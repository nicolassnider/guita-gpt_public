# GuitaGPT — Privacy-First Personal & Household Financial Intelligence

🇪🇸 *Versión en español: [README.es.md](./README.es.md)*

[![Release](https://img.shields.io/badge/Release-v0.1.0-245c43?style=for-the-badge)](#%EF%B8%8F-current-progress--roadmap)
[![.NET](https://img.shields.io/badge/.NET-10_ASP.NET_Core-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)](https://dotnet.microsoft.com/)
[![Astro](https://img.shields.io/badge/Astro-7_Frontend-BC52EE?style=for-the-badge&logo=astro&logoColor=white)](https://astro.build/)
[![React](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![MongoDB](https://img.shields.io/badge/MongoDB-Vector_Search-47A248?style=for-the-badge&logo=mongodb&logoColor=white)](https://www.mongodb.com/)
[![Ollama](https://img.shields.io/badge/Ollama-Local_AI-000000?style=for-the-badge)](https://ollama.com/)
[![Docker](https://img.shields.io/badge/Docker-Containerized-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com/)

> **A privacy-first, local-AI financial platform** built for individuals, couples, and cross-border households to organize multi-currency expenses (`MXN`, `ARS`, `USD`), preserve immutable receipt evidence, compute 100% deterministic financial insights, and ask questions in plain language using local **Ollama** and **MongoDB Vector Search**—without ever sending sensitive financial data to the cloud.
>
> ℹ️ *This public repository serves as a high-level product overview and portfolio case study. Full application source code, internal specifications, and private workflows are maintained in a private repository.*

---

## 🎯 The Challenge

Managing real-world personal and family finances across borders exposes clear gaps in traditional budgeting apps and cloud AI assistants:

- **Cross-Border & Multi-Currency Friction:** Living and working in one country while sharing household costs and maintaining real estate in another (for example, daily `MXN` living expenses alongside an `ARS` property and `USD` reference tracking) quickly breaks single-currency spreadsheets and naive timezone handling.
- **Privacy Cannot Be an Afterthought:** Financial records, receipts, and household spending habits are deeply personal—uploading them to third-party cloud AI services or handing over live bank credentials is an unacceptable trade-off.
- **AI Should Explain, Never Guess the Math:** Letting a language model add up expenses, convert currencies, or silently edit records invites costly mistakes. Real financial clarity requires exact server-side math paired with human review.

---

## 💡 The Solution

**GuitaGPT** keeps exact financial calculations strictly separate from private local AI assistance, organized inside isolated, permission-controlled workspaces:

```mermaid
flowchart LR
    A["Manual Entry, CSV Previews\n& PDF Receipts (Immutable Vault)"] --> B["Isolated Workspaces\nPersonal · Household · Property"]
    B --> C[".NET 10 Core Platform\nExact Totals & USD Parity"]
    C --> D[("MongoDB + Vector Search\nSpace-Scoped Context & Audit")]
    D --> E["Local Ollama AI\nRead-Only Q&A with Citations"]
    C --> F["Astro 7 + React 19 Web App\nWorkspaces, Expenses & Insights"]
    E --> F
```

---

## ✨ Key Capabilities & Highlights

- **Strict Workspace Isolation (`Personal`, `Household`, `Property`):** Keep personal spending completely private while collaborating on shared household budgets or independent properties across countries—each with its own time zone (e.g., Mexico City or Buenos Aires), archiving controls, and per-space `Owner` / `Member` roles that revoke access immediately.
- **Multi-Currency Integrity (`MXN`, `ARS`, `USD`):** Every expense keeps its original currency, exact decimal amount, and true calendar date without timezone drift. Optional `USD` reference parity uses an isolated exchange-rate source (with a configurable default `ARS` reference such as MEP plus manual fallback) that never shares personal data and always shows the applied rate, source, and date.
- **100% Deterministic Numbers, Read-Only Local AI:** Totals, month-over-month comparisons, category breakdowns, receipt coverage, and currency conversions are always calculated deterministically by the application—never by AI. Local **Ollama** only reads verified metrics and records from the active workspace to explain trends and answer questions with clear source citations.
- **Human-in-the-Loop Receipts & Imports:** Supports manual entry, structured `CSV` import previews, and original `PDF` receipts archived immutably per workspace with integrity verification. No AI-suggested entry is ever saved as a final expense without explicit human approval, and soft deletion keeps original files safe until an intentional admin purge.
- **Privacy-Preserving Audit & Honest Availability:** AI conversations stay strictly private to the person who asked—even administrators only see audit metadata (who, which space, when, which model, and status). Granular health visibility reports real dependency states honestly without faking results, keeping core features usable even when AI or exchange-rate services are offline.

---

## 🛠️ Technology at a Glance

- **Backend:** .NET 10 (ASP.NET Core), C#, Clean Architecture, standardized API contracts & validation
- **Frontend:** Astro 7, React 19, TypeScript, pnpm
- **Data & Evidence:** MongoDB (Document Store + Vector Search), local immutable receipt vault
- **Local AI:** Ollama (100% local, private natural-language Q&A)
- **Delivery Discipline:** Decoupled automated testing, interactive API prototyping, GitFlow releases

---

## 🗺️ Current Progress & Roadmap

GuitaGPT is delivered incrementally in verifiable milestones under **GitFlow**:

- **Milestone 0 — Product Scope & Foundation *(Completed)*:** Approved cross-border product rules, multi-workspace privacy boundaries, automated quality gates, and initial web + API foundation.
- **Release `v0.1.0` — Iteration 1: People, Workspaces & Permissions *(Completed — in-memory core)*:**
  - Individual local authentication with revocable sessions and admin user lifecycle management that preserves historical attribution.
  - Full `Personal`, `Household`, and `Property` workspace management with configurable time zones, logical archiving, strict cross-space isolation, and instant membership revocation.
  - Hardened, predictable API error & validation contract backed by comprehensive automated testing (requiring no Docker or cloud services).
  - Interactive web experience for signing in, switching active workspaces, managing members/users, and previewing upcoming Expenses and Analytics screens through contract prototypes.
- **Upcoming `v1.0` Iterations:**
  - **Iteration 2 — Multi-Currency Expense Ledger & Receipt Vault *(Next)*:** Audited expense tracking, non-blocking duplicate alerts, and immutable `.csv`/`.pdf` receipt storage.
  - **Iteration 3 — Assisted Document Import:** Deterministic `CSV` column-mapping previews and human-reviewed `PDF` draft extraction.
  - **Iteration 4 — Exchange Rates, Deterministic Insights & Local AI:** `USD` reference parity, monthly server-side KPIs, MongoDB persistence & vector search, and private Ollama Q&A with citations.

---

## 👤 Author & Links

- **Author:** Nicolás Snider — *.NET Developer & Software Engineer*
- **Portfolio:** [nicolassnider.github.io](https://nicolassnider.github.io)
- **LinkedIn:** [linkedin.com/in/nicolassnider](https://www.linkedin.com/in/nicolassnider/)
- **GitHub:** [github.com/nicolassnider](https://github.com/nicolassnider)
