# BookFlow • Sprint 9 demonstration

**Goal** — show how a customer requests a real appointment, the owner decides and the customer sees the result. Allow five minutes after setup. Use isolated browser profiles for the three roles so their session cookies stay separate.

## 1. Start from two clean checkouts

Use Git with access to the team repositories, Node.js 24 and npm, Bun on PATH, Docker with Compose, and PowerShell. Start Docker first. Use a new working directory and an empty local database volume. Keep ports 55435, 8000 and 5173 free. Do not start the central Compose stack alongside these repositories.

```powershell
git clone https://github.com/bookflow-team/bookflow-backend.git
git clone https://github.com/bookflow-team/bookflow-frontend.git
Set-Location bookflow-backend
git switch --detach fec561b53fbfa2ff2facb7af438a6166f543451b
git rev-parse HEAD
Copy-Item .env.example .env
```

In the new backend .env, set a private URL-safe local password in POSTGRES_PASSWORD and use the same password in DATABASE_URL. Keep the example user and database bookflow, host 127.0.0.1 and port 55435. Set BACKEND_HOST=127.0.0.1, BACKEND_PORT=8000, CORS_ORIGIN=http://localhost:5173 and COOKIE_SECURE=false for local HTTP. Never commit .env or include passwords or session cookies in screenshots.

**Terminal A** — run from bookflow-backend. The seed creates the first administrator and leaves existing accounts unchanged. Use a new address and at least 12 characters for the password.

```powershell
bun install --frozen-lockfile
if ($LASTEXITCODE -ne 0) { throw 'Backend install failed' }
bun -e "import { migrate } from 'drizzle-orm/postgres-js/migrator'; import { z } from 'zod'; console.log(typeof migrate, typeof z.object)"
if ($LASTEXITCODE -ne 0) { throw 'Incomplete Bun install. Check the troubleshooting note below.' }
docker compose up -d --wait db
docker compose ps db
bun run db:migrate
$env:ADMIN_EMAIL = 'admin-demo@example.test'
$secret = Read-Host 'Local demo admin password' -AsSecureString
try {
  $env:ADMIN_PASSWORD = [System.Net.NetworkCredential]::new('', $secret).Password
  bun run seed:admin
} finally {
  Remove-Item Env:ADMIN_PASSWORD, Env:ADMIN_EMAIL -ErrorAction SilentlyContinue
  $secret.Dispose()
}
bun run dev
```

**Windows troubleshooting.** The import check must print `function function`. If Bun reports success but the package folders are empty, run `bun install --frozen-lockfile --force --backend=copyfile` and repeat the import check before migrating. If the administrator already exists, the seed does not reset its password. Use the existing credentials in the demo terminal.

**Terminal B** — start in the parent directory containing both clones.

```powershell
Set-Location bookflow-frontend
git fetch origin refs/pull/44/head
git switch --detach b9627b06e2eff01a8f1017043bd3bd0e41480e43
git rev-parse HEAD
npm.cmd ci
npm.cmd run build
npm.cmd run lint
npm.cmd run dev -- --host 127.0.0.1 --strictPort
```

These commands pin the reviewed [frontend PR 44](https://github.com/bookflow-team/bookflow-frontend/pull/44) and the backend used in its live API test. Record both checkout hashes. For normal development return to your branch after the rehearsal.

**Terminal C** — check API, database connectivity and the Vite proxy before signing in.

```powershell
foreach ($url in 'http://127.0.0.1:8000/health','http://localhost:5173/api/v1/health') {
  if ((Invoke-RestMethod $url).data.status -ne 'ok') { throw "Health check failed at $url" }
  Write-Output "OK $url"
}
```

Open [BookFlow](http://localhost:5173). If the API fails, check db health and DATABASE_URL first. If only the proxy fails, check the Vite and API ports. For login loops use localhost consistently in the browser. Stop both dev servers with Ctrl+C and run `docker compose stop db` from the backend to preserve the data.

## 2. Prepare the demonstration

### Automated setup or rehearsal

With the stack running, open a fresh PowerShell terminal in the frontend clone at the revision above. The [demo script](https://github.com/bookflow-team/bookflow-frontend/blob/b9627b06e2eff01a8f1017043bd3bd0e41480e43/tests/demo-booking.mjs) uses only Node 24 and the local API through Vite. Run it on a disposable local database. Use the administrator password from Terminal A and a different temporary password for the two demo users. Each run creates new records. Use the printed emails and business URL, not the manual examples below.

```powershell
$env:ADMIN_EMAIL = 'admin-demo@example.test'
try {
  $env:ADMIN_PASSWORD = [System.Net.NetworkCredential]::new('', (Read-Host 'Seeded admin password' -AsSecureString)).Password
  $env:BOOKFLOW_DEMO_PASSWORD = [System.Net.NetworkCredential]::new('', (Read-Host 'Temporary customer and owner password, 12+ characters' -AsSecureString)).Password
  node tests/demo-booking.mjs --verify
  if ($LASTEXITCODE -ne 0) { throw 'Demo verification failed' }
} finally {
  Remove-Item Env:ADMIN_EMAIL, Env:ADMIN_PASSWORD, Env:BOOKFLOW_DEMO_PASSWORD -ErrorAction SilentlyContinue
}
```

Expect the verification message for approval, cancellation, withdrawal, rejection and capacity release. For a live presentation with an empty booking history, omit `--verify`. The accounts, approved company, service and schedule are still created. In this mode, show the existing approval in the administrator history at minute zero. Use the manual route if you want to perform the approval on stage.

### Manual alternative

1. Register owner-demo@example.test as BUSINESS_OWNER and client-demo@example.test as CUSTOMER with distinct local passwords. Use fresh email aliases for a repeated run.
2. As the owner submit **Студия Север**, category BARBERSHOP, timezone Asia/Krasnoyarsk. As the seeded administrator open /admin, inspect the pending application and approve it.
3. Refresh the owner workspace. Under /owner/services create **Стрижка**, duration 60 minutes, price 1200, capacity one. Set the weekly schedule to 09:00–13:00 for the weekday three days from today in the business timezone. Choose a day without an exception or block. Check the service is visible in /catalog.
4. Keep /customer/bookings and /owner/bookings available in separate profiles. Use different slots for each decision. Refresh the other profile after every change.

## 3. Five-minute presentation

| Time | Show | Presenter notes |
| --- | --- | --- |
| 0:00–0:45 | Admin decision and owner schedule | Администратор проверяет компанию. После одобрения владелец добавляет услугу и настраивает расписание. |
| 0:45–1:45 | Customer opens the business, selects 09:00, checks the summary and submits once | Клиент выбирает свободное время. Заявка получает статус PENDING и ждёт решения владельца. |
| 1:45–2:30 | Owner approves in Входящие записи. Customer opens Мои записи | Владелец подтверждает заявку. В истории клиента появляется статус CONFIRMED. |
| 2:30–3:15 | Customer cancels the confirmed appointment, then checks availability again | До начала больше двенадцати часов. После отмены место снова доступно. |
| 3:15–4:00 | Request 10:00 and withdraw while pending | Пока владелец не принял решение, клиент может отозвать заявку. |
| 4:00–5:00 | Request 11:00. Owner rejects with a reason. Refresh customer history | Владелец указывает причину отказа. Клиент видит результат в истории записей. |

For a capacity check, leave a capacity-one booking confirmed and open the same date from a second customer profile. The slot should be unavailable. A stale selection must refresh after a conflict without showing success. Save the selected time, result, viewport and both commit hashes.

## 4. Architecture and data

React and TypeScript render role-specific routes. Vite proxies /api/v1 to Bun and Elysia. The API validates the session, role, ownership and input. Drizzle persists changes in PostgreSQL 16. The server checks availability again during creation and snapshots the price. The browser uses allowedActions for customer decisions.

```mermaid
classDiagram
  User "1" --> "0..*" Session
  User "1" --> "0..1" Business : owns
  Business "1" --> "0..*" Service
  Service "1" --> "0..*" ServiceSchedule
  Service "1" --> "0..*" AvailabilityException
  Service "1" --> "0..*" TimeBlock
  Service "1" --> "0..*" Booking
  User "1" --> "0..*" Booking : requests
  class Booking {
    uuid customerId
    uuid serviceId
    timestamp startAt
    timestamp endAt
    decimal priceAtBooking
    string status
  }
```

The [Drizzle schema](https://github.com/bookflow-team/bookflow-backend/blob/main/src/db/schema.ts) defines the foreign keys. A weekly interval uses weekday and local start/end times. Exceptions and blocks change availability. The admin_actions table records moderation decisions. Use the business timezone for dates and UTC instants for requests.

## 5. API and decision flow

All routes below have prefix /api/v1. See [local OpenAPI](http://localhost:8000/api/v1/openapi) and the [backend contract](https://github.com/bookflow-team/bookflow-backend#booking-requests-sprint-7).

| Request | Expected result |
| --- | --- |
| POST /owner/business → POST /admin/businesses/:id/approve | Pending application becomes approved after administrator review |
| GET /services/:serviceId/availability?date=YYYY-MM-DD | Offer slots with remainingCapacity above zero |
| POST /bookings with serviceId and startAt | 201 PENDING. Up to three unexpired pending requests per customer |
| GET /owner/bookings → POST /owner/bookings/:id/approve or /reject | Owner approves or supplies a rejection reason |
| GET /bookings/me | Customer history, pagination and allowedActions |
| POST /bookings/:id/cancel | Send action WITHDRAW for pending or CANCEL for confirmed bookings at least 12 hours ahead, when allowed |

```mermaid
sequenceDiagram
  actor Customer
  participant API
  participant DB as PostgreSQL
  actor Owner
  Customer->>API: Request slot
  API->>DB: Check approval, schedule and capacity
  alt Available
    API->>DB: Persist pending request
    API-->>Customer: 201 PENDING
    Owner->>API: Approve or reject
    API->>DB: Persist decision
    Customer->>API: Refresh history
    API-->>Customer: Status and allowed actions
  else Slot stale or full
    API-->>Customer: 409 INVALID_SLOT or CAPACITY_EXCEEDED
    Customer->>API: Reload availability
  end
```

## 6. Verification record

### Mohamed’s follow-up for #53 · 19 December 2026

Mohamed reported the following results to the team for frontend PR #44 `b9627b0` and backend main `fec561b` after backend PR #39. These results supersede the earlier candidate for #54 and #87.

- Frontend build and lint passed. Backend type checking, 33/33 suites and 314/314 tests passed.
- `node tests/demo-booking.mjs --verify` passed approval, confirmed cancellation, withdrawal, rejection, history and capacity release. The three slots returned to 1/1/1.
- API and role checks returned the expected 401/403 responses. Pending companies stayed hidden and approved companies were visible.
- In headless Chromium at 1440 px, Mohamed selected 09:00 and submitted a PENDING request. At 390 px he selected 10:00. He reported no horizontal overflow or console errors.

Mohamed used headless Chromium locally without Playwright. His direct Figma comparison remains pending. After PR #44 merges, record both main revisions, repeat the demo verification on an isolated database and check booking selection at both widths before final sign-off.

### Automated and local evidence

The revised candidate passed 6 booking and demo tests plus 14 schedule and exception tests. The browser cases covered touch at 390 × 844 and mouse at 1440 × 900. On Windows the database, migrations and API started with restored dependencies. A full clean Windows rehearsal remains unconfirmed.

[Clean full-stack run](https://github.com/bookflow-team/bookflow-frontend/actions/runs/50464075413) — the Sprint 7 booking job checks out both repositories, installs locked dependencies, builds the UI and migrates an isolated PostgreSQL 16 database. It starts the API and Vite, then runs the catalog tests and the three-role demo with the admin seed. The runner uses a PostgreSQL service container and injected environment variables in place of Windows Docker Desktop and a local .env file.

- [Integrated lifecycle report](../sprint-08/booking-lifecycle/README.md) and [PR 89](https://github.com/bookflow-team/bookflow/pull/89) document prior role, concurrency, expiry and database checks. These are team results from Sprint 8.
- [Sprint 9 frontend candidate](https://github.com/bookflow-team/bookflow-frontend/pull/44/checks) — inspect the owner, customer and live booking jobs. CI uses fresh checkouts and disposable PostgreSQL with workflow-specific backend revisions. This differs from a local Docker Desktop rehearsal.
- [UI evidence](https://github.com/bookflow-team/bookflow-frontend/tree/b9627b06e2eff01a8f1017043bd3bd0e41480e43/docs/sprint9) — 14 client browser cases passed locally with mocked responses, including expired availability, capacity and a mismatched response. The customer UI was compared with the desktop and mobile Figma screenshots supplied by Nikita. The separate booking screen and mobile history filters were updated. Formal follow-up review is pending.
- Record final environment, checkout hashes, health results and any deviations in [delivery tracking](https://github.com/bookflow-team/bookflow/issues/87). Track the separate final MVP review in [issue 53](https://github.com/bookflow-team/bookflow/issues/53).
