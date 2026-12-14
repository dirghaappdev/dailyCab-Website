# Daily Cab (Web Platform & Portal Mirror) — Project Knowledge Transfer & Agent Guide

> **Mandatory Agent Maintenance Rule**: Whenever any coding agent (OpenCode, Antigravity, Cursor, Claude Code, etc.) modifies static pages, translations, fares/routes, portal storage/sync, backend files, or deployment settings, it **must update this `AGENTS.md` file in the same change** before completing the task. Only document file paths, symbols, and commands verified directly in the repository.

---

## 1. Project Overview

**Daily Cab** (`daily-pune-cab`) covers the Shrirampur ⇄ Sangamner ⇄ Ahilyanagar ⇄ Pune corridor (`https://dailycab.co.in`, WhatsApp booking `+91 9529657004`). This workspace includes:
- **Static Multilingual Marketing Site**:
  - `index.html`: Main landing website, route/fare booking engine, and highway transit animation banner.
  - `app.html`: Dedicated mobile application showcase page (ride history/GST invoice simulator, 3-step booking, live tracking preview, commuter passes).
  - `privacy-policy.html`, `terms.html`, `about.html`: Public Privacy Policy, Terms & Conditions, and About Us pages linked from `index.html`, `app.html`, `portal.html`, and `sitemap.xml` (resolving at `/privacy-policy`, `/terms`, `/about` on GitHub Pages).
  - `translations.js` + `script.js` + `styles.css`: Client-side **English (EN)**, **मराठी (MR)**, and **हिंदी (HI)** translation engine (`localStorage` preference, language-aware WhatsApp booking text).
- **Standalone Portal & Cloud Config**:
  - `portal.html`, `portal.js`, `portal-store.js`, `firebase-config.js`, `supabase-config.js`
- **Full-Stack Directories**:
  - `frontend/`, `backend/`, `docker-compose.yml` (see also `ARCHITECTURE.md` and `dailycab-app/` for the Next.js + FastAPI full-stack workspace).

---

## 2. Running & Deploying Locally

### Static Preview
```bash
python -m http.server 8000
```
Open `http://localhost:8000` (`index.html`), `http://localhost:8000/app.html`, or `http://localhost:8000/portal.html`.

### Full-Stack Preview (when using `docker-compose.yml`)
```bash
docker compose up --build
```
- Web App: `http://localhost:3000`
- FastAPI Docs: `http://localhost:8000/docs`

### GitHub Pages Hosting
- `CNAME` configures custom domain deployment; GitHub Pages deploys from the `main` branch `/ (root)` directory.

---

## 3. How to Keep `AGENTS.md` Updated

1. Update this file whenever you add/modify translation keys (`translations.js`), portal flows (`portal.html` / `portal.js` / `portal-store.js`), route stops/fares, or sync changes with `dailycab-app/`.
2. Verify all file names and URLs match disk before completing a change.
