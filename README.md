# GuitaGPT — Privacy-First Personal & Household Financial Intelligence

🇪🇸 *Versión en español: [README.es.md](./README.es.md)*

[![Status](https://img.shields.io/badge/Milestone_1-v1_Code_Complete-245c43?style=for-the-badge)](#current-progress--roadmap)
[![.NET](https://img.shields.io/badge/.NET-10_ASP.NET_Core-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)](https://dotnet.microsoft.com/)
[![Astro](https://img.shields.io/badge/Astro-7_Frontend-BC52EE?style=for-the-badge&logo=astro&logoColor=white)](https://astro.build/)
[![React](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![MongoDB](https://img.shields.io/badge/MongoDB-Atlas_Vector_Search-47A248?style=for-the-badge&logo=mongodb&logoColor=white)](https://www.mongodb.com/)
[![Ollama](https://img.shields.io/badge/Ollama-Local_AI-000000?style=for-the-badge)](https://ollama.com/)
[![Docker](https://img.shields.io/badge/Docker-Ready-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com/)

> **A privacy-first, local-AI financial platform** built for individuals, couples, and cross-border households to organize multi-currency expenses (`MXN`, `ARS`, `USD`), preserve immutable `.csv`/`.pdf` receipt evidence, compute 100% deterministic financial insights, and ask questions in plain language using local **Ollama** and **MongoDB Vector Search**—without ever sending sensitive financial data to cloud AI providers.
>
> ℹ️ *This public repository serves as a high-level product overview and engineering case study. Full application source code, internal specifications, and private workflows are maintained in a private repository.*

---

## The Challenge

Managing real-world personal and family finances across borders exposes clear gaps in traditional budgeting apps and cloud AI assistants:

- **Cross-Border & Multi-Currency Friction:** Living and working in one country while sharing household costs and maintaining real estate in another (for example, daily `MXN` living expenses alongside an `ARS` property and `USD` reference tracking) quickly breaks single-currency spreadsheets and naive timezone handling.
- **Privacy Cannot Be an Afterthought:** Financial records, receipts, and household spending habits are deeply personal—uploading them to third-party cloud AI services or handing over live bank credentials is an unacceptable trade-off.
- **AI Should Explain, Never Guess the Math:** Letting a language model add up expenses, convert currencies, or silently edit records invites costly mistakes. Real financial clarity requires exact server-side math paired with human review.

---

## The Solution

**GuitaGPT** keeps exact financial calculations strictly separate from private local AI assistance, organized inside isolated, permission-controlled workspaces:

```mermaid
flowchart LR
    A["Manual Entry, CSV Previews\n& PDF Drafts (Human Review)"] --> B["Isolated Workspaces\nPersonal · Household · Property"]
    B --> C[".NET 10 Clean Architecture\nExact KPIs, USD Parity & Health"]
    C --> D[("MongoDB + $vectorSearch\nSpace-Scoped Context & Audit")]
    C --> V["Immutable Local Vault\n.csv / .pdf + SHA-256"]
    D --> E["Local Ollama AI\nRead-Only Q&A with Citations"]
    C --> F["Astro 7 + React 19 Web App\nDark Theme · Desktop & Mobile"]
    E --> F
```

---

## Key Capabilities & Highlights

- **Strict Workspace Isolation (`Personal`, `Household`, `Property`):** Keep personal spending completely private while collaborating on shared household budgets or independent properties across countries—each with its own validated IANA time zone (e.g., `America/Mexico_City`, `America/Argentina/Buenos_Aires`), logical archiving, and per-space `Owner` / `Member` roles with immediate access revocation.
- **Multi-Currency Integrity (`MXN`, `ARS`, `USD`):** Every expense preserves its original currency, exact decimal amount, and true calendar date (`DateOnly`) without UTC drift. Optional `USD` reference parity uses a decoupled HTTP quote provider (with configurable defaults such as `ARS` MEP and `MXN` Spot, plus persisted manual fallback) that never transmits personal data and always surfaces rate, reference, source, and UTC timestamp.
- **Human-in-the-Loop Receipts & Assisted Imports:** Supports manual entry, RFC-4180 `CSV` column-mapping previews, and deterministic `PDF` draft extraction—keeping every extracted candidate in `PendingReview` until explicit human editing and atomic confirmation. Original `.csv`/`.pdf` files are archived immutably per workspace with SHA-256 integrity digests, soft-delete protection, and administrator-only coordinated physical purge.
- **100% Deterministic Numbers, Read-Only Local AI:** Monthly totals by original currency, month-over-month deltas, category breakdowns, top expenses, receipt coverage, per-member summaries (preserving deactivated user attribution), and `USD` parity are computed deterministically on the server—never by AI. Local **Ollama** only explains verified metrics and space-prefiltered records (`$vectorSearch` with safe lexical fallback) with explicit source citations and read-only disclaimers.
- **Privacy-Preserving Audit & Honest Availability:** AI conversations remain strictly private to their author—even system administrators only see non-content audit metadata (`userId`, `spaceId`, `model`, `status`, `errorCode`, `createdAtUtc`). Disaggregated health checks report real live status for `api`, `mongodb`, `vectorSearch`, `ollama`, and `exchangeRates` without faking unavailable dependencies.
- **Responsive, Accessible Dark-Theme UX:** Obsidian dark UI with restrained fluor-lime primary actions and punctual cyan AI/data indicators, responsive mobile stacked cards for expense tables, inline field validation, keyboard skip-links, reduced-motion support, and full Postman Mock Server scenarios for offline UX prototyping.

---

## Architecture & Engineering Discipline

- **Backend:** .NET 10 (ASP.NET Core Minimal APIs), C#, Clean Architecture (`Domain`, `Application`, `Infrastructure`, `Api`, `Tests`), lightweight CQRS (`*Queries` / `*Commands`), explicit mapping, and strongly typed `*Settings` validated on startup (`IOptions<T>` + `ValidateOnStart()`).
- **Frontend:** Astro 7, React 19, TypeScript, pnpm, modular feature-scoped components and hooks, centralized typed settings, and React error boundaries.
- **Data & Evidence:** Official `MongoDB.Driver` with explicit BSON document mappers, startup operational indexes, Atlas Local `$vectorSearch` pre-filtered by `spaceId`, decoupled in-memory mode for offline development/testing, local immutable SHA-256 evidence vault, and a documented joint MongoDB + evidence backup/restore & SHA-256 verification runbook.
- **Local AI:** Exclusive local Ollama integration (`BaseUrl`, chat/embedding models, and timeouts isolated in `OllamaSettings`), never transmitting workspace data to external AI clouds.
- **Quality Gates & Delivery:** Zero-warning builds (`TreatWarningsAsErrors`, .NET analyzers, `dotnet format --verify-no-changes`), ESLint (`--max-warnings=0`), `knip` dead-code detection, Astro static builds, **121 passing decoupled automated tests** plus separated live integration suites (`RequiresMongoDb`, `RequiresOllama`), and **GitFlow** delivery.

---

## Current Progress & Roadmap

GuitaGPT is built in verifiable increments under **GitFlow**:

- **Milestone 0 — Product Scope & Technical Foundation *(Completed)*:** Cross-border business rules, strict workspace privacy boundaries, coding standards, static analysis gates, and initial web + API architecture.
- **Milestone 1 — First Functional Version (`v1`) *(Code & Decoupled Tests Complete — Pending Live Host Verification)*:**
  - **Iteration 1 — People, Workspaces & Permissions *(Completed)*:** Local PBKDF2-SHA256 authentication with revocable HTTP-only sessions, admin user lifecycle management preserving historical attribution, `Personal`/`Home`/`Property` workspaces with IANA time zones, archiving, and instant membership revocation.
  - **Iteration 2 — Multi-Currency Expense Ledger & Receipt Vault *(Completed)*:** Audited CRUD and soft-delete for `MXN`/`ARS`/`USD` expenses, non-blocking duplicate warnings, immutable `.csv`/`.pdf` storage with SHA-256 digests, and admin-only coordinated physical purge.
  - **Iteration 3 — Assisted Document Import *(Completed)*:** `CSV` header inspection, explicit column mapping and deterministic previews, `PDF` draft extraction in `PendingReview`, and atomic human confirmation preserving mandatory evidence provenance.
  - **Iteration 4 & MongoDB v1 Persistence *(Completed in code & decoupled tests)*:** Full MongoDB v1 persistence (`MongoDB.Driver` + explicit BSON mappers + indexes + `$vectorSearch` with lexical fallback), configurable HTTP exchange rates + manual fallback, deterministic monthly KPIs, local Ollama Q&A with citations, private per-author history, metadata-only admin audit, disaggregated `/api/v1/health/detailed`, and joint backup/restore runbook.
  - **UX/UI Refinement & Contract Prototyping *(Completed)*:** Dark-theme responsive UI, mobile expense cards, inline validation, accessibility hardening, and a 53-request / 180-example Postman Mock Server suite covering empty, degraded, member, and admin UX flows.
  - **Remaining Exit Check Before Tagging `v1.0.0`:** Run live `RequiresMongoDb` (MongoDB Atlas Local + `$vectorSearch`) and `RequiresOllama` suites on an equipped host, verify live external quote endpoints, and execute a joint MongoDB + evidence test restore with SHA-256 integrity validation.
- **Milestone 2 — Hardening & Evolution *(Planned — Post-v1)*:**
  - Payroll slips (`PendingReview` with human confirmation), income tracking, account transfers, recurring expenses, reimbursements, historical multi-rate `ARS` support, full financial account reconciliation, and scheduled automated backups.

---

## Author & Links

- **Author:** Nicolás Snider — *.NET Developer & Software Engineer*
- **Portfolio:** [nicolassnider.github.io](https://nicolassnider.github.io)
- **LinkedIn:** [linkedin.com/in/nicolassnider](https://www.linkedin.com/in/nicolassnider/)
- **GitHub:** [github.com/nicolassnider](https://github.com/nicolassnider)
