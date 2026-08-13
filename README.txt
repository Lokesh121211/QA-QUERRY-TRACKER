# Trace — Supplier Query Log
A query-management screen for QA managers to raise, track, and resolve supplier questions (allergens, certificates, ingredient safety) without losing them in email.

Single self-contained file: `index.html`. No build tools, no npm, no server — open it in a browser and it works.

## User flow
```
Supplier List (health dashboard)  →  select supplier  →  Raise Query (pre-filled + suggested)  →  Submit
         ↑                                                                                          ↓
         └──────────────────────  Query Status (live countdown + collaboration)  ←  Analytics  ──────┘
```
1. **Suppliers** — scan every supplier's health score, 6-month trend, and open-query status at a glance.
2. **Raise Query** — pick a supplier; Trace suggests templates and shows their query history so you're not typing from scratch.
3. **Query Status** — countdown to SLA, urgency-aware styling, and a full comment/notes thread instead of a follow-up email.
4. **Analytics** — response times, category breakdown, supplier ranking, and volume trends across the whole program.

## What's in the build

**Screen 1 — Supplier Health Dashboard**
- Circular health-score ring (SVG, color-coded green/amber/red) per supplier
- 6-month performance strip (resolved/pending/overdue blocks) + trend arrow
- Audit-critical warning badge on the supplier avatar
- Fuzzy, typo-tolerant search + real voice search (Web Speech API, Chrome/Edge)
- Advanced filter panel (category, priority, date range), quick-filter chips, saved searches
- Row checkboxes + floating bulk-action bar (bulk reminder, report, cert request, batch queries, bulk resolve)

**Screen 2 — Raise Query**
- Supplier-aware quick-action templates that auto-fill subject/message
- "Previously asked" list so you don't duplicate a question
- Certificate-expiry warning banner
- Priority selector + "repeat monthly" toggle + "save as template"

**Screen 3 — Query Status**
- Live SLA countdown per priority (Standard 48h / Urgent 24h / Audit-critical 12h), computed from real timestamps
- Urgency-reactive card styling (calm → warm → urgent gradient + pulsing border when overdue)
- Risk-level chip, auto "checking for updates" every 30s, simulated supplier acknowledgment toast
- Assignee, watch toggle, share-link, internal notes, and a real comment thread with `@mention` highlighting
- Resolve sweep animation + confetti on close

**Screen 4 — Analytics**
- KPIs (avg response time, total queries, resolution rate, open audit-critical count)
- Query volume trend, category breakdown, supplier reliability ranking, day-of-week heatmap
- PDF/CSV export buttons (demo — would call a real export endpoint in production)

**Cross-cutting**
- Login gate (demo auth — any email/password works), dark mode (persisted, respects system preference), focus mode
- Notification bell with unread badge, weekly summary toast
- Keyboard shortcuts: `Ctrl/Cmd+1..4` to switch screens, `Ctrl/Cmd+F` to jump to search
- Time-of-day ambient background, health-reactive tint, drifting supplier-colored shapes (auto-disabled on mobile)
- Achievement toasts ("Morning Productivity," "Supplier Rockstar," "Perfect Score" badge when every query is resolved)
- Swipe-to-navigate on touch devices, offline banner, print stylesheet, 44px minimum touch targets
- `prefers-reduced-motion` respected throughout

## Design note
- **Borrowed the visual language of a QA record, not a generic SaaS dashboard.** Monospace type for IDs, dates, and batch numbers; a stamped confirmation animation and chain-of-custody-style timeline — because this tool exists to replace an audit trail that currently lives in email.
- **Status is color-coded consistently everywhere** (amber = pending, green = resolved, red = overdue/audit-critical) so a manager can scan the supplier list in seconds without reading every row — the ambient background tint and health rings reuse the same three colors so the whole app reads as one system.
- **One click from list → form → status**, with the form pre-filled from whichever row you clicked and submission dropping you straight onto that query's live status page.
- **Accessible by default**: high-contrast text on off-white (not grey-on-grey), visible focus outlines, labels on every field, 44px touch targets on mobile, `aria-live` toasts, and status conveyed with both color *and* a text word — never color alone.

## Honest scope notes
This is a fully interactive front-end prototype with real logic (search, filtering, countdowns, bulk actions, notes/comments all actually work), but no backend:
- Slack/Teams notifications, PDF/CSV export, and the "repeat monthly" scheduler are UI-complete but simulated with toasts — say so if presenting this as a finished product.
- Voice search requires a Chromium-based browser (Web Speech API isn't implemented in Firefox/Safari).
- All data lives in memory and resets on page reload — nothing is persisted to a real database.

---

## How to run this on your laptop
1. Download `index.html`.
2. Double-click it, or drag it into Chrome/Edge/Firefox — it opens and works immediately, no install required.
3. Sign in with the pre-filled demo credentials (or hit "Continue as demo user"), then click through: **Suppliers → New query → Submit → Query Status → Analytics.**

### To edit it
1. Open the file in [VS Code](https://code.visualstudio.com).
2. Install the **"Live Server"** extension → right-click `index.html` → **"Open with Live Server."** Every save auto-refreshes the browser.
3. Design tokens (colors, fonts, spacing, motion timing) are CSS variables at the top of the `<style>` block — change one value, save, and the whole app restyles, including dark mode.
4. Sample suppliers and queries are plain JavaScript arrays near the top of the `<script>` block (`const suppliers = [...]`, `let queries = [...]`) — edit these to try your own data.

### Optional: turn this into a real React/Vite project
```bash
npm create vite@latest trace-app -- --template react
cd trace-app
npm install
npm run dev
```
Then split the single file into components (`SupplierList.jsx`, `RaiseQuery.jsx`, `QueryStatus.jsx`, `Analytics.jsx`), move the CSS variables into `index.css`, and replace the in-memory arrays and simulated toasts with real API calls (auth, a queries table, a notifications service). For a design submission or portfolio piece, the single HTML file is enough — it's fully interactive and needs zero setup for whoever's reviewing it.