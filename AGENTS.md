# Daily Cab (Web Platform & Portal Mirror) — Project Knowledge Transfer & Agent Guide

> **Mandatory Agent Maintenance Rule**: Whenever any coding agent (OpenCode, Antigravity, Cursor, Claude Code, etc.) modifies static pages, translations, fares/routes, portal storage/sync, backend files, or deployment settings, it **must update this `AGENTS.md` file in the same change** before completing the task. Only document file paths, symbols, and commands verified directly in the repository.

---

## 1. Project Overview

**Daily Cab** (`daily-pune-cab`) covers the Shrirampur ⇄ Sangamner ⇄ Ahilyanagar ⇄ Pune corridor (`https://dailycab.co.in`, WhatsApp booking `+91 9529657004`). This workspace includes:
- **Static Multilingual Marketing Site (Unified App Option 1 UI — `?v=opt1_41`)**:
  - `index.html`: Main landing website, route/fare booking engine, and light Option-1 interactive app preview, styled to match `portal.html` (`#2563EB` Azure Blue, `#162B56` Logo Indigo, `#87C349` Leaf Green, `#F1EDE1` Cream, `.futuristic-card` / `.glass-panel-dark`, and `assets/dailycab-logo.jpg`).
  - `app.html`: Dedicated mobile application showcase page (ride history/GST invoice simulator, 3-step booking, live tracking preview, commuter passes) aligned to the same Option-1 light theme.
  - `privacy-policy.html`, `terms.html`, `about.html`: Public Privacy Policy, Terms & Conditions, and About Us pages styled with `styles.css?v=opt1_41`, `assets/dailycab-logo.jpg`, and `.futuristic-card`, linked from `index.html`, `app.html`, `portal.html`, and `sitemap.xml` (resolving at `/privacy-policy`, `/terms`, `/about` on GitHub Pages).
  - `translations.js` + `script.js` + `styles.css`: Client-side **English (EN)**, **मराठी (MR)**, and **हिंदी (HI)** translation engine (`localStorage` preference, language-aware WhatsApp booking text, `translations.js?v=opt1_42`) with Option-1 light theme classes and styling.
- **Standalone Portal & Cloud Config**:
  - `portal.html`, `portal.js`, `portal-store.js`, `firebase-config.js`, `supabase-config.js`: Unified web/mobile portal (`?v=opt1_49`) with Super Admin-only database status/setup access (dynamically mounted in `#superadmin-db-slot` as `[data-cloud-status-btn]` only when `isSuperAdminUser()` is true and removed from DOM for all other users; `openFirebaseSetupModal` / `handleConnectSupabase` / `handleConnectFirebase` / `handleDisconnectFirebaseOverride` / `handleResetDemo` gated via `requireSuperAdminDbAccess()`), Settings → **Share App** direct OS share intent (`triggerShareAppIntent` using native bridge / `navigator.share({ title, text, url })` with Super Admin-controlled `shareAppTitle`, `shareAppUrl`, and `shareAppMessage` configured under `Rules & Rates → Share App Content` and synced via Supabase `backend_config`), Forgot PIN OTP recovery (`Store.requestForgotPinOtp` / `Store.verifyMobileOtp(..., 'forgot_pin')` / `Store.resetPinWithOtp` via Supabase RPCs `dailycab_request_forgot_pin_otp`, `dailycab_verify_phone_otp`, `dailycab_reset_pin_with_otp`), Splash Config API (`Store.fetchAppConfig` / Supabase RPC `dailycab_get_app_config` using `sb.config` and caching live DB config locally) evaluating separate integer Force (`force_update_version_code`) & Soft (`soft_update_version_code`) thresholds strictly for Android (APK) & iOS (IPA) native apps (`client <= force_code` → button-only Force `Update` button redirecting to Play/App Store URL; else `client <= soft_code` → button-only Soft `OK` dialog; web browsers always skip update prompts), Rules & Rates vertical-row menu opening separate internal pages (Booking Rules, Parcel Rules, Rejection Reasons, Parcel Rates, Pickup & Drop Points, Super Admin App Version, Super Admin Share App Content) with item-level Add (required field + mandatory badge option) / Edit / Delete, multi-city via & pickup/drop spots selection on ride creation (`pickupSpots` / `dropSpots`), dedicated Notifications screen (`activeTab === 'notifications'`) with `Unread` / `Read` filters, inline `Mark read`, and direct click-to-navigate + mark-as-read (`handleNotificationClick` / `markNotificationReadLocallyAndPersist` / `openNotificationTargetScreen` updating `header-notif-badge` without a detail modal) + targeted user offer alerts (`dailycab_send_offer_notification`), and Maharashtra Tier 1–3 city selection.
- **Full-Stack Directories**:
  - `frontend/`, `backend/`, `docker-compose.yml` (see also `ARCHITECTURE.md` and `dailycab-app/` for the Next.js + FastAPI full-stack workspace, including `/api/v1/config/app-config`).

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
