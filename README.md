# GuitaGPT — Privacy-First Personal & Household Financial Intelligence

🇪🇸 *Versión en español: [README.es.md](./README.es.md)*

[![Status](https://img.shields.io/badge/Milestone_2-Iterations_1--10_Code_Complete-245c43?style=for-the-badge)](#current-progress--roadmap)
[![.NET](https://img.shields.io/badge/.NET-10_ASP.NET_Core-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)](https://dotnet.microsoft.com/)
[![Astro](https://img.shields.io/badge/Astro-7_Frontend-BC52EE?style=for-the-badge&logo=astro&logoColor=white)](https://astro.build/)
[![React](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![MongoDB](https://img.shields.io/badge/MongoDB-Atlas_Vector_Search-47A248?style=for-the-badge&logo=mongodb&logoColor=white)](https://www.mongodb.com/)
[![Ollama](https://img.shields.io/badge/Ollama-Local_AI-000000?style=for-the-badge)](https://ollama.com/)
[![Docker](https://img.shields.io/badge/Docker-Ready-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com/)

> **A privacy-first, local-AI financial platform** built for individuals, couples, and cross-border households to organize multi-currency expenses, incomes, accounts, recurring drafts, and linked refunds (`MXN`, `ARS`, `USD`), preserve immutable `.csv`/`.pdf`/`.jpg`/`.png` evidence and payroll-slip vaults, generate traceable JSON summaries for professional consultation with historical closing-rate conversions, and ask questions in plain language using local **Ollama** and **MongoDB Vector Search**—without ever sending sensitive financial data to cloud AI providers.
>
> ℹ️ *This public repository serves as a high-level product overview and engineering case study. Full application source code, internal specifications, and private workflows are maintained in a private repository.*

---

## The Challenge

Managing real-world personal and family finances across borders exposes clear gaps in traditional budgeting apps and cloud AI assistants:

- **Cross-Border & Multi-Currency Friction:** Living and working in one country while sharing household costs and maintaining real estate in another (for example, daily `MXN` living expenses alongside an `ARS` property and `USD` reference tracking) quickly breaks single-currency spreadsheets, naive timezone handling, and "latest rate" conversions that silently rewrite history.
- **Privacy Cannot Be an Afterthought:** Financial records, receipts, payroll slips, and household spending habits are deeply personal—uploading them to third-party cloud AI services or handing over live bank credentials is an unacceptable trade-off.
- **AI Should Explain, Never Guess the Math:** Letting a language model add up expenses, convert currencies, or silently confirm drafts invites costly mistakes. Real financial clarity requires exact server-side math paired with mandatory human review.

---

## The Solution

**GuitaGPT** keeps exact financial calculations strictly separate from private local AI assistance, organized inside isolated, permission-controlled workspaces:

```mermaid
flowchart LR
    A["Manual Entry, CSV/PDF Imports,\nPayroll Slips & Recurring Drafts"] --> B["Isolated Workspaces\nPersonal · Household · Property"]
    B --> C[".NET 10 Clean Architecture\nExact KPIs, Historical FX & Reports"]
    C --> D[("MongoDB + $vectorSearch\nSpace-Scoped Context & Audit")]
    C --> V["Immutable Local Vault\nEvidence & Payroll Slips + SHA-256"]
    D --> E["Local Ollama AI\nRead-Only Q&A with Citations"]
    C --> F["Astro 7 + React 19 Web App\nDark Theme · Desktop & Mobile"]
    E --> F
    D --> G["Automated Backup & Restore-Check\n7D / 4W / 3M + SHA-256 Verification"]
    V --> G
```

---

## Key Capabilities & Highlights

- **Strict Workspace Isolation (`Personal`, `Household`, `Property`):** Keep personal finances completely private while collaborating on shared household budgets or independent properties across countries—each with its own validated IANA time zone (e.g., `America/Mexico_City`, `America/Argentina/Buenos_Aires`), logical archiving, and per-space `Owner` / `Member` roles with immediate access revocation.
- **Multi-Currency Ledger, Incomes, Accounts, Recurring Drafts & Refunds (`MXN`, `ARS`, `USD`):**
  - Every record preserves its original currency, exact decimal amount (`Decimal128` in MongoDB), and true calendar date (`DateOnly`) without UTC drift.
  - **Incomes & Payroll Slips:** Tracks gross income and separate deductions/withholdings with deterministic net calculation (no double counting), paired with an immutable `.pdf`/`.jpg`/`.png` payroll vault and human-reviewed `PendingReview` drafts.
  - **Financial Accounts & Same-Currency Transfers:** Space-scoped account catalog (`Bank`, `DebitCard`, `CreditCard`, `DigitalWallet`, `Cash`, `Other`) without synthetic balances, internal transfers strictly within the same space and currency (never counted as income or expense), and optional account linking on expenses and incomes.
  - **Recurring Expenses & Linked Refunds:** `Weekly`/`Biweekly`/`Monthly`/`Yearly` templates with deterministic month-end clamping and idempotent manual generation of `PendingReview` drafts (never auto-confirmed); partial and multiple refunds linked strictly to confirmed same-space expenses capped at the original gross amount, never counted as income, and reported separately as **Gross**, **Refunded**, and **Net Expense**.
- **Historical Closing Exchange Rates & Explicit Conversions:** Stores closing-rate history separating each quote's closing `EffectiveDate` from its UTC fetch/recording timestamp (`FetchedAtUtc`), indexed by `(currency, normalizedReference, effectiveDate DESC, asOfUtc DESC)`. Applies the latest closing rate with `EffectiveDate <= movementEffectiveDate` (`Expense.Date`, `Income.ReceivedDate`, `Refund.Date`—never entry or edit date), rolls back deterministically on weekends/holidays without silently switching market references (e.g., `MEP` vs `Oficial` vs `CCL`), and preserves original currency amounts with explicit explanations whenever no prior close exists.
- **Traceable Professional Consultation Reports & Explicit Multi-Space Consolidation:** Generates 100% deterministic JSON reports (`POST /api/v1/reports/professional-summary`) with explicit space selection, per-space authorization (`403` with zero partial leak), optional `consolidated` cross-space aggregation (requiring ≥2 distinct spaces and preserving original currencies separately), optional historical `USD` conversion with full per-movement closing-rate metadata, nullable coverage ratios (`null` when denominator is `0` to avoid ambiguity with `0%`), self-documenting `inclusionRules`, `PendingReview` isolation, SHA-256 document catalogs, an exact JSON inspector/downloader, and a mandatory non-advice disclaimer.
- **100% Deterministic Numbers, Read-Only Local AI & Private Audit:** Monthly KPIs are always computed deterministically on the server. Local **Ollama** only explains verified metrics and space-prefiltered records (`$vectorSearch` with safe lexical fallback) with citations. AI conversations remain strictly private to their author—even system administrators only see non-content audit metadata.
- **Native Observability & Repeatable Backup Automation:** Native .NET structured logging (`X-Trace-Id` correlation, optional rolling NDJSON file, metadata-only privacy) and versioned PowerShell operational scripts (`backup.ps1` with `7D / 4W / 3M` retention and `restore-check.ps1` restoring to an isolated temporary database to validate collection counts and SHA-256 file integrity).

---

## Architecture & Engineering Discipline

- **Backend:** .NET 10 (ASP.NET Core Minimal APIs), C#, Clean Architecture (`Domain`, `Application`, `Infrastructure`, `Api`, `Tests`), lightweight CQRS (`*Queries` / `*Commands`), explicit mapping, strongly typed `*Settings` validated on startup (`IOptions<T>` + `ValidateOnStart()`), and native structured logging (`StructuredLoggingSettings`).
- **Frontend:** Astro 7, React 19, TypeScript, pnpm, obsidian dark UI with fluor-lime primary accents and cyan data/AI indicators, modular feature-scoped components and hooks, responsive mobile cards, inline validation, accessibility hardening, and React error boundaries.
- **Data & Evidence:** Official `MongoDB.Driver` with explicit BSON document mappers, startup operational indexes, Atlas Local `$vectorSearch` pre-filtered by `spaceId`, decoupled in-memory mode for offline development/testing, local immutable SHA-256 file vault, and versioned joint backup + repeatable restore-check scripts (`scripts/backup/`).
- **Local AI:** Exclusive local Ollama integration (`BaseUrl`, chat/embedding models, and timeouts isolated in `OllamaSettings`), never transmitting workspace data to external AI clouds.
- **Quality Gates & Delivery:** Zero-warning builds (`TreatWarningsAsErrors`, .NET analyzers, Roslyn style conventions enforced in `backend/.editorconfig` and `.githooks/pre-commit`, `dotnet format --verify-no-changes`), ESLint (`--max-warnings=0`), `knip` dead-code detection, Astro static builds, **144 passing decoupled automated tests** plus separated live integration suites (`RequiresMongoDb`, `RequiresOllama`), a **13-folder / 68-request / 243-example** Postman Mock Server suite, and **GitFlow** delivery.

---

## Current Progress & Roadmap

GuitaGPT is built in verifiable increments under **GitFlow**:

- **Milestone 0 — Product Scope & Technical Foundation *(Completed)*:** Cross-border business rules, strict workspace privacy boundaries, coding standards, static analysis gates, and initial web + API architecture.
- **Milestone 1 — First Functional Version (`v1`, Iterations 1–4) *(Code & Decoupled Tests Complete — Pending Live Host Verification)*:**
  - **Iteration 1 — People, Workspaces & Permissions:** Local PBKDF2-SHA256 auth with revocable HTTP-only sessions, admin user lifecycle preserving attribution, `Personal`/`Home`/`Property` workspaces with IANA time zones, archiving, and instant membership revocation.
  - **Iteration 2 — Multi-Currency Expense Ledger & Receipt Vault:** Audited CRUD/soft-delete for `MXN`/`ARS`/`USD` expenses, non-blocking duplicate warnings, immutable `.csv`/`.pdf` storage with SHA-256 digests, and admin-only coordinated physical purge.
  - **Iteration 3 — Assisted Document Import:** `CSV` header inspection, explicit column mapping and deterministic previews, `PDF` draft extraction in `PendingReview`, and atomic human confirmation preserving evidence provenance.
  - **Iteration 4 & MongoDB v1 Persistence:** Full `MongoDB.Driver` persistence with BSON mappers, indexes, `$vectorSearch` + lexical fallback, configurable HTTP exchange rates + manual fallback, deterministic monthly KPIs, local Ollama Q&A with citations, private history, metadata-only admin audit, `/api/v1/health/detailed`, and joint backup/restore runbook.
- **Milestone 2 — Evolution for Professional Consultation & Operations (Iterations 5–10) *(Code, Scripts & Decoupled Tests Complete)*:**
  - **Iteration 5 — Incomes & Payroll Slips:** Multi-currency incomes (gross + separate deductions → deterministic net), immutable `.pdf`/`.jpg`/`.png` payroll vault with SHA-256, and human-reviewed `PendingReview` drafts.
  - **Iteration 6 & Observability — Professional Consultation Summary & Native Structured Logging:** Deterministic JSON report by period and explicitly authorized spaces, `PendingReview` isolation (`AllActiveInSelectedSpaces`), exact JSON inspector/download, and native .NET structured logging with `X-Trace-Id`.
  - **Iteration 7 — Financial Accounts & Same-Currency Transfers:** Space-scoped account catalog (immutable currency, no synthetic balances), same-space/same-currency internal transfers without double counting, and optional account linking.
  - **Iteration 8 — Recurring Expenses & Linked Refunds:** Recurring templates (`Weekly`/`Biweekly`/`Monthly`/`Yearly`), idempotent monthly `PendingReview` draft generation, partial/multiple refunds capped at gross expense, and explicit **Gross / Refunded / Net** breakdown.
  - **Iteration 9 — Historical Closing Exchange Rates & Explicit Conversions:** Closing-rate history (`EffectiveDate` vs `FetchedAtUtc`) with indexed MongoDB queries, deterministic `EffectiveDate <= movementEffectiveDate` lookup (weekend/holiday rollback, explicit references, tie-breaking, `AwayFromZero` rounding), and opt-in traceable report conversions.
  - **Iteration 10 — Explicit Multi-Space Consolidation & Automated Backups:** Opt-in `consolidated` multi-space summaries (≥2 distinct spaces, strict `403` zero-leak authorization, nullable coverage ratios, self-documenting `inclusionRules`) plus versioned PowerShell operational scripts (`backup.ps1` with `7D / 4W / 3M` retention and `restore-check.ps1` with repeatable temporary-DB SHA-256 verification).
- **Remaining Exit Check Before Tagging `v1.0.0`:** Run live `RequiresMongoDb` (MongoDB Atlas Local + `$vectorSearch`) and `RequiresOllama` suites on an equipped host, verify live external quote endpoints, and run `backup.ps1` + `restore-check.ps1` end-to-end against a real MongoDB instance.

---

## Author & Links

- **Author:** Nicolás Snider — *.NET Developer & Software Engineer*
- **Portfolio:** [nicolassnider.github.io](https://nicolassnider.github.io)
- **LinkedIn:** [linkedin.com/in/nicolassnider](https://www.linkedin.com/in/nicolassnider/)
- **GitHub:** [github.com/nicolassnider](https://github.com/nicolassnider)
