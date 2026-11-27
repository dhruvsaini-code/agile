# Lab Assignment 06: Agile Sprint Planning, Estimation and GitHub-Linked Delivery Tracking

**Course:** B.Tech (Agile Software Development - CSET-455)  
**Student Name:** Dhruv Saini | **Enrollment:** S24CSEU0818  
**Project:** HealthTracker App (Key: `HA`)  
**Jira Cloud Site:** https://dhruv213112.atlassian.net/jira/software/c/projects/HA/boards/72/backlog  
**Team Velocity:** 20 Story Points / 2-Week Sprint  

---

## Executive Summary & Objectives

This report documents the end-to-end execution of Agile Sprint Planning, relative Story Point estimation using Planning Poker, velocity-based capacity management, MoSCoW scope trade-offs, release tracking with hardening sprints, and Git-linked Definition of Done (DoD) for the **HealthTracker App** project directly configured inside Jira Software Cloud.

---

## Task 1: Product Backlog Creation & Relative Estimation with Story Points

### 1.1 Planning Poker & Baseline Sizing
- **Agreed Reference Story (Baseline '3'):** `HA-16` (Requirements Analysis & User Acceptance Specs) and `HA-18` (PostgreSQL Database Schema).
- **Scale:** Standard Fibonacci sequence (1, 2, 3, 5, 8, 13, 21).
- **Epics Created:**
  - `HA-13`: *Design & Discovery*
  - `HA-14`: *Core Platform & Cloud Architecture*
  - `HA-15`: *Quality Assurance, Hardening & Release*

### 1.2 Backlog Estimation Table

| Jira Key | Epic | User Story ('As a... I want... so that...') | Story Points | Assignee Skill/Role | Sizing Rationale |
| :--- | :--- | :--- | :---: | :--- | :--- |
| **HA-16** | Design & Discovery | As a Product Manager, I want to define core health tracking requirements, so that dev has clear criteria | **3** | Business Analyst | Reference baseline '3'; standard functional documentation & acceptance criteria. |
| **HA-17** | Design & Discovery | As a Mobile User, I want an intuitive and accessible UI/UX prototype, so that I can easily track metrics | **5** | UI/UX Designer | Comprehensive design system tokens, WCAG 2.1 AA accessibility, and Figma prototypes. |
| **HA-18** | Core Platform | As a Backend Engineer, I want to set up relational database schema, so that health data is safely stored | **3** | Developer 1 | Matches baseline '3'; table schemas, indexing, and migration scripts. |
| **HA-19** | Core Platform | As a Mobile Client, I want secure RESTful backend APIs for data sync, so that logs are reliably processed | **8** | Developer 2 | High complexity; JWT authentication, sync conflict resolution, security compliance. |
| **HA-20** | Core Platform | As a Mobile User, I want responsive dashboard and activity tracking screens, so that I can view daily stats | **8** | Developer 1 | Mobile UI architecture, state management, charting libraries, and local storage caching. |
| **HA-21** | Core Platform | As a System Architect, I want to integrate mobile frontend with backend sync APIs, so that data flows cleanly | **5** | Developer 2 | API client connection, offline queue handling, token refresh, and retry backoff logic. |
| **HA-22** | Quality & Release | As a QA Engineer, I want automated regression and end-to-end test suites, so that calculations are defect-free | **5** | QA Engineer | Appium/Cypress E2E test suites, Postman API collections, and regression coverage. |
| **HA-23** | Quality & Release | As a Product Team, I want to resolve critical priority defects and stabilize performance, so that app is ready | **3** | Dev 1 & Dev 2 | Targeted defect fixing buffer, memory leak profiling, and stabilization. |
| **HA-24** | Quality & Release | As a Release Manager, I want to bundle signed release builds and submit to App Store, so that users download | **2** | Release Mgr / QA | Store signing, privacy compliance manifest, store screenshots, and publishing. |
| **HA-25** | Core Platform | As a Health Enthusiast, I want daily push notification reminders & weekly wellness summaries, so that I stay motivated | **5** | Developer 2 | Nice-to-have push triggers; deferred to v1.1 backlog per MoSCoW scope agreement. |

**Estimation Consensus Discussion:**  
The most intensely debated stories during Planning Poker were **HA-19 (Backend Sync APIs)** and **HA-20 (Frontend Dashboard)**. Initial developer estimates fluctuated between 5 and 8 points. Due to cloud-synchronization edge cases (offline queueing, race conditions, biometric payload encryption), the team reached consensus on **8 Story Points** to reflect the true architectural risk.

---

## Task 2: Velocity-Based Sprint Planning (Team Velocity: 20 SP/Sprint)

The team of 5 (1 Business Analyst, 1 Designer, 2 Developers, 1 QA) operates on a 2-week Sprint cycle with a verified velocity of **20 Story Points**. Sprints are structured strictly respecting dependency sequence:

| Sprint Name | State / Timeline | Sprint Goal | Included Stories | Total Points | Capacity Adherence |
| :--- | :--- | :--- | :--- | :---: | :--- |
| **Sprint 1** | Active (Oct 1 - Oct 14) | **Discovery & Design Complete:** Finalize functional specs & high-fidelity UI prototypes | HA-16 (3 SP), HA-17 (5 SP) | **8 / 20 SP** | Under Capacity (40% load) |
| **Sprint 2** | Future (Oct 15 - Oct 28) | **Core Platform Ready:** Database schema, backend sync APIs, and mobile UI screens | HA-18 (3 SP), HA-19 (8 SP), HA-20 (8 SP) | **19 / 20 SP** | Optimal Capacity (95% load) |
| **Sprint 3** | Future (Oct 29 - Nov 12) | **Integration & QA Complete:** API integration, automated testing, defect fixes & release | HA-21 (5 SP), HA-22 (5 SP), HA-23 (3 SP), HA-24 (2 SP) | **15 / 20 SP** | Optimal Capacity (75% load) |
| **Sprint 4 (Hardening)** | Future (Nov 13 - Nov 26) | **Contingency Buffer & Hardening:** Production regression, store approval buffer | Zero new feature stories | **0 / 20 SP** | Hardening Contingency |

---

## Task 3: Responding to Deadline Change with MoSCoW Scope Trade-offs

### 3.1 Deadline Scenario
The client requested shipping the release **one full Sprint earlier** (by Sprint 3 instead of Sprint 4). In Scrum, compression cannot be achieved by forcing overtime or compressing QA testing.

### 3.2 MoSCoW Prioritization
- **Must-Have (MVP In-Scope - 37 SP):** Requirements (HA-16), UI/UX (HA-17), Database (HA-18), Backend APIs (HA-19), Frontend UI (HA-20), API Integration (HA-21), Testing (HA-22), Bug Fixes (HA-23), App Store Submission (HA-24).
- **Could-Have / Won't-Have (Deferred - 5 SP):** Push Notifications & Weekly Summaries (HA-25).

### 3.3 Trade-off Evaluation Table

| Strategy Option | Option Type | Effect on Timeline & Points | Associated Trade-off / Risk |
| :--- | :--- | :--- | :--- |
| **Option A: Add Contractor Developer** | Capacity Increase | Adds ~8-10 points capacity for Sprint 2 | High onboarding ramp-up cost, communication overhead (Brooks' Law), increased defect injection risk. |
| **Option B: Defer Push Notifications (HA-25)** | Scope Reduction (MoSCoW: Won't-Have for v1.0) | Frees 5 Story Points from final sprint | Feature ships in v1.1 update; core health tracking MVP ships 100% stable on the earlier date. |
| **Selected Decision: Blended Scope Trade-off** | Recommended Strategy | Releases MVP 1 Sprint earlier (Launch in Sprint 3) | Deliver zero-defect core MVP to client on time; scheduled push notification enhancement in v1.1. |

---

## Task 4: Release Tracking with Burndown, Burnup & Hardening Sprint

1. **Jira Release Configured:** `HealthTracker App v1.0` (Fix Version ID: 10000) attached to all in-scope stories (`HA-16` through `HA-24`).
2. **Hardening Sprint Buffer:** Sprint 4 represents a contingency buffer (~10% buffer sizing) strictly dedicated to defect remediation and store approval stabilization.
3. **Burndown / Burnup Analysis:** Tracking story points remaining against the ideal guideline gives real-time visibility. If the team drops behind pace, low-priority subtasks are shed immediately rather than compromising QA validation.

---

## Task 5: GitHub-Linked Definition of Done (DoD)

### 5.1 Verified Definition of Done Criteria
A story is only marked **'Done'** when:
1. **Branch Reference:** Git branch follows `feature/<issue-key>-<description>` (e.g. `feature/HA-19-backend-api-sync`).
2. **Code Review:** Minimum 1 peer code review approved on GitHub.
3. **Pull Request Merged:** PR reference linked and merged into `main` branch.
4. **Automated CI/CD Green:** Automated test suite and security linting passing with 85%+ coverage.
5. **QA Verification:** Feature verified on staging build.

### 5.2 Honest Velocity Discussion
Tying 'Done' to merged pull requests ensures story point burndowns reflect real code delivery rather than premature status changes in Jira. To protect against pull requests merged without thorough testing, the mandatory QA acceptance step ensures functional correctness before sprint closure.

---

## Practitioner Reflection: Velocity Planning vs. Fixed Durations

Planning by **velocity and relative story points** fundamentally shifts software engineering from speculative calendar guesswork to empirical, data-driven forecasting:
1. **Eliminating the Illusion of Precision:** Estimating in fixed days ignores hidden complexities and technical debt. Fibonacci story points capture relative complexity, uncertainty, and cognitive effort.
2. **Predictable Capacity Allocation:** Sizing sprints to the team's proven velocity (20 SP) prevents overburdening developers and enforces sustainable pace.
3. **Collaborative Scope Management:** When deadlines shift, MoSCoW prioritization empowers Product Owners and clients to make transparent scope vs. capacity trade-offs rather than sacrificing code quality.
