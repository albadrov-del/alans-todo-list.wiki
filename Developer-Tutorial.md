# Developer Tutorial

> **Alan's To Do List** — from local setup to live deployment.

This tutorial covers everything a developer needs: setting up locally, understanding the architecture, running tests, implementing features, and deploying to Railway.

---

## Contents

1. [Project Overview](#1-project-overview)
2. [Setting Up Locally](#2-setting-up-locally)
3. [Database Schema](#3-database-schema)
4. [Running the Tests](#4-running-the-tests)
5. [Architecture & API Routes](#5-architecture--api-routes)
6. [Dark Mode Feature](#6-dark-mode-feature)
7. [CI/CD with GitHub Actions](#7-cicd-with-github-actions)
8. [Deploying to Railway](#8-deploying-to-railway)

---

## 1. Project Overview

### What is Alan's To Do List?

A full-stack web application for creating and managing rich-text to-do panels. It demonstrates a complete, production-ready Node.js + PostgreSQL application with JWT authentication, dark mode, automated testing (Jest + Playwright), CI/CD via GitHub Actions, and cloud deployment on Railway.

### Tech stack

| Layer | Technology |
|-------|-----------|
| Backend | Node.js + Express |
| Database | PostgreSQL 17 |
| Auth | JWT in httpOnly cookies (7-day expiry) |
| Passwords | bcryptjs (saltRounds = 12) |
| Rich text | Quill.js (Delta as JSONB) |
| Frontend | Vanilla JS + HTML + CSS |
| API tests | Jest + supertest (46 tests) |
| E2E tests | Playwright Chromium (31 tests) |
| PDF reports | pdfkit (custom reporters) |
| CI/CD | GitHub Actions |
| Hosting | Railway + managed PostgreSQL |

### Key features

- User registration and login with secure JWT authentication
- Per-user to-do panels with Quill rich-text editing
- Dark mode toggle with preference persisted in the database
- Full automated test suite: 46 Jest API tests + 31 Playwright E2E tests (77 total)
- Auto-generated PDF test reports after every test run
- GitHub Actions CI pipeline: runs tests on every push and pull request
- Deployed to Railway with a managed PostgreSQL database

---

## 2. Setting Up Locally

### Why this matters

A working local environment is the foundation for all development. You must be able to run the app locally before writing code, running tests, or debugging.

### Prerequisites

- **Node.js 18+** — [nodejs.org](https://nodejs.org)
- **PostgreSQL 17** — [postgresql.org](https://postgresql.org) (note your port — 5432 by default, 5433 on some Windows installs)
- **Git** — to clone the repository
- **A code editor** — VS Code is recommended

### Installation steps

```bash
# 1. Clone the repo
git clone https://github.com/albadrov-del/alans-todo-list.git
cd alans-todo-list

# 2. Install dependencies
npm install

# 3. Create your .env file
cp .env.example .env       # Mac/Linux
copy .env.example .env     # Windows

# 4. Edit .env with your values (see below)

# 5. Create the databases
createdb alans_todo
createdb alans_todo_test

# 6. Run the schema
psql -d alans_todo -f setup.sql

# 7. Start the server
node server.js             # or double-click Start App.bat on Windows
```

Open http://localhost:3000 in your browser.

### Required .env variables

```
DATABASE_URL=postgresql://postgres:YOUR_PASSWORD@localhost:5432/alans_todo
TEST_DATABASE_URL=postgresql://postgres:YOUR_PASSWORD@localhost:5432/alans_todo_test
JWT_SECRET=change_me_to_a_long_random_string
PORT=3000
```

> **Never commit your `.env` file** — it is already in `.gitignore`. Generate a strong `JWT_SECRET` with:
> ```bash
> node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
> ```

---

## 3. Database Schema

### Why PostgreSQL?

PostgreSQL gives us referential integrity via foreign keys, efficient per-user queries, and native JSONB support for Quill Delta content — all without needing a separate NoSQL store.

### Tables

```sql
-- Users
CREATE TABLE IF NOT EXISTS users (
  id            SERIAL PRIMARY KEY,
  username      TEXT UNIQUE NOT NULL,
  email         TEXT UNIQUE NOT NULL,
  password_hash TEXT NOT NULL,
  created_at    TIMESTAMP DEFAULT NOW()
);

-- Per-user to-do panels
CREATE TABLE IF NOT EXISTS todo_panels (
  id          SERIAL PRIMARY KEY,
  user_id     INTEGER REFERENCES users(id) ON DELETE CASCADE,
  panel_name  TEXT    DEFAULT 'To Do List',
  content     JSONB   DEFAULT '{}',
  panel_order INTEGER DEFAULT 0,
  created_at  TIMESTAMP DEFAULT NOW()
);

-- Per-user preferences
CREATE TABLE IF NOT EXISTS user_preferences (
  id         SERIAL PRIMARY KEY,
  user_id    INTEGER UNIQUE REFERENCES users(id) ON DELETE CASCADE,
  dark_mode  BOOLEAN   DEFAULT FALSE,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);
```

### Key design decisions

- **`ON DELETE CASCADE`** on `todo_panels` and `user_preferences` — deleting a user removes all their data automatically.
- **`panel_order`** is per-user (not global) and auto-incremented via `MAX(panel_order) + 1`.
- **`user_preferences`** uses `ON CONFLICT (user_id) DO UPDATE` for safe upsert — idempotent, crash-safe.
- All `CREATE TABLE` statements use `IF NOT EXISTS` — `setup.sql` is safe to re-run and is used directly by CI.

### Auto-migration on startup

`server.js` calls `migrate()` before starting the HTTP listener. `migrate()` reads `setup.sql` and runs it against the database. New tables are created on first start after a schema change — no manual migration step required.

```js
// server.js
async function migrate() {
  const sql = fs.readFileSync(path.join(__dirname, 'setup.sql'), 'utf8');
  await pool.query(sql);
}
migrate().then(() => app.listen(PORT)).catch(() => process.exit(1));
```

---

## 4. Running the Tests

### Why automated tests?

77 automated tests verify every feature works correctly. A failing test tells you exactly what broke and where — instantly, without manual clicking.

### Jest — API tests (46 tests)

Jest uses `supertest` to call the Express API directly — no browser. Covers: registration, login, logout, the `/me` endpoint, all panel CRUD operations, and user preferences.

```bash
npm test
# PDF report → Alans_to_do_list_JestTest/
```

### Playwright — browser E2E tests (31 tests)

Playwright controls a real Chromium browser. Clicks through registration, login, sign-out, panel create/save/cancel/delete, accordion toggle, dark mode toggle, theme switching, and preference persistence.

```bash
npm run test:e2e
# PDF report → Alans_to_do_list_PlaywrightTest/
```

### Run everything at once

```bash
npm run test:all    # Jest first, then Playwright
```

### PDF reports

Custom reporters in `reports/jestReporter.js` and `reports/playwrightReporter.js` auto-generate a PDF after each run. The PDF lists every test with a plain-English description and its pass/fail status.

> **Note:** The test database (`alans_todo_test`) is wiped between runs using `TRUNCATE ... CASCADE`. Neither Jest nor Playwright requires the app server to be running — each manages its own environment.

---

## 5. Architecture & API Routes

### App structure

- **`server.js`** — entry point; imports `app.js` and starts the HTTP listener after migration
- **`app.js`** — mounts middleware and all route files
- **`routes/auth.js`** — `POST /api/auth/register|login|logout`, `GET /api/auth/me`
- **`routes/panels.js`** — `GET|POST|PUT|DELETE /api/panels`
- **`routes/preferences.js`** — `GET|PATCH /api/users/preferences`
- **`middleware/auth.js`** — `requireAuth` middleware (reads + verifies JWT cookie)
- **`db.js`** — `pg.Pool` instance (uses `TEST_DATABASE_URL` when `NODE_ENV=test`)

### Auth middleware

`requireAuth` reads the JWT from the `httpOnly` cookie, verifies it with `JWT_SECRET`, and attaches `req.userId`. All protected routes use this middleware. An invalid or missing token returns `401`.

### API endpoints

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| `POST` | `/api/auth/register` | No | Creates user + preferences row |
| `POST` | `/api/auth/login` | No | Sets JWT cookie on valid credentials |
| `POST` | `/api/auth/logout` | No | Clears JWT cookie |
| `GET` | `/api/auth/me` | ✅ | Returns `{ username, email }` |
| `GET` | `/api/panels` | ✅ | Returns caller's panels ordered by `panel_order` asc |
| `POST` | `/api/panels` | ✅ | Creates a new panel |
| `PUT` | `/api/panels/:id` | ✅ | Updates panel content/name (ownership-checked) |
| `DELETE` | `/api/panels/:id` | ✅ | Deletes panel (ownership-checked) |
| `GET` | `/api/users/preferences` | ✅ | Returns `{ dark_mode: bool }` |
| `PATCH` | `/api/users/preferences` | ✅ | Updates `dark_mode` (boolean only, upserts row) |

> **Privacy pattern:** Panel routes return `404` (not `403`) when a user tries to access another user's panel. This intentionally reveals nothing about whether the panel exists.

---

## 6. Dark Mode Feature

### Why this is a useful reference

Dark mode touches every layer of the stack: database column, API endpoint, frontend JS, CSS custom properties, and Playwright tests. Understanding it end-to-end is a good model for any full-stack feature.

### Backend (database + API)

- `user_preferences.dark_mode`: `BOOLEAN DEFAULT FALSE` — one row per user, auto-created at registration
- `GET /api/users/preferences` returns `{ dark_mode: bool }`
- `PATCH /api/users/preferences`: validates that `dark_mode` is a boolean, then upserts with `ON CONFLICT`

### Frontend — `public/app.js`

- On `DOMContentLoaded`: fetch `GET /api/users/preferences` → call `applyTheme(dark_mode)` **before** rendering panels
- `applyTheme(bool)`: sets `document.documentElement.setAttribute('data-theme', dark ? 'dark' : 'light')` and syncs the checkbox
- Toggle `change` event: calls `PATCH /api/users/preferences` with `{ dark_mode: checked }`
- Sign-out handler: calls `applyTheme(false)` to reset the theme before redirecting

### CSS — `public/styles.css`

```css
/* Light mode — default */
:root {
  --bg: #f8fafc;
  --text: #1e293b;
  --panel-bg: #ffffff;
}

/* Dark mode — overrides via data attribute */
[data-theme="dark"] {
  --bg: #0f172a;
  --text: #f1f5f9;
  --panel-bg: #1e293b;
}

/* Smooth transitions */
body, .panel, .accordion-item {
  transition: background-color 250ms ease, color 250ms ease;
}
```

### HTML toggle structure

```html
<div class="dark-mode-toggle">
  <input type="checkbox" class="toggle-checkbox" id="toggle-dark-mode"
         aria-label="Dark mode" role="switch"/>
  <label class="toggle-track" for="toggle-dark-mode" aria-hidden="true"></label>
  <label class="toggle-label" for="toggle-dark-mode">Dark mode</label>
</div>
```

### Playwright testing gotchas

- **Always click `.toggle-track`** (the label), **never** `checkbox.check()`. The label covers the hidden checkbox and intercepts pointer events.
- **Use `waitForLoadState('networkidle')` in `beforeEach`** to let the preferences fetch complete before test interactions.

```js
// e2e/darkmode.spec.js — correct pattern
test.beforeEach(async ({ page, request }) => {
  await apiRegister(request);
  await page.goto('/login');
  await page.fill('#email', 'e2e@example.com');
  await page.fill('#password', 'password123');
  await page.click('button[type="submit"]');
  await page.waitForLoadState('networkidle'); // critical!
});

// Click the LABEL, not the checkbox
await page.locator('.toggle-track').click();
```

---

## 7. CI/CD with GitHub Actions

### Why CI matters

The CI pipeline runs all 77 tests automatically on every push and pull request to `main`. Bugs are caught before they reach production, and the `main` branch is always in a known-good state.

### Workflow summary (`.github/workflows/ci.yml`)

- **Trigger:** push or pull_request to `main`
- **Runner:** ubuntu-latest
- **Service:** postgres:17 (password=postgres, db=alans_todo_test, port 5432, health-checked)
- **Steps:** checkout → Node.js 20 → `npm ci` → `playwright install chromium` → `psql setup.sql` → `npm test` → `npm run test:e2e`
- **Artifacts:** Jest PDF + Playwright PDF (uploaded even on failure, kept 30 days)

### Required GitHub Secrets

| Secret | Value |
|--------|-------|
| `TEST_DATABASE_URL` | `postgresql://postgres:postgres@localhost:5432/alans_todo_test` |
| `JWT_SECRET` | Any long random string |

### Branch protection

The **"Protect main"** ruleset requires the `test` CI check to pass before any PR can be merged. Force pushes to `main` are also blocked.

> **Always** work on a feature branch, open a PR, and merge only after CI passes. This is enforced by branch protection — direct pushes to `main` are blocked.

---

## 8. Deploying to Railway

### Why Railway?

Railway auto-detects Node.js, builds with Nixpacks, and provides a managed PostgreSQL database with a single click. You get an HTTPS URL and zero server management.

### Setup steps

1. Create a free account at [railway.app](https://railway.app) and connect your GitHub account.
2. Create a new project → **"Deploy from GitHub repo"** → select your repository.
3. Railway detects Node.js and uses the `startCommand` from `railway.toml` (`node server.js`).
4. Add PostgreSQL: click **"+ New"** → **"Database"** → **"Add PostgreSQL"**.
5. In your app service **Variables** tab, add `DATABASE_URL` = `${{Postgres.DATABASE_URL}}`.
6. Add `JWT_SECRET` and `NODE_ENV=production`.
7. Railway auto-deploys. Note your public HTTPS URL.

### `railway.toml`

```toml
[build]
builder = "nixpacks"

[deploy]
startCommand = "node server.js"
restartPolicyType = "on_failure"
restartPolicyMaxRetries = 3
```

### SSL and auto-migration

In production, PostgreSQL requires SSL. `db.js` detects `NODE_ENV=production` and enables it:

```js
const pool = new Pool({
  connectionString,
  ssl: process.env.NODE_ENV === 'production' ? { rejectUnauthorized: false } : false,
});
```

The auto-migration in `server.js` runs `setup.sql` on every start — all tables are created the first time the app boots on Railway.

> **Troubleshooting:** If the deployment crashes, check Railway logs. The most common issue is a wrong `DATABASE_URL` — make sure you used `${{Postgres.DATABASE_URL}}` (with double braces), not a hardcoded string.
