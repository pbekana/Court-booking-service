# Court Booking Service

A backend reservation and booking management system for a community sports club operating multiple courts across multiple venues. Built with **Python 3.11+**, **FastAPI**, **SQLAlchemy 2.0**, **Alembic**, and **PostgreSQL 15+**.

The service provides JWT authentication, role-based access control, venue and court management, peak/off-peak pricing, two-step hold-and-confirm reservations, PostgreSQL GiST double-booking prevention, member active booking limits, idempotent payment and refund processing, weekly recurring bookings, and staff court utilization reporting.

---

## Table of Contents

- [Architecture & Project Structure](#architecture--project-structure)
- [Tech Stack & Requirements](#tech-stack--requirements)
- [Getting Started](#getting-started)
  - [Environment Variables](#environment-variables)
  - [Database Setup & Migrations](#database-setup--migrations)
  - [Running the Server](#running-the-server)
  - [Development Seeding Scripts](#development-seeding-scripts)
- [Authentication & RBAC](#authentication--rbac)
- [Core Domain & Concurrency Design](#core-domain--concurrency-design)
  - [Database Tables](#database-tables)
  - [Double-Booking Prevention](#double-booking-prevention)
  - [Member Booking Limit (Max 3)](#member-booking-limit-max-3)
  - [Idempotency & Transaction Safety](#idempotency--transaction-safety)
- [Modules & API Reference](#modules--api-reference)
  - [1. Authentication (`/api/v1/auth`)](#1-authentication-apiv1auth)
  - [2. Venues (`/api/v1/venues`)](#2-venues-apiv1venues)
  - [3. Courts & Availability (`/api/v1/courts`, `/courts`)](#3-courts--availability-apiv1courts-courts)
  - [4. Peak & Off-Peak Pricing (`/pricing-rules`, `/pricing/preview`)](#4-peak--off-peak-pricing-pricing-rules-pricingpreview)
  - [5. Temporary Holds & Confirmation (`/holds`)](#5-temporary-holds--confirmation-holds)
  - [6. Bookings & Cancellations / Refunds (`/bookings`)](#6-bookings--cancellations--refunds-bookings)
  - [7. Member Booking Limits (`/members`)](#7-member-booking-limits-members)
  - [8. Payments & Webhooks (`/payments`)](#8-payments--webhooks-payments)
  - [9. Weekly Recurring Bookings (`/recurring-bookings`)](#9-weekly-recurring-bookings-recurring-bookings)
  - [10. Staff Utilization Reports (`/staff/reports`)](#10-staff-utilization-reports-staffreports)
- [Payment Provider Abstraction](#payment-provider-abstraction)
- [Hold Expiration Worker](#hold-expiration-worker)
- [Testing & Code Quality](#testing--code-quality)
- [Interactive API Documentation](#interactive-api-documentation)

---

## Architecture & Project Structure

The backend follows a layered architecture separating HTTP routing, request/response validation, business logic, database access, and external payment provider integrations:

```text
Court-booking-service/
├── README.md
├── scripts/                          # Repo-root wrappers for dev seeding scripts
│   ├── create_admin.py
│   └── create_staff.py
└── Backend/
    ├── alembic/                      # Alembic migration environment & revisions
    │   └── versions/
    │       ├── fe107379e541_add_hold_fields_and_constraints.py
    │       ├── 90702aa288f3_add_pricing_rule_is_active_and_relax_.py
    │       └── a305ff6e6967_create_refunds_table.py
    ├── alembic.ini
    ├── Design.md                     # Original system design specification
    ├── pyproject.toml                # Ruff configuration
    ├── pytest.ini                    # Pytest configuration
    ├── scripts/                      # Development-only ADMIN/STAFF seeding utilities
    │   ├── create_admin.py
    │   ├── create_staff.py
    │   └── seed_user.py
    ├── app/
    │   ├── main.py                   # FastAPI app initialization, exception handlers, router mounting
    │   ├── requirement.txt           # Python dependencies
    │   ├── auth/
    │   │   ├── dependencies.py       # get_current_user, require_role, require_roles
    │   │   └── router.py             # /api/v1/auth endpoints
    │   ├── core/
    │   │   ├── config.py             # Environment loading (DATABASE_URL, PORT, HOLD_DURATION_MINUTES)
    │   │   ├── db.py                 # SQLAlchemy engine, SessionLocal, Base, get_db
    │   │   └── security.py           # bcrypt hashing & HS256 JWT creation
    │   ├── database/
    │   │   └── connection.py         # Database connection re-exports
    │   ├── models/                   # SQLAlchemy 2.0 ORM models
    │   │   ├── user.py
    │   │   ├── venue.py
    │   │   ├── court.py
    │   │   ├── reservations.py
    │   │   ├── hold.py
    │   │   ├── booking.py
    │   │   ├── payment.py
    │   │   ├── refund.py
    │   │   ├── pricing_rules.py
    │   │   ├── recurring_series.py
    │   │   ├── booking_ocurrences.py
    │   │   └── idempotency.py
    │   ├── schemas/                  # Pydantic v2 schemas
    │   ├── repositories/             # Persistence & query helpers
    │   ├── services/                 # Core business logic & transaction orchestration
    │   ├── routers/                  # FastAPI route handlers
    │   ├── providers/                # Payment provider interface & mock implementation
    │   │   ├── base.py
    │   │   └── mock_payment_provider.py
    │   └── workers/
    │       └── hold_expiration.py    # Stale hold expiration helper
    └── tests/
        ├── conftest.py               # Transactional savepoint fixtures & TestClient setup
        ├── unit/                     # 18 unit test modules
        ├── integration/              # 12 API integration test modules
        ├── concurrency/              # 5 multi-threaded PostgreSQL concurrency test suites
        └── transactions/             # 2 transaction rollback & atomicity test suites
```

---

## Tech Stack & Requirements

- **Language:** Python 3.11+
- **Web Framework:** FastAPI (`fastapi[standard]`)
- **ORM & Migrations:** SQLAlchemy 2.0, Alembic, `psycopg[binary]`
- **Database:** PostgreSQL 15+ (uses `gen_random_uuid()`, `tstzrange`, and `btree_gist` exclusion constraints)
- **Validation:** Pydantic v2 (`pydantic`, `pydantic-settings`, `email-validator`)
- **Security:** `python-jose[cryptography]` (HS256 JWT), `passlib[bcrypt]` (`bcrypt<5`)
- **Testing & Tooling:** `pytest`, `pytest-asyncio`, `httpx`, `ruff`, `mypy`

---

## Getting Started

### Environment Variables

Create `Backend/.env` (or export variables in your shell):

| Variable | Required | Default | Description |
|---|:---:|---|---|
| `DATABASE_URL` | Yes | — | PostgreSQL connection string (e.g. `postgresql://postgres:password@localhost:5432/court_booking_service`) |
| `JWT_SECRET` | Yes | — | Secret key used to sign and verify HS256 JWT tokens |
| `PORT` | No | `8000` | Application server port |
| `HOLD_DURATION_MINUTES` | No | `10` | Lifetime of temporary court holds in minutes |
| `TEST_DATABASE_URL` | Tests | `postgresql://postgres:123456@localhost:5432/court_booking_service_test_db` | PostgreSQL database URL used by `pytest` |
| `ENVIRONMENT` / `APP_ENV` / `ENV` | No | — | Set to `prod` or `production` in production to disable dev seeding scripts |

### Database Setup & Migrations

Ensure PostgreSQL is running and the `btree_gist` extension is permitted on your target database. Run Alembic migrations from `Backend/`:

```bash
cd Backend
alembic upgrade head
```

Applied migrations (`Backend/alembic/versions/`):
1. `fe107379e541` — Enables `btree_gist`, adds `court_id`/`start_time`/`end_time` to `holds`, configures `holds_court_id_tstzrange_excl` and `bookings_court_id_tstzrange_excl` GiST exclusion constraints.
2. `90702aa288f3` — Adds `pricing_rules.is_active` with `idx_pricing_rules_active` and relaxes `pricing_rules_check` to `start_time != end_time` for overnight rules.
3. `a305ff6e6967` — Creates the `refunds` table with status/amount check constraints, unique `idempotency_key`, and partial unique index `idx_refunds_booking_payment_success`.

### Running the Server

```bash
cd Backend
.venv/bin/uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload
```

### Development Seeding Scripts

`ADMIN` and `STAFF` accounts cannot be self-registered through `/api/v1/auth/register`. In non-production environments, use the CLI seeding scripts (which prompt securely for passwords via `getpass` when `--password` is omitted):

```bash
# From repository root or Backend/
python scripts/create_admin.py
python scripts/create_staff.py

# Non-interactive example
python Backend/scripts/create_admin.py --name "Admin User" --email "admin@example.com" --password "securePass123!"
```

> **Production Safety:** `Backend/scripts/seed_user.py` checks `ENVIRONMENT`, `APP_ENV`, and `ENV` and refuses to execute if any equals `prod` or `production`.

---

## Authentication & RBAC

Authentication uses stateless **HS256 JWT Bearer tokens** (`ACCESS_TOKEN_EXPIRE_MINUTES = 60`) containing `sub` (user UUID) and `role`. Passwords are hashed with `bcrypt` and limited to 72 UTF-8 bytes (`min_length=8` on registration).

The system defines three roles:
- **`MEMBER`**: Can browse active venues/courts, check availability, preview pricing, manage their own holds, confirm/cancel bookings, create/manage recurring bookings, and inspect their booking limit and own payments/refunds.
- **`STAFF`**: Can view all venues/courts (including inactive), create venues, view other users' bookings/payments/refunds/recurring series, cancel bookings/series, and view weekly utilization reports.
- **`ADMIN`**: Full access across venues, courts, pricing rules, bookings, payments, refunds, recurring series, and staff utilization reports.

### Permissions Matrix

| Resource / Action | Unauthenticated | MEMBER | STAFF | ADMIN |
|---|:---:|:---:|:---:|:---:|
| Register / Login (`/api/v1/auth/*`) | ✅ | ✅ | ✅ | ✅ |
| View active venues & courts | ❌ 401 | ✅ | ✅ | ✅ |
| View inactive venues & courts (`active_only=false`) | ❌ 401 | ❌ (Forced active only) | ✅ | ✅ |
| Create venue (`POST /api/v1/venues`) | ❌ 401 | ❌ 403 | ✅ | ✅ |
| Update / deactivate venue | ❌ 401 | ❌ 403 | ❌ 403 | ✅ |
| Create / update / deactivate court | ❌ 401 | ❌ 403 | ❌ 403 | ✅ |
| Check court availability (`GET .../availability`) | ✅ (Public) | ✅ | ✅ | ✅ |
| View pricing rules / preview pricing | ❌ 401 | ✅ | ✅ | ✅ |
| Create / update / delete pricing rules | ❌ 401 | ❌ 403 | ❌ 403 | ✅ |
| Create / view / confirm / cancel own holds | ❌ 401 | ✅ (Own only) | ✅ (Own only) | ✅ (Own only) |
| View / cancel / refund booking | ❌ 401 | ✅ (Own only) | ✅ (Any) | ✅ (Any) |
| View / cancel recurring series & occurrences | ❌ 401 | ✅ (Own only) | ✅ (Any) | ✅ (Any) |
| View payment by ID or reference | ❌ 401 | ✅ (Own only) | ✅ (Any) | ✅ (Any) |
| Payment webhook (`POST /payments/webhook`) | ✅ (Signature verified) | — | — | — |
| Weekly utilization report (`GET /staff/reports/utilization`) | ❌ 401 | ❌ 403 | ✅ | ✅ |

---

## Core Domain & Concurrency Design

### Database Tables

| Table | Model (`Backend/app/models/`) | Purpose |
|---|---|---|
| `users` | `User` | Member, staff, and admin accounts (`role`, `is_active`, `password_hash`) |
| `venues` | `Venue` | Physical clubs with IANA `timezone` (default `Africa/Addis_Ababa`), `opening_time`, `closing_time`, `is_active` |
| `courts` | `Court` | Individual courts belonging to a venue (`unique(venue_id, name)`, `sport_type`, `is_active`) |
| `pricing_rules` | `PricingRule` | Peak/off-peak hourly rates per court, time window, optional `day_of_week`, and effective date range |
| `reservations` | `Reservation` | Central occupancy ledger (`HELD`, `CONFIRMED`, `EXPIRED`, `CANCELLED`) used for availability & member limit counting |
| `holds` | `Hold` | Temporary court locks (`ACTIVE`, `HELD`, `CONFIRMED`, `EXPIRED`, `CANCELLED`) with `expires_at` and optional `idempotency_key` |
| `bookings` | `Booking` | Confirmed reservations (`CONFIRMED`, `CANCELLED`) storing immutable `total_price` and `currency` snapshots |
| `payments` | `Payment` | Payment attempts (`PENDING`, `PROCESSING`, `SUCCESS`, `FAILED`, `REFUND_PENDING`, `REFUNDED`) linked exclusively to either `hold_id` or `booking_id` |
| `refunds` | `Refund` | Cancellation refund ledger (`PENDING`, `PROCESSING`, `SUCCESS`, `FAILED`) with unique `idempotency_key` |
| `recurring_series` | `RecurringSeries` | Weekly recurring schedule definitions (`day_of_week`, time range, date range, `status`) |
| `booking_occurrences` | `BookingOccurrence` | Links a confirmed `Booking` to a specific `occurrence_date` in a `RecurringSeries` |
| `idempotency_records` | `IdempotencyRecord` | Request-level idempotency store (`unique(user_id, idempotency_key)` + SHA-256 `request_hash`) |

### Double-Booking Prevention

Double-booking is prevented by both application-level locking and PostgreSQL database constraints using half-open intervals `[start, end)` (adjacent back-to-back bookings are permitted):

1. **PostgreSQL GiST Exclusion Constraints** (`btree_gist`):
   - `holds`: `EXCLUDE USING gist (court_id WITH =, tstzrange(start_time, end_time, '[)') WITH &&) WHERE (status = 'ACTIVE')`
   - `bookings`: `EXCLUDE USING gist (court_id WITH =, tstzrange(start_at, end_at, '[)') WITH &&) WHERE (status = 'CONFIRMED')`
2. **Row-Level Serialization**: Hold creation, confirmation, and recurring series creation acquire `SELECT ... FOR UPDATE` on the target `courts` row, expire stale holds for that court (`HoldRepository.expire_stale_holds`), and re-check overlapping holds/bookings before inserting.

### Member Booking Limit (Max 3)

Each member is limited to **`MAX_ACTIVE_FUTURE_BOOKINGS = 3`** active future bookings at any time (`Backend/app/services/booking_limit_service.py`):
- **Counts toward the limit:** `Reservation` rows with `status = 'HELD'` and `expires_at > now()`, or `status = 'CONFIRMED'` and `end_at > now()`.
- **Excluded:** Expired holds (lazily transitioned to `EXPIRED` before evaluation), `CANCELLED` reservations, and completed past bookings (`end_at <= now()`).
- **Concurrency lock:** Before evaluating the limit, `BookingLimitService.acquire_member_lock` acquires a row lock (`SELECT id FROM users WHERE id = :user_id FOR UPDATE`) and a transaction-scoped advisory lock (`SELECT pg_advisory_xact_lock(:lock_id)`).
- **Confirmation exclusion:** Confirming an existing hold excludes that hold's own `reservation_id` so it is not double-counted.
- **Error format (`409 Conflict`):** Raises `BookingLimitExceededException`:
  ```json
  {
    "success": false,
    "message": "You have reached the maximum limit of 3 active future bookings.",
    "detail": "You have reached the maximum limit of 3 active future bookings.",
    "data": {
      "booking_limit": 3,
      "active_bookings": 3,
      "remaining_bookings": 0
    }
  }
  ```

### Idempotency & Transaction Safety

- **Hold Creation (`POST /holds`):** Checks `(user_id, idempotency_key)` on `holds`. Reusing a key with identical `(court_id, start_time, end_time)` returns the existing hold; reusing it with different parameters returns `409 Conflict`.
- **Hold Confirmation (`POST /holds/{id}/confirm`):** Stores a SHA-256 request hash in `idempotency_records`. Retries return the existing `Booking` without re-charging; conflicting key reuse returns `409 Conflict`. Already-confirmed holds also return their existing `Booking`.
- **Booking Cancellation (`POST /bookings/{id}/cancel`):** Uses `idempotency_records` and locks the `bookings` row (`SELECT ... FOR UPDATE`). Cancellation commits the `CANCELLED` booking/reservation and `PENDING` refund *before* calling the external payment provider, so provider outages never roll back slot release.
- **Refund Idempotency:** `refunds` enforces a unique `idempotency_key` (`refund-booking-{booking.id}-{payment.id}`) and a partial unique index preventing more than one `SUCCESS` refund per `(booking_id, payment_id)`.
- **All-or-Nothing Recurring Series:** Creating a recurring series wraps `RecurringSeries`, `Reservation`, and `Hold` creation in one database transaction; any conflict rolls back the entire series.

---

## Modules & API Reference

> **Router Prefix Note:** In `Backend/app/main.py`, most domain routers are mounted both at the root path (e.g. `/holds`, `/bookings`, `/payments`, `/pricing-rules`, `/recurring-bookings`, `/members`, `/staff`) and under `/api/v1/...`. Auth (`/api/v1/auth`) and Venues (`/api/v1/venues`) are mounted under `/api/v1` only; Courts is mounted at `/api/v1/courts`, with availability also mounted at `/courts/{court_id}/availability`.

### 1. Authentication (`/api/v1/auth`)

| Method | Endpoint | Auth | Description |
|---|---|---|---|
| `POST` | `/api/v1/auth/register` | Public | Register a new `MEMBER` (`full_name`, `email`, `password`). Returns `201` with `{user, token}`. (Also aliased at `/api/v1/auth/signup`). |
| `POST` | `/api/v1/auth/login` | Public | Authenticate with `email` and `password`. Rejects inactive users (`401`). Returns `{user, token}`. |
| `POST` | `/api/v1/auth/logout` | Bearer | Stateless logout acknowledgment returning the current user. |
| `GET` | `/api/v1/auth/me` | Bearer | Returns `{"user": {id, full_name, email, role}}`. |
| `GET` | `/api/v1/auth/staff/me` | `STAFF` | Returns `UserPublic` for an authenticated staff user. |

### 2. Venues (`/api/v1/venues`)

| Method | Endpoint | Auth | Description |
|---|---|---|---|
| `POST` | `/api/v1/venues` | `ADMIN`, `STAFF` | Create a venue (`name`, optional `address`, valid IANA `timezone`, `opening_time < closing_time`). Returns `201`. |
| `GET` | `/api/v1/venues` | Bearer | List venues. Query `active_only` (bool, default `true`); `MEMBER` always sees active only. |
| `GET` | `/api/v1/venues/{venue_id}` | Bearer | Retrieve a venue by UUID (`404` if missing or inactive for `MEMBER`). |
| `PATCH` | `/api/v1/venues/{venue_id}` | `ADMIN` | Partially update venue details (`opening_time < closing_time` enforced). |
| `DELETE` | `/api/v1/venues/{venue_id}` | `ADMIN` | Soft-deactivate venue (`is_active = false`). Rejects with `409 Conflict` if any court has active future reservations (`HELD` or `CONFIRMED` with `end_at > now()`). Returns `204`. |

### 3. Courts & Availability (`/api/v1/courts`, `/courts`)

| Method | Endpoint | Auth | Description |
|---|---|---|---|
| `POST` | `/api/v1/courts` | `ADMIN` | Create a court (`venue_id`, `name`, `sport_type`). Venue must exist (`404`) and be active (`400`); name must be unique per venue (`409`). |
| `GET` | `/api/v1/courts` | Bearer | List courts with optional filters `venue_id`, `sport_type` (case-insensitive), `active_only`. |
| `GET` | `/api/v1/courts/{court_id}` | Bearer | Retrieve court details including nested `venue`. |
| `PATCH` | `/api/v1/courts/{court_id}` | `ADMIN` | Update court name, sport type, active status, or move to another active venue. |
| `DELETE` | `/api/v1/courts/{court_id}` | `ADMIN` | Soft-deactivate court (`is_active = false`). Rejects with `409 Conflict` if active future reservations exist. Returns `204`. |
| `GET` | `/courts/{court_id}/availability` <br> `/api/v1/courts/{court_id}/availability` | Public | Check availability for timezone-aware query params `start_at` and `end_at`. |

**Availability Check Behavior:**
1. Validates court exists (`404`), is active, and its venue is active (returns `200` with `available: false` if inactive).
2. Validates `end_at > start_at` and `start_at > now()` (`400`), and timezone presence (`422`).
3. Evaluates interval in the venue's local IANA timezone; rejects overnight/cross-day intervals or times outside `[opening_time, closing_time]` (`available: false`).
4. Runs `cleanup_expired_holds(db, court_id=court_id)` and commits before checking overlapping `Reservation`, `Booking`, or `Hold` rows.
5. Calculates and returns `PricingBreakdown` when `available: true`.

### 4. Peak & Off-Peak Pricing (`/pricing-rules`, `/pricing/preview`)

All pricing endpoints are mounted at both `/...` and `/api/v1/...`:

| Method | Endpoint | Auth | Description |
|---|---|---|---|
| `POST` | `/pricing-rules` | `ADMIN` | Create a `PEAK` or `OFF_PEAK` rule (`court_id`, `start_time`, `end_time`, optional `day_of_week` `0..6`, `hourly_rate > 0`, 3-letter `currency`, `effective_from`, optional `effective_until`). Rejects overlapping rules (`409`). |
| `GET` | `/pricing-rules` | Bearer | List rules with optional `court_id`, `active_only`, and `effective_date` filters. |
| `GET` | `/pricing-rules/{rule_id}` | Bearer | Get a single pricing rule (`404` if not found). |
| `GET` | `/courts/{court_id}/pricing-rules` | Bearer | List pricing rules for a specific court. |
| `PUT` | `/pricing-rules/{rule_id}` | `ADMIN` | Update a pricing rule (`409` if updated schedule conflicts with another active rule). |
| `DELETE` | `/pricing-rules/{rule_id}` | `ADMIN` | Soft-deactivate a pricing rule (`is_active = false`) to preserve audit history. |
| `POST` | `/pricing/preview` | Bearer | Calculate a `PricingBreakdown` (`currency`, `total_price`, `segments`) for `{court_id, start_at, end_at}`. |

**Pricing Calculation Engine (`Backend/app/services/pricing_service.py`):**
- Evaluates local dates, times, and weekdays in the venue's IANA timezone.
- Supports **overnight rules** (`start_time > end_time`, e.g. `22:00:00` to `06:00:00`) and intervals crossing midnight.
- Splits the requested window at midnight and rule boundaries, samples segment midpoints, prefers day-specific rules (`day_of_week != null`) over general rules (`day_of_week == null`), and rejects uncovered or ambiguous intervals with `422 Unprocessable Content`.
- Computes subtotals with `Decimal` arithmetic quantized to `0.01`, merges adjacent segments with identical `(pricing_type, hourly_rate)`, and snapshots `total_price` and `currency` onto `Booking` upon confirmation.

### 5. Temporary Holds & Confirmation (`/holds`)

Mounted at `/holds` and `/api/v1/holds`:

| Method | Endpoint | Auth | Description |
|---|---|---|---|
| `POST` | `/holds` | Bearer | Create a temporary hold (`{court_id, start_time, end_time, idempotency_key?}`). Also accepts `Idempotency-Key` header. Enforces 3-booking limit and court locks. Returns `201`. |
| `GET` | `/holds/{hold_id}` | Bearer (Owner) | Retrieve hold details. Automatically transitions expired holds (`expires_at <= now`) to `EXPIRED`. |
| `POST` | `/holds/{hold_id}/confirm` | Bearer (Owner) | Atomically confirms hold + processes payment + creates `Booking` (and `BookingOccurrence` if part of a recurring series). Supports `Idempotency-Key` header. |
| `DELETE` | `/holds/{hold_id}` | Bearer (Owner) | Cancel an `ACTIVE` unexpired hold and set its reservation to `CANCELLED`. |

**Hold Confirmation Flow (`HoldService.confirm_hold`):**
1. Validates idempotency key (`idempotency_records`), ownership (`403`), and active/unexpired hold status (`400` if cancelled/expired).
2. Acquires member lock, court lock, and hold `SELECT ... FOR UPDATE`.
3. Re-checks booking limit (excluding `hold.reservation_id`) and court booking conflicts (`409`).
4. Calculates price snapshot (if court has pricing rules; otherwise `0.00` `ETB`).
5. Processes or reconciles payment via `BasePaymentProvider` (`initiate_payment` + `verify_payment`), or records a `FREE` payment when `total_price == 0.00`.
6. Marks hold and reservation `CONFIRMED`, inserts `Booking`, transfers `payment.booking_id` (clearing `payment.hold_id`), links any matching `RecurringSeries` occurrence, and saves the idempotency record.

### 6. Bookings & Cancellations / Refunds (`/bookings`)

Mounted at `/bookings` and `/api/v1/bookings`:

| Method | Endpoint | Auth | Description |
|---|---|---|---|
| `GET` | `/bookings` | Bearer | List all bookings belonging to the authenticated user (ordered by `start_at` descending). |
| `GET` | `/bookings/{booking_id}` | Bearer (Owner / `STAFF` / `ADMIN`) | Retrieve booking details including attached payment. |
| `POST` | `/bookings/{booking_id}/cancel` | Bearer (Owner / `STAFF` / `ADMIN`) | Cancel a `CONFIRMED` future booking and initiate a refund if eligible. Supports `Idempotency-Key` header. |
| `GET` | `/bookings/{booking_id}/refund` | Bearer (Owner / `STAFF` / `ADMIN`) | View refund eligibility, status, amount, and provider refund ID for a booking. |
| `POST` | `/bookings/{booking_id}/refund/retry` | Bearer (Owner / `STAFF` / `ADMIN`) | Retry a `PENDING` or `FAILED` refund for a cancelled booking. |

**Cancellation & Refund Policy (`Backend/app/services/refund_service.py`):**
- Cancelling an already-cancelled or already-started (`now >= start_at`) booking returns `409 Conflict`.
- **At least 24 hours before `start_at` (`start_at - now >= timedelta(hours=24)`):** Eligible for **100% refund**.
- **Less than 24 hours before `start_at`:** **0% refund** (`refund.eligible = false`, `refund.amount = 0.00`).
- Cancellation commits the `CANCELLED` booking/reservation and `PENDING` refund first, then invokes the payment provider outside the DB lock so a provider failure marks the refund `FAILED` (retryable via `/refund/retry` or `RefundService.process_pending_refunds`) without leaving the slot blocked.

### 7. Member Booking Limits (`/members`)

Mounted at `/members` and `/api/v1/members`:

| Method | Endpoint | Auth | Description |
|---|---|---|---|
| `GET` | `/members/me/booking-limit` | Bearer | Returns `{booking_limit: 3, active_bookings, remaining_bookings, active_reservations}` after expiring stale holds for the member. |

### 8. Payments & Webhooks (`/payments`)

Mounted at `/payments` and `/api/v1/payments`:

| Method | Endpoint | Auth | Description |
|---|---|---|---|
| `GET` | `/payments/{payment_id}` | Bearer (Owner / `STAFF` / `ADMIN`) | Retrieve a payment by UUID. Ownership checked via linked `booking` or `hold`. |
| `GET` | `/payments/reference/{payment_reference}` | Bearer (Owner / `STAFF` / `ADMIN`) | Retrieve a payment by its unique `payment_reference` (e.g. `PAY-...`). |
| `POST` | `/payments/webhook` | Signature Verified | Receives asynchronous provider callbacks (`PaymentWebhookPayload`). Rejects missing/`"invalid_sig"` signatures (`401`), looks up the payment, verifies status server-to-server via `provider.verify_payment(...)`, and updates payment status safely. |

### 9. Weekly Recurring Bookings (`/recurring-bookings`)

Mounted at root and `/api/v1`:

| Method | Endpoint | Auth | Description |
|---|---|---|---|
| `POST` | `/recurring-bookings` <br> (`/recurring-series` hidden alias) | Bearer | Create a weekly recurring series (`{court_id, day_of_week, start_time, end_time, recurrence_start_date, recurrence_end_date}`). Returns `201` with `RecurringSeriesDetailResponse`. |
| `GET` | `/recurring-bookings` <br> (`/recurring-series` hidden alias) | Bearer | List all recurring series and per-occurrence details for the authenticated member. |
| `GET` | `/recurring-bookings/{series_id}` <br> (`/recurring-series/{series_id}` hidden alias) | Bearer (Owner / `STAFF` / `ADMIN`) | Retrieve a single recurring series and its occurrences. |
| `POST` | `/recurring-bookings/{series_id}/occurrences/{occurrence_id}/cancel` | Bearer (Owner / `STAFF` / `ADMIN`) | Cancel a single occurrence (cancels confirmed `Booking` using 24h refund policy, or cancels unconfirmed `Hold`). |
| `DELETE` | `/recurring-occurrences/{occurrence_id}` | Bearer (Owner / `STAFF` / `ADMIN`) | Legacy hidden alias for cancelling an individual occurrence. |
| `POST` | `/recurring-bookings/{series_id}/cancel` | Bearer (Owner / `STAFF` / `ADMIN`) | Cancel the series and all remaining future holds/bookings; past occurrences remain untouched. |

**Recurring Booking Policy:**
- Validates that the court and venue are active, `start_time < end_time`, `recurrence_end_date >= recurrence_start_date`, venue operating schedule is non-overnight, and requested times fall within venue operating hours.
- Generates weekly dates matching `day_of_week` (`0=Monday .. 6=Sunday`) and requires all occurrences to be in the future.
- **All-or-nothing atomicity:** Enforces the 3-booking member limit across `current_active + len(occurrences)` and checks availability for every date; if any occurrence fails or conflicts, the entire transaction rolls back with zero orphaned records.
- Occurrences start as temporary `Hold`s (`idempotency_key` tagged with `recurring:{series.id}:{date}`) and become `BookingOccurrence` records when each hold is confirmed via `POST /holds/{hold_id}/confirm`.

### 10. Staff Utilization Reports (`/staff/reports`)

Mounted at `/staff/reports` and `/api/v1/staff/reports`:

| Method | Endpoint | Auth | Description |
|---|---|---|---|
| `GET` | `/staff/reports/utilization` | `STAFF`, `ADMIN` | Compute weekly court utilization across active courts and active venues. |

**Query Parameters:**
- `venue_id` (UUID, optional): Filter by venue (`404` if venue does not exist).
- `court_id` (UUID, optional): Filter by court (`404` if missing; `400` if court does not belong to `venue_id`).
- `start_date` / `end_date` (date, optional): Date range inclusive. Defaults to Monday–Sunday of the current week (in the target venue's timezone, or UTC when unfiltered). Supplying only one bound defaults to a 7-day window; `end_date < start_date` returns `400`.

**Calculation Rules (`Backend/app/services/utilization_service.py`):**
- Computes daily UTC operating windows from `[opening_time, closing_time]` in each venue's IANA timezone (accurately handling DST transitions).
- Counts only `CONFIRMED` bookings clipped to operating windows; `CANCELLED` and `EXPIRED` bookings are excluded, and each booking ID is counted once.
- Formula: $\text{Utilization Percentage} = \frac{\text{Confirmed Booked Hours}}{\text{Total Operating Hours}} \times 100$ (rounded with `Decimal` `ROUND_HALF_UP` to 2 decimal places).
- Active unexpired holds (`ACTIVE` / `HELD` with `expires_at > now`) are reported separately via `active_holds_count` and `active_hold_hours` and do not inflate utilization.

---

## Payment Provider Abstraction

Located in `Backend/app/providers/`:
- `base.py` defines `BasePaymentProvider` (`provider_name`, `initiate_payment`, `verify_payment`, `refund_payment`), `PaymentResult`, and `RefundResult`.
- `mock_payment_provider.py` implements `MockPaymentProvider` (`provider_name = "MOCK"`) for local development and automated testing. It supports deterministic test controls (`set_next_payment_outcome`, `set_next_refund_outcome`, `set_transaction_status`, `should_return_invalid_response`, `simulate_duplicate_refund_error`, and `reset`) and caches idempotent refund responses without communicating with external gateways.

---

## Hold Expiration Worker

`Backend/app/workers/hold_expiration.py` provides `cleanup_expired_holds(db: Session, court_id: UUID | None = None) -> int`, which delegates to `HoldRepository.expire_stale_holds`.

By design, hold expiration does not depend exclusively on an external cron/worker process: availability checks, hold lookups, hold creation, booking limit evaluations, and recurring booking creation all expire stale holds transactionally on demand.

---

## Testing & Code Quality

The test suite in `Backend/tests/` runs against an isolated PostgreSQL test database (`TEST_DATABASE_URL`, default `court_booking_service_test_db`) using transaction savepoint rollbacks in `Backend/tests/conftest.py` so test data is never persisted.

### Test Organization
- `tests/unit/` (18 files): Auth, JWT, passwords, RBAC, dev seeding, venues, courts, availability, pricing, booking limits, holds, payments, cancellations/refunds, and recurring bookings.
- `tests/integration/` (12 files): End-to-end API tests across all routers and PostgreSQL constraints.
- `tests/concurrency/` (5 files): Multi-threaded race-condition tests for availability, booking limits, confirmation, cancellation, and recurring bookings.
- `tests/transactions/` (2 files): Atomicity and rollback verification for bookings and recurring series.

### Common Commands

```bash
cd Backend

# Run all tests
.venv/bin/pytest

# Run by suite
.venv/bin/pytest tests/unit/ -v
.venv/bin/pytest tests/integration/ -v
.venv/bin/pytest tests/concurrency/ -v
.venv/bin/pytest tests/transactions/ -v

# Linting & Type Checking
.venv/bin/ruff check .
.venv/bin/mypy app
```

---

## Interactive API Documentation

When the FastAPI server is running, OpenAPI documentation is served automatically at:
- **Swagger UI:** `http://localhost:8000/docs`
- **ReDoc:** `http://localhost:8000/redoc`
- **OpenAPI JSON:** `http://localhost:8000/openapi.json`
