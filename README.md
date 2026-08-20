<div align="center">

# 🌸 BudgetBloom

**A colorful, friction-free monthly budget tracker.**
Set a budget, allocate it across categories, log what you spend, and see exactly where you stand — all in your browser, with no sign-up required.

[**🔗 Live Demo**](https://budgetbloom-akanksha.netlify.app) · [Features](#-features) · [Getting Started](#-getting-started) · [Architecture](#-architecture) · [Deployment](#-deployment)

</div>

---

## Overview

BudgetBloom is a single-page personal finance app: pick a monthly spending target, split it across categories like Rent, Food, and Transportation, log expenses as they happen, and let the app do the arithmetic. A running dashboard, a set of charts, and a plain-language "Companion" summary keep you oriented without spreadsheets.

It was generated as a [Google AI Studio](https://ai.studio) app and ships as a static, client-only React build — there's no server-side account system and no database; every budget and expense lives in the browser that created it.

| | |
|---|---|
| **Live demo** | https://budgetbloom-akanksha.netlify.app |
| **Sign-in** | Guest (instant), email/password, or "Continue with Google" — all simulated, see [Data, privacy & the auth model](#-data-privacy--the-auth-model) |
| **Data storage** | Browser `localStorage` only — nothing leaves your device |
| **Status** | Functional demo / prototype build |

---

## ✨ Features

### Budgeting
- Set a **Monthly Target Allowance** (your income/spend ceiling for the month) and lock it in as your baseline.
- Allocate that target across **budget categories**, each with its own spend limit.
- Reset to the **10 standard categories** in one click, or define **custom categories** with their own name and limit.

### Expense tracking
- Log a transaction with amount, category, and notes in a couple of taps.
- **Search and filter** the full list of monthly expenses.
- Edit or delete any entry, with a confirmation step before anything is discarded.

### Insights & reporting
- **Dashboard** snapshot: total spent, remaining balance, and percentage of budget used.
- **Charts** (via Recharts): Budget vs. Actual, Category Allocation, and Category Budget Consumption/Variance.
- **Companion Advice** — short, plain-language read-outs of your budget health (e.g. *"You still have room in your shopping budget"*, *"We've crossed our total target threshold"*).
- **Monthly Summary Report** — a print-ready executive summary of the month, generated on demand.

### Accounts
- **Continue as Guest** for an instant, zero-friction start.
- **Email/password** or **Google** sign-in (simulated — see below).
- **Upgrade a guest session** to a permanent local profile without losing existing data.

### Default categories

| Category | Category |
|---|---|
| 🏠 Rent & Housing | 🛍️ Shopping |
| 🍔 Food & Dining | ✈️ Travel & Trips |
| 💡 Utilities & Bills | 🩺 Health & Pharmacy |
| 🚗 Transportation | 📚 Education & Academics |
| 🎬 Entertainment | 📦 Miscellaneous |

---

## 🧰 Tech stack

| Layer | Technology |
|---|---|
| UI framework | [React 19](https://react.dev/) |
| Build tool | [Vite 6](https://vitejs.dev/) |
| Styling | [Tailwind CSS 4](https://tailwindcss.com/) |
| Charts | [Recharts](https://recharts.org/) |
| Animation | [Motion](https://motion.dev/) (Framer Motion) |
| Icons | [lucide-react](https://lucide.dev/) |
| Static hosting | [Netlify](https://www.netlify.com/) |
| Local dev server | Node's built-in `http` module (`server.cjs`, zero dependencies) |

`firebase` and `@google/genai` are listed in `package.json` — they were scaffolded by AI Studio for a possible real backend/AI layer, but **nothing in the current build calls them**. See [Data, privacy & the auth model](#-data-privacy--the-auth-model).

---

## 🏗 Architecture

BudgetBloom is intentionally simple: there is no API server and no database. The React app owns all state and persists it directly to the browser.

```mermaid
flowchart LR
    subgraph Browser
        UI["React UI\n(Dashboard · Expenses · Categories · Reports · Settings)"]
        Store["App state\n(budgets, categories, transactions)"]
        LS[("localStorage\nbudgetbloom_active_user\nbudgetbloom_simulated_users")]
    end

    Netlify["Netlify CDN\n(static index.html + assets)"] -->|serves| UI
    UI <--> Store
    Store <--> LS
```

**Auth model at a glance:**

```mermaid
flowchart LR
    Start(["Open app"]) --> Guest["Continue as Guest\n(instant, local-only)"]
    Start --> EmailGoogle["Email/password or Google\n(simulated)"]
    Guest -->|"Link & Upgrade Account"| Permanent["Permanent local profile\n(same browser, same data)"]
    EmailGoogle --> Permanent
```

Because everything is local, switching browsers or devices — or clearing site data — starts you over with a fresh budget.

---

## 🚀 Getting started

### Prerequisites

- [Node.js](https://nodejs.org/) 18+ and npm

### Run the built app

This repository currently ships the **compiled production build** rather than raw application source (see [Repository status](#-repository-status)), so the fastest path to running it locally is to serve that build directly:

```bash
git clone https://github.com/akankshashuklaWork/BudgetBloom.git
cd BudgetBloom
npm install
npm start
```

`npm start` runs `server.cjs` — a small, dependency-free static file server with SPA fallback routing, correct MIME types, and long-lived caching for hashed asset files. The app opens at **http://localhost:3000** (override with `PORT=<port> npm start`).

### Develop from source

The `dev`, `build`, and `preview` scripts below assume the original Vite project structure (`src/`, `vite.config.ts`, etc.), which is **not currently present** in this repo — only its build output is. To use them, restore the app's source into this repository (e.g. re-export it from AI Studio), then:

```bash
npm run dev      # Vite dev server with hot reload, :3000
npm run build    # production build → served by server.cjs
npm run preview  # preview a local production build
npm run lint      # type-check with tsc --noEmit
```

---

## 📦 Repository status

> This repository currently tracks the app's **compiled output** — `index.html`, `assets/*.js` / `*.css`, and an equivalent `app.tar.gz` bundle — plus `package.json` and `server.cjs`. The original React/TypeScript source is not committed. This README documents the app **as built and running**, reverse-engineered from that build where source wasn't available; if you add the source back, keep this file in sync with anything that changes.

---

## 🌐 Deployment

The live demo is deployed to **Netlify** as a static site:

- **Publish directory**: only `index.html` and `assets/` — deliberately just the app itself, not the whole repository.
- **SPA fallback**: a `netlify.toml` rewrites unmatched routes to `index.html`:

  ```toml
  [build]
    publish = "."

  [[redirects]]
    from = "/*"
    to = "/index.html"
    status = 200
  ```

To redeploy after a change, from a directory containing only `index.html`, `assets/`, and `netlify.toml`:

```bash
npx netlify deploy --prod
```

(or via the Netlify dashboard / CI of your choice — no build step is required since the output is already compiled).

---

## 🔒 Data, privacy & the auth model

BudgetBloom's current build is a **local-only demo**:

- Authentication is **simulated** — there is no real backend verifying credentials.
- "Continue with Google" and email/password sign-in create a **local, simulated profile**; nothing is sent to Google or any server.
- All budgets, categories, and transactions are stored in the browser's `localStorage` under `budgetbloom_active_user` and `budgetbloom_simulated_users` — data never leaves your device.
- A guest session is scoped to that one browser; linking/upgrading a guest account re-saves the same local data under a permanent local profile rather than syncing it anywhere.
- **Don't enter real passwords** — the app says as much on the sign-in screen, and it's worth repeating here.

`firebase` and `@google/genai` are present in `package.json` (likely intended for a future real backend and AI-assisted insights) but are not invoked anywhere in the current build.

---

## 🗺 Roadmap ideas

These aren't committed plans — just the natural next steps implied by the dependencies already in `package.json`:

- [ ] Wire up `firebase` for real authentication and cross-device data sync (Firestore).
- [ ] Use `@google/genai` to generate the "Companion Advice" copy dynamically instead of rule-based thresholds.
- [ ] Commit the actual application source (`src/`, `vite.config.ts`) so `npm run dev`/`build` work out of the box.
- [ ] Add automated tests and a CI pipeline.

---

## 🤝 Contributing

This is currently a personal/portfolio project. Issues and suggestions are welcome — open an issue or a PR against `main`.

## 📄 License

No license file is currently included. Add one (e.g. [MIT](https://choosealicense.com/licenses/mit/)) if you intend for others to reuse this code.

## 🙏 Acknowledgments

- Built with [Google AI Studio](https://ai.studio)
- Icons by [Lucide](https://lucide.dev/)
- Charts by [Recharts](https://recharts.org/)
