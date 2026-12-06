<div align="center">

# 📊 HL Sales & Receivables Management App

**Sales, receivables, settlements, and reports in one workspace.**

![Next.js 14](https://img.shields.io/badge/Next.js-14-111827?style=flat&logo=nextdotjs&logoColor=white)
![TypeScript 5](https://img.shields.io/badge/TypeScript-5-3178C6?style=flat&logo=typescript&logoColor=white)
![Prisma ORM](https://img.shields.io/badge/Prisma-ORM-2D3748?style=flat&logo=prisma&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)

</div>

---

Internal single-user web app for **HL** to manage Pelanggan (Customers), Produk (Products),
Bon/Transaksi (Transactions), Piutang (Receivables), Bonus, Pelunasan (Settlements), and
reports with PDF export.

![HL Sales dashboard showing receivables, paid sales, and recent transactions](screenshots/premium-ui/03-dashboard-desktop.png)

*Existing repository screenshot of the dashboard.*

[Setup](#setup) · [Operator guide](ops/README_RUN.md) · [Configuration](#environment-variables-env) · [Deployment](VERCEL_DEPLOY.md)

## Business rules

- **Currency:** IDR / Rupiah only. **No tax/PPN anywhere.** Accounting is **cash basis**.
- Omzet, Laba HL, and bonus eligibility are recognized **only when status = Lunas**.
- New transactions default to **Piutang**. **Ongkir** is pass-through (billed, excluded from omzet/profit).
- Bonus items are free: 0 omzet, 0 receivable, 0 profit impact.

## Tech Stack

- **Next.js 14** (App Router) + **TypeScript**
- **Prisma** ORM + **PostgreSQL** (local + Vercel; see [`VERCEL_DEPLOY.md`](VERCEL_DEPLOY.md))
- **Tailwind CSS** for UI
- **decimal.js** for decimal-safe money math (single source of truth in `src/lib/calc.ts`)
- **jose** (JWT) + **bcryptjs** for single-user auth
- **pdfkit** for PDF exports
- **Vitest** for unit tests

## Setup

Use **Node.js 22** (the manifest allows `>=18.18.0 <23`), npm, and PostgreSQL.

```bash
# 1. Install dependencies
npm ci

# 2. Configure environment
cp .env.example .env
#   Set DATABASE_URL (PostgreSQL). AUTH_SECRET is optional (a per-build fallback is
#   auto-generated) but recommended; set ADMIN_USERNAME / ADMIN_PASSWORD too.

# 3. Create the database, generate the client, and seed the admin user
npm run setup
#   (= prisma generate + prisma db push + seed) — needs a PostgreSQL DATABASE_URL

# 4. Run
npm run dev          # development at http://localhost:3000
# or
npm run build && npm run start   # production
```

## Easiest way to run — one folder (`ops/`)

For non-technical operators there is a dedicated **`ops/`** folder with double-click
scripts for Windows and Linux/macOS. They check tools, create `.env`, install
dependencies, run safe migrations, build, start the server, write logs, and store the
PID — all automatically.

```bash
# Linux / macOS (first time: chmod +x ops/linux/*.sh ops/doctor.sh run-linux.sh stop-linux.sh)
./run-linux.sh        # start    ->  http://localhost:3000
./stop-linux.sh       # stop
```
```bat
:: Windows (double-click or run from terminal)
run-windows.bat       :: start
stop-windows.bat      :: stop
```

Full operator guide: **[`ops/README_RUN.md`](ops/README_RUN.md)** (run, stop, restart,
check-health, show-status, change password, logs, troubleshooting).

- **Health check:** `GET /api/health` returns `{ status, db }` (also `npm run health`).
- **Change admin password (safe, hashed):** `ops/linux/edit-password.sh` /
  `ops\windows\edit-password.bat` (or `npm run set-password`). Never stores plaintext.
- **Diagnose problems (incl. SIGBUS):** `ops/doctor.sh` / `ops\doctor.bat`.

> **SIGBUS / "build worker exited" on Linux/macOS** is almost always caused by running
> the project from a non-native filesystem (NTFS/exFAT/external/network drive). Move the
> project into your `$HOME` (e.g. `~/HL-Project`) and run again. `ops/doctor.sh` detects this.

## Environment variables (`.env`)

| Variable         | Description                                              |
| ---------------- | ------------------------------------------------------- |
| `DATABASE_URL`   | PostgreSQL connection string (local + Vercel). **Required.** |
| `AUTH_SECRET`    | Signs session JWTs. **Optional** — a per-build fallback is auto-generated; set it for sessions that survive redeploys. |
| `ADMIN_USERNAME` | The single admin login username (default `admin`).      |
| `ADMIN_PASSWORD` | The single admin login password, hashed on seed (default `admin123`). |

## Login / Admin account

The app is **single-user with no public registration**. The one account is created/updated
by the seed script from `ADMIN_USERNAME` / `ADMIN_PASSWORD` in `.env`. The login page does
**not** display any credential hints.

- First run seeds the admin from `.env` (`ADMIN_USERNAME`, default `admin`; `ADMIN_PASSWORD`).
  When `.env` is created from `.env.example`, set a real `ADMIN_PASSWORD` before first run, or
  change it afterwards with the tool below.
- **Change the password later (recommended):** run `ops/linux/edit-password.sh` /
  `ops\windows\edit-password.bat` (or `npm run set-password`). It prompts with hidden input,
  stores a bcrypt hash in the database, and never writes plaintext. No restart needed.

## Scripts

| Command            | Purpose                                       |
| ------------------ | --------------------------------------------- |
| `npm run dev`      | Start dev server                              |
| `npm run build`    | Generate Prisma client + production build     |
| `npm run start`    | Start production server                       |
| `npm run lint`     | ESLint                                        |
| `npm run test`     | Vitest unit tests (calculation reference)     |
| `npm run setup`    | prisma generate + db push + seed admin        |
| `npm run db:seed`  | (Re)seed admin user                           |
| `npm run set-password` | Change the admin password securely (bcrypt) |
| `npm run health`   | Ping `/api/health` and print OK/WARNING/ERROR |

## Domain glossary

- **Bon** — one transaction/invoice, identified by a unique **Nomor Bon**.
- **LM / BR** — product types. Each customer has independent cascading discount sets per type.
- **Harga Modal** — cost price (internal, used only for Laba HL; never shown in customer PDFs).
- **Harga Base / Harga Jual** — list price before discount.
- **Diskon bertingkat** — cascading discounts applied sequentially (never summed):
  `B × (1−d1/100) × (1−d2/100) × …`. Example: base 100, `[20,20,10]` → **57.6** (effective 42.4%).
- **Ongkir** — shipping; added to amount owed, excluded from omzet & profit.
- **Omzet** — discounted unit price × qty (excludes ongkir).
- **Laba HL** — `(discounted unit price − harga modal) × qty`.
- **Piutang** — unpaid receivable. **Lunas** — paid/settled.

## Calculation reference

All money math lives in [`src/lib/calc.ts`](src/lib/calc.ts) and is covered by unit tests in
`src/lib/calc.test.ts`:

- `applyCascadingDiscount(basePrice, steps)`
- `calculateLine({ basePrice, hargaModal, qty, discountSteps, isBonus })`
- `calculateTransaction({ lines, ongkir, isBonus })`
- `calculateRecognizedTotals(txns)`
- `calculateBonusEligibility({ threshold, accumulatedPaidOmzet, bonusesAlreadyGranted })`

Bonus rule: `bonusesAvailable = floor(accumulatedPaidOmzet / threshold) − bonusesAlreadyGranted`.
Worked example: threshold 10jt, paid omzet 25jt, none granted → 2 available; granting 2 consumes
20jt, carries over 5jt.

## Features / Modules

- **Auth** — login/logout, JWT cookie session, middleware-protected pages & API.
- **Pelanggan** — CRUD, two ordered cascading discount sets (LM/BR) with add/edit/delete/reorder,
  bonus threshold, soft-delete.
- **Produk** — CRUD, LM/BR type, harga base & modal, soft-delete.
- **Bon/Transaksi** — multi-line, auto discount per customer×type, ongkir, live totals,
  per-line snapshots (history-safe), view/edit/soft-delete, unique Nomor Bon.
- **Bonus** — eligibility tracking, bonus bons (free items), grant cap enforcement, bonus log.
- **Pelunasan** — settle a single bon or a whole month (modal asks Tanggal Pelunasan).
- **Customer detail** — monthly activity grouping with totals (Piutang, sudah dibayar, Omzet,
  Laba HL, Omzet LM/BR, combined).
- **Rekap/Laporan** — overall, per-customer, per product type (LM/BR), with month/year filters.
- **PDF export** — Piutang list, transaction list, recaps (IDR formatting, filters, generated
  date, totals; no PPN; no Harga Modal in customer-facing docs).

## Data integrity

- Unique index on `nomorBon`; indexes on `customerId`, `tanggal`, `status`, `isBonus`, `deletedAt`.
- Settlement and bonus-grant operations run in DB transactions.
- Transaction line **snapshots** (type, base/modal price, discount steps, discounted price,
  line omzet, line profit) preserve historical bon values even if master data later changes.
- Master data uses **soft-delete** (never hard-deleted when history exists).
- LM/BR and Piutang/Lunas are constrained values validated with Zod at the application layer.

## Assumptions / deferred items

- **Enums as strings:** LM/BR and Piutang/Lunas are stored as strings constrained via Zod at the
  application layer (kept portable; could become native Postgres enums if preferred).
- **Bonus bon status:** stored as `LUNAS` with 0 amount owed so it never appears as outstanding
  Piutang; it is fully excluded from all financial totals and shown only in the bonus log/markers.
- **Editing a bon** intentionally recomputes snapshots from current customer/product master data
  (the documented "edit recalculates" behavior); unedited bons keep their original snapshots.
- Single-user only by design; there is no user-management UI.
