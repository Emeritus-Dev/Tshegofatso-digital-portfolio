<div align="center">

# B.E. Cortege (`beCortege`)
### *Arrive in Procession*
**Entrepreneurial Work-Integrated Learning (WIL) Digital Portfolio**  
**Project Presentation 3 (PRP370S / PRP372S) — Assessment 2**

[![Live Deployment](https://img.shields.io/badge/Live_Demo-becortege.netlify.app-0D9488?style=for-the-badge&logo=netlify&logoColor=white)](https://becortege.netlify.app)
[![GitHub Repo](https://img.shields.io/badge/GitHub-Emeritus--Dev%2FbeCortege-1E40AF?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Emeritus-Dev/beCortege)
[![Status](https://img.shields.io/badge/Build-22_Commits_%7C_Verified-EA580C?style=for-the-badge)](#3-project-repositories--evaluator-access)

</div>

---

## Navigation Index
* [1. Executive Summary & Venture Overview](#1-executive-summary--venture-overview)
* [2. Academic & Student Credentials](#2-academic--student-credentials)
* [3. Architecture & Technology Stack](#3-architecture--technology-stack)
* [4. Project Repositories & Evaluator Access](#4-project-repositories--evaluator-access)
* [5. Portfolio Evidence & STAR Reflections](#5-portfolio-evidence--star-reflections)
  * [5.1 Individual Entrepreneurial Project Charter](#51-individual-entrepreneurial-project-charter)
  * [5.2 User Stories & Technical Task Breakdowns](#52-user-stories--technical-task-breakdowns)
  * [5.3 Product Backlog & Relational Persistence](#53-product-backlog--relational-persistence)
  * [5.4 Sprint Backlog & Delivery Traceability](#54-sprint-backlog--delivery-traceability)
  * [5.5 Agile Logbooks & Sprint Retrospectives](#55-agile-logbooks--sprint-retrospectives)
* [6. Evidence Limits & Original Source Documents](#6-evidence-limits--original-source-documents)

---

## 1. Executive Summary & Venture Overview

**B.E. Cortege** is a full-stack luxury e-hailing, chauffeur dispatch, and fleet operations platform conceptualised and engineered within the **Black Elegance Group (`B.E.Group`)** ecosystem in Cape Town, South Africa. While mass-market ride-hailing platforms optimise purely for high-volume, lowest-cost trips, they frequently suffer from driver cancellations, surge-pricing volatility, opaque pre-boarding driver vetting, and failure in low-connectivity precincts.

B.E. Cortege bridges these gaps by uniting **passengers**, **verified career chauffeurs**, and a **live operational command centre** around deterministic service assurance, South African regulatory compliance (`NLTA / PRE / PrDP`), and hospitality-grade cabin standards.

### Target Market Segments
* **Corporate Executives & Business Travellers:** Commuters across the Cape Town CBD, Foreshore, V&A Waterfront, and CTICC requiring guaranteed punctuality, VAT-compliant corporate cost-centre billing (*Cortege BusinessDesk*), and discreet movement (*Executive Privacy Mode*).
* **VIP Event Guests, Diplomats & Luxury Tourists:** High-net-worth visitors, gala/wedding organisers, and international arrivals at Cape Town International Airport (CPT) requiring name-board meet-and-greet protocols, multi-vehicle security convoys, and bespoke Winelands/private terminal transfers (*Cortege Concierge* & *Private Terminals*).
* **High-Support & Family Riders:** Households utilising shared mobility wallets with monthly ZAR spend caps (*Cortege Household*), third-party guest bookings without app installation (*Cortege GuestPass*), and documented accessibility/sensory boarding support (*Cortege Access Passport*).
* **Career Professional Chauffeurs:** Licensed South African `PrDP` and Provincial Regulatory Entity (`PRE`) operators seeking net-income transparency after fuel and maintenance deductions (*Cortege Chauffeur Prosperity*), active shift fatigue tracking, and instant ZAR payouts.

### Core Differentiators Engineered
| Feature | Operational Problem Solved | Technical Implementation |
| :--- | :--- | :--- |
| **Cortege FareLock (15m)** | Protects riders from sudden surge-pricing spikes during booking. | Freezes quoted ZAR tier fare (`R122`–`R166`) for 15 minutes prior to dispatch. |
| **Arrival Assurance & Continuity** | Eliminates late pickups and sudden driver cancellations. | Backward traffic-buffered pickup scheduling with automatic backup chauffeur reassignment at the locked fare. |
| **Two-Way Boarding PIN & Pulse** | Prevents boarding wrong vehicles and overcomes cellular dead zones. | Generates a cryptographic 4-digit boarding PIN (`#1807`) cached offline via browser `localStorage` (*Cortege Pulse*). |
| **Chauffeur Passport & NLTA Lockout** | Eliminates unverified drivers and expired operating permits. | Displays verified `PrDP` and `PRE` licence credentials with instant administrative suspension controls in `/admin`. |
| **Guardian SOS & Command Centre** | Provides immediate emergency escalation and live fleet visibility. | Real-time Socket.IO incident telemetry and system health monitoring (`/admin`). |

> **Operational Service Area:** Cape Town Metropolitan Area — Cape Town CBD, V&A Waterfront, Green Point, Cape Town Stadium, Table Mountain, Camps Bay, Winelands, and Cape Town International Airport (CPT).

<div align="center">
  <img src="assets/01-rider-home.jpg" alt="B.E. Cortege Cape Town Dispatch Interface" width="320" />
  <br />
  <em>Figure 1.1: Rider Home interface centered on Cape Town CBD featuring Ride Now, Arrival Assurance, Reserve & Return, and GuestPass.</em>
</div>

[⬆ Back to top](#navigation-index)

---

## 2. Academic & Student Credentials

| Attribute | Profile Information |
| :--- | :--- |
| **Candidate Name** | Tshegofatso Hlabela |
| **Student Number** | 222975016 |
| **Academic Department** | Department of Information Technology |
| **Faculty** | Faculty of Informatics and Design |
| **Institution** | Cape Peninsula University of Technology (CPUT) |
| **Qualification** | National Diploma in ICT: Applications Development |
| **Module** | Project Presentation 3 (`PRP370S` / `PRP372S`) |
| **Assessor** | Mrs. P. Inderlal |
| **Project Structure** | Individual Entrepreneurial & Engineering Project (Solo) |
| **Development Period** | 1 October 2026 – 3 December 2026 |

[⬆ Back to top](#navigation-index)

---

## 3. Architecture & Technology Stack

### Client-Side Architecture (`/web`)
* ![React](https://img.shields.io/badge/React_18-20232A?style=flat-square&logo=react&logoColor=61DAFB) **React 18 & React Router:** Powers the component-driven Single-Page Application and multi-role client routing (`/home`, `/rides`, `/events`, `/account`, `/driver`, `/admin`).
* ![Vite](https://img.shields.io/badge/Vite_&_ES6+-646CFF?style=flat-square&logo=vite&logoColor=white) **Vite & Modern ECMAScript (ES6+):** Optimised build pipeline and modular client state management.
* ![CSS3](https://img.shields.io/badge/Modular_CSS3-1572B6?style=flat-square&logo=css3&logoColor=white) **Modular CSS3 Design System:** Custom stylesheets (`theme.css`, `layout.css`, `home.css`, `account.css`, `driver.css`, `tracking.css`, `a11y.css`) implementing high-contrast dark/light surfaces, tabular numeric formatting, and multi-language localisation (`i18n`).
* ![Mapping](https://img.shields.io/badge/Esri_Tiles_&_Haversine-0D9488?style=flat-square) **Geospatial Visualisation & Offline Vault:** Interactive Cape Town map tiles, Haversine distance/fare calculation, live route interpolation, and `localStorage` credential persistence (*Cortege Pulse*).

### Server, Real-Time Engine & Persistence (`/server`)
* ![Node.js](https://img.shields.io/badge/Node.js_&_Express-339933?style=flat-square&logo=nodedotjs&logoColor=white) **Node.js & Express.js REST API:** Modular service endpoints (`/api/auth`, `/api/rides`, `/api/wallet`, `/api/chauffeur`, `/api/admin`, `/api/member`) handling ZAR wallet ledgers, voucher redemptions, and compliance lockouts.
* ![Socket.IO](https://img.shields.io/badge/Socket.IO-010101?style=flat-square&logo=socketdotio&logoColor=white) **Socket.IO Real-Time Layer:** Bi-directional dispatch and safety telemetry events (`ride:created`, `ride:status`, `ride:continuity`, `guardian:alert`).
* ![Prisma](https://img.shields.io/badge/Prisma_ORM_&_SQLite-2D3748?style=flat-square&logo=prisma&logoColor=white) **Prisma ORM & SQLite (`dev.db`):** Relational schema persistence (`SQLITE_PRISMA_CONNECTED`) for users, rides, chauffeur profiles, payouts, promo vouchers, and safety incidents—structured for cloud PostgreSQL migration.
* ![Security](https://img.shields.io/badge/JWT_%7C_Zod_%7C_Helmet-EA580C?style=flat-square) **Security & POPIA-Aligned Controls:** JSON Web Token (JWT) role-based authentication, Zod payload validation, Helmet HTTP headers, and card-masking design principles.

### Cloud Infrastructure & CI/CD
* ![GitHub](https://img.shields.io/badge/Git_%26_GitHub-181717?style=flat-square&logo=github&logoColor=white) **Git & GitHub (`Emeritus-Dev/beCortege`):** Incremental version control across 22 commits separating `/web` and `/server` workspaces.
* ![Netlify](https://img.shields.io/badge/Netlify_Edge-00C7B7?style=flat-square&logo=netlify&logoColor=white) **Netlify Continuous Deployment:** Automated frontend builds and SPA routing (`netlify.toml`) published live at `becortege.netlify.app`.

[⬆ Back to top](#navigation-index)

---

## 4. Project Repositories & Evaluator Access

| Resource | Direct Link | Verification Details |
| :--- | :--- | :--- |
| **Live Production Web App** | [becortege.netlify.app](https://becortege.netlify.app) | Continuously deployed React frontend (`Published 1 Dec 2026`). |
| **GitHub Source Code** | [Emeritus-Dev/beCortege](https://github.com/Emeritus-Dev/beCortege) | Monorepo containing `/web` frontend, `/server` Express/Prisma API, and `netlify.toml` (22 commits). |
| **Agile Project Board** | Trello Kanban Workspace | Tracks user stories, acceptance criteria, and Sprint 1–3 task progression. |

### Evaluator Demo Credentials
* **Rider Portal (`/home`):** `rider@becortege.co.za` | Password: `CortegePass123!`
* **Chauffeur Portal (`/driver`):** `chauffeur@becortege.co.za` | Password: `CortegePass123!`
* **Command Centre (`/admin`):** Direct route access `/admin`
* **Active Promo Vouchers (`/account/payments`):** `WELCOME50`, `CORTEGE100`, `CAPE250`, `ELEGANCE500`

[⬆ Back to top](#navigation-index)

---

## 5. Portfolio Evidence & STAR Reflections

Following the **Assessment 2** rubric, each Agile component below documents primary technical **Evidence** alongside a structured **STAR Methodology Reflection** (*Situation, Task, Action, Result*).

| # | Agile Component | Core Focus | Quick Jump |
| :-: | :--- | :--- | :--- |
| **01** | **Project Charter** | Solo governance, Kanban rules, Definition of Done (DoD), and deployment traceability. | [Evidence & STAR](#51-individual-entrepreneurial-project-charter) |
| **02** | **User Stories & Tasks** | Four multi-role user stories with 20 technical tasks and 9 live UI screenshots. | [Evidence & STAR](#52-user-stories--technical-task-breakdowns) |
| **03** | **Product Backlog** | MoSCoW prioritisation, Prisma relational schema, and live system health telemetry. | [Evidence & STAR](#53-product-backlog--relational-persistence) |
| **04** | **Sprint Backlog** | Traceability matrix across Sprints 1–3 from UX architecture to Netlify release. | [Evidence & STAR](#54-sprint-backlog--delivery-traceability) |
| **05** | **Agile Logbook** | Dated sprint stand-ups, Kanban snapshots, walkthroughs, and retrospectives. | [Evidence & STAR](#55-agile-logbooks--sprint-retrospectives) |

---

### 5.1 Individual Entrepreneurial Project Charter

#### Primary Evidence
* **Original Source Document:** [`docs/BE_Cortege_Agile_Project_Charter.docx`](docs/BE_Cortege_Agile_Project_Charter.docx)

1. **Venture Purpose & Vision:** Design and engineer a deterministic, high-security luxury mobility and fleet compliance platform within the **Black Elegance Group** ecosystem in Cape Town, resolving driver cancellations, surge volatility, pre-boarding safety gaps, and opaque chauffeur earnings.
2. **Solo Role Separation:** Executed individually by **Tshegofatso Hlabela** across three disciplined operational hats:
   * *Product Owner:* 40-module functional specification, MoSCoW prioritisation, and South African `NLTA / PRE / PrDP` regulatory alignment.
   * *UI/UX & Frontend Architect:* Modular CSS3 design system, interactive Cape Town mapping, and *Cortege Pulse* offline credential vault.
   * *Full-Stack & QA Engineer:* Express.js REST API, Socket.IO real-time dispatch layer, Prisma/SQLite database schema, and Netlify CI/CD.
3. **Working Agreements & Kanban Cadence:** Enforced a strict **Work-in-Progress (WIP) limit of 2 active tasks**, regular GitHub commits (`Emeritus-Dev/beCortege`), daily stand-up logging, and transparent separation between live deployed features and unvalidated commercial assumptions.
4. **Definition of Done (DoD):** A user story is marked *Completed* only when acceptance criteria pass, UI views render cleanly across mobile/desktop viewports, API inputs validate via Zod/JWT, commits push cleanly to GitHub, and visual evidence is captured.

| GitHub Repository Commit Traceability (`22 Commits`) | Netlify Continuous Deployment (`1 Dec 2026`) |
| :---: | :---: |
| ![GitHub Repo](assets/02-github-repo.png) | ![Netlify Deploy](assets/03-netlify-deploy.png) |

*Figures 5.1–5.2: Repository directory structure (`/web`, `/server`, `netlify.toml`) and live Netlify production deployment dashboard.*

#### STAR Reflection — Project Charter
* **Situation:** At the start of the B.E. Cortege project in October 2026, I needed to translate an ambitious 40-module luxury e-hailing and fleet operations concept into a working software prototype as a solo developer while completing my IT In-Service Training in Cape Town. Without a multi-person team, there was a high risk of scope creep or unverified technical claims.
* **Task:** My responsibility was to establish a structured Project Charter that defined clear boundaries, separated my duties into distinct Product Owner, UI/UX, and Engineering roles, enforced a strict Definition of Done, and kept commercial assumptions separate from demonstrated software.
* **Action:** I drafted the charter before full-scale coding, enforcing a two-task WIP limit and structuring delivery across three monthly sprints. I anchored modules to real South African transport regulations (`NLTA` operating licences and `PrDP` permits) and maintained continuous version control on GitHub paired with Netlify preview builds.
* **Result:** The charter prevented premature feature sprawl before core Rider, Chauffeur, and Command Centre flows were complete. It established objective traceability across 22 GitHub commits and live Netlify builds while keeping prototype boundaries transparent. I learnt that on a solo venture, an Agile charter acts as an essential self-governance contract that enforces discipline and quality.

---

### 5.2 User Stories & Technical Task Breakdowns

#### Primary Evidence

##### User Story 1: Assured Luxury Dispatch & Fare Protection (Rider Journey)
> **As a** corporate or executive rider in Cape Town, **I want to** lock in my trip fare and schedule a traffic-buffered pickup with automatic chauffeur continuity **so that** I arrive on time without surge volatility or last-minute cancellations.

* **Technical Tasks:**
  1. Build interactive Cape Town map route plotting (`V&A Waterfront` to `Table Mountain`) with Haversine fare estimation.
  2. Implement multi-tier vehicle selection (*Cortege Black* `R122`, *Cortege Airport* `R160`, *Cortege SUV* `R166`).
  3. Build *Cortege FareLock* (`Lock R122 (15m)`) and *Arrival Assurance* scheduling controls.
  4. Implement *Ride Signature* (`Cortege Quiet`, `Door-to-Door Escort`) and *Cortege Essentials* (`Chilled Water`, `USB-C Charger`).
  5. Build vetted chauffeur selection carousel (*Sipho M. ★ 4.97*, *Thabo K. ★ 4.92*).

| Route Estimation | Fleet Tiers & FareLock | Cabin Amenities & Driver Choice |
| :---: | :---: | :---: |
| ![Route Preview](assets/04-route-preview.jpg) | ![Fleet and FareLock](assets/05-fleet-farelock.jpg) | ![Cabin and Driver](assets/06-cabin-driver.jpg) |

##### User Story 2: Boarding Verification & Offline Credential Resilience (Safety Journey)
> **As a** passenger boarding a vehicle in low-signal precincts or airports, **I want** a Two-Way Boarding PIN, a verifiable Chauffeur Passport, and offline access to my active trip credentials **so that** I can verify my chauffeur safely even without cellular connectivity.

* **Technical Tasks:**
  1. Generate a unique 4-digit Two-Way Boarding PIN (`#1807`) linking rider and chauffeur prior to boarding.
  2. Display verified *Chauffeur Passport* credentials (`Sipho M.`, `Black Mercedes E-Class · CA 482-910`, `PRDP-WC-884920`).
  3. Implement *Cortege Pulse* offline credential caching in browser `localStorage` (*"Saved offline for low-data zones"*).
  4. Build live route tracking (`Trip in progress — To Table Mountain, 8 min`).
  5. Implement post-trip chauffeur quality rating submission.

| Boarding PIN & Cortege Pulse | Live Trip Tracking | Post-Trip Rating |
| :---: | :---: | :---: |
| ![Boarding PIN](assets/07-boarding-pin.png) | ![Trip Progress](assets/08-trip-progress.jpg) | ![Trip Rating](assets/09-trip-rating.png) |

##### User Story 3: Chauffeur Compliance Passport, Fatigue & Safety Protection (Chauffeur Portal)
> **As a** licensed career chauffeur, **I want to** monitor my digital compliance passport, active shift fatigue window, maintenance reserves, and safety reporting tools **so that** I can operate profitably and safely without burnout.

* **Technical Tasks:**
  1. Build the Chauffeur Portal (`/driver`) with `ONLINE / OFFLINE` duty status controls.
  2. Display *Cortege Chauffeur Passport* (`PrDP Permit: PRDP-WC-884920`, `PRE Operating Licence: PRE-CPT-2026-0419`, expiry dates, spoken languages).
  3. Build the *Fatigue & Maintenance Tracker* (`Active shift: 5.5 hrs · Within safe shift window`, `Next Scheduled Service: in 1850 km`, `Tyre Tread Health: 92%`, `Est. Monthly Maintenance Reserve: R3400`).
  4. Implement *Chauffeur Safety Centre* (`Trigger Safety SOS` and `Log Conduct Report`).
  5. Connect navigation to *Prosperity & Earnings* and the *Command Centre*.

| Chauffeur Passport & Fatigue Tracker | Chauffeur Safety Centre |
| :---: | :---: |
| ![Chauffeur Passport](assets/10-chauffeur-passport.png) | ![Chauffeur Safety](assets/11-chauffeur-safety.png) |

##### User Story 4: Regulatory Fleet Compliance & Incident Command (Admin Command Centre)
> **As a** fleet operations administrator, **I want to** monitor live system health, enforce NLTA/PrDP fleet compliance lockouts, and track Guardian SOS alerts **so that** unverified vehicles are suspended from dispatch and safety incidents receive immediate response.

* **Technical Tasks:**
  1. Build the *Cortege Command Centre* (`/admin`) operational telemetry header (`Active Rides`, `Online Fleet`, `Guardian Alerts`).
  2. Display live backend health telemetry (`API & Socket.IO: OPERATIONAL`, `Database (Prisma): SQLITE_PRISMA_CONNECTED`, `Intelligent Dispatch: ONLINE`).
  3. Build the *Cortege Guardian Incidents* monitoring queue.
  4. Implement the *Fleet Compliance Centre (NLTA / PrDP)* with verified vehicle records (`Sipho Dlamini · CA 482-910`, `Thabo Mokoena · CA-120-985`) and one-click `Suspend` lockout buttons.
  5. Connect admin endpoints (`/api/admin`) to persistent SQLite records via Prisma ORM.

<div align="center">
  <img src="assets/12-command-centre.png" alt="Cortege Command Centre" width="320" />
  <br />
  <em>Figure 5.9: Cortege Command Centre (/admin) showing live Prisma SQLite connectivity, Guardian incident queue, and NLTA/PrDP compliance suspension controls.</em>
</div>

#### STAR Reflection — User Stories & Tasks
* **Situation:** B.E. Cortege serves three distinct user roles—riders, chauffeurs, and fleet administrators—across a 40-module functional blueprint. Without clear user stories anchored to specific human goals, the platform risked becoming a disconnected set of screens.
* **Task:** My task was to formulate four high-impact user stories covering booking assurance, boarding safety, chauffeur welfare, and regulatory compliance, break each down into five engineering tasks, and verify them through working UI workflows.
* **Action:** I structured each requirement using the standard *"As a [role], I want... so that..."* format and built corresponding React routes across `/home`, `/rides`, `/driver`, and `/admin` backed by `localStorage` offline resilience and Express/Prisma persistence.
* **Result:** The four user stories and nine UI screenshots provide end-to-end visual proof from Cape Town route estimation and `#1807` offline boarding PINs to chauffeur `PrDP/PRE` passports and administrative fleet suspension controls. I learnt that user stories keep complex multi-role engineering focused on real user outcomes rather than isolated technical features.

---

### 5.3 Product Backlog & Relational Persistence

#### Primary Evidence — MoSCoW Prioritisation Matrix
| Priority | Backlog ID | Feature Module | Technical Layer | Status |
| :--- | :--- | :--- | :--- | :--- |
| **Must Have** | `PB-01` | Cape Town Map Dispatch, Fleet Tiers & FareLock | `/web` React + Esri/Haversine | Completed |
| **Must Have** | `PB-02` | Two-Way Boarding PIN & Cortege Pulse Offline Vault | `/web` `localStorage` | Completed |
| **Must Have** | `PB-03` | JWT Auth, Express REST API & Prisma SQLite Schema | `/server` Node/Express/Prisma | Completed |
| **Must Have** | `PB-04` | Chauffeur Passport (`PrDP`/`PRE`) & NLTA Compliance Lockout | `/driver` + `/admin` + `/api/admin` | Completed |
| **Should Have** | `PB-05` | Socket.IO Real-Time Dispatch & Guardian SOS Telemetry | `/server` Socket.IO | Completed |
| **Should Have** | `PB-06` | Fatigue & Maintenance Tracker + Prosperity Calculator | `/driver` | Completed |
| **Could Have** | `PB-07` | Private Terminals, Cortege Green, Concierge & BusinessDesk | `/events` + `/account` | Completed |
| **Won't Have (Now)** | `PB-08` | Live PayFast Banking Gateway & Live eNaTIS Government API | External Third-Party APIs | Deferred |

#### Relational Schema & Telemetry Evidence
* **Prisma ORM Models (`/server/prisma/schema.prisma`):** Defines structured entities for `User`, `Ride`, `ChauffeurProfile`, `WalletTransaction`, `Voucher`, and `SafetyIncident`.
* **Live System Health Proof:** Confirmed in **Figure 5.9** (`API & Socket.IO: OPERATIONAL`, `Database (Prisma): SQLITE_PRISMA_CONNECTED`, `Intelligent Dispatch: ONLINE`).

#### STAR Reflection — Product Backlog
* **Situation:** Managing a 40-module product specification as a solo engineer required strict prioritisation so foundational booking, security, and database layers were completed before secondary luxury modules.
* **Task:** My responsibility was to classify requirements using the MoSCoW framework, align frontend views with relational database entities, and document verified system integration.
* **Action:** I separated core dispatch, boarding PINs, JWT/Zod validation, and Prisma persistence into *Must Have* items, deferred paid external payment/government APIs to future phases, and structured `/web` and `/server` cleanly inside `Emeritus-Dev/beCortege`.
* **Result:** Every user-facing portal maps cleanly to an underlying data model and API route, evidenced by the live `SQLITE_PRISMA_CONNECTED` indicator in the Command Centre. I learnt that MoSCoW prioritisation prevents gold-plating and ensures core transactional integrity comes first.

---

### 5.4 Sprint Backlog & Delivery Traceability

#### Primary Evidence — Sprint Traceability Matrix
| Sprint | Period | Sprint Goal | Key Deliverables & GitHub Commit Evidence | Status |
| :--- | :--- | :--- | :--- | :--- |
| **Sprint 1** | Oct 2026 | Discovery, UX Architecture & Core Rider Dispatch | 40-module blueprint, modular CSS3 system, Cape Town map & Haversine estimation, *FareLock*, *Two-Way Boarding PIN*, *Cortege Pulse*, `netlify.toml` setup. | Completed |
| **Sprint 2** | Nov 2026 | Full-Stack Backend, Chauffeur Portal & Command Centre | Express.js REST API, Prisma ORM (`dev.db`), JWT/Zod validation, Socket.IO events, Chauffeur Portal (`/driver`), Command Centre (`/admin`). | Completed |
| **Sprint 3** | Dec 2026 | Ecosystem Modules, Visual Polish & Cloud Deployment | *Concierge*, *Private Terminals*, *Household*, *BusinessDesk*, visual polish (`6bd5836`), production publish on `becortege.netlify.app` (`1 Dec 2026`). | Completed |

#### STAR Reflection — Sprint Backlog
* **Situation:** Delivering a multi-role full-stack application alongside full-time WIL responsibilities required sequencing work into timeboxed monthly sprints so UI routing stabilised before backend integration.
* **Task:** My task was to plan, execute, and verify Sprints 1–3, maintaining clear traceability between sprint goals, GitHub commits, and Netlify deployments.
* **Action:** Sprint 1 established the core Rider booking and offline boarding experience; Sprint 2 introduced the `/server` Express/Prisma/Socket.IO stack and operational portals; Sprint 3 completed ecosystem features and executed a dedicated visual polish pass before publishing on 1 December 2026.
* **Result:** All 22 commits culminated in a cohesive live frontend on Netlify paired with a structured local backend. Reserving Sprint 3 for ecosystem modules and UI polish prevented premature styling tweaks during API wiring. I learnt that disciplined sprint sequencing turns complex solo builds into predictable milestones.

---

### 5.5 Agile Logbooks & Sprint Retrospectives

#### Primary Evidence
* **Original Source Documents:**
  * [`docs/BE_Cortege_Agile_Logbook_12_16_Oct_2026.docx`](docs/BE_Cortege_Agile_Logbook_12_16_Oct_2026.docx)
  * [`docs/BE_Cortege_Agile_Logbook_23_27_Nov_2026.docx`](docs/BE_Cortege_Agile_Logbook_23_27_Nov_2026.docx)
  * [`docs/BE_Cortege_Agile_Logbook_30_Nov_03_Dec_2026.docx`](docs/BE_Cortege_Agile_Logbook_30_Nov_03_Dec_2026.docx)

| Logbook Period | Sprint Focus | Key Stand-Up Milestones | Retrospective Lesson & Action Taken |
| :--- | :--- | :--- | :--- |
| **12–16 Oct 2026** | Sprint 1: Rider UX & Dispatch | Built Cape Town route plotting, `R122`–`R166` fleet tiers, `FareLock`, `#1807` boarding PIN, and `netlify.toml`. | **Lesson:** Avoid paid map billing via Esri tiles + Haversine math; separate UI polish from core logic. |
| **23–27 Nov 2026** | Sprint 2: Backend & Portals | Built `/server` Express API, Prisma SQLite schema, JWT/Zod auth, Socket.IO, `/driver`, and `/admin`. | **Lesson:** Implemented graceful frontend fallback so Netlify preview works seamlessly when local server is offline. |
| **30 Nov – 3 Dec 2026** | Sprint 3: Polish & Release | Completed Phase 3 modules, pushed commit `6bd5836`, published on `1 Dec 2026`, captured 12 evidence screens. | **Lesson:** Enforced a strict feature freeze after `6bd5836` to complete verification and portfolio documentation. |

#### STAR Reflection — Agile Logbook
* **Situation:** Working solo across three months created a risk of losing track of daily architectural decisions, blockers, and technical trade-offs.
* **Task:** My responsibility was to maintain dated Agile Logbooks across Sprints 1–3 recording daily progress, impediments, walkthrough checks, and retrospective improvements.
* **Action:** I recorded daily stand-up entries aligned with my GitHub commit timeline, documenting both completed increments and prototype constraints (such as local SQLite execution and simulated tariff rates).
* **Result:** The three dated logbooks provide an auditable chronological record linking daily engineering decisions directly to repository commits and live deployment timestamps. I learnt that honest Agile logging builds credible documentation and keeps solo execution accountable.

[⬆ Back to top](#navigation-index)

---

## 6. Evidence Limits & Original Source Documents

### 6.1 Evidence Limits & Prototype Boundaries
In accordance with academic integrity standards, this portfolio explicitly distinguishes verified implementation from simulated or unvalidated assumptions:
* **Frontend vs. Backend Hosting Boundary:** The React frontend (`/web`) is deployed live on Netlify (`becortege.netlify.app`). The Node.js/Express/Socket.IO/Prisma backend (`/server`) and SQLite database (`dev.db`) run in a local development environment (`SQLITE_PRISMA_CONNECTED`) and have not yet been deployed to a public cloud server or managed PostgreSQL instance.
* **Geospatial & Offline Simulations:** Cape Town map routing, Haversine fare estimation, GPS movement, and *Cortege Pulse* (`localStorage` boarding PIN caching) demonstrate functional client-side engineering rather than paid Google Maps Platform routing or live commercial fleet GPS hardware.
* **Regulatory & Compliance Workflows:** *Chauffeur Passport* credentials (`PRDP-WC-884920`, `PRE-CPT-2026-0419`) and *NLTA/PrDP Fleet Compliance Lockouts* represent domain-accurate software rules and administrative controls; they are not integrated with live Department of Transport or eNaTIS government APIs.
* **Commercial & Financial Assumptions:** ZAR fare tariffs (`R122`–`R166`), promo vouchers (`WELCOME50`, `CORTEGE100`, `CAPE250`, `ELEGANCE500`), maintenance reserves (`R3400`), and corporate VAT billing operate on simulated wallet ledgers rather than live PayFast/Stripe payment gateways or signed fleet contracts.
* **Testing Scope:** Screenshots and commit logs verify functional user flows and local database connectivity; automated unit/load test suites and external security audits remain scheduled for future production hardening.

### 6.2 Original Word Documents (`/docs`)
* [`docs/BE_Cortege_Agile_Project_Charter.docx`](docs/BE_Cortege_Agile_Project_Charter.docx) — Individual Entrepreneurial Project Charter & Working Agreement
* [`docs/BE_Cortege_Agile_Logbook_12_16_Oct_2026.docx`](docs/BE_Cortege_Agile_Logbook_12_16_Oct_2026.docx) — Sprint 1 Agile Logbook
* [`docs/BE_Cortege_Agile_Logbook_23_27_Nov_2026.docx`](docs/BE_Cortege_Agile_Logbook_23_27_Nov_2026.docx) — Sprint 2 Agile Logbook
* [`docs/BE_Cortege_Agile_Logbook_30_Nov_03_Dec_2026.docx`](docs/BE_Cortege_Agile_Logbook_30_Nov_03_Dec_2026.docx) — Sprint 3 Agile Logbook

[⬆ Back to top](#navigation-index)
