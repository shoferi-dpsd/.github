# Shoferi

A driving-school booking platform for Rwanda. Students discover licensed schools, reserve lesson slots, track training progress through five practical stages, and retrieve their Irembo exam results — all from an Android app backed by a NestJS REST API.

**Live API base URL:** `http://ec2-52-200-114-230.compute-1.amazonaws.com/:3000`
**Swagger docs:** `http://ec2-52-200-114-230.compute-1.amazonaws.com/:3000/api/docs`

---

## Repository layout

```
shoferi/
├── shoferi-backend/    NestJS + Prisma + PostgreSQL REST API
└── shoferi-frontend/   Android app (Kotlin + Jetpack Compose)
```

---

## System architecture

```
┌─────────────────────────────────────────────┐
│             Android Client                  │
│  Jetpack Compose UI + Hilt DI               │
│  Retrofit → ShoferiApiService               │
│  WorkManager (BookingSyncWorker)            │
│  JWT stored in Jetpack DataStore            │
└────────────────┬────────────────────────────┘
                 │ HTTPS (REST JSON)
                 ▼
┌─────────────────────────────────────────────┐
│         EC2 Instance (Ubuntu)               │
│  ┌──────────────────────────────────────┐   │
│  │  Docker container (network_mode:host)│   │
│  │  NestJS API  :3000                   │   │
│  │  ├── Auth module (JWT, bcrypt)       │   │
│  │  ├── Schools module                  │   │
│  │  ├── Bookings module + state machine │   │
│  │  ├── Progress module                 │   │
│  │  ├── Exam results + MockIrembo       │   │
│  │  └── Cron scheduler (every 6 h)     │   │
│  └──────────────────────────────────────┘   │
│  PostgreSQL 15 (native, :5432)              │
└─────────────────────────────────────────────┘
```

### Authentication flow

1. Client calls `POST /auth/register` or `POST /auth/login`.
2. Server returns a signed JWT (HS256, 1-day expiry).
3. `AuthInterceptor` attaches `Authorization: Bearer <token>` to every subsequent request.
4. `JwtAuthGuard` + `RolesGuard` enforce access per endpoint.

### Booking state machine

```
PENDING → RESERVED → CONFIRMED → LESSON_COMPLETED → EXAM_SUBMITTED → COMPLETED
                                                                    ↘ FAILED
Any state (only PENDING) → CANCELLED
```

### Cron job (exam results)

Every 6 hours the scheduler finds `EXAM_SUBMITTED` bookings whose `examDate` is at least 2 days in the past and that have no `ExamAttempt` yet. It calls `MockIremboService` (deterministic: even last digit of `nationalId` → pass) and writes the result. If the student passed, the school's `resultCount` is incremented and `passRate` is recalculated once `resultCount >= 30`.

---

## Backend setup (`shoferi-backend/`)

### Prerequisites

- Node.js 20+, pnpm 9+
- PostgreSQL 15 running locally

### Steps

```bash
cd shoferi-backend
pnpm install

# Copy and fill in environment variables
cp .env.example .env
# Edit .env: set DATABASE_URL and JWT_SECRET

# Apply migrations and generate Prisma client
npx prisma migrate deploy
npx prisma generate

# Start in watch mode
pnpm run start:dev
```

### Environment variables

| Variable | Description | Example |
|----------|-------------|---------|
| `DATABASE_URL` | PostgreSQL connection string | `postgresql://user:pass@localhost:5432/shoferi` |
| `JWT_SECRET` | Secret used to sign JWTs | `change-me-in-production` |
| `PORT` | Port the API listens on (optional) | `3000` |

### Useful commands

```bash
pnpm run test            # unit tests
pnpm run test:cov        # tests with coverage
npx prisma migrate dev   # create + apply a new migration (development only)
npx prisma studio        # visual DB browser
```

### Docker (production)

```bash
# entrypoint.sh runs: npx prisma migrate deploy && node dist/main.js
docker-compose up --build -d
```

---

## Frontend setup (`shoferi-frontend/`)

### Prerequisites

- Android Studio Hedgehog (2023.1) or later
- JDK 17
- Android SDK 34 (min SDK 26)

### Steps

```bash
cd shoferi-frontend

# Set the API base URL (create the file if absent)
echo "BASE_URL=http://<EC2_HOST>:3000/" > local.properties

# Build a debug APK
./gradlew assembleDebug

# Run unit tests
./gradlew test
```

The `BASE_URL` value is injected at build time via `BuildConfig.BASE_URL`. The `AuthInterceptor` reads it at runtime.

### Install on a device / emulator

```bash
adb install app/build/outputs/apk/debug/app-debug.apk
```

---

## API reference

All endpoints are documented in Swagger at `/api/docs` when the server is running. Key endpoints:

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| `POST` | `/auth/register` | — | Register (STUDENT or SCHOOL_ADMIN) |
| `POST` | `/auth/login` | — | Login, receive JWT |
| `GET` | `/schools` | JWT | List schools (filter by district, transmission, maxPrice) |
| `POST` | `/schools/register` | SCHOOL_ADMIN | Register a new school |
| `POST` | `/bookings` | STUDENT | Create a booking |
| `GET` | `/bookings/mine` | STUDENT | My bookings |
| `PATCH` | `/bookings/:id/confirm` | SCHOOL_ADMIN | Confirm a booking |
| `PATCH` | `/bookings/:id/exam-date` | SCHOOL_ADMIN | Set exam date |
| `POST` | `/progress` | SCHOOL_ADMIN | Create progress plan |
| `PATCH` | `/progress/:id/session` | SCHOOL_ADMIN | Record completed session |
| `GET` | `/progress/mine` | STUDENT | My progress plans |
| `GET` | `/exam-results/mine` | STUDENT | My exam attempts |

---

## MVP vs. Production intent

> This table documents every major technical shortcut taken during MVP development and the concrete path to replace each with a production-grade solution.

| Dimension | MVP — what was actually built | Production — target state | Migration path |
|-----------|-------------------------------|---------------------------|----------------|
| **Hosting** | Single AWS EC2 t2.micro; NestJS runs in Docker with `network_mode: host`; no load balancer; manual SSH deploy via GitHub Actions | AWS ECS Fargate cluster behind an Application Load Balancer; auto-scaling policies; blue-green deployments; private subnets | 1. Create ECS task definition from existing Dockerfile. 2. Provision ALB + target group. 3. Move EC2 Postgres data to RDS (pg_dump / pg_restore). 4. Switch GitHub Actions deploy step to `aws ecs update-service`. Estimated downtime: ~5 min for DNS cutover. |
| **Database** | PostgreSQL 15 installed natively on the same EC2 instance as the API; no connection pooling; no automated backups; single point of failure | AWS RDS PostgreSQL 16 Multi-AZ; PgBouncer connection pooling (100-connection pool); automated daily snapshots with 7-day retention; read replica for analytics | 1. Provision RDS Multi-AZ instance. 2. `pg_dump` from EC2, `pg_restore` into RDS. 3. Update `DATABASE_URL` secret. 4. Deploy PgBouncer sidecar in ECS task. 5. Enable automated backups. Zero data migration risk — schema is managed by Prisma migrations. |
| **Auth** | JWT access tokens (HS256, 1-day expiry) stored in Android DataStore; bcrypt password hashing (10 rounds); role-based guards (`STUDENT`, `SCHOOL_ADMIN`, `PLATFORM_ADMIN`); no refresh tokens; no MFA | Short-lived access tokens (15 min) + rotating refresh tokens (7 days) stored server-side in Redis; OAuth2 social login (Google); TOTP-based MFA for `SCHOOL_ADMIN` and `PLATFORM_ADMIN` | 1. Add `refresh_tokens` table (token hash, expiry, userId). 2. Issue refresh token on login. 3. Add `POST /auth/refresh` endpoint. 4. Implement token rotation (invalidate old on use). 5. Add Redis session store for token revocation. 6. Integrate Passport Google strategy for OAuth2. |
| **Observability** | `console.log` only; no structured logging; no metrics endpoint; no distributed tracing; no alerting | Pino structured JSON logging shipped to AWS CloudWatch Logs; Prometheus `/metrics` endpoint (via `prom-client`); Grafana dashboards for request latency, booking funnel, cron job success rate; PagerDuty alert on 5xx spike | 1. Replace `console.log` with Pino + NestJS logger adapter. 2. Add CloudWatch Logs agent to EC2. 3. Install `prom-client`, expose `/metrics`. 4. Deploy Grafana on a separate instance or use Grafana Cloud. 5. Wire PagerDuty webhook on error-rate alert. |
| **Offline sync** | `BookingSyncWorker` (Android WorkManager) queues failed booking writes and retries on `NetworkType.CONNECTED`; 4xx errors are not retried; no server-side push; no Room database for local caching | Server-Sent Events push for real-time booking status changes; Room database as local truth with Retrofit updating it in the background; full offline read for cached school list and booking history; conflict resolution on reconnect | 1. Add SSE endpoint `GET /bookings/mine/stream` using NestJS EventEmitter. 2. Integrate Room: create `BookingEntity`, DAO, `AppDatabase`. 3. Repositories return `Flow<List<BookingEntity>>` from Room; Retrofit updates Room in background. 4. Handle merge conflicts in `BookingRepository` (server wins on status field). |
| **Security** | TLS not terminated in-app (EC2 public IP accessed directly over HTTP); CORS open to all origins (default NestJS); no rate limiting; JWT secret stored in GitHub Actions secret; no WAF | TLS via ACM certificate on the ALB (HTTPS only); strict CORS whitelist (`com.shoferi` app origin + admin domain); `@nestjs/throttler` (60 req/min per IP); secrets in AWS Secrets Manager with IAM role access; AWS WAF in front of ALB (SQL-injection + bot rules) | 1. Request ACM certificate for the domain. 2. Attach cert to ALB listener (port 443); redirect port 80 → 443. 3. Set CORS whitelist in `main.ts`. 4. Install `@nestjs/throttler`, apply `ThrottlerGuard` globally. 5. Migrate `JWT_SECRET` and `DATABASE_URL` from GitHub Secrets to Secrets Manager. 6. Enable AWS WAF managed rule groups on ALB. |
| **Irembo integration** | `MockIremboService` — deterministic logic: even last digit of `nationalId` → pass, odd → fail. Approved by course instructor for D3/D4. | Real HTTP `GET` to Irembo e-services portal using student `nationalId`; parse JSON response; handle network timeouts and API errors with retry (3 attempts, exponential backoff) | 1. Obtain Irembo API credentials and endpoint documentation. 2. Replace `MockIremboService` with `IremboService` that wraps `HttpService`. 3. Add circuit breaker (e.g., `opossum`) to avoid cascading failures. 4. Store raw API response in `ExamAttempt.rawResponse` for audit. |

---

## Known limitations

- **No local Room database**: The frontend fetches from the API on every screen load. Only the JWT token is persisted locally (DataStore). School and booking data are not cached offline beyond the `BookingSyncWorker` queue.
- **Mocked Irembo**: `MockIremboService` uses `nationalId` parity — not a real API call. Approved for this deliverable.
- **No TLS in MVP**: The API is served over HTTP on the EC2 public IP. HTTPS requires a domain name and ACM certificate.
- **No refresh tokens**: JWT expires after 1 day. Users must re-login after expiry.
- **Pass rate hidden below 30 results**: Schools with fewer than 30 completed exams show `null` pass rate. This is intentional per domain rules.
- **No payments**: MTN MoMo integration is out of MVP scope.
- **Frontend unit tests**: Only placeholder stubs exist (`ExampleUnitTest.kt`). Integration tests require Hilt + MockWebServer setup not completed in MVP.
- **Cron job resolution**: Exam results are polled every 6 hours, not in real time. There is a maximum 6-hour delay between exam completion and result visibility.

---

## CI/CD

| Workflow | File | Triggers | Jobs |
|----------|------|----------|------|
| Backend | `.github/workflows/backend-ci.yml` | Push any branch, PR to main | lint → test → deploy (main only, SSH to EC2) |
| Android | `.github/workflows/android-ci.yml` | Push to main | lint → test → build APK (artifact uploaded) |

### Required GitHub Secrets

| Secret | Used by |
|--------|---------|
| `EC2_HOST` | Backend deploy SSH |
| `EC2_USER` | Backend deploy SSH |
| `EC2_SSH_KEY` | Backend deploy SSH (full `.pem` content) |
| `JWT_SECRET` | Runtime — NestJS |
| `DATABASE_URL` | Runtime — NestJS |
| `BASE_URL` | Android build — Retrofit base URL |

---

## Team

| Name | Role |
|------|------|
| Benie Sereine Mugwaneza | Backend (NestJS, Prisma, CI/CD, deployment) |
| Bonheur Tuyikunde| Frontend (Android, Jetpack Compose, WorkManager, Backend) |
