# Alan's To Do List — Wiki

Welcome to the documentation wiki for **Alan's To Do List**, a full-stack to-do list app built with Node.js, PostgreSQL, and Playwright-tested dark mode support.

---

## Documentation

| Page | Description |
|------|-------------|
| [[User Guide]] | How to use the app — registration, lists, dark mode, and privacy |
| [[Developer Tutorial]] | From local setup to Railway deployment — the complete developer guide |

---

## Quick Links

- 🚀 **Live app**: https://alans-todo-list.up.railway.app
- 📦 **Repository**: https://github.com/albadrov-del/alans-todo-list
- ✅ **CI status**: see the Actions tab for the latest test results

---

## Project Summary

Alan's To Do List is a production-quality full-stack web application demonstrating:

- **Authentication** — JWT in httpOnly cookies, bcrypt password hashing
- **Per-user data** — each user sees only their own to-do panels
- **Rich-text editing** — Quill.js with Delta stored as JSONB in PostgreSQL
- **Dark mode** — CSS custom properties, server-persisted preference per account
- **Automated testing** — 46 Jest API tests + 31 Playwright E2E tests (77 total, all green)
- **CI/CD** — GitHub Actions runs the full test suite on every push and pull request
- **Cloud deployment** — Railway with managed PostgreSQL
