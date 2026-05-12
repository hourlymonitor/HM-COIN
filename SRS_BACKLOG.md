# SRS + Sprint Backlog for Dividend Events Website

## 1) Software Requirements Specification (SRS)

### 1.1 Product Goal
Build a web platform for tracking **dividend and entitlement events** so users can:
- Search upcoming events by ticker and date.
- Follow favorite stocks.
- Manage portfolio positions to estimate expected dividends.
- Receive reminders before important dates.

### 1.2 Scope

#### In Scope (MVP)
- Homepage with upcoming events summary.
- Event list with filtering and sorting.
- Event detail page.
- Email/password authentication.
- Personal watchlist.
- Basic portfolio and dividend estimation.
- Read-only blog pages.
- Admin CRUD for event records.

#### Out of Scope (Future)
- Trading execution.
- Advanced KYC.
- Wallet/deposit/withdrawal.
- Public paid API.

### 1.3 User Roles
- **Guest**: view public event data.
- **Registered User**: use watchlist, portfolio, reminders.
- **Admin/Editor**: manage events and content.

### 1.4 Core Use Cases
- UC01: View event calendar.
- UC02: Filter events by ticker/type/date.
- UC03: View event detail.
- UC04: Register and log in.
- UC05: Add/remove watchlist items.
- UC06: Add/edit portfolio positions.
- UC07: Calculate expected dividends.
- UC08: Receive reminder emails before ex-date.
- UC09: Admin manages event data.

### 1.5 Functional Requirements

#### Module A — Public Pages

##### FR-A1 Homepage
- Show upcoming events (next 7–30 days).
- Show summary stats (events this month, top symbols).
- Include stock ticker search input.

**Acceptance Criteria**
- Homepage data loads in under 2s with warm cache.
- Clicking an event row opens correct detail page.

##### FR-A2 Event List (`/su-kien`)
- Table columns: ticker, event type, ratio/value, ex-date, payment date.
- Filters: ticker (multi-select), event type, ex-date range, exchange.
- Sorting by date ascending/descending.

**Acceptance Criteria**
- Filter/sort/paging work independently and together.
- URL preserves filter state for sharing.

##### FR-A3 Event Detail (`/su-kien/[slug]`)
- Show event metadata and key dates.
- Show source URL.
- Include dividend estimate widget by user quantity input.

**Acceptance Criteria**
- Quantity > 0 returns estimate using configured formula.
- If cash value missing, show “insufficient data” state.

#### Module B — Authentication & Personalization

##### FR-B1 Authentication
- Register with email/password.
- Login/logout and password reset via email.
- Protect authenticated routes.

**Acceptance Criteria**
- Passwords are hashed with bcrypt/argon2.
- Session/token expiration is enforced.

##### FR-B2 Watchlist (`/theo-doi`)
- Add/remove ticker to watchlist.
- Display watchlist and nearest events.

**Acceptance Criteria**
- Add/remove updates visible immediately.
- Duplicate ticker in watchlist is prevented.

##### FR-B3 Portfolio (`/danh-muc`)
- Add/edit/delete positions: ticker, quantity, avg price (optional), buy date (optional).
- Calculate expected dividend totals and monthly breakdown.

**Acceptance Criteria**
- Cash dividend formula is accurate.
- UI indicates that numbers are estimated.

#### Module C — Notifications

##### FR-C1 Email Reminders
- User can toggle reminder preferences.
- Scheduler sends reminder N days before ex-date (default 3).
- Prevent duplicate notifications per user-event.

**Acceptance Criteria**
- `notification_sent` log exists to enforce idempotency.
- Retry transient email failures via queue.

#### Module D — Admin

##### FR-D1 Event Management
- Admin CRUD for events.
- CSV import for batch updates.
- Status workflow: draft/published.

**Acceptance Criteria**
- Publish requires data validation.
- Audit fields (`created_by`, `updated_by`, `updated_at`) maintained.

### 1.6 Business Rules
- BR01: Event must reference a valid stock symbol.
- BR02: `ex_date` must not be after `pay_date` (when both exist).
- BR03: `cash_per_share >= 0`.
- BR04: Unique watchlist constraint per `(user_id, stock_id)`.
- BR05: Formula: `estimated_dividend = quantity * cash_per_share`.

### 1.7 Non-Functional Requirements (NFR)
- Performance: list API p95 < 800ms with warm cache.
- Availability target: 99.5%.
- Security: OWASP baseline, login rate-limit, CSRF protection.
- Observability: structured logs and error tracking.
- SEO: title/meta, sitemap, canonical URLs, schema markup.

### 1.8 Data Model (Core)
- `users(id, email, password_hash, role, created_at)`
- `stocks(id, ticker, company_name, exchange, status)`
- `dividend_events(id, stock_id, event_type, ratio_text, cash_per_share, ex_date, record_date, pay_date, source_url, status, created_at, updated_at)`
- `watchlists(id, user_id, stock_id, created_at, UNIQUE(user_id, stock_id))`
- `portfolios(id, user_id, stock_id, quantity, avg_price, buy_date, created_at, updated_at)`
- `notifications(id, user_id, event_id, channel, scheduled_at, sent_at, status)`

### 1.9 API Endpoints (MVP)
- `GET /api/events`
- `GET /api/events/:id`
- `POST /api/auth/register`
- `POST /api/auth/login`
- `GET /api/watchlist`
- `POST /api/watchlist`
- `DELETE /api/watchlist/:stockId`
- `GET /api/portfolio`
- `POST /api/portfolio`
- `PUT /api/portfolio/:id`
- `DELETE /api/portfolio/:id`
- `POST /api/notifications/preferences`

### 1.10 Definition of Done (MVP)
- Critical flows pass QA: auth, event filtering, watchlist, portfolio, estimation.
- No high/critical defects open.
- Monitoring and DB backup baseline configured.

---

## 2) Product Backlog

Legend:
- Priority: P0 (highest) to P3.
- Story points: 1, 2, 3, 5, 8, 13.

### Epic E1 — Event Discovery
1. US-001 (P0, 5SP): Guest can view upcoming events.
2. US-002 (P0, 8SP): Guest can filter events by ticker/type/date.
3. US-003 (P0, 5SP): Guest can view event detail page.
4. US-004 (P1, 3SP): Guest can sort events by date.

### Epic E2 — Auth
5. US-005 (P0, 5SP): Register with email/password.
6. US-006 (P0, 3SP): Login and logout.
7. US-007 (P1, 5SP): Password reset via email.

### Epic E3 — Watchlist
8. US-008 (P0, 3SP): Add stock to watchlist.
9. US-009 (P0, 3SP): Remove stock from watchlist.
10. US-010 (P1, 5SP): View nearest events from watchlist symbols.

### Epic E4 — Portfolio
11. US-011 (P0, 5SP): Add portfolio position.
12. US-012 (P0, 5SP): Edit/delete position.
13. US-013 (P0, 8SP): Show total expected dividends.
14. US-014 (P1, 5SP): Monthly expected dividend breakdown.

### Epic E5 — Notifications
15. US-015 (P1, 8SP): User toggles email reminders.
16. US-016 (P1, 8SP): Scheduler sends reminders before ex-date.

### Epic E6 — Admin
17. US-017 (P0, 8SP): Admin CRUD for events.
18. US-018 (P1, 5SP): Admin CSV import.
19. US-019 (P2, 3SP): Admin publish/unpublish.

### Epic E7 — Platform Quality
20. US-020 (P0, 5SP): Logging and error tracking setup.
21. US-021 (P0, 5SP): Unit tests for dividend calculator service.
22. US-022 (P1, 5SP): E2E smoke tests for core flows.
23. US-023 (P1, 3SP): CI pipeline for lint/test/build.

---

## 3) Sprint Backlog Plan (2 weeks per sprint)

### Sprint 1 — Public MVP
**Target SP**: 35–40
- US-001, US-002, US-003, US-004
- US-005, US-006
- US-020, US-023

**Outcome**: Public event pages + auth + CI baseline.

### Sprint 2 — Personalization
**Target SP**: 32–38
- US-008, US-009, US-010
- US-011, US-012, US-013
- US-021

**Outcome**: Watchlist + portfolio + dividend estimate.

### Sprint 3 — Data Operations
**Target SP**: 30–36
- US-017, US-018, US-019
- US-014
- US-022

**Outcome**: Admin tools + monthly breakdown + smoke tests.

### Sprint 4 — Notifications & Hardening
**Target SP**: 25–30
- US-015, US-016
- US-007
- Performance tuning and bug fixing.

**Outcome**: Reminder system + reliability improvements.
