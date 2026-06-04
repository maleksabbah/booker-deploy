# Booker — Multi-Service Football Court Booking Platform

A football court booking system built as four Spring Boot services on a shared PostgreSQL database, with race-condition-free slot reservation enforced at the database layer.

Booker lets players browse courts, check availability, and book time slots — either privately or as public games that other players can join. Facility owners manage their courts, set weekly availability, block off maintenance windows, and track check-ins. A background worker handles time-sensitive state transitions (hold expiration, quorum checks, no-show detection) on a scheduled cadence.

Deployed on AWS (ECS Fargate, RDS, ALB).

## What it does

**Players** browse public facilities and courts, check real-time availability, and create bookings. Private bookings are confirmed instantly. Public bookings enter a hold period where other players can join — if enough players join before the hold expires, the booking is confirmed automatically.

**Owners** register facilities, add courts with sport type and surface, define weekly availability windows, and create blackout periods. They view their court schedule and manage booking lifecycle: mark players as seated on arrival, complete games, or flag no-shows.

**Worker** runs in the background with no API. It expires holds that didn't reach quorum, auto-confirms bookings that did, detects no-shows after the slot start time, and cleans up stale idempotency records.

## Architecture

Booker is four services and a dedicated migration runner, all sharing one PostgreSQL database. There is no service-to-service HTTP — all cross-service coordination happens through database state. Each service connects to Postgres independently, reads and writes the tables it cares about, and never calls another service directly.

The schema is owned by a standalone migration project so that no service has special database privileges over the others. The three runtime services have Liquibase disabled and JPA set to `validate` — they trust the schema but never modify it.

```mermaid
flowchart TB
    CL["Client"]

    CL -->|"REST"| US["User Service<br/>browse, book, cancel"]
    CL -->|"REST"| OS["Owner Service<br/>manage, schedule, check-in"]

    US -->|"validate"| PG[("PostgreSQL 16<br/>9 tables · GIST constraint")]
    OS -->|"validate"| PG
    WS["Worker Service<br/>holds, quorum, no-shows"] -->|"validate"| PG
    DB["Database<br/>Liquibase migrations"] -->|"DDL"| PG

    classDef client fill:#F1EFE8,color:#2C2C2A,stroke:#5F5E5A
    classDef user fill:#E6F1FB,color:#042C53,stroke:#185FA5
    classDef owner fill:#E1F5EE,color:#04342C,stroke:#0F6E56
    classDef worker fill:#FAECE7,color:#4A1B0C,stroke:#993C1D
    classDef db fill:#EEEDFE,color:#26215C,stroke:#534AB7
    classDef pg fill:#EEEDFE,color:#26215C,stroke:#534AB7

    class CL client
    class US user
    class OS owner
    class WS worker
    class DB client
    class PG pg
```

## Services

| Service | Repo | Responsibility |
|---------|------|----------------|
| User Service | `booker-user-service` | Player-facing API. Auth (JWT + refresh tokens), browse facilities/courts, check availability, create/cancel/join bookings. |
| Owner Service | `booker-owner-service` | Owner-facing API. Facility and court CRUD, weekly availability, blackout management, booking state transitions (seat, complete, no-show). |
| Worker Service | `booker-worker-service` | Background jobs. Hold expiration, quorum checks, no-show detection, idempotency cleanup. No HTTP endpoints. |
| Database | `booker-database` | Schema owner. Runs Liquibase migrations on startup, then exits. All 9 tables + the GIST exclusion constraint. |
| Deploy | `booker-deploy` | Docker Compose for local dev, ECS Fargate task definitions, deployment scripts. |

## Booking flow

### Private booking (instant)

A player picks a court and time slot. The user-service creates a booking with state `CONFIRMED` in a single INSERT. If the time slot overlaps with an existing active booking on the same court, the PostgreSQL GIST exclusion constraint rejects the insert — the application catches the `DataIntegrityViolationException` and returns a conflict response. No application-level locking.

### Public booking (hold → quorum → confirm)

A player creates a public booking. The user-service inserts it as `HELD` with a `hold_expires_at` timestamp. Other players can join via a compare-and-swap atomic UPDATE that increments `slots_filled` only if the current value matches what the joiner saw — preventing over-subscription under concurrent joins.

The worker-service polls on a schedule:
1. **Hold expiration (every 5s)** — bookings still `HELD` past their deadline are flipped to `CANCELLED`.
2. **Quorum check (every 30s)** — `HELD` bookings approaching their slot start with enough players are confirmed; those without enough are cancelled.
3. **No-show detection (every 60s)** — `CONFIRMED` bookings 15 minutes past slot start with no check-in are marked `NO_SHOW`.

### Booking states

```
PRIVATE:  → CONFIRMED → SEATED → COMPLETED
                                → NO_SHOW
                      → CANCELLED (by player)

PUBLIC:   → HELD → CONFIRMED → SEATED → COMPLETED
                                       → NO_SHOW
                             → CANCELLED (by player/system)
                → CANCELLED (hold expired / quorum failed)
```

### State transitions by service

| Transition | Who | How |
|------------|-----|-----|
| → CONFIRMED (private) | User Service | INSERT with GIST constraint |
| → HELD (public) | User Service | INSERT |
| HELD → CONFIRMED | Worker Service | Scheduled quorum check |
| HELD → CANCELLED | Worker Service | Scheduled hold expiration |
| CONFIRMED → SEATED | Owner Service | Compare-and-swap UPDATE + idempotency key |
| SEATED → COMPLETED | Owner Service | Compare-and-swap UPDATE + idempotency key |
| CONFIRMED → NO_SHOW | Worker Service / Owner Service | Scheduled detection or manual |
| Any active → CANCELLED | User Service | Player-initiated cancel |

## Concurrency design

Three mechanisms prevent race conditions, each solving a different problem:

**GIST exclusion constraint.** A PostgreSQL exclusion constraint over `(court_id, tsrange(slot_start, slot_end))` filtered to active booking states. The database itself rejects any INSERT or UPDATE that would create an overlapping slot on the same court. This replaces application-level locking entirely — two concurrent booking requests for the same slot will have one succeed and one fail at the constraint level.

**Compare-and-swap atomic UPDATEs.** For public booking joins and state transitions, the service issues an UPDATE with a WHERE clause that includes the expected current state. If another transaction changed the state first, the UPDATE affects zero rows, and the service knows the operation was contested.

**Idempotency table.** State-changing endpoints accept an `Idempotency-Key` header. Before executing, the service checks a dedicated `idempotency_records` table — if the key exists, the stored response is replayed. This makes every state-changing call safely retryable across network blips and client retries.

## Database schema

Nine tables, managed by 10 Liquibase changesets:

```
users
  └── user_roles
  └── refresh_tokens

facilities (owner_user_id → users)
  └── courts (sport, surface, capacity, price)
       └── court_availability (weekly recurring windows)
       └── court_blackouts (one-off closures)
       └── bookings (GIST exclusion constraint on court + time range)
            └── booking_participants

idempotency_records (standalone, keyed by idempotency key + endpoint)
```

## Tech stack

- **Language:** Java 21
- **Framework:** Spring Boot 3.5, Spring MVC (blocking)
- **Auth:** Spring Security, JWT access tokens + database-stored refresh tokens
- **Persistence:** Spring Data JPA, Hibernate, PostgreSQL 16
- **Migrations:** Liquibase (YAML changesets)
- **Validation:** Jakarta Bean Validation
- **Build:** Maven
- **Infra:** Docker, AWS (ECS Fargate behind ALB, RDS Multi-AZ, Secrets Manager, CloudWatch)

## Design decisions

**Shared database over per-service databases.** The booking data is one logical thing — players' bookings and owners' schedules are the same rows. Splitting databases would create a consistency nightmare for overlapping-slot prevention. One database, one source of truth, one GIST constraint.

**No service-to-service HTTP.** Services coordinate through database state rather than calling each other. The worker doesn't ask user-service "is this hold expired?" — it queries the bookings table directly. This eliminates an entire class of failure modes (timeouts, retries, circuit breakers, service discovery) and keeps the system simple.

**Dedicated migration runner.** Schema changes are owned by a single project so no service has DDL privileges in production. The three runtime services validate the schema on startup but never modify it.

**Database-level slot exclusion.** The GIST constraint is the authoritative guard against double-booking, not application logic. Two concurrent requests hitting different service instances will still have one rejected by PostgreSQL. This is stronger than any application-level lock because it works regardless of how many service replicas are running.

**Blocking over reactive.** Spring MVC with blocking I/O, not WebFlux. The workload is database-bound CRUD — reactive would add complexity without meaningful throughput gains at this scale.
