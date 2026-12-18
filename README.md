# LifeSync (LifeLoop)

**A personal life-administration platform that unifies bills, renewals, notices, deadlines, and everyday obligations into a connected, dependency-aware workflow.**

> **Live Static Demo:** [https://inish2007.github.io/LifeSync/](https://inish2007.github.io/LifeSync/)  
> *(Runs in browser-local demo mode on GitHub Pages; no server accounts or external WhatsApp messages are sent.)*

---

## Why LifeSync?

Most to-do apps treat every task as an isolated checkbox. Real-world obligations aren't isolated—missing one document or renewal blocks downstream tasks, and overdue items shouldn't vanish behind a snooze button.

LifeSync (interface title: **LifeLoop**) models obligations as a connected dependency graph with explicit, source-backed consequences, energy-aware next steps, and proof-of-completion tracking.

---

## Screenshots

| Timeline Overview | Focus Mode |
|---|---|
| ![Timeline Overview](docs/screenshots/timeline-overview.png) | ![Focus Mode](docs/screenshots/focus-mode.png) |

| Dependency Graph & Next Best Action | Universal Inbox |
|---|---|
| ![Dependency Graph](docs/screenshots/dependency-graph.png) | ![Universal Inbox](docs/screenshots/universal-inbox.png) |

---

## Core Workflows

- **Universal Inbox:** Paste text or upload PDF/image documents to extract obligation details (title, due date, amount, payee, consequence, and source excerpt) for human review before committing to the timeline.
- **Obligation Dependency Graph & Next Best Action:** Visualizes prerequisite chains (`Ready`, `Blocked`, `Completed`) and highlights the single action that unlocks the most downstream work.
- **Focus Mode:** Surfaces the top 3 actionable steps while keeping critical overdue obligations visible with their documented consequences.
- **Energy-Matched Micro-Steps:** Match your next unfinished step from a ready obligation to your current energy level and available minutes.
- **Collision Detector & Deadline Backplanner:** Flags overloaded days against adjustable capacity, prerequisite handoff risks, backplanner overruns, and missed recommended start dates.
- **Waiting Room & Resolution Copilot:** Track items waiting on another person or organization with follow-up dates, and generate local extension, clarification, or follow-up message drafts.
- **Proof of Completion:** Record confirmation notes/references or attach up to 3 PNG, JPG, WebP, or PDF receipts (1 MB per file) stored locally in browser storage before closing an obligation.
- **WhatsApp Reminder Preview & Sync:** Built-in local reminder preview (`TODAY`, `HELP`, `STOP`, `START`), with an optional Cloudflare Workers + D1 backend for authenticated accounts and Meta WhatsApp test-number integration (see [WHATSAPP-SETUP.md](WHATSAPP-SETUP.md)).

---

## Tech Stack

- **Frontend:** Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS, Lucide Icons, Zod
- **Runtime & Build:** Vite 8 + [vinext](https://github.com/cloudflare/vinext) (Cloudflare Workers local & production runtime)
- **Backend & Storage:**
  - **Browser-local demo:** `localStorage` persistence for obligations, micro-steps, and completion receipts
  - **Full Worker mode:** Cloudflare Workers + D1 (`loop_users`, `loop_sessions`, `loop_tasks`, `loop_messages`, `loop_limits`, `loop_webhooks`), Drizzle ORM, and `/api/lifeloop/*` route handlers
- **Deployment:** GitHub Actions static export to GitHub Pages (`.github/workflows/pages.yml`)

---

## Run Locally

### Prerequisites

- **Node.js** `>= 22.13.0`

### 1. Install & Start Dev Server

```bash
git clone https://github.com/inish2007/LifeSync.git
cd LifeSync
npm run install:ci
npm run dev
```

Open [http://127.0.0.1:5173/](http://127.0.0.1:5173/) in your browser. Click **Explore demo** to use the local workspace immediately, or sign up/sign in using the local Wrangler/D1 preview.

### 2. Optional Environment Configuration

For local Worker/WhatsApp preview settings, copy `.dev.vars.example` to `.dev.vars`:

```bash
cp .dev.vars.example .dev.vars
```

The default `WHATSAPP_MODE=preview` requires no credentials and never sends external messages. See [WHATSAPP-SETUP.md](WHATSAPP-SETUP.md) for optional Meta developer test-number setup.

### 3. Build & Test

```bash
# Run workflow, Focus Mode, and Backplanner tests
npm run test:workflows

# Typecheck
npx tsc --noEmit --incremental false

# Build Cloudflare Worker bundle
npm run build

# Preview built Worker locally with Wrangler + local D1 state
npm start
```

---

## Project Structure

```text
LifeSync/
├── app/
│   ├── api/lifeloop/[...path]/route.ts   # Worker API: auth, tasks, reminder sweep, webhooks
│   ├── lifeloop.tsx                       # Main LifeLoop workspace & views
│   ├── page.tsx                           # Client entry point
│   └── globals.css                        # Responsive layout & visual design
├── components/
│   ├── account-gate.tsx                   # Auth gate + static/local demo fallback
│   └── whatsapp-reminders.tsx             # Reminder preview & command simulator
├── lib/                                   # Workflow engines, storage, server D1/security helpers
├── scripts/                               # Dev/build runner & workflow test suite
├── docs/screenshots/                      # UI snapshots
├── WORKFLOWS.md                           # Detailed workflow specs & invariants
└── WHATSAPP-SETUP.md                      # Optional Meta WhatsApp test-mode guide
```

---

## Notes on Static Hosting vs. Full Backend

- **GitHub Pages (`https://inish2007.github.io/LifeSync/`):** Deployed as a static export (`NEXT_STATIC_EXPORT=true`, `NEXT_PUBLIC_STATIC_DEMO=true`) so anyone can explore all core workflows in the browser using local storage without server setup.
- **Full Backend (Cloudflare Workers + D1):** Required for persistent user accounts, cross-device task sync, and Meta WhatsApp webhook/cron delivery via `app/api/lifeloop/[...path]/route.ts`.
