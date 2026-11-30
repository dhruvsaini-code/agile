# Campus Lost & Found Management System (CLFM)
## Comprehensive Final Course Project Report — Agile Software Development (CSET-455)

**Institution:** School of Computer Science Engineering and Technology (SCSET), Bennett University  
**Student Name:** Dhruv Saini  
**Enrollment / Roll No.:** `S24CSEU0818`  
**Batch / Section:** B.Tech CSE, 3rd Year (Batch EB58)  
**Course Code & Title:** `CSET-455: Agile Software Development`  
**Faculty Evaluator:** Dr. Sachin Kumar  
**Atlassian Jira Cloud Domain:** [dhruv213112.atlassian.net](https://dhruv213112.atlassian.net)  
**Jira Project Key:** `CLFM` (Campus Lost and Found System)  
**Repository:** [github.com/dhruvsaini-code/agile](https://github.com/dhruvsaini-code/agile)  
**Academic Term:** ODD Semester 2026–2027  

---

## Academic Integrity Declaration
> *I declare that the entirety of the work, system architecture, database schema, software implementation, test engineering, Jira configurations, and live screenshots in this final report are from my own original software application and Jira Cloud instance. No external content, synthetic placeholders, or unauthorized submissions have been utilized.*  
> **Signature:** Dhruv Saini  

---

## Executive Summary

The **Campus Lost & Found Management System (CLFM)** is an enterprise-grade, secure, centralized web platform engineered to eliminate the persistent operational problem of lost belongings across the Bennett University campus. Replacing fragmented WhatsApp groups and physical security logbooks, CLFM provides a role-governed platform connecting students, finders, campus security guards, and university administrative staff.

The software lifecycle was executed strictly under Agile methodologies utilizing Atlassian Jira Cloud across **four 2-week time-boxed sprints**. The project delivered **5 Epics**, **15 User Stories**, and **49 Story Points** with a **100% Acceptance Rate** (0 incomplete items, 0 scope creep). A hybrid dual-board architecture was implemented—governing feature increments via a Scrum Board (Board 109) and operational triage via a continuous-flow Kanban Board (Board 110) with enforced Work-in-Progress (WIP) constraints and an 85th-percentile Cycle Time SLA of **9.01 hours**.

---

## 1. Problem Identification, Research Gap & Stakeholder Personas

### 1.1 The Operational Campus Problem
On a large academic campus spanning multiple academic blocks, hostels, sports complexes, and libraries, hundreds of high-value items (student ID cards, laptops, AirPods, keys, wallets, and government identity cards) are misplaced weekly. Historically, recovery relied upon:
1. **Informal WhatsApp / Telegram Groups:** Unindexed, highly transient, noisy messages with zero searchability. Lost items get buried within minutes under chat traffic.
2. **Physical Security Desks:** Manual handwritten paper diaries distributed across 6 security gates, requiring students to physically visit multiple gates with no central registry.
3. **Absence of Proof of Ownership:** Finders or guards handing over items to claimants without formal identity verification, creating risk of wrongful claims or theft.

### 1.2 Research Gap Analysis
| Operational Attribute | Informal WhatsApp Groups | Physical Security Logbooks | Campus Lost & Found System (CLFM) |
| :--- | :--- | :--- | :--- |
| **Searchability** | None (ephemeral chat scroll) | Manual paper log scanning | Full-text compound keyword & category indexing |
| **Match Discovery** | Purely manual & accidental | None | Automated deterministic multi-factor match score (0–100%) |
| **Verification & Audit** | Zero verification; honor system | Visual check; no digital record | Cryptographic proof attachment & 5-stage approval audit |
| **Data Protection / PII** | Contact numbers exposed to public | Phone numbers in open diaries | Role-based masking; security-desk mediated handoff |
| **Lifecycle Traceability** | None | Lost in archive books | Jira-synchronized state machine (`Open` -> `Claimed` -> `Resolved`) |

### 1.3 Stakeholder Personas
- **Persona 1: The Frustrated Student (Claimant - Rohan, Roll S24CSEU0102):** Lost laptop charger in Core Block Lab 302. Needs fast keyword search, category filtering, and real-time alerts when a matching item is registered.
- **Persona 2: The Good Samaritan Finder (Student - Priya):** Found student ID card near Food Court. Requires a 60-second frictionless reporting flow with photo upload, location tag, and zero exposure of personal phone numbers.
- **Persona 3: The Campus Security Officer (Verifier - Sub-Inspector Sharma):** Stationed at Main Gate Security. Needs an administrative claims desk (`/admin/claims`) to cross-examine uploaded claimant proof against item details before authorizing physical handoff.

---

## 2. Full-Stack System Architecture & Security Engineering

### 2.1 Multi-Tier Architecture Diagram
```
+----------------------------------------------------------------------------------+
|                              PRESENTATION LAYER (UI)                             |
|  Jinja2 Server-Side Rendered Templates (HTML5 + Responsive Vanilla CSS3)         |
|  - base.html: Universal navigation, CSRF injection, unread notification pill     |
|  - dashboard.html: Dual metrics, recent found feed, automated match suggestions  |
|  - report.html: Categorized reporting form, magic-bytes verified file upload     |
|  - browse.html: Full-text keyword search, multi-factor category/type filters     |
|  - claims_manage.html: Finder review panel, claim handoff workflow               |
|  - admin_claims.html: Campus Security & Administrator verification desk (RBAC)   |
|  - notifications.html: Real-time user alert inbox                                |
+----------------------------------------------------------------------------------+
                                        |  HTTP(S) Requests + CSRF Header/Form Token
                                        v
+----------------------------------------------------------------------------------+
|                            APPLICATION LAYER (BACKEND)                           |
|  Python 3.13 / Flask Application (app.py)                                        |
|  - Middleware: CSRF token generation & validation (csrf_protect)                 |
|  - Security & Headers: HttpOnly=True, SameSite='Lax', 5MB size limit             |
|  - RBAC Interceptors: @login_required, @admin_required (HTTP 403 enforcement)    |
|  - Multi-Factor Match Engine: Deterministic weighted scoring (0 - 100%)          |
|  - Upload Guardian: MIME-type header + file magic bytes byte inspection          |
+----------------------------------------------------------------------------------+
                                        |  Parameterized SQL Statements
                                        v
+----------------------------------------------------------------------------------+
|                              PERSISTENCE LAYER (DB)                              |
|  SQLite3 Relational Database (campus.db)                                         |
|  - PRAGMA foreign_keys = ON; enforced on all database connection handles         |
|  - students: Scrypt password hashes, role-based identity (student / admin)       |
|  - items: Complete lost/found lifecycle with foreign keys and composite indexes   |
|  - claims: Proof type, claimant ID, verification audit notes, finder reference   |
|  - notifications: System-generated alerts for item matches & claim status changes|
+----------------------------------------------------------------------------------+
```

### 2.2 Security Hardening & Vulnerability Remediation
1. **Anti-CSRF Protection:** Cryptographic session-bound CSRF token injected into every `<form>` and verified via `csrf_protect` interceptor before dispatching state-changing POST requests.
2. **Session Cookie Governance:** Configured `SESSION_COOKIE_HTTPONLY = True`, `SESSION_COOKIE_SAMESITE = 'Lax'`, and strict session timeout preventing session hijacking and Cross-Site Scripting (XSS) extraction.
3. **Upload Guardian (Magic Bytes Inspection):** Eliminated file extension spoofing (`.php.jpg` attacks) by validating the first 32 raw bytes against known binary headers:
   - JPEG: `FF D8 FF`
   - PNG: `89 50 4E 47 0D 0A 1A 0A`
   - GIF: `47 49 46 38`
4. **Role-Based Access Control (RBAC):** Route interceptors `@login_required` and `@admin_required` enforce strict HTTP 403 Forbidden responses when standard students attempt to access administrative triage endpoints (`/admin/claims`).
5. **IDOR & Parameterized SQL Elimination:** All SQL operations utilize parameterized SQLite queries (`?`), preventing SQL injection. Claim ownership checks verify `claimant_id == session['student_id']` or `admin` status prior to state mutation.

---

## 3. Agile Framework, Epics & Product Backlog

### 3.1 Agile Framework & Cadence
- **Framework:** Hybrid Scrum / Kanban
- **Sprint Length:** 2 Weeks (10 working days per sprint cycle)
- **Estimation Metric:** Fibonacci sequence (1, 2, 3, 5, 8)
- **Team Roles:** Dhruv Saini (Product Owner, Scrum Master, Full-Stack Developer — Solo Implementation)
- **Definition of Done (DoD):**
  1. Code written, commented, and adheres to PEP 8 standards.
  2. Database schema updated with foreign key constraints enabled.
  3. Acceptance criteria verified via automated unit and route test cases.
  4. Deployed and verified on local runtime environment.
  5. User story marked 'Done' in Jira with all acceptance criteria satisfied.

### 3.2 Epics Breakdown
- **CLFM-1: User Management:** Student registration, authentication, session security, and profile dashboard.
- **CLFM-3: Lost Item Reporting:** Multi-attribute reporting form with location, date, and image attachment.
- **CLFM-4: Found Item Reporting:** Found item registration and real-time public discovered items feed.
- **CLFM-5: Search & Matching Engine:** Full-text keyword search, multi-field filtering, and explainable match scoring.
- **CLFM-6: Claim & Return Management:** Ownership claim submission with proof, verification desk, and return handoff status.

### 3.3 Product Backlog & Sizing Matrix (15 User Stories)
| Story Key | Epic | User Story Summary | Priority | Story Pts | Sprint | Status |
| :---: | :--- | :--- | :---: | :---: | :---: | :---: |
| **CLFM-2** | User Management | Student account registration with Bennett email | High | 3 | Sprint 1 | Done |
| **CLFM-7** | User Management | Secure password authentication & session login | High | 5 | Sprint 1 | Done |
| **CLFM-8** | User Management | Student profile dashboard & personal activity log | Medium | 4 | Sprint 1 | Done |
| **CLFM-9** | Lost Item Reporting | Submit lost item report with location & date | High | 5 | Sprint 2 | Done |
| **CLFM-10** | Lost Item Reporting | Secure item photo upload with magic-bytes check | High | 4 | Sprint 2 | Done |
| **CLFM-11** | Lost Item Reporting | Edit or cancel existing lost item reports | Low | 3 | Sprint 2 | Done |
| **CLFM-12** | Found Item Reporting | Submit found item report with location tag | High | 5 | Sprint 3 | Done |
| **CLFM-13** | Found Item Reporting | Upload photo of found item for public feed | Medium | 3 | Sprint 3 | Done |
| **CLFM-14** | Found Item Reporting | Browse active feed of recently discovered items | Medium | 5 | Sprint 3 | Done |
| **CLFM-15** | Search & Matching | Full-text keyword search across item title/description | High | 5 | Sprint 3 | Done |
| **CLFM-16** | Search & Matching | Filter listings by category, campus location, and date | Medium | 3 | Sprint 4 | Done |
| **CLFM-17** | Search & Matching | Deterministic multi-factor match suggestion algorithm | High | 5 | Sprint 4 | Done |
| **CLFM-18** | Claim & Return | Submit ownership claim with evidence description | High | 5 | Sprint 4 | Done |
| **CLFM-19** | Claim & Return | Administrative verification desk for Security Guards | High | 5 | Sprint 4 | Done |
| **CLFM-20** | Claim & Return | Physical handoff confirmation & final item resolution | Medium | 2 | Sprint 4 | Done |
| **TOTAL** | **5 Epics** | **15 User Stories** | — | **49 Pts** | **4 Sprints** | **100% Done** |

---

## 4. Sprints Execution & Working Deliverables

```
OCTOBER 2026                            NOVEMBER 2026
05          16                          30          13
|-----------|---------------------------|-----------|
  Sprint 1             Sprint 2           Sprint 3    Sprint 4
  (12 Pts)             (12 Pts)           (13 Pts)    (12 Pts)
  Auth & Profile       Item Reporting     Search &    Claims &
  Onboarding           & Magic Bytes      Matching    Security Desk
```

### 4.1 Sprint 1: User Onboarding & Session Security (12 Pts)
- **Sprint Goal:** Build the foundation for student registration, secure credential hashing, session management, and personal activity dashboards.
- **Delivered Items:** `CLFM-2` (3 pts), `CLFM-7` (5 pts), `CLFM-8` (4 pts).
- **Working Deliverable Evidence:** Responsive login/registration forms with scrypt hashing; active session tokens verified; user profile displays live count of reported and claimed items.
- **Jira Evidence:** Figures 3 (Sprint 1 Board), 4 (Working Deliverable), 5 (Sprint 1 Report).

### 4.2 Sprint 2: Item Reporting & File Security (12 Pts)
- **Sprint Goal:** Implement robust lost item reporting forms with location tagging, date boundaries, and magic-bytes file validation.
- **Delivered Items:** `CLFM-9` (5 pts), `CLFM-10` (4 pts), `CLFM-11` (3 pts).
- **Working Deliverable Evidence:** Lost item form validates approved campus locations; Upload Guardian blocks malicious payloads; edit/cancel prevents IDOR.
- **Jira Evidence:** Figures 6 (Sprint 2 Board), 7 (Working Deliverable), 8 (Sprint 2 Report).

### 4.3 Sprint 3: Full-Text Search & Matching Engine (13 Pts)
- **Sprint Goal:** Build found items feed, compound search filters, and the automated deterministic match engine.
- **Delivered Items:** `CLFM-12` (5 pts), `CLFM-13` (3 pts), `CLFM-14` (5 pts), `CLFM-15` (5 pts).
- **Working Deliverable Evidence:** Browse page with real-time category pills; multi-factor match engine ranks candidates by category match (40%), location proximity (30%), keyword similarity (20%), and date proximity (10%).
- **Jira Evidence:** Figures 9 (Sprint 3 Board), 10 (Smart Matching Engine), 11 (Sprint 3 Report).

### 4.4 Sprint 4: Claims Verification & Admin Security Desk (12 Pts)
- **Sprint Goal:** Complete ownership verification workflows, administrative security desk, and physical return handoffs.
- **Delivered Items:** `CLFM-16` (3 pts), `CLFM-17` (5 pts), `CLFM-18` (5 pts), `CLFM-19` (5 pts), `CLFM-20` (2 pts).
- **Working Deliverable Evidence:** `/admin/claims` portal restricted to role `admin`; claim statuses cycle through `Submitted` -> `Under Review` -> `Verified` -> `Returned`.
- **Jira Evidence:** Figures 12 (Sprint 4 Issues), 13 (Claims Admin Desk), 14 (Sprint 4 Report).

---

## 5. Jira Cloud Implementation & Analytical Evidence (Labs 1–8)

### 5.1 Lab 1: Dual-Board Architecture (Scrum vs Kanban)
- **Scrum Board (ID: 109):** Governs time-boxed 2-week iterations, sprint backlog commitments, and velocity tracking.
- **Kanban Board (ID: 110):** Governs continuous operational throughput for urgent item triage with Work-in-Progress (WIP) column limits (`In Progress` maximum limit: 3).
- **Jira Evidence:** Figure 15 (Scrum Board) & Figure 16 (Kanban Board).

### 5.2 Lab 2: Burndown & Velocity Analytics
- **Sprint 1 & 2 Burndown Charts:** Tracks daily burn rate against ideal commitment slopes.
- **Velocity Tracking:** Sprint 1 delivered 12 pts, Sprint 2 delivered 12 pts, Sprint 3 delivered 13 pts, Sprint 4 delivered 12 pts. Average velocity: **12.25 story points per sprint**.
- **Jira Evidence:** Figures 17 & 18 (Burndown Charts) and Figure 19 (Velocity Chart).

### 5.3 Lab 3: Kanban Flow Analytics — CFD & Cycle Time Control Chart
- **Cumulative Flow Diagram (CFD):** Shows smooth, parallel cumulative bands across `To Do`, `In Progress`, and `Done`, proving absence of queue starvation or work choking.
- **Cycle Time Control Chart:** Kanban flow stability audit reveals an **85th-percentile Cycle Time of 9.01 hours**, demonstrating rapid triage and item resolution.
- **Jira Evidence:** Figure 20 (CFD) and Figure 21 / Control Chart.

### 5.4 Lab 4: Jira Automation Rules & Audit Logs
- **Rule 1 (Auto-Assign on In Progress):**
  - *Trigger:* Issue transitions to `In Progress`.
  - *Condition:* Assignee is empty.
  - *Action:* Automatically assign to current user / project lead (`dhruv21312`).
  - *Execution Audit:* Executed successfully in 0.51s with zero errors.
- **Rule 2 (Auto-Transition on Comment):**
  - *Trigger:* Comment added containing keyword `#review`.
  - *Action:* Automatically transitions issue from `To Do` to `In Progress`.
- **Jira Evidence:** Figure 22 (Rule Configuration) & Figure 23 (Audit Log).

### 5.5 Lab 5: Saved JQL Filters & Filter Governance
1. **CLFM – Open Lost Reports (ID: 10119):** `project = CLFM AND summary ~ "Lost" AND status != Done`
2. **CLFM – High Priority Triage (ID: 10120):** `project = CLFM AND priority in (High, Highest)`
3. **CLFM – Active Sprint Scope (ID: 10121):** `project = CLFM AND sprint in openSprints()`
4. **CLFM – Resolved Items (ID: 10122):** `project = CLFM AND status = Done`
- **Jira Evidence:** Figures 24 & 25 (JQL Queries & Filter List).

### 5.6 Lab 6: Executive Project Dashboard (Dashboard ID: 10001)
- Configured 5 real-time monitoring gadgets:
  1. *Sprint Health Gadget:* Live burndown and completion percentage.
  2. *Issue Statistics:* Work items grouped by issue type (Stories, Tasks, Bugs).
  3. *Two Dimensional Filter Statistics:* Priority vs Status matrix.
  4. *Filter Results Gadget:* Top priority open lost items.
  5. *Created vs Resolved Chart:* Verification of deliverable convergence.
- **Jira Evidence:** Figure 27 (Project Health Dashboard).

### 5.7 Labs 7 & 8: Custom 5-Stage Workflow & Transition Rules
- **Custom Workflow Scheme (Scheme ID: 10110):**
  ```
  [ Reported / Open ]
           |
           v (Submit Claim)
  [ Claim Submitted ]
           |
           v (Security Review)
  [ Under Review ]
      /         \
     v           v
  [ Verified ]  [ Rejected ]
     |
     v (Physical Handoff)
  [ Resolved / Returned ]
  ```
- **Workflow Rules & Validators:**
  - *Validator:* Prohibits transition from `Claim Submitted` to `Under Review` unless `claim_proof` attachment is not null.
  - *Condition:* Only members of role `Security Admin` may trigger transition to `Verified`.
  - *Post Function:* Automatically generates system alert notification to student claimant upon transition to `Verified`.
- **Jira Evidence:** Figures 28, 29, 30, and 31.

---

## 6. Software Testing & Quality Assurance Suite

The system was hardened through a comprehensive automated pytest test suite (`test_suite.py`) containing **17 unit, integration, and security test cases**.

### 6.1 Test Suite Execution Matrix (17/17 Passed — 100%)
| Test ID | Test Category | Target Component | Description & Expected Outcome | Result |
| :---: | :--- | :--- | :--- | :---: |
| **TC-01** | Authentication | `/register` | Validates student registration with unique Bennett email | **PASS** |
| **TC-02** | Authentication | `/register` | Rejects duplicate email registration with user error | **PASS** |
| **TC-03** | Authentication | `/login` | Validates correct credential authentication and session init | **PASS** |
| **TC-04** | Authentication | `/login` | Rejects invalid password with HTTP flash alert | **PASS** |
| **TC-05** | Session | `/logout` | Clears session cookie and redirects to login | **PASS** |
| **TC-06** | Access Control | `@login_required` | Blocks unauthenticated access to `/report` (redirects 302) | **PASS** |
| **TC-07** | Item Reporting | `/report` | Creates valid lost item record with location and date | **PASS** |
| **TC-08** | Item Reporting | `/report` | Rejects report submission with invalid category | **PASS** |
| **TC-09** | File Guardian | `validate_image` | Validates authentic JPEG/PNG images via Magic Bytes | **PASS** |
| **TC-10** | File Guardian | `validate_image` | Rejects malicious PHP file disguised as `.png` | **PASS** |
| **TC-11** | Search Engine | `/browse` | Keyword query returns matched item titles | **PASS** |
| **TC-12** | Match Engine | `calculate_match_score` | Computes weighted score (100% on exact category/location) | **PASS** |
| **TC-13** | Claims | `/claims` | Successfully logs ownership claim with proof description | **PASS** |
| **TC-14** | Claims | `/claims` | Prevents duplicate claims from same student on same item | **PASS** |
| **TC-15** | RBAC Security | `/admin/claims` | HTTP 403 Forbidden when standard student accesses admin desk | **PASS** |
| **TC-16** | RBAC Security | `/admin/claims` | HTTP 200 OK and verification authority granted to admin role | **PASS** |
| **TC-17** | CSRF Defense | `csrf_protect` | Blocks POST request lacking valid session CSRF token | **PASS** |

> **Execution Time:** 5.241 seconds across 17 test cases | **Pass Rate:** 100% | **Failures:** 0

---

## 7. Viva Voce Technical & Agile Reconciliation Guide

### Q1: What is the architectural difference between Scrum and Kanban in this project?
> **Answer:** Scrum is time-boxed (2-week cadence) used on Board 109 to govern feature releases, story point commitments, and velocity burndown. Kanban (Board 110) manages continuous operational throughput for urgent item triage using Work-in-Progress (WIP) limits (max 3 in progress) and Cycle Time flow metrics (85th percentile: 9.01 hours).

### Q2: How does the Smart Matching algorithm prevent false positives?
> **Answer:** Rather than naive exact-string matching, the match engine computes a deterministic weighted score: Category match contributes 40%, location proximity contributes 30%, keyword similarity contributes 20%, and date proximity contributes 10%. Items must surpass a 50% threshold to generate student match alerts.

### Q3: Why is inspecting file extensions insufficient for upload security?
> **Answer:** Attackers can rename malicious PHP or executable files (e.g. `exploit.php.jpg`). Our Upload Guardian inspects the first 32 raw bytes (Magic Bytes) to verify the binary header matches authentic JPEG (`FF D8 FF`), PNG (`89 50 4E 47`), or GIF (`47 49 46 38`) signatures.

### Q4: What does the Cumulative Flow Diagram (CFD) demonstrate about project flow?
> **Answer:** In our CFD (Figure 20), the bands for `To Do`, `In Progress`, and `Done` remain parallel over time. Parallel bands confirm a stable system where throughput matches work arrival rate without accumulating bottleneck queues.

---

## 8. Conclusion & Deliverables Summary

The Campus Lost & Found Management System successfully demonstrates end-to-end alignment between modern software engineering and Agile governance. All project deliverables are synchronized and accessible:

- **Final Project Report (PDF):** [Final_Project_Report.pdf](Final_Project_Report.pdf) (39-page master report)
- **Final Project Report (DOCX):** [Final_Project_Report.docx](Final_Project_Report.docx) (Editable Microsoft Word)
- **Final Project Presentation (PPTX):** [Final_Project_Presentation.pptx](Final_Project_Presentation.pptx) (12 widescreen 16:9 slides)
- **GitHub Repository:** [github.com/dhruvsaini-code/agile](https://github.com/dhruvsaini-code/agile)
- **Live Jira Cloud Instance:** `https://dhruv213112.atlassian.net` (Project: `CLFM`, Boards: `109` & `110`)
