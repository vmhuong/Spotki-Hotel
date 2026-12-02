# SpotkiHotel — Multi-Branch Hotel PMS & Booking Platform

[![Spotki Hotel CI](https://github.com/vmhuong/Spotki-Hotel-API/actions/workflows/ci.yml/badge.svg)](https://github.com/vmhuong/Spotki-Hotel-API/actions/workflows/ci.yml)

A full-stack hotel management (PMS) and room booking application built with **Java 21 / Spring Boot 3**, **React / TypeScript**, **PostgreSQL**, and **Redis**. Designed around multi-branch operations, booking concurrency safety, POS checkout with VietQR (SePay) webhooks, and role-based access control.

## At a Glance

| Aspect | Scope (Codebase Verified) |
| --- | --- |
| **Backend (`backend/`)** | 66 REST endpoints · 11 Controllers · 11 Services · 11 JPA Entities · 6 Flyway migrations (`V1`–`V6`) |
| **Frontend (`web/`)** | 9 Pages · 15 React/TypeScript components · Responsive customer portal & staff PMS |
| **Security & Auth** | 6 RBAC roles (`Admin`, `Manager`, `Reception`, `Accounting`, `Housekeeping`, `Customer`) · Branch scoping (`hotelId`) |
| **Data & Caching** | PostgreSQL 16 (`PESSIMISTIC_WRITE` row locks) · Redis 7 (JWT blacklist, refresh rotation, auth rate-limit, catalog cache) |
| **Testing & CI** | 6 JUnit 5 suites (Mockito, MockMvc RBAC/Rate-Limit, PostgreSQL Testcontainers) · GitHub Actions CI |
| **Runtime** | 4-container Docker Compose setup (`api`, `web`, `postgres`, `redis`) |

## Key Engineering Highlights

### 1. Booking Concurrency & Schedule Synchronization
- Uses database pessimistic locking (`PESSIMISTIC_WRITE` via `findByIdForUpdate`) during reservation creation and updates to prevent double-booking race conditions under concurrent requests.
- Synchronizes room calendars across both **nightly stays** and **hourly stays**, enforcing a `12:00` turnover cutoff before upcoming check-ins to prevent overlapping check-out/check-in windows.

### 2. POS Billing & VietQR (SePay) Webhook Pipeline
- Interactive bill workflow supporting advance bookings, walk-in check-ins, pre-check-in edits, itemized service add/remove, and 8% VAT calculation.
- Dynamic **VietQR** payment initiation (`POST /api/v1/payments/gateway/initiate`) paired with live status polling and an idempotent **SePay webhook** endpoint (`POST /api/v1/payments/gateway/vietqr-webhook`):
  - Validates `VIETQR_WEBHOOK_API_KEY` (`Authorization: Apikey` / `X-Webhook-Secret`) using constant-time `MessageDigest.isEqual` comparison, plus HMAC-SHA256 verification on gateway callbacks.
  - Filters outgoing transactions (`transferType: "out"`), deduplicates retries by `gatewayTransId`/`referenceCode`, and matches bank transfer notes even when hyphens are stripped.
  - Enforces immutability of completed bank transfers in both UI and backend, while allowing cash/card/point payments to be removed before checkout (automatically refunding redeemed points).
- Membership tier calculation based on cumulative spend (`Bronze`, `Silver`, `Gold`, `Platinum`) and point redemption verified by customer phone or ID number.

### 3. Defense-in-Depth Security & Branch Isolation
- Dual JWT authentication flows (`CUSTOMER` vs. staff) with **Refresh Token Rotation** (`jwt:refresh:{tokenId}`), **Redis Logout Blacklist** (`jwt:blacklist:{jti}`), and **Redis fixed-window Rate Limiting** (`ratelimit:auth:{ip}`, `429 Too Many Requests`) on `/api/v1/auth/**`, falling back to in-memory stores when `app.token-store.redis=false`.
- Strict method-level `@PreAuthorize` checks combined with service-layer **branch scoping** (`hotelId`) across bookings, live rooms, housekeeping queues, staff management, revenue summaries, and review moderation, plus customer **IDOR** ownership checks.
- Persistent security audit logs (`/api/v1/admin/audit-logs`) for authentication, rate-limit blocks, booking updates, and scheduled cancellations.

## Tech Stack

- **Backend**: Java 21, Spring Boot 3.3.5, Spring Security 6, Spring Data JPA / Hibernate, PostgreSQL 16, Flyway, Redis 7, JJWT, SpringDoc OpenAPI 3.
- **Frontend**: React 19, TypeScript, Vite, Tailwind CSS v4, Axios.
- **DevOps & Quality**: Docker, Docker Compose, GitHub Actions ([ci.yml](.github/workflows/ci.yml)), JUnit 5, Mockito, MockMvc, Testcontainers (`postgres:16-alpine`), H2.

## Architecture & Schema

```text
SpotkiHotel/
├── backend/                     # Spring Boot 3 API, Flyway SQL migrations & JUnit/Testcontainers tests
│   └── src/main/java/com/spotkihotel/
│       ├── config/              # SecurityConfig, OpenApiConfig, CacheConfig, DataSeeder
│       ├── controller/          # REST controllers (/api/v1/...)
│       ├── dto/                 # Validated Request/Response DTOs
│       ├── entity/              # JPA entities & domain enums
│       ├── exception/           # GlobalExceptionHandler (@RestControllerAdvice)
│       ├── job/                 # Scheduled overdue-booking cleanup
│       ├── repository/          # Spring Data JPA specs & pessimistic locks
│       ├── security/            # JwtService, TokenStoreService, RateLimitService & filters
│       └── service/             # Transactional business logic & VietQR/SePay gateway
├── web/                         # React + TypeScript + Vite SPA & Staff PMS
├── docker-compose.yml           # 4-container orchestration (postgres, redis, api, web)
└── .env.example                 # Environment variables template
```

```mermaid
erDiagram
    HOTELS ||--o{ ROOMS : contains
    ROOMS ||--o{ BOOKINGS : reserved_in
    GUESTS ||--o{ BOOKINGS : places
    BOOKINGS ||--o{ BOOKING_SERVICES : uses
    SERVICES ||--o{ BOOKING_SERVICES : billed_as
    BOOKINGS ||--o{ PAYMENTS : paid_by
    BOOKINGS ||--o{ PAYMENT_GATEWAY_TRANSACTIONS : processed_via
    PAYMENTS ||--o| PAYMENT_GATEWAY_TRANSACTIONS : settles
    BOOKINGS ||--o| REVIEWS : reviewed_by
    ADMIN_USERS }o--o| HOTELS : assigned_to
```

## Getting Started

### Option 1: Docker Compose (Recommended)

1. Copy `.env.example` to `.env` and update secrets/VietQR values (`JWT_SECRET`, `DB_PASS`, `VIETQR_*`):

```bash
cp .env.example .env
```

2. Build and run all containers:

```bash
docker compose up -d --build
```

- **Web Portal & Admin PMS**: `http://localhost:5173`
- **API Base URL**: `http://localhost:8088`
- **Swagger / OpenAPI UI**: `http://localhost:8088/swagger-ui.html`

> **SePay Webhook Setup**: Point SePay's incoming transfer webhook (`application/json`) to `https://<your-domain>/api/v1/payments/gateway/vietqr-webhook` with API Key auth matching `VIETQR_WEBHOOK_API_KEY` in `.env`.

### Option 2: Run Tests & Services Locally

```bash
# Backend tests (in-memory H2 + Testcontainers when Docker is available)
cd backend && ./mvnw test

# Frontend typecheck & production build
cd web && npm ci && npm run build
```

## Demo Accounts (Auto-Seeded in Dev)

| Role | Scope | Username / Email | Password |
| --- | --- | --- | --- |
| Admin | Global | `admin` | `Admin@12345` |
| Manager | Branch #1 (Saigon) — Operations & Reviews | `manager_sg` | `Manager@12345` |
| Reception | Branch #1 — Bookings & Live Rooms | `reception_sg` | `Reception@12345` |
| Accounting | Branch #1 — Overview & Transactions | `accounting_sg` | `Accounting@12345` |
| Housekeeping | Branch #1 — Housekeeping Queue & Read-only Live Rooms | `housekeeping_sg` | `Housekeeping@12345` |
| Customer | Self-service Booking & Loyalty Portal | `guest@spotkihotel.vn` | `Customer@12345` |
