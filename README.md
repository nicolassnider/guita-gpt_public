# GuitaGPT — Privacy-First Personal & Household Financial Intelligence

🇪🇸 *Versión en español: [README.es.md](./README.es.md)*

[![.NET](https://img.shields.io/badge/.NET-10_ASP.NET_Core-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)](https://dotnet.microsoft.com/)
[![Astro](https://img.shields.io/badge/Astro-7_Frontend-BC52EE?style=for-the-badge&logo=astro&logoColor=white)](https://astro.build/)
[![React](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![MongoDB](https://img.shields.io/badge/MongoDB-Vector_Search-47A248?style=for-the-badge&logo=mongodb&logoColor=white)](https://www.mongodb.com/)
[![Ollama](https://img.shields.io/badge/Ollama-Local_AI-000000?style=for-the-badge)](https://ollama.com/)
[![Docker](https://img.shields.io/badge/Docker-Containerized-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com/)

> **A privacy-first, local-AI financial platform** built for individuals, couples, and cross-border households to organize multi-currency expenses (`MXN`, `ARS`, `USD`), preserve immutable receipt evidence, compute 100% deterministic backend analytics, and query their finances in natural language using local **Ollama** and **MongoDB Vector Search**.
>
> ℹ️ *This public repository serves as a high-level product overview and portfolio case study. Full application source code, internal domain specifications, and private workflows are maintained in a private repository.*

---

## 🎯 The Challenge

Managing real-world personal and family finances across borders exposes clear gaps in traditional budgeting tools and cloud AI assistants:

- **Cross-Border & Multi-Currency Friction:** Living and working in one country while maintaining shared household expenses and real estate in another (for example, `MXN` daily expenses alongside an `ARS` property and `USD` reference tracking) quickly breaks single-currency spreadsheets and naive UTC date handling.
- **Zero-Trust Privacy Requirements:** Financial records, receipts, and household spending habits are deeply sensitive—sending them to third-party cloud LLMs or handing over live bank credentials is an unacceptable privacy trade-off.
- **Unreliable AI Math:** Letting an LLM sum transactions, convert currencies, or auto-edit financial records invites silent hallucinations. Financial analysis requires exact deterministic computation paired with human oversight.

---

## 💡 The Solution

**GuitaGPT** separates strict deterministic accounting from private local AI reasoning inside isolated, permission-scoped workspaces:

```mermaid
flowchart LR
    A["Manual Entry, CSV Previews\n& PDF Receipts (SHA-256 Vault)"] --> B["Isolated Workspaces\nPersonal · Household · Property"]
    B --> C[".NET 10 Clean Architecture\nDeterministic Totals & USD Parity"]
    C --> D[("MongoDB + Vector Search\nSpace-Scoped Context & Audit")]
    D --> E["Local Ollama LLM\nRead-Only Q&A with Citations"]
    C --> F["Astro 7 + React 19 UI\nAnalytics, Evidence & Private AI History"]
    E --> F
```

---

## ✨ Key Capabilities & Highlights

- **Strict Workspace Isolation (`Personal`, `Household`, `Property`):** Keep personal expenses completely private while collaborating on shared household budgets or independent properties across countries—each with its own configurable time zone (e.g., `America/Mexico_City`, `America/Argentina/Buenos_Aires`) and per-space `Owner` / `Member` roles.
- **Multi-Currency Integrity (`MXN`, `ARS`, `USD`):** Every expense preserves its original currency, exact decimal amount, and calendar date (`DateOnly`) without UTC drift. Optional `USD` parity runs via a decoupled exchange-rate adapter (supporting a configurable default `ARS` reference such as MEP plus manual fallback) that never transmits personal data and always displays the applied rate, source, and timestamp.
- **100% Deterministic Analytics, Read-Only Local AI:** All totals, period comparisons, category breakdowns, receipt-coverage ratios, and currency conversions are computed deterministically in the `.NET 10` backend—never by the language model. Local **Ollama** only receives verified backend metrics and space-filtered records to explain, summarize, and answer natural-language questions with explicit source citations.
- **Human-in-the-Loop Evidence & Ingestion:** Supports manual entry, deterministic `CSV` imports with column-mapping previews, and `PDF` receipts archived immutably per workspace with SHA-256 hashes. No AI-extracted draft is ever finalized without explicit human review, and soft-delete keeps original files intact until an explicit `Admin` purge.
- **Privacy-Preserving Audit & Graceful Degradation:** AI query content remains strictly private to its author—even system `Admin` accounts only view audit metadata (user, space, timestamp, model, status). Granular health checks (`api`, `mongodb`, `vectorSearch`, `ollama`, `exchangeRates`) surface real dependency states without faking results, keeping deterministic features operational even when Ollama or FX APIs are offline.

---

## 🛠️ Tech Stack

- **Backend:** .NET 10 (ASP.NET Core), C#, Clean Architecture, Strongly-Typed Settings Pattern (`IOptions<T>`)
- **Frontend:** Astro 7, React 19, TypeScript, pnpm
- **Database & Storage:** MongoDB (Document Store + Vector Search), Local Immutable Evidence Storage (SHA-256)
- **Local AI Engine:** Ollama (100% Local, Private Natural-Language Q&A)
- **Engineering Practices:** SOLID, Ports & Adapters, Automated Decoupled Testing, GitFlow

---

## 🗺️ Architectural Maturity & Roadmap

GuitaGPT is engineered iteratively under strict **Clean Architecture** and **GitFlow** discipline:

- **Milestone 0 — Architectural Foundation & Business Rules *(Completed)*:** Finalized domain rules, multi-space security boundaries, `.NET 10` API foundation (`/api/v1/health`), navigable Astro 7 + React 19 interface, and decoupled testability without requiring local Docker/Ollama during core development.
- **v1.0 Iterative Delivery Plan:**
  1. **Identity, Workspaces & Permissions:** Local authentication, system/space RBAC, and strict cross-space isolation.
  2. **Multi-Currency Ledger & Immutable Evidence:** Audited expense CRUD, non-blocking duplicate warnings, and SHA-256 local file preservation.
  3. **Assisted Document Ingestion:** Deterministic `CSV` preview/mapping and human-reviewed `PDF` draft extraction.
  4. **FX Parity, Deterministic KPIs & Local RAG:** Decoupled `USD` parity, backend period analytics, space-scoped MongoDB Vector Search, and private Ollama Q&A with citations.

---

## 👤 Author & Links

- **Author:** Nicolás Snider — *.NET Developer & Software Engineer*
- **Portfolio:** [nicolassnider.github.io](https://nicolassnider.github.io)
- **LinkedIn:** [linkedin.com/in/nicolassnider](https://www.linkedin.com/in/nicolassnider/)
- **GitHub:** [github.com/nicolassnider](https://github.com/nicolassnider)
