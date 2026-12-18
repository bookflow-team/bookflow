# Sprint 8 — End-to-end booking lifecycle verification

Issue: [bookflow #45](https://github.com/bookflow-team/bookflow/issues/45). Verification: 19 December 2026 (Asia/Krasnoyarsk); Ian Correa (@EuRuni).

## Integrated baseline

- Backend `main` at [`856a05f`](https://github.com/bookflow-team/bookflow-backend/commit/856a05f), including [booking decisions #34](https://github.com/bookflow-team/bookflow-backend/pull/34), [cancellation/history #37](https://github.com/bookflow-team/bookflow-backend/pull/37), and [capacity #33](https://github.com/bookflow-team/bookflow-backend/pull/33).
- Frontend `main` at [`156c368`](https://github.com/bookflow-team/bookflow-frontend/commit/156c368), including [customer requests #30](https://github.com/bookflow-team/bookflow-frontend/pull/30), [owner bookings #32](https://github.com/bookflow-team/bookflow-frontend/pull/32), and [customer history #42](https://github.com/bookflow-team/bookflow-frontend/pull/42).
- All four declared dependencies ([#37](https://github.com/bookflow-team/bookflow/issues/37), [#39](https://github.com/bookflow-team/bookflow/issues/39), [#40](https://github.com/bookflow-team/bookflow/issues/40), [#44](https://github.com/bookflow-team/bookflow/issues/44)) and prerequisite [#38](https://github.com/bookflow-team/bookflow/issues/38) are integrated.
- Local Vite frontend, Bun API and isolated PostgreSQL 16. The automated test database was separate from the manual browser database. The browser test started with zero bookings, six QA user accounts, two approved businesses, one pending business, and three services. The lifecycle service had one place per slot, with a daily 09:00–20:00 schedule in Asia/Krasnoyarsk.

## Manual browser evidence

| Scenario | Result | Screenshots |
| --- | --- | --- |
| Admin approves pending business and history reflects decision | Pass | [1](evidence/01-admin-approval.png), [2](evidence/02-admin-history.png) |
| Customer opens catalog, selects service and available slot, creates pending booking | Pass | [3](evidence/03-catalog.png), [4](evidence/04-available-slots.png), [5](evidence/05-request-pending.png) |
| Owner sees and approves request; customer history shows confirmation | Pass | [6](evidence/06-owner-pending.png), [7](evidence/07-owner-confirmed.png), [8](evidence/08-customer-confirmed.png) |
| Owner rejects with a reason; customer sees rejection; slot reopens | Pass | [9](evidence/09-owner-rejected.png), [10](evidence/10-customer-rejected.png), [11](evidence/11-rejection-capacity-released.png) |
| Customer books reopened slot and withdraws pending request | Pass | [12](evidence/12-customer-withdrawal.png) |
| Customer cancels confirmed booking; owner separately cancels confirmed booking; history updates | Pass | [13](evidence/13-customer-cancellation.png), [14](evidence/14-owner-cancellation.png), [15](evidence/15-customer-final-history.png) |
| Two customers compete for same last place; one succeeds and UI explains stale/full slot to the other | Pass | [16](evidence/16-last-slot-success.png), [17](evidence/17-last-slot-conflict.png) |
| Other owner sees no foreign bookings; second customer sees only own booking | Pass | [18](evidence/18-other-owner-empty.png), [19](evidence/19-other-customer-history.png) |

## PostgreSQL reconciliation

Read-only query after the manual browser walkthrough, before the controlled expiry fixture. Times are Asia/Krasnoyarsk. All rows belong to QA Lifecycle 45 (capacity 1).

| Booking ID | Customer | Local start | Stored status | Cancelled by |
| --- | --- | --- | --- | --- |
| `a541da04-1761-45ca-88c7-7042a73d0374` | customer45 | Dec 22 10:00 | CANCELLED | CUSTOMER |
| `e968eb1a-c78a-454c-8096-06c7d48961e3` | customer45 | Dec 24 09:00 | REJECTED | — |
| `d8027bef-ffd4-4782-8541-28fa1ad7643a` | customer45 | Dec 24 09:00 | CANCELLED | CUSTOMER |
| `f2d2c1b3-f1d9-4cac-929b-1362e2d8a1bd` | customer45 | Dec 22 09:00 | CANCELLED | BUSINESS_OWNER |
| `d6d01222-21a1-47a5-9c36-8378b53fb4ae` | customer2-45 | Dec 22 09:00 | PENDING | — |

The rejected request stores its reason (`Не хочу`). Only one active booking occupies the contested Dec 22 09:00 slot. The separate pending business is stored as APPROVED, alongside the two pre-approved QA businesses. The screenshots preserve the intermediate PENDING and CONFIRMED states; the table reflects their final persisted state.

## Expiration and cancellation boundary checks

The existing backend cancellation and lifecycle integration suites use an injected clock and real PostgreSQL. At exactly 12 hours remaining for CUSTOMER and 6 hours for BUSINESS_OWNER cancellation succeeds, while one millisecond after either deadline returns `CANCELLATION_DEADLINE_PASSED`. Both roles can cancel before their cutoff. The suite verifies the resulting cancellation actor and restored capacity.

A separate real HTTP expiry check created booking `a3075909-568a-463a-8086-0330cf0cd462` through POST `/api/v1/bookings`, then backdated its creation/expiry timestamps in the disposable database to simulate elapsed time. The previously occupied slot on Dec 29 at 09:00 recovered its single available place. Customer and owner history returned effective `EXPIRED`; the customer's `allowedActions` was empty. Owner approval, rejection and customer withdrawal each returned HTTP 409 `BOOKING_EXPIRED`. The underlying persisted row remains `PENDING`, because expiry is derived on reads and capacity calculations by design.

The expired booking was also checked in both real browser interfaces: [customer expired history](evidence/20-customer-expired.png) and [owner expired list](evidence/21-owner-expired.png). Both displayed the expected localized EXPIRED status. These two screenshots were captured by automated Chrome sessions after the controlled database fixture was created.

## Live HTTP authorization

Using separate authenticated sessions against the running local API through the frontend proxy, foreign cancellation (customer and owner) and foreign approval (owner) returned 404; customer approval and administrator cancellation through the regular booking route returned 403; unauthenticated cancellation returned 401. The second customer history contained only its own reservation and the second owner's history was empty. The admin-specific exceptional cancellation endpoint remains tracked separately in [#46](https://github.com/bookflow-team/bookflow/issues/46).

## Automated verification

| Check | Result |
| --- | --- |
| Backend typecheck | Pass |
| Full backend suite on separate real PostgreSQL database | 33 suites, 297/297 tests passed |
| Focused rerun: booking-cancellation, owner-bookings, booking-concurrency, booking-routes, booking-create | 5 suites, 43/43 tests passed |
| Frontend production build | Pass |
| Frontend lint | Pass |

Reproduce the focused run after setting up the separate test database as described in the [backend README](https://github.com/bookflow-team/bookflow-backend/blob/856a05f/README.md):

```sh
bun run db:migrate:test
bun run test -- --runInBand test/booking-cancellation.test.ts test/owner-bookings.test.ts test/booking-concurrency.test.ts test/booking-routes.test.ts test/booking-create.test.ts
```

The focused tests also verify simultaneous requests, pending and confirmed capacity, independent service capacity, rejection, expiry, authorization, stale withdrawals, and invalid transitions. The OpenAPI generator emitted a non-fatal `Void cannot be represented in JSON Schema` warning during the focused run; all assertions passed.

## Walkthrough follow-up and priority

The [Sprint 7 walkthrough evidence #85](https://github.com/bookflow-team/bookflow/issues/85) and [report PR #88](https://github.com/bookflow-team/bookflow/pull/88) established approval, schedules, the first pending request and last-seat contention. The browser and backend checks above retest the booking paths. The original follow-ups are still tracked:

| Issue | Finding | Suggested priority for #45 |
| --- | --- | --- |
| [frontend #39](https://github.com/bookflow-team/bookflow-frontend/issues/39) | Catalog visual alignment with Figma | P3, design polish; catalog navigation and booking work |
| [frontend #40](https://github.com/bookflow-team/bookflow-frontend/issues/40) | First-visit owner welcome after admin approval | P2, onboarding; admin approval works and owner booking management works |
| [frontend #41](https://github.com/bookflow-team/bookflow-frontend/issues/41) | Weekly schedule editor layout and interaction review | P3, design; schedule/availability rules covered by backend tests |
| [backend #35](https://github.com/bookflow-team/bookflow-backend/issues/35) | Admin decision date and comment not exposed on tested main (see screenshot 2) | Existing issue; verified separately from booking lifecycle |

These open follow-ups have no delivered fixes to retest as of this verification. Final responsive booking polish is tracked by [#52](https://github.com/bookflow-team/bookflow/issues/52), which depends on this issue. No critical booking defect was observed in the tested core paths. No API contract changes are introduced by this evidence report.
