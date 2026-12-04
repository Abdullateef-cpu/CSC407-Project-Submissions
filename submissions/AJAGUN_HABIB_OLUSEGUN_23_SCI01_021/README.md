# InvoiceMS — Invoice Management System

A full-stack, security-focused invoice management application built with
**Node.js + Express + SQLite**, featuring a clean **monochrome** interface that
works on phones, tablets and desktops.


---

## 1. Quick start

```bash
cd invoice-management-system
npm install          # express, ejs, better-sqlite3, bcryptjs (0 vulnerabilities)
npm start            # starts http://0.0.0.0:3000
```

The first run creates `data/app.db` and seeds demo data automatically.

### Demo accounts

| Role           | Email            | Password    |
| -------------- | ---------------- | ----------- |
| Administrator  | `admin@demo.com` | `Admin@123` |
| Standard user  | `user@demo.com`  | `User@123`  |

> Change these credentials (or delete the demo users) before any real
> deployment. Seeding can be disabled with `SEED_DEMO=0`.

### Run the tests

```bash
npm test             # 95 automated tests, 7 suites
```

Results are written to `tests/summary.json` + `tests/results.tap` and shown
live inside the app on the **Testing** page (`/testing`).

---

## 2. Features

### User interface
- **Dashboard** — KPI cards (totals, paid, outstanding, overdue), 6-month
  billing bar chart, quick links, recent invoices.
- **Registration & login** — with inline validation and demo credentials panel.
- **User profile** — edit details (email change re-authenticates with the
  current password), change password (revokes other sessions), account summary.
- **Invoices** — create/edit with dynamic line items, live totals, print view,
  status workflow (draft → sent → paid, cancellations), delete rules.
- **Clients** — CRUD with invoice-count awareness.
- **User management (admin)** — roles, enable/disable, delete with safeguards.
- **Search / filter / sort / pagination** — on invoices (text, status incl.
  *overdue*, date range) and clients/users (text, role).
- **Navigation** — persistent sidebar on desktop; slide-out drawer with
  hamburger toggle on phones; skip-link, ARIA landmarks and current-page
  indicators throughout.
- **Responsive design** — breakpoints at 1080 px, 780 px and 420 px; tables
  scroll horizontally on small screens; dedicated print stylesheet.
- **Security page** (`/security`) — explains every security measure and shows
  the live configuration; admins also see the audit-log tail.
- **Testing page** (`/testing`) — live automated test results + manual
  usability/responsive checklist.

### Web-application security (see SECURITY.md for details)
- User authentication (login/logout) with session regeneration at login
- bcrypt password hashing (cost 12) + password policy
- Role-based access control (Admin / User) with resource-ownership checks
- Server-side input validation & normalisation on every field
- SQL-injection protection (100 % prepared statements, whitelisted ORDER BY)
- XSS protection (contextual output escaping + strict Content-Security-Policy)
- Session management (hashed tokens, idle + absolute expiry, revocation)
- CSRF protection (synchroniser tokens, constant-time comparison)
- Secure handling of secrets (env vars, 0600 secret file, no secret logging)
- HTTPS / security headers (HSTS over TLS, nosniff, frame options, CSP, …)
- Rate limiting, account lockout, open-redirect defence, audit trail

### Testing (see TESTING.md for details)
Functional · Login/registration · Form validation · Security · Database ·
Error handling · Usability & responsive — **95 automated tests**, all passing,
plus a manual device-test checklist.

---

## 3. Technology stack

| Layer      | Choice                                        | Why |
| ---------- | --------------------------------------------- | --- |
| Runtime    | Node.js 20                                    | Async, widely deployed |
| Web framework | Express 4                                 | Minimal, well-understood middleware model |
| Templates  | EJS (server-rendered)                         | Automatic HTML escaping = XSS defence |
| Database   | SQLite via better-sqlite3                     | Zero-config SQL database with full constraint support |
| Passwords  | bcryptjs (bcrypt, cost 12)                    | Adaptive one-way hashing |
| Sessions   | Custom DB-backed server-side sessions         | Opaque hashed tokens, instant revocation |
| Tests      | node:test + fetch (built-in)                  | No extra dependencies; TAP output |

No frontend framework is used: the UI is hand-written semantic HTML, one
monochrome stylesheet and a small CSP-safe script

---

## 4. Project structure

```
invoice-management-system/
├── server.js               # entry point (binds 0.0.0.0)
├── src/
│   ├── app.js              # Express app factory + middleware pipeline
│   ├── config.js           # env-driven configuration + secret management
│   ├── db.js               # schema, prepared-statement helpers, totals math
│   ├── seed.js             # demo data (first run only)
│   ├── format.js           # money/date/status formatting for views
│   ├── security/
│   │   ├── passwords.js    # bcrypt hashing + password policy
│   │   ├── sessions.js     # server-side session store (hashed tokens)
│   │   ├── csrf.js         # synchroniser-token CSRF middleware
│   │   ├── rateLimit.js    # sliding-window rate limiter
│   │   ├── validate.js     # input validation / sanitisation helpers
│   │   └── headers.js      # security headers / CSP
│   ├── middleware/auth.js  # session loading, requireAuth, requireRole
│   └── routes/             # auth, dashboard, invoices, clients, users,
│                           # profile, security, testing
├── views/                  # EJS templates (auto-escaping)
├── public/                 # style.css (monochrome, responsive), app.js
├── tests/                  # 7 automated suites + runner + reports
└── data/                   # SQLite database + .session-secret (generated)
```

---

## 5. Database schema (entity relationships)

```
users 1───∞ clients 1───∞ invoices 1───∞ invoice_items
  │                                  │
  └─────────────── ∞ sessions        └── (invoice_number UNIQUE,
              1─── audit_log              status/currency/tax CHECKs,
                                          totals recomputed server-side)
```

- `invoices.user_id` / `clients.user_id` scope data to its owner (admins see all).
- `invoice_items` cascade when an invoice is deleted; clients with invoices
  cannot be deleted (FK RESTRICT).
- `sessions.id` stores **SHA-256(token)** — never the raw token.

---

## 6. Configuration & HTTPS deployment

All configuration is environment-driven (see `src/config.js`):

| Variable        | Default        | Purpose |
| --------------- | -------------- | ------- |
| `PORT`          | `3000`         | HTTP port |
| `DB_PATH`       | `data/app.db`  | SQLite file |
| `SESSION_SECRET`| auto-generated | Master secret (persisted to `data/.session-secret`, mode 0600) |
| `COOKIE_SECURE` | `0`            | Set `1` when serving over HTTPS |
| `STRICT_HEADERS`| `0`            | `1` enables `X-Frame-Options: DENY` + CSP `frame-ancestors 'none'` |
| `TRUST_PROXY`   | `1`            | Honour `X-Forwarded-For` behind a reverse proxy |
| `BCRYPT_ROUNDS` | `12`           | bcrypt cost factor |
| `SEED_DEMO`     | `1`            | Seed demo users/clients/invoices on first run |

**Serving over HTTPS (production):**

```bash
# behind nginx / Caddy / a load balancer with TLS:
NODE_ENV=production COOKIE_SECURE=1 STRICT_HEADERS=1 TRUST_PROXY=1 npm start
```

- Terminate TLS at the proxy and forward to the Node process.
- HSTS is advertised automatically on HTTPS responses
  (`Strict-Transport-Security: max-age=31536000; includeSubDomains`).
- Keep `data/.session-secret` private; supply `SESSION_SECRET` from a secrets
  manager in real deployments.

---

## 7. Roles & permissions


Resource access is double-checked: SQL scoping *and* per-resource ownership
verification (non-owned resources answer **404** to prevent ID enumeration).

---

## 8. Documentation map

- **SECURITY.md** — every security control, where it lives in the code, the
  OWASP Top-10 mapping, and residual-risk notes.
- **TESTING.md** — test strategy, the full 95-case results table, the manual
  usability/responsive checklist, and the defect log.
- **/security** and **/testing** pages — the same information inside the app.
