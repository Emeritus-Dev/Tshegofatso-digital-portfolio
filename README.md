<div align="center">

# B.E. Cortege (`beCortege`)
### *Arrive in Procession*
**Entrepreneurial Work-Integrated Learning (WIL) Digital Portfolio**  
**Project Presentation 3 (PRP370S / PRP372S) — Assessment 2**

[![Live Deployment](https://img.shields.io/badge/Live_Demo-becortege.netlify.app-0D9488?style=for-the-badge&logo=netlify&logoColor=white)](https://becortege.netlify.app)
[![GitHub Repo](https://img.shields.io/badge/GitHub-Emeritus--Dev%2FbeCortege-1E40AF?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Emeritus-Dev/beCortege)
[![Status](https://img.shields.io/badge/Build-22_Commits_%7C_Verified-EA580C?style=for-the-badge)](#4-project-repositories--evaluator-access)

</div>

---

## Navigation Index
- [1. Executive Summary & Venture Overview](#1-executive-summary--venture-overview)
- [2. Academic & Student Credentials](#2-academic--student-credentials)
- [3. Architecture & Technology Stack](#3-architecture--technology-stack)
- [4. Project Repositories & Evaluator Access](#4-project-repositories--evaluator-access)
- [5. Portfolio Evidence & STAR Reflections](#5-portfolio-evidence--star-reflections)
  - [5.1 Individual & Sprint Project Charters (Post-1 Oct 2026)](#51-individual--sprint-project-charters-post-1-oct-2026)
  - [5.2 User Stories & Technical Task Breakdowns](#52-user-stories--technical-task-breakdowns)
  - [5.3 Product Backlog & Relational Persistence](#53-product-backlog--relational-persistence)
  - [5.4 Sprint Backlog & Delivery Traceability](#54-sprint-backlog--delivery-traceability)
  - [5.5 Weekly Agile Logbooks (1 Oct – 2 Dec 2026)](#55-weekly-agile-logbooks-1-oct--2-dec-2026)
- [6. Evidence Limits & Original Source Documents](#6-evidence-limits--original-source-documents)

---

## 1. Executive Summary & Venture Overview

**B.E. Cortege** is a full-stack luxury e-hailing, chauffeur dispatch, and fleet operations platform conceptualised and engineered within the **Black Elegance Group (`B.E.Group`)** ecosystem in Cape Town, South Africa. While mass-market ride-hailing platforms optimise purely for high-volume, lowest-cost trips, they frequently suffer from driver cancellations, surge-pricing volatility, opaque pre-boarding driver vetting, and failure in low-connectivity precincts.

B.E. Cortege bridges these gaps by uniting **passengers**, **verified career chauffeurs**, and a **live operational command centre** around deterministic service assurance, South African regulatory compliance (`NLTA / PRE / PrDP`), and hospitality-grade cabin standards.

### Target Market Segments
- **Corporate Executives & Business Travellers:** Commuters across the Cape Town CBD, Foreshore, V&A Waterfront, Bellville business corridor, and CTICC requiring guaranteed punctuality, VAT-compliant corporate cost-centre billing (*Cortege BusinessDesk*), and discreet movement (*Executive Privacy Mode*).
- **VIP Event Guests, Diplomats & Luxury Tourists:** High-net-worth visitors, gala/wedding organisers, and international arrivals at Cape Town International Airport (CPT) requiring name-board meet-and-greet protocols, multi-vehicle security convoys, and bespoke Winelands/private terminal transfers (*Cortege Concierge* & *Private Terminals*).
- **High-Support & Family Riders:** Households utilising shared mobility wallets with monthly ZAR spend caps (*Cortege Household*), third-party guest bookings without app installation (*Cortege GuestPass*), and documented accessibility/sensory boarding support (*Cortege Access Passport*).
- **Career Professional Chauffeurs:** Licensed South African `PrDP` and Provincial Regulatory Entity (`PRE`) operators seeking net-income transparency after fuel and maintenance deductions (*Cortege Chauffeur Prosperity*), active shift fatigue tracking, and instant ZAR payouts.

### Core Differentiators Engineered
| Feature | Operational Problem Solved | Technical Implementation |
| :--- | :--- | :--- |
| **Cortege FareLock & Deterministic Pricing** | Protects riders from sudden surge-pricing spikes during booking. | Calculates distance-based ZAR tier fares (`R127`–`R395`) upfront before dispatch confirmation. |
| **Arrival Assurance & Continuity** | Eliminates late pickups and sudden driver cancellations. | Backward traffic-buffered pickup scheduling with live **`Cortege Continuity (Re-dispatch)`** controls. |
| **Two-Way Boarding PIN & Pulse** | Prevents boarding wrong vehicles and overcomes cellular dead zones. | Generates a unique 4-digit boarding PIN (`#7316`) cached offline via browser `localStorage` (*Cortege Pulse*). |
| **Chauffeur Passport & NLTA Lockout** | Eliminates unverified drivers and expired operating permits. | Displays verified `PrDP` and `PRE` licence credentials with instant administrative suspension controls in `/admin`. |
| **Guardian SOS & Command Centre** | Provides immediate emergency escalation and live fleet visibility. | Real-time Socket.IO incident telemetry (`Guardian SOS`) and system health monitoring (`/admin`). |

> **Operational Service Area:** Cape Town Metropolitan Area — Cape Town CBD, V&A Waterfront, Bellville, Cape Town Stadium, Table Mountain, Camps Bay, Winelands, and Cape Town International Airport (CPT).

<div align="center">
  <img src="assets/01-rider-home.png" alt="B.E. Cortege Cape Town Dispatch Interface" width="320" />
  <br />
  <em>Figure 1.1: Rider Home interface centered on Cape Town CBD (CPUT / Zonnebloem precinct) featuring Ride Now, Arrival Assurance, Reserve & Return, and GuestPass.</em>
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
- ![React](https://img.shields.io/badge/React_18-20232A?style=flat-square&logo=react&logoColor=61DAFB) **React 18 & React Router:** Powers the component-driven Single-Page Application and multi-role client routing (`/home`, `/rides`, `/events`, `/account`, `/driver`, `/admin`).
- ![Vite](https://img.shields.io/badge/Vite_&_ES6+-646CFF?style=flat-square&logo=vite&logoColor=white) **Vite & Modern ECMAScript (ES6+):** Optimised build pipeline and modular client state management.
- ![CSS3](https://img.shields.io/badge/Modular_CSS3-1572B6?style=flat-square&logo=css3&logoColor=white) **Modular CSS3 Design System:** Custom stylesheets (`theme.css`, `layout.css`, `home.css`, `account.css`, `driver.css`, `tracking.css`, `a11y.css`) implementing high-contrast dark/light surfaces, tabular numeric formatting, and multi-language localisation (`i18n`).
- ![Mapping](https://img.shields.io/badge/Esri_Tiles_&_Haversine-0D9488?style=flat-square) **Geospatial Visualisation & Offline Vault:** Interactive Cape Town map tiles, Haversine distance/fare calculation (`24.3 km` road estimate), live route interpolation, and `localStorage` credential persistence (*Cortege Pulse*).

### Server, Real-Time Engine & Persistence (`/server`)
- ![Node.js](https://img.shields.io/badge/Node.js_&_Express-339933?style=flat-square&logo=nodedotjs&logoColor=white) **Node.js & Express.js REST API:** Modular service endpoints (`/api/auth`, `/api/rides`, `/api/wallet`, `/api/chauffeur`, `/api/admin`, `/api/member`) handling ZAR wallet ledgers, voucher redemptions, and compliance lockouts.
- ![Socket.IO](https://img.shields.io/badge/Socket.IO-010101?style=flat-square&logo=socketdotio&logoColor=white) **Socket.IO Real-Time Layer:** Bi-directional dispatch and safety telemetry events (`ride:created`, `ride:status`, `ride:continuity`, `guardian:alert`).
- ![Prisma](https://img.shields.io/badge/Prisma_ORM_&_SQLite-2D3748?style=flat-square&logo=prisma&logoColor=white) **Prisma ORM & SQLite (`dev.db`):** Relational schema persistence (`SQLITE_PRISMA_CONNECTED`) for users, rides, chauffeur profiles, payouts, promo vouchers, and safety incidents—structured for cloud PostgreSQL migration.
- ![Security](https://img.shields.io/badge/JWT_%7C_Zod_%7C_Helmet-EA580C?style=flat-square) **Security & POPIA-Aligned Controls:** JSON Web Token (JWT) role-based authentication, Zod payload validation, Helmet HTTP headers, and card-masking design principles.

### Cloud Infrastructure & CI/CD
- ![GitHub](https://img.shields.io/badge/Git_%26_GitHub-181717?style=flat-square&logo=github&logoColor=white) **Git & GitHub (`Emeritus-Dev/beCortege`):** Incremental version control across 22 commits separating `/web` and `/server` workspaces.
- ![Netlify](https://img.shields.io/badge/Netlify_Edge-00C7B7?style=flat-square&logo=netlify&logoColor=white) **Netlify Continuous Deployment:** Automated frontend builds and SPA routing (`netlify.toml`) published live at `becortege.netlify.app`.

[⬆ Back to top](#navigation-index)

---

## 4. Project Repositories & Evaluator Access

| Resource | Direct Link | Verification Details |
| :--- | :--- | :--- |
| **Live Production Web App** | [becortege.netlify.app](https://becortege.netlify.app) | Continuously deployed React frontend (`Published 1 Dec 2026`). |
| **GitHub Source Code** | [Emeritus-Dev/beCortege](https://github.com/Emeritus-Dev/beCortege) | Monorepo containing `/web` frontend, `/server` Express/Prisma API, and `netlify.toml` (22 commits). |
| **Agile Project Board** | Trello Kanban Workspace | Tracks user stories, acceptance criteria, and Sprint 1–3 task progression. |

### Evaluator Demo Credentials
- **Rider Portal (`/home`):** `rider@becortege.co.za` | Password: `CortegePass123!`
- **Chauffeur Portal (`/driver`):** `chauffeur@becortege.co.za` | Password: `CortegePass123!`
- **Command Centre (`/admin`):** Direct route access `/admin`
- **Active Promo Vouchers (`/account/payments`):** `WELCOME50`, `CORTEGE100`, `CAPE250`, `ELEGANCE500`

[⬆ Back to top](#navigation-index)

---

## 5. Portfolio Evidence & STAR Reflections

Following the **Assessment 2** rubric, each Agile component below documents primary technical **Evidence** alongside a structured **STAR Methodology Reflection** (*Situation, Task, Action, Result*).

| # | Agile Component | Core Focus | Quick Jump |
| :-: | :--- | :--- | :--- |
| **01** | **Project Charters** | Post-1 Oct 2026 master & sprint charters, solo governance, DoD, and boundaries. | [Evidence & STAR](#51-individual--sprint-project-charters-post-1-oct-2026) |
| **02** | **User Stories & Tasks** | Four multi-role user stories with 20 technical tasks and live UI screenshots. | [Evidence & STAR](#52-user-stories--technical-task-breakdowns) |
| **03** | **Product Backlog** | MoSCoW prioritisation, Prisma relational schema, and live system health telemetry. | [Evidence & STAR](#53-product-backlog--relational-persistence) |
| **04** | **Sprint Backlog** | Traceability matrix across Sprints 1–3 from UX architecture to Netlify release. | [Evidence & STAR](#54-sprint-backlog--delivery-traceability) |
| **05** | **Weekly Agile Logbooks** | Ten weekly logbooks (`1 Oct – 2 Dec 2026`) with taskboards, walkthroughs & stand-ups. | [Evidence & STAR](#55-weekly-agile-logbooks-1-oct--2-dec-2026) |

---

### 5.1 Individual & Sprint Project Charters (Post-1 Oct 2026)

#### Primary Charter Documents (`docs/`, Post-1 October 2026)
| Charter ID | Active Date Window | Charter Document | Focus Area |
| :--- | :--- | :--- | :--- |
| **CHARTER-01** | `01 Oct 2026 – 03 Dec 2026` | [`docs/Charter_01_Master_Venture_01_Oct_to_03_Dec_2026.docx`](docs/Charter_01_Master_Venture_01_Oct_to_03_Dec_2026.docx) | Master entrepreneurial charter, solo role separation, WIP limit, DoD & prototype boundaries. |
| **CHARTER-02** | `12 Oct 2026 – 16 Oct 2026` | [`docs/Charter_02_Sprint1_Rider_Dispatch_12_Oct_to_16_Oct_2026.docx`](docs/Charter_02_Sprint1_Rider_Dispatch_12_Oct_to_16_Oct_2026.docx) | Sprint 1 charter: Cape Town dispatch, fleet tiers, Two-Way Boarding PIN (`#7316`), *Cortege Pulse* & `netlify.toml`. |
| **CHARTER-03** | `23 Nov 2026 – 27 Nov 2026` | [`docs/Charter_03_Sprint2_Backend_Chauffeur_Admin_23_Nov_to_27_Nov_2026.docx`](docs/Charter_03_Sprint2_Backend_Chauffeur_Admin_23_Nov_to_27_Nov_2026.docx) | Sprint 2 charter: Express/Prisma/Socket.IO backend, Chauffeur Portal (`/driver`) & Command Centre (`/admin`). |
| **CHARTER-04** | `30 Nov 2026 – 03 Dec 2026` | [`docs/Charter_04_Sprint3_Loyalty_Polish_Release_30_Nov_to_03_Dec_2026.docx`](docs/Charter_04_Sprint3_Loyalty_Polish_Release_30_Nov_to_03_Dec_2026.docx) | Sprint 3 charter: Loyalty, vouchers, Access Passport, Chauffeur Circle, Cape Town Passport, polish (`6bd5836`) & `1 Dec 2026` release. |

1. **Venture Purpose & Vision:** Design and engineer a deterministic, high-security luxury mobility and fleet compliance platform within the **Black Elegance Group** ecosystem in Cape Town, resolving driver cancellations, surge volatility, pre-boarding safety gaps, and opaque chauffeur earnings.
2. **Solo Role Separation:** Executed individually by **Tshegofatso Hlabela** across three disciplined operational hats:
   - *Product Owner:* 40-module functional specification, MoSCoW prioritisation, and South African `NLTA / PRE / PrDP` regulatory alignment.
   - *UI/UX & Frontend Architect:* Modular CSS3 design system, interactive Cape Town mapping, and *Cortege Pulse* offline credential vault.
   - *Full-Stack & QA Engineer:* Express.js REST API, Socket.IO real-time dispatch layer, Prisma/SQLite database schema, and Netlify CI/CD.
3. **Working Agreements & Kanban Cadence:** Enforced a strict **Work-in-Progress (WIP) limit of 2 active tasks**, regular GitHub commits (`Emeritus-Dev/beCortege`), daily stand-up logging, and transparent separation between live deployed features and unvalidated commercial assumptions.
4. **Definition of Done (DoD):** A user story is marked *Completed* only when acceptance criteria pass, UI views render cleanly across mobile/desktop viewports, API inputs validate via Zod/JWT, commits push cleanly to GitHub, and visual evidence is captured.

| GitHub Repository Commit Traceability (`22 Commits`) | Netlify Continuous Deployment (`1 Dec 2026`) |
| :---: | :---: |
| ![GitHub Repo](assets/14-github-repo.png) | ![Netlify Deploy](assets/15-netlify-deploy.png) |

*Figures 5.1–5.2: Repository directory structure (`/web`, `/server`, `/backend`, `netlify.toml`) and live Netlify production deployment dashboard.*

#### STAR Reflection — Project Charters
- **Situation:** At the start of the B.E. Cortege project in October 2026, I needed to translate an ambitious 40-module luxury e-hailing and fleet operations concept into a working software prototype as a solo developer while completing my IT In-Service Training in Cape Town. Without a multi-person team, there was a high risk of scope creep or unverified technical claims.
- **Task:** My responsibility was to establish a structured master charter and chronological sprint charters after 1 October 2026 that defined clear boundaries, separated my duties into distinct Product Owner, UI/UX, and Engineering roles, enforced a strict Definition of Done, and kept commercial assumptions separate from demonstrated software.
- **Action:** I structured governance across `CHARTER-01` (full post-1 Oct cycle) and sprint charters `CHARTER-02` (12–16 Oct), `CHARTER-03` (23–27 Nov), and `CHARTER-04` (30 Nov – 03 Dec), enforcing a two-task WIP limit and anchoring modules to real South African transport regulations (`NLTA` operating licences and `PrDP` permits).
- **Result:** The charters prevented premature feature sprawl before core Rider, Chauffeur, and Command Centre flows were complete. They established objective date-by-date traceability across 22 GitHub commits and live Netlify builds while keeping prototype boundaries transparent. I learnt that on a solo venture, clear charters act as an essential governance contract that enforces discipline and quality.

---

### 5.2 User Stories & Technical Task Breakdowns

#### Primary Evidence

##### User Story 1: Assured Luxury Dispatch & Custom Cabin Configuration (Rider Journey)
> **As a** corporate or executive rider in Cape Town, **I want to** view upfront distance-based tier fares, customise cabin preferences, and choose a vetted chauffeur **so that** I receive a tailored, predictable executive transfer without surge surprises.

- **Technical Tasks:**
  1. Build interactive Cape Town map dispatch interface with destination search and quick-select presets.
  2. Implement multi-tier vehicle selection (*Cortege Black* `R127`/`R302`, *Cortege Airport* `R166`/`R357`, *Cortege SUV* `R173`/`R395`) with road distance estimation (`24.3 km` for `V&A Waterfront → Bellville`).
  3. Build *Ride Signature* (`Cortege Quiet`, `Door-to-Door Escort`, `Cortege Green (EV/Hybrid)`, `WeatherCare Umbrella`) and *Cortege Essentials* (`Chilled Water`, `USB-C Charger`, `Tissues`).
  4. Build vetted chauffeur selection carousel (*Sipho M. ★ 4.97*, *Thabo K. ★ 4.92*).
  5. Implement real-time dispatch matching (`Finding your Cortege... Matching you with the closest driver`).

| Default Fleet Tiers | Route Pricing (`V&A Waterfront → Bellville`) | Cabin Preferences & Chauffeur Selection |
| :---: | :---: | :---: |
| ![Default Fleet](assets/02-default-fleet.png) | ![Route Bellville](assets/03-route-bellville.png) | ![Cabin and Driver](assets/04-cabin-driver.png) |

##### User Story 2: Boarding Verification, Offline Resilience & Continuity Controls (Safety Journey)
> **As a** passenger boarding a vehicle in low-signal precincts or airports, **I want** a Two-Way Boarding PIN, a verifiable Chauffeur Passport, offline credential caching, and instant re-dispatch/SOS controls **so that** I can board and travel safely even without cellular connectivity.

- **Technical Tasks:**
  1. Build real-time chauffeur matching feedback screen (`Finding your Cortege...`).
  2. Generate a unique 4-digit Two-Way Boarding PIN (`#7316`) linking rider and chauffeur prior to boarding.
  3. Display verified *Chauffeur Passport* credentials (`Sipho M.`, `Black Mercedes E-Class · CA 482-910`, `PRDP-WC-884920`) and implement *Cortege Pulse* (`localStorage` offline caching).
  4. Embed quick-action **`Cortege Continuity (Re-dispatch)`** and **`Guardian SOS`** buttons on the active dispatch card.
  5. Build live blue-route progress tracking (`Trip in progress — To Bellville, 14 min`).

| Driver Matching State | Boarding PIN `#7316`, Pulse & Continuity | Live Route Progress (`To Bellville`) |
| :---: | :---: | :---: |
| ![Finding Cortege](assets/05-finding-cortege.png) | ![Boarding PIN](assets/06-boarding-pin.png) | ![Trip Progress](assets/07-trip-bellville.png) |

##### User Story 3: Membership Assurance, Wallet Vouchers, Accessibility & Chauffeur Circle (Account & Loyalty Journey)
> **As a** returning executive or high-support rider, **I want to** manage my ZAR wallet and promo vouchers, configure non-clinical accessibility preferences, prioritise trusted chauffeurs, and claim automated service-recovery credits **so that** every trip matches my personal standards.

- **Technical Tasks:**
  1. Build the *Account & Membership* hub displaying wallet balance (`R350`), *Executive Privacy Mode*, and emergency Guardian contact configuration.
  2. Implement *Cortege Membership* (`Gold Tier · 680 Elegance Points`), *Priority Dispatch*, and automated *Cortege Service Recovery* (`R150` wallet compensation + `+100 Elegance Points`).
  3. Build the *Payments & Vouchers* module supporting ZAR wallet top-ups and voucher redemption (`WELCOME50`, `CORTEGE100`, `CAPE250`).
  4. Implement the *Cortege Access Passport* (`Mobility`, `Hearing support`, `Vision support`, `Calm ride`) sharing simple boarding instructions without medical diagnoses.
  5. Build *My Chauffeur Circle* (`Sipho M.`, `Lerato D.`, `Thabo K.`, `Andile P.`) and the gamified *Cape Town Passport* (`6 of 9 stamps`) in *My rides*.

| Account & Privacy Hub | Gold Membership & Service Recovery | ZAR Wallet & Voucher Redemption |
| :---: | :---: | :---: |
| ![Account Hub](assets/08-account-hub.png) | ![Membership and Recovery](assets/09-membership-recovery.png) | ![Payments and Vouchers](assets/10-payments-vouchers.png) |

| Cortege Access Passport | My Chauffeur Circle | My Rides & Cape Town Passport |
| :---: | :---: | :---: |
| ![Accessibility Passport](assets/11-accessibility-passport.png) | ![Chauffeur Circle](assets/12-chauffeur-circle.png) | ![My Rides Passport](assets/13-my-rides-passport.png) |

##### User Story 4: Chauffeur Prosperity, Compliance & Regulatory Fleet Command (Operations & Admin Journey)
> **As a** licensed career chauffeur and fleet operations administrator, **I want to** calculate net earnings after fuel and maintenance deductions, verify `PrDP / PRE` permits, and enforce NLTA compliance lockouts **so that** chauffeurs operate sustainably and unverified vehicles are blocked from dispatch.

- **Technical Tasks:**
  1. Build the Chauffeur Portal (`/driver`) displaying verified `PrDP` (`PRDP-WC-884920`) and `PRE` (`PRE-CPT-2026-0419`) operating licences alongside the *Fatigue & Maintenance Tracker*.
  2. Implement the dark-mode **Chauffeur Wallet & Prosperity** view (`R1 450` balance, instant `R500` payout) and **True Net Prosperity Calculator** (`60% net keep` after `R420` fuel, `R180` maintenance, and `15%` platform fee).
  3. Build the dark-mode **Chauffeur Live Dispatch Queue** (`Accept Dispatch / Decline` across *Arrival Assurance*, *FareLock*, and *GuestPass* trips) and **Chauffeur Account** hub (`Sipho M. · ★ 4.97`, `85% share`).
  4. Build the *Chauffeur Safety Centre* (`Trigger Safety SOS` and `Log Conduct Report`) and *Cortege Command Centre* (`/admin`) showing live system telemetry (`API & Socket.IO: OPERATIONAL`, `Database (Prisma): SQLITE_PRISMA_CONNECTED`).
  5. Implement the *Fleet Compliance Centre (NLTA / PrDP)* with instant administrative `Suspend` lockout controls.

| Chauffeur Passport & Fatigue | Chauffeur Safety Centre | True Net Prosperity Calculator |
| :---: | :---: | :---: |
| ![Chauffeur Passport](assets/16-chauffeur-passport.png) | ![Chauffeur Safety](assets/17-chauffeur-safety.png) | ![Chauffeur Prosperity](assets/19-chauffeur-prosperity.png) |

| Chauffeur Live Dispatch Queue (`Drive`) | Dark-Mode Chauffeur Account | Cortege Command Centre (`/admin`) |
| :---: | :---: | :---: |
| ![Chauffeur Dispatch Queue](assets/21-chauffeur-dispatch-queue.png) | ![Chauffeur Account](assets/20-chauffeur-account.png) | ![Command Centre](assets/18-command-centre.png) |

#### STAR Reflection — User Stories & Tasks
- **Situation:** B.E. Cortege serves three distinct user roles—riders, chauffeurs, and fleet administrators—across a 40-module functional blueprint. Without clear user stories anchored to specific human goals, the platform risked becoming a disconnected set of screens.
- **Task:** My task was to formulate four high-impact user stories covering booking assurance, boarding safety, loyalty/accessibility, and chauffeur/admin operations, break each down into five engineering tasks, and verify them through working UI workflows.
- **Action:** I structured each requirement using the standard *"As a [role], I want... so that..."* format and built corresponding React routes across `/home`, `/rides`, `/account`, `/driver`, and `/admin` backed by `localStorage` offline resilience and Express/Prisma persistence.
- **Result:** The four user stories and UI screenshots provide end-to-end visual proof from Cape Town route estimation (`V&A Waterfront → Bellville`, `24.3 km`) and `#7316` offline boarding PINs to loyalty/accessibility modules, chauffeur net-earnings calculators, and administrative fleet suspension controls. I learnt that user stories keep complex multi-role engineering focused on real user outcomes rather than isolated technical features.

---

### 5.3 Product Backlog & Relational Persistence

#### Primary Evidence — MoSCoW Prioritisation Matrix
| Priority | Backlog ID | Feature Module | Technical Layer | Status |
| :--- | :--- | :--- | :--- | :--- |
| **Must Have** | `PB-01` | Cape Town Map Dispatch, Fleet Tiers & Fare Estimation | `/web` React + Esri/Haversine | Completed |
| **Must Have** | `PB-02` | Two-Way Boarding PIN (`#7316`) & Cortege Pulse Offline Vault | `/web` `localStorage` | Completed |
| **Must Have** | `PB-03` | JWT Auth, Express REST API & Prisma SQLite Schema | `/server` Node/Express/Prisma | Completed |
| **Must Have** | `PB-04` | Chauffeur Passport (`PrDP`/`PRE`) & NLTA Compliance Lockout | `/driver` + `/admin` + `/api/admin` | Completed |
| **Should Have** | `PB-05` | Socket.IO Real-Time Dispatch, Continuity & Guardian SOS | `/server` Socket.IO | Completed |
| **Should Have** | `PB-06` | Fatigue & Maintenance Tracker + Prosperity Calculator | `/driver` | Completed |
| **Could Have** | `PB-07` | Membership, Vouchers, Access Passport, Chauffeur Circle & Cape Town Passport | `/account` + `/rides` + `/events` | Completed |
| **Won't Have (Now)** | `PB-08` | Live PayFast Banking Gateway & Live eNaTIS Government API | External Third-Party APIs | Deferred |

#### Relational Schema & Telemetry Evidence
- **Prisma ORM Models (`/server/prisma/schema.prisma`):** Defines structured entities for `User`, `Ride`, `ChauffeurProfile`, `WalletTransaction`, `Voucher`, and `SafetyIncident`.
- **Live System Health Proof:** Confirmed in the Command Centre screenshot (`assets/18-command-centre.png`: `API & Socket.IO: OPERATIONAL`, `Database (Prisma): SQLITE_PRISMA_CONNECTED`, `Intelligent Dispatch: ONLINE`).

#### STAR Reflection — Product Backlog
- **Situation:** Managing a 40-module product specification as a solo engineer required strict prioritisation so foundational booking, security, and database layers were completed before secondary luxury modules.
- **Task:** My responsibility was to classify requirements using the MoSCoW framework, align frontend views with relational database entities, and document verified system integration.
- **Action:** I separated core dispatch, boarding PINs, JWT/Zod validation, and Prisma persistence into *Must Have* items, deferred paid external payment/government APIs to future phases, and structured `/web` and `/server` cleanly inside `Emeritus-Dev/beCortege`.
- **Result:** Every user-facing portal maps cleanly to an underlying data model and API route, evidenced by the live `SQLITE_PRISMA_CONNECTED` indicator in the Command Centre. I learnt that MoSCoW prioritisation prevents gold-plating and ensures core transactional integrity comes first.

---

### 5.4 Sprint Backlog & Delivery Traceability

#### Primary Evidence — Sprint Traceability Matrix
| Sprint | Period | Sprint Goal | Key Deliverables & GitHub Commit Evidence | Status |
| :--- | :--- | :--- | :--- | :--- |
| **Sprint 1** | Oct 2026 | Discovery, UX Architecture & Core Rider Dispatch | 40-module blueprint, modular CSS3 system, Cape Town map & Haversine estimation, *Two-Way Boarding PIN*, *Cortege Pulse*, `netlify.toml` setup (`CHARTER-02`). | Completed |
| **Sprint 2** | Nov 2026 | Full-Stack Backend, Chauffeur Portal & Command Centre | Express.js REST API, Prisma ORM (`dev.db`), JWT/Zod validation, Socket.IO events, Chauffeur Portal (`/driver`), Command Centre (`/admin`) (`CHARTER-03`). | Completed |
| **Sprint 3** | Dec 2026 | Ecosystem Modules, Visual Polish & Cloud Deployment | Membership, Vouchers, Access Passport, Chauffeur Circle, Cape Town Passport, visual polish (`6bd5836`), production publish on `becortege.netlify.app` (`1 Dec 2026`) (`CHARTER-04`). | Completed |

#### STAR Reflection — Sprint Backlog
- **Situation:** Delivering a multi-role full-stack application alongside full-time WIL responsibilities required sequencing work into timeboxed monthly sprints so UI routing stabilised before backend integration.
- **Task:** My task was to plan, execute, and verify Sprints 1–3, maintaining clear traceability between sprint goals, GitHub commits, and Netlify deployments.
- **Action:** Sprint 1 established the core Rider booking and offline boarding experience; Sprint 2 introduced the `/server` Express/Prisma/Socket.IO stack and operational portals; Sprint 3 completed loyalty/accessibility/ecosystem features and executed a dedicated visual polish pass before publishing on 1 December 2026.
- **Result:** All 22 commits culminated in a cohesive live frontend on Netlify paired with a structured local backend. Reserving Sprint 3 for ecosystem modules and UI polish prevented premature styling tweaks during API wiring. I learnt that disciplined sprint sequencing turns complex solo builds into predictable milestones.

---

### 5.5 Weekly Agile Logbooks (1 Oct – 2 Dec 2026)

#### Primary Weekly Logbook Documents (`logbooks/`, 1 Oct – 2 Dec 2026)
| Week | Date Window | Weekly Logbook Document | Primary Focus |
| :--- | :--- | :--- | :--- |
| **Week 1** | `1 Oct – 2 Oct 2026` | [`logbooks/Logbook_Week01_01_Oct_to_02_Oct_2026.docx`](logbooks/Logbook_Week01_01_Oct_to_02_Oct_2026.docx) | WIL placement start, solo repo baseline & 40-module scope alignment. |
| **Week 2** | `5 Oct – 9 Oct 2026` | [`logbooks/Logbook_Week02_05_Oct_to_09_Oct_2026.docx`](logbooks/Logbook_Week02_05_Oct_to_09_Oct_2026.docx) | Cape Town map dispatch, fleet tiers & route fare estimation. |
| **Week 3** | `12 Oct – 16 Oct 2026` | [`logbooks/Logbook_Week03_12_Oct_to_16_Oct_2026.docx`](logbooks/Logbook_Week03_12_Oct_to_16_Oct_2026.docx) | Two-Way Boarding PIN (`#7316`), *Cortege Pulse* offline cache, Continuity/SOS & `netlify.toml`. |
| **Week 4** | `19 Oct – 23 Oct 2026` | [`logbooks/Logbook_Week04_19_Oct_to_23_Oct_2026.docx`](logbooks/Logbook_Week04_19_Oct_to_23_Oct_2026.docx) | Prisma schema design, API route planning & compliance prep. |
| **Week 5** | `26 Oct – 30 Oct 2026` | [`logbooks/Logbook_Week05_26_Oct_to_30_Oct_2026.docx`](logbooks/Logbook_Week05_26_Oct_to_30_Oct_2026.docx) | `/server` scaffold, Prisma/SQLite setup & portfolio structure alignment. |
| **Week 6** | `2 Nov – 6 Nov 2026` | [`logbooks/Logbook_Week06_02_Nov_to_06_Nov_2026.docx`](logbooks/Logbook_Week06_02_Nov_to_06_Nov_2026.docx) | Express REST API, Prisma SQLite persistence, JWT/Zod/Helmet & Socket.IO. |
| **Week 7** | `9 Nov – 13 Nov 2026` | [`logbooks/Logbook_Week07_09_Nov_to_13_Nov_2026.docx`](logbooks/Logbook_Week07_09_Nov_to_13_Nov_2026.docx) | Chauffeur Passport (`PrDP/PRE`), fatigue/maintenance tracker, prosperity calculator, dispatch queue & safety centre. |
| **Week 8** | `16 Nov – 20 Nov 2026` | [`logbooks/Logbook_Week08_16_Nov_to_20_Nov_2026.docx`](logbooks/Logbook_Week08_16_Nov_to_20_Nov_2026.docx) | Command Centre (`/admin`), NLTA compliance suspension controls & offline fallback hardening. |
| **Week 9** | `23 Nov – 27 Nov 2026` | [`logbooks/Logbook_Week09_23_Nov_to_27_Nov_2026.docx`](logbooks/Logbook_Week09_23_Nov_to_27_Nov_2026.docx) | Account hub, Gold Tier membership, vouchers, Access Passport, Chauffeur Circle & Cape Town Passport. |
| **Week 10** | `30 Nov – 2 Dec 2026` | [`logbooks/Logbook_Week10_30_Nov_to_02_Dec_2026.docx`](logbooks/Logbook_Week10_30_Nov_to_02_Dec_2026.docx) | Visual polish commit `6bd5836`, Netlify publish on `1 Dec 2026` & GitHub portfolio readiness through `2 Dec 2026`. |

#### STAR Reflection — Weekly Agile Logbooks
- **Situation:** Working solo across ten weeks from 1 October to 2 December 2026 created a risk of losing track of daily architectural decisions, blockers, and technical trade-offs.
- **Task:** My responsibility was to maintain structured weekly Agile logbooks recording taskboards, walkthrough questions, daily stand-ups, and retrospective improvements.
- **Action:** I recorded daily stand-up entries across each week aligned with my GitHub commit timeline, documenting both completed increments and prototype constraints (such as local SQLite execution and simulated tariff rates).
- **Result:** The ten weekly logbooks provide a granular week-by-week record linking daily engineering decisions directly to repository commits and live deployment timestamps. I learnt that honest Agile logging builds credible documentation and keeps solo execution accountable.

[⬆ Back to top](#navigation-index)

---

## 6. Evidence Limits & Original Source Documents

### 6.1 Evidence Limits & Prototype Boundaries
In accordance with academic integrity standards, this portfolio explicitly distinguishes verified implementation from simulated or unvalidated assumptions:
- **Frontend vs. Backend Hosting Boundary:** The React frontend (`/web`) is deployed live on Netlify (`becortege.netlify.app`). The Node.js/Express/Socket.IO/Prisma backend (`/server`) and SQLite database (`dev.db`) run in a local development environment (`SQLITE_PRISMA_CONNECTED`) and have not yet been deployed to a public cloud server or managed PostgreSQL instance.
- **Geospatial & Offline Simulations:** Cape Town map routing (`V&A Waterfront → Bellville`, `24.3 km`), Haversine fare estimation, GPS movement, and *Cortege Pulse* (`localStorage` boarding PIN `#7316` caching) demonstrate functional client-side engineering rather than paid Google Maps Platform routing or live commercial fleet GPS hardware.
- **Regulatory & Compliance Workflows:** *Chauffeur Passport* credentials (`PRDP-WC-884920`, `PRE-CPT-2026-0419`) and *NLTA/PrDP Fleet Compliance Lockouts* represent domain-accurate software rules and administrative controls; they are not integrated with live Department of Transport or eNaTIS government APIs.
- **Commercial & Financial Assumptions:** ZAR fare tariffs (`R127`–`R395`), promo vouchers (`WELCOME50`, `CORTEGE100`, `CAPE250`, `ELEGANCE500`), maintenance reserves (`R3400`), service-recovery credits (`R150`), and wallet top-ups operate on simulated wallet ledgers rather than live PayFast/Stripe payment gateways or signed fleet contracts.
- **Testing Scope:** Screenshots and commit logs verify functional user flows and local database connectivity; automated unit/load test suites and external security audits remain scheduled for future production hardening.

### 6.2 Charter & Weekly Logbook Documents (`docs/` & `logbooks/`)
- [`docs/Charter_01_Master_Venture_01_Oct_to_03_Dec_2026.docx`](docs/Charter_01_Master_Venture_01_Oct_to_03_Dec_2026.docx) — Master Entrepreneurial Charter (`01 Oct 2026 – 03 Dec 2026`)
- [`docs/Charter_02_Sprint1_Rider_Dispatch_12_Oct_to_16_Oct_2026.docx`](docs/Charter_02_Sprint1_Rider_Dispatch_12_Oct_to_16_Oct_2026.docx) — Sprint 1 Charter (`12 Oct 2026 – 16 Oct 2026`)
- [`docs/Charter_03_Sprint2_Backend_Chauffeur_Admin_23_Nov_to_27_Nov_2026.docx`](docs/Charter_03_Sprint2_Backend_Chauffeur_Admin_23_Nov_to_27_Nov_2026.docx) — Sprint 2 Charter (`23 Nov 2026 – 27 Nov 2026`)
- [`docs/Charter_04_Sprint3_Loyalty_Polish_Release_30_Nov_to_03_Dec_2026.docx`](docs/Charter_04_Sprint3_Loyalty_Polish_Release_30_Nov_to_03_Dec_2026.docx) — Sprint 3 Charter (`30 Nov 2026 – 03 Dec 2026`)
- [`logbooks/Logbook_Week01_01_Oct_to_02_Oct_2026.docx`](logbooks/Logbook_Week01_01_Oct_to_02_Oct_2026.docx) — Week 1 Logbook (`1 Oct – 2 Oct 2026`)
- [`logbooks/Logbook_Week02_05_Oct_to_09_Oct_2026.docx`](logbooks/Logbook_Week02_05_Oct_to_09_Oct_2026.docx) — Week 2 Logbook (`5 Oct – 9 Oct 2026`)
- [`logbooks/Logbook_Week03_12_Oct_to_16_Oct_2026.docx`](logbooks/Logbook_Week03_12_Oct_to_16_Oct_2026.docx) — Week 3 Logbook (`12 Oct – 16 Oct 2026`)
- [`logbooks/Logbook_Week04_19_Oct_to_23_Oct_2026.docx`](logbooks/Logbook_Week04_19_Oct_to_23_Oct_2026.docx) — Week 4 Logbook (`19 Oct – 23 Oct 2026`)
- [`logbooks/Logbook_Week05_26_Oct_to_30_Oct_2026.docx`](logbooks/Logbook_Week05_26_Oct_to_30_Oct_2026.docx) — Week 5 Logbook (`26 Oct – 30 Oct 2026`)
- [`logbooks/Logbook_Week06_02_Nov_to_06_Nov_2026.docx`](logbooks/Logbook_Week06_02_Nov_to_06_Nov_2026.docx) — Week 6 Logbook (`2 Nov – 6 Nov 2026`)
- [`logbooks/Logbook_Week07_09_Nov_to_13_Nov_2026.docx`](logbooks/Logbook_Week07_09_Nov_to_13_Nov_2026.docx) — Week 7 Logbook (`9 Nov – 13 Nov 2026`)
- [`logbooks/Logbook_Week08_16_Nov_to_20_Nov_2026.docx`](logbooks/Logbook_Week08_16_Nov_to_20_Nov_2026.docx) — Week 8 Logbook (`16 Nov – 20 Nov 2026`)
- [`logbooks/Logbook_Week09_23_Nov_to_27_Nov_2026.docx`](logbooks/Logbook_Week09_23_Nov_to_27_Nov_2026.docx) — Week 9 Logbook (`23 Nov – 27 Nov 2026`)
- [`logbooks/Logbook_Week10_30_Nov_to_02_Dec_2026.docx`](logbooks/Logbook_Week10_30_Nov_to_02_Dec_2026.docx) — Week 10 Logbook (`30 Nov – 2 Dec 2026`)

[⬆ Back to top](#navigation-index)
```[cite: 15, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26]

Once you paste and commit this `README.md`, create `assets/.gitkeep`, upload your screenshots into `assets/`, and remove the duplicate root `.png` files, every link in the file will line up cleanly.
