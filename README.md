<div align="center">
<img alt="Ahmed Elsayed, .NET and Laravel backend developer" src=".github/assets/v50-hero-laravel-dark.png" width="100%">
</div>

<p align="center">
  <a href="#work">Selected Work</a> ·
  <a href="#verify">Verify</a> ·
  <a href="#stack">Stack</a> ·
  <a href="#decide">How I Decide</a> ·
  <a href="#background">Background</a> ·
  <a href="#contact">Contact</a>
</p>

Backend developer working in **.NET** and **Laravel**, based in Cairo (B.I.S. @ Capital University, GPA 3.66 · DEPI .NET Scholarship Graduate). I like the point where two sound designs disagree and someone has to pick one, write down the cost, and live with it.

> *"I build backends that hold. I consume frontends that work."*

<p align="center"><img alt="Phases: idea, structure, build, cost" src=".github/assets/v50-phase-dark.png" width="90%"></p>

<p align="center"><img alt="divider" src=".github/assets/v50-divider-dark.png"></p>

<a id="work"></a>
## Selected Work

Flagship systems built around clean boundaries, verifiable tests, and explicit engineering tradeoffs. Full archive of 25 projects & tools → **[PROJECTS.md](./PROJECTS.md)**.

### [TeamUp](https://github.com/AhmedTyson/TeamUp) — Student Collaboration & Gamification Platform
**Links:** [Live App](https://teamup-ieee.vercel.app) · [Repository](https://github.com/AhmedTyson/TeamUp) · [CI Runs](https://github.com/AhmedTyson/TeamUp/actions)  
**Stack:** `.NET 11` · `C# 15` · `EF Core 11` · `SQL Server` · `React 19` · `TypeScript` · `Docker`

Cross-faculty team formation, student organization recruitment, workshop scheduling, rotating 60-second HMAC-SHA256 QR/PIN attendance, and an immutable scoring ledger with levels and achievement badges.

- **Key decisions:** Enforced zero physical `ON DELETE CASCADE` / `SET NULL` (`DeleteBehavior.Restrict`) across all migrations verified via CI SQL scripts; replaced `SQL OFFSET` on high-churn feeds with opaque Base64 keyset cursors; materialized `Student.TotalPoints` atomically for O(1) leaderboards; pinned HS256 JWTs with rotating refresh tokens (RFC 6819 reuse revocation).
- **Proof:** **473/473 passing tests** (unit, integration, Vitest, Playwright E2E) · GitHub Actions CI + MonsterASP.NET WebDeploy CD + Vercel SPA.

---

### [Itinera](https://github.com/AhmedTyson/Team2-Conference-Project) — Luxury Travel Orchestration API `Project Lead`
**Links:** [Live Showcase](https://itinera-showcase.vercel.app/) · [Repository](https://github.com/AhmedTyson/Team2-Conference-Project) · [Showcase Repo](https://github.com/AhmedTyson/itinera-showcase) · [Wiki (17 docs)](https://github.com/AhmedTyson/Team2-Conference-Project/wiki/Home.md)  
**Stack:** `Laravel 12` · `PHP 8.2+` · `JWT` · `Redis` · `PayMob HMAC` · `Groq AI` · `OpenAPI`

Conference case study built by Team 2 (Fullstack) — end-to-end itinerary orchestration, multi-step bookings, automated payment verification, and executive telemetry exports.

- **Key decisions:** Designed **106 distinct `api/*` routes (213 OpenAPI operations)** across 44 migrations; enforced PayMob HMAC SHA-512 webhook verification and Redis caching; integrated Groq AI itinerary review; shipped a full Apidog contract audit so frontend consumers could develop against verified mocks without drift.
- **Proof:** **213/213 mock-ready endpoints** ([API portal audit](https://github.com/AhmedTyson/itinera-showcase/blob/main/docs/apidog-portal-audit.md)) · 17 architecture/operations wiki pages · deployed Vercel showcase.

---

### [LMS Backend](https://github.com/AhmedTyson/lms-laravel-backend) — Modular Learning Management API
**Links:** [Repository](https://github.com/AhmedTyson/lms-laravel-backend) · [Schema ERD](https://github.com/AhmedTyson/lms-laravel-backend/blob/main/docs/DATABASE.md) · [CI Workflow](https://github.com/AhmedTyson/lms-laravel-backend/blob/main/.github/workflows/ci.yml)  
**Stack:** `Laravel 13` · `PHP 8.4` · `nWidart Modules` · `Spatie Permission (Teams)` · `JWT` · `Pest 4` · `Larastan L5` · `Filament 5`

Versioned REST API for course authoring, enrollment, assignments, quizzes, and a hierarchical Access Management subsystem with delegated group permissions.

- **Key decisions:** Split the monolith into **9 explicit domain modules** with a 19-table relational schema; enabled Spatie Permission **Teams mode** for scoped permission delegation instead of flat global roles; zero-infra local dev (`SQLite` + `sync` queue) scaling cleanly to `MySQL` + `Redis` in staging/production.
- **Proof:** CI enforces **Pest 4**, **Laravel Pint**, **Larastan Level 5**, and clean `migrate:fresh` on every push; live Scramble OpenAPI docs (`/docs/api`) and Mermaid/DBML ERDs in-repo.

---

### [Tafsilk](https://github.com/AhmedTyson/Tafsilk) — Multi-Role Tailoring Marketplace
**Links:** [Live App](https://tafsilk.runasp.net) · [Repository](https://github.com/AhmedTyson/Tafsilk)  
**Stack:** `ASP.NET Core` · `.NET 9` · `C#` · `SQL Server` · `Stripe` · `Google OAuth`

DEPI capstone connecting customers with local tailors for custom measurement orders alongside a multi-vendor product marketplace.

- **Key decisions:** Implemented multi-tailor checkout splitting cart orders automatically per vendor, Stripe payment processing, Google OAuth, and strict role-based access control across Customer, Tailor, and Admin portals.

---

### [TeamsLeech Bot](https://github.com/AhmedTyson/TeamsLeech-Bot) — Zero-Bandwidth Lecture Mirror
**Links:** [Repository](https://github.com/AhmedTyson/TeamsLeech-Bot) · [CI Runs](https://github.com/AhmedTyson/TeamsLeech-Bot/actions)  
**Stack:** `Python 3.11` · `Pyrogram (MTProto)` · `HTTPX` · `Pydantic` · `Microsoft Graph API` · `GitHub Actions`

Async bot that discovers Microsoft Teams academic recordings via Graph API and streams them straight to Telegram via chunked MTProto transfers — zero local bandwidth or storage.

- **Key decisions:** Eliminated database hosting cost by persisting state as a JSON document in a pinned Telegram message and rotating OAuth2 refresh tokens automatically into GitHub Secrets via PyNaCl.
- **Proof:** Every PR gated by **Ruff**, **Mypy**, **pytest**, and automated semantic releases. *(Currently paused between semesters.)*

<p align="center"><img alt="divider" src=".github/assets/v50-divider-dark.png"></p>

<a id="verify"></a>
## Verify It Yourself

Every claim above maps to a public artifact you can audit in under a minute.

| Claim | Where to Check |
| :--- | :--- |
| **TeamUp** — `.NET 11` target, `473/473` tests, CI + Playwright E2E, live app | [Live App](https://teamup-ieee.vercel.app) · [CI Runs](https://github.com/AhmedTyson/TeamUp/actions) · [`Directory.Build.props`](https://github.com/AhmedTyson/TeamUp/blob/main/backend/Directory.Build.props) |
| **Itinera** — `106 api/*` routes / `213` ops, 44 migrations, 17 wiki docs | [Live Showcase](https://itinera-showcase.vercel.app/) · [API Audit](https://github.com/AhmedTyson/itinera-showcase/blob/main/docs/apidog-portal-audit.md) · [Wiki](https://github.com/AhmedTyson/Team2-Conference-Project/wiki/Home.md) |
| **LMS Backend** — Laravel 13 modular layout, 19-table ERD, Pest + Larastan CI | [Schema ERD](https://github.com/AhmedTyson/lms-laravel-backend/blob/main/docs/DATABASE.md) · [CI Workflow](https://github.com/AhmedTyson/lms-laravel-backend/blob/main/.github/workflows/ci.yml) · [Actions](https://github.com/AhmedTyson/lms-laravel-backend/actions) |
| **Tafsilk** — Multi-role e-commerce marketplace, live deployment | [tafsilk.runasp.net](https://tafsilk.runasp.net) · [Repo](https://github.com/AhmedTyson/Tafsilk) |
| **TeamsLeech Bot** — Ruff + Mypy + pytest gate on every PR | [CI Runs](https://github.com/AhmedTyson/TeamsLeech-Bot/actions) |
| **Certifications** — GitHub Foundations, Python & Flask, AI Essentials | [DataCamp](https://www.datacamp.com/completed/statement-of-accomplishment/track/f1d16eb46190782bc484d441ab62c26be5a3b7b4) · [Udemy](https://www.udemy.com/certificate/UC-853a36da-af1c-4bff-a5f6-4bc4b66a90e5/) · [ALX](https://intranet.alxswe.com/certificates/NFzyxYreET) |

<p align="center"><img alt="divider" src=".github/assets/v50-divider-dark.png"></p>

<a id="stack"></a>
## Technical Stack

| Domain | Technologies |
| :--- | :--- |
| **Backend Core *(Primary)*** | C# · .NET 11 / ASP.NET Core · Entity Framework Core · PHP 8.4 · Laravel 12/13 · REST APIs · OpenAPI / Scramble · JWT & OAuth2 |
| **Data & Caching** | SQL Server (T-SQL) · MySQL · SQLite · Redis · Schema Modeling & 3NF Normalization · Query & Keyset Pagination |
| **Testing & CI/CD** | xUnit · Pest 4 · Playwright E2E · Vitest · Larastan · Pint · Ruff · Mypy · GitHub Actions · Docker |
| **Frontend *(Working Capability)*** | React 19 · TypeScript · JavaScript · Vite · Tailwind CSS · HTML5/CSS3 · REST Integration *(functional UIs — backend is the primary focus)* |
| **Automation & Tooling** | Python 3.11 · Flask · HTTPX · Git · Visual Studio · JetBrains Rider · Postman · n8n · MonsterASP.NET / Vercel / Railway |

<details>
<summary><strong>AI-Augmented Engineering Workflow (SDD, TDD & MCP Tooling)</strong></summary>

<br>

Operating a structured CLI/agentic engineering workflow focused on specification discipline, deterministic verification, and token efficiency rather than "vibe coding":

| System | Practice |
| :--- | :--- |
| **Spec & Test First** | Mandatory `SPEC.md` architecture blueprints and failing-test-first TDD loops before implementation. |
| **Automated Quality Guards** | Custom review skills (`clean-code-guard`, `test-guard`, `docs-guard`) checking SOLID, DRY, and architectural boundaries. |
| **Framework MCP Servers** | Tailored Model Context Protocol servers (`mcp-dotnet`, `mcp-laravel`, `dotnet-ef`, `artisan`) + **Serena** & **Context7** for symbol mapping and live docs. |
| **Context & Knowledge Hygiene** | Token-budget profiling, aggressive session context purging, and CLI-driven Notion knowledge persistence (`ntn`) with Mermaid diagrams. |

</details>

<p align="center"><img alt="divider" src=".github/assets/v50-divider-dark.png"></p>

<a id="decide"></a>
## How I Make a Call

1. Name the problem in one sentence.
2. Argue the other side properly.
3. Pick one, write the cost next to it.
4. Come back and see if I was wrong.

### Argue with me about

- Does this need to be a service, or is it a method call with ambitions?
- Is this query worth an ORM?
- What breaks first when the traffic arrives?
- What did we decide not to build, and was that right?

<p align="center"><img alt="divider" src=".github/assets/v50-divider-dark.png"></p>

<a id="background"></a>
## Background & Training

| Program | Role | Period | Outcome |
| :--- | :--- | :--- | :--- |
| **Capital University — B.I.S.** | Undergraduate Student | 2023 – Present | 4th Year · GPA 3.66 · Business Information Systems |
| **ThreeDOS Backend Program** | Backend Delegate & Team Lead | Apr 2026 – Present | Laravel 12, PHP 8, Redis, JWT — led Team 4 on Task 9 E-Commerce API & Team 2 on Itinera |
| **Digital Egypt Pioneers Initiative (DEPI)** | Full Stack .NET Track | 2025 | Certified 6-month scholarship graduate — shipped Tafsilk capstone |
| **Information Technology Institute (ITI)** | Python & Flask Track | Sep 2024 | Capstone: Personal Assistant App (Blueprints, Jinja2, Sierra ILS) |

**Credentials:** [GitHub Foundations (DataCamp)](https://www.datacamp.com/completed/statement-of-accomplishment/track/f1d16eb46190782bc484d441ab62c26be5a3b7b4) · [Python & Flask Developer (Udemy)](https://www.udemy.com/certificate/UC-853a36da-af1c-4bff-a5f6-4bc4b66a90e5/) · [AI Essentials (ALX)](https://intranet.alxswe.com/certificates/NFzyxYreET) · [Microsoft Excel Expert (Udemy)](https://www.udemy.com/certificate/UC-eac85e19-e391-4906-9404-8439b955c85d/)

<p align="center"><img alt="divider" src=".github/assets/v50-divider-dark.png"></p>

<details>
<summary><strong>Activity, Metrics & Anime Soul</strong></summary>

<br>

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/AhmedTyson/AhmedTyson/output/github-snake-dark.svg"/>
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/AhmedTyson/AhmedTyson/output/github-snake.svg"/>
    <img alt="Contribution snake" src="https://raw.githubusercontent.com/AhmedTyson/AhmedTyson/output/github-snake.svg" width="840"/>
  </picture>

  <br><br>

  <img src="github-metrics.svg" alt="GitHub Metrics" width="480"/>

  <br><br>

  <img src="github-metrics-anime.svg?v=1" alt="Anime Soul" width="840"/>
</div>

</details>

<details>
<summary><strong>Portfolio Changelog (2024 – Dec 2026)</strong></summary>

<br>

> Monthly snapshots live on `readme/YYYY-MM` branches and merge into `main`.

| Period | Highlights |
| :--- | :--- |
| **Dec 2026** | Full editorial overhaul — removed `Currently` section, promoted Selected Work with architectural tradeoffs above the fold, updated TeamUp (`473/473` tests + live Vercel link), added modular Laravel 13 LMS Backend, removed private dead link, and tucked secondary widgets into collapsible panels |
| **Nov 2026** | **TeamUp v1.0** — `.NET 11` Clean Architecture API + React 19 SPA, CI + Playwright E2E · TeamsLeech CI hardening (5 PRs merged) · Verify-It-Yourself section added |
| **Aug 2026** | **Itinera conference case study shipped** — Laravel 12 REST API (106 routes / 213 operations), PayMob HMAC, Groq AI review, 17 wiki docs, Vercel showcase |
| **Jul 2026** | ThreeDOS Delegate + Team 4 Leader on Task 9 (Laravel E-Commerce API) · Zero-framework Doctorna API · Agentic SDD/TDD/MCP workflow documented |
| **Jun 2026** | TeamsLeech Bot v2.3.1 released with Ruff + Mypy + pytest + semantic release · Savory Bistro launched |
| **Apr–May 2026** | ThreeDOS Backend Program started (PHP · Laravel) · Artistic E-commerce · Synapse Library |
| **Nov–Dec 2025** | **Tafsilk** multi-role e-commerce platform shipped live at `tafsilk.runasp.net` |
| **2024–Early 2025** | ITI Flask capstone · DEPI .NET scholarship · CollegeDB & C# OOP assignments |

</details>

<p align="center"><img alt="divider" src=".github/assets/v50-divider-dark.png"></p>

<a id="contact"></a>
## Let's Connect

Open to **backend internships**, **.NET / Laravel engineering roles**, and **freelance API architecture work** (Cairo, Egypt · Remote).

<p align="center">
  <a href="https://linkedin.com/in/ahmed-elsayed-8b9bba28a"><strong>LinkedIn</strong></a> ·
  <a href="mailto:ahmed.elsayed.abdelal.2025@gmail.com"><strong>ahmed.elsayed.abdelal.2025@gmail.com</strong></a> ·
  <a href="https://linkedin.com/in/ahmed-elsayed-8b9bba28a"><strong>CV / Experience</strong></a>
</p>

<div align="center">
<img alt="Closing line" src=".github/assets/v50-footer-dark.png" width="100%">
</div>
