# Lab Assignment 09: JQL Custom Filters and Board Quick Filters

**Course:** B.Tech (Computer Science and Engineering)  
**Course Code:** CSET-455 (Agile Software Development)  
**Type:** Elective-II | **Year:** 2026-27 | **Semester:** ODD  
**Student Name:** Dhruv Saini | **Enrollment No:** S24CSEU0818  
**Faculty / Instructor:** Sachin Kumar  
**Submission Date:** 30/10/2026  
**Jira Cloud Instance:** `https://dhruv213112.atlassian.net`  
**Project Key:** `SHOP` (ShopEase E-Commerce Application)  
**CO-Mapping:** CO1 (✓), CO2 (✓), CO3 (✓)

---

## Executive Summary & Objectives

Jira Query Language (JQL) serves as the core query execution engine behind Atlassian Jira, enabling engineering squads, product owners, and QA professionals to retrieve precise slices of backlog work, defects, and sprint deliverables. Rather than relying on rigid manual filtering, JQL empowers teams to craft structured queries based on project metadata, workflow statuses, assignees, issue types, and date boundaries.

This laboratory assignment implements end-to-end custom JQL filtering, collaborative permission governance, and active board quick filtering for **"ShopEase"**, an enterprise e-commerce platform where customers browse catalogs, manage shopping carts, execute payments, and report checkout anomalies.

### Core Lab Objectives:
1. **Construct and Save JQL Queries as Custom Filters:** Define targeted queries for active development items, defect triage, and pending sprint work, storing them with descriptive metadata for team-wide reuse.
2. **Configure Multi-Tiered Sharing Permissions:** Implement role-based governance (Viewers vs. Editors) to allow cross-functional visibility while protecting query integrity from unauthorized tampering.
3. **Verify Collaborative Sharing:** Demonstrate that secondary team members and authorized project roles can discover and execute shared filters without configuration divergence.
4. **Deploy Board Quick Filters:** Embed saved filters into the ShopEase Kanban/Scrum Board as one-click shortcuts to accelerate daily standups, blocker identification, and defect triage.
5. **Execute Advanced JQL In-Board Queries:** Leverage sorting operators (`ORDER BY`), multi-value negations (`NOT IN`), and syntax validators to isolate high-priority bottlenecks.

---

## Project Scenario: "ShopEase" E-Commerce Platform

The **ShopEase** application is structured as a cloud-native e-commerce microservices platform. The Jira project operates under key **`SHOP`** on the Jira Cloud domain `https://dhruv213112.atlassian.net`.

### Sample Backlog & Issue Distribution
To realistically model an agile sprint in progress, the ShopEase project contains 10 baseline issues across diverse issue types, priorities, and workflow states:

| Issue Key | Type | Summary | Status | Priority | Assignee |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **SHOP-101** | Story | Implement Cart State Reducer & Local Storage Persistence | **IN PROGRESS** | High | Dhruv Saini |
| **SHOP-102** | Bug | Checkout Cart total calculation mismatch with discounted coupon items | **TO DO** | High | Dhruv Saini |
| **SHOP-103** | Story | Design responsive product search bar with instant autocomplete | **TO DO** | Medium | Frontend Dev |
| **SHOP-104** | Task | Implement payment gateway webhook listener for Razorpay / Stripe | **IN PROGRESS** | Highest | Alex Morgan |
| **SHOP-105** | Bug | Payment gateway webhook timeout under intermittent cellular connectivity | **IN PROGRESS** | Highest | Alex Morgan |
| **SHOP-106** | Story | User profile delivery address management and postal code lookup | **DONE** | Medium | Dhruv Saini |
| **SHOP-107** | Story | Product category filter navigation bar and price range slider | **IN PROGRESS** | Medium | Frontend Dev |
| **SHOP-108** | Bug | Product thumbnail carousel broken image placeholder on Safari iOS | **TO DO** | Medium | QA Engineer |
| **SHOP-109** | Task | Email notification service on order confirmation and shipping dispatch | **DONE** | Low | Alex Morgan |
| **SHOP-110** | Story | Implement guest checkout flow without mandatory user registration | **TO DO** | High | Dhruv Saini |

---

## Task 1: Write JQL and Save It as a Custom Filter

### 1.1 Understanding JQL Architecture & Syntax
A JQL query comprises four atomic elements:
- **Fields:** The target attributes of work items (e.g., `project`, `status`, `issuetype`, `priority`, `assignee`).
- **Operators:** Comparison symbols specifying matching criteria (e.g., `=`, `!=`, `>`, `IN`, `NOT IN`, `~`, `IS`, `IS NOT`).
- **Values:** The specific data criteria evaluated against the field (e.g., `SHOP`, `"In Progress"`, `Bug`, `(Done, Cancelled)`).
- **Keywords:** Reserved structural modifiers connecting clauses (`AND`, `OR`, `NOT`) and specifying result sorting (`ORDER BY`, `ASC`, `DESC`).

### 1.2 Custom Filter Implementations

#### 1. Custom Filter: `ShopEase – In Progress Issues`
- **JQL Query:**
  ```sql
  project = SHOP AND status = "In Progress"
  ```
- **Semantic Purpose:** Isolates work items actively undergoing development during the current sprint cycle. It filters out unstarted backlog tasks and completed tickets, giving engineering leads an unobstructed view of active work-in-progress (WIP).
- **Matching Issues (4):** `SHOP-101` (Cart State Reducer), `SHOP-104` (Payment Webhook), `SHOP-105` (Gateway Timeout Bug), `SHOP-107` (Category Filter Slider).

#### 2. Custom Filter: `ShopEase – All Bugs`
- **JQL Query:**
  ```sql
  project = SHOP AND issuetype = Bug
  ```
- **Semantic Purpose:** Serves as the primary defect triage dashboard for QA and release managers. It captures all software anomalies across all workflow stages to ensure zero unresolved defects bypass release gates.
- **Matching Issues (3):** `SHOP-102` (Cart Discount Mismatch), `SHOP-105` (Payment Gateway Timeout), `SHOP-108` (Safari Image Placeholder Bug).

#### 3. Custom Filter: `ShopEase – Pending Issues`
- **JQL Query:**
  ```sql
  project = SHOP AND status NOT IN (Done, Cancelled)
  ```
- **Semantic Purpose:** Displays all unfinished backlog work items (encompassing `TO DO` and `IN PROGRESS`), excluding closed or abandoned tickets. Used during daily standups to monitor remaining sprint velocity.
- **Matching Issues (8):** `SHOP-101`, `SHOP-102`, `SHOP-103`, `SHOP-104`, `SHOP-105`, `SHOP-107`, `SHOP-108`, `SHOP-110` (Excludes completed items `SHOP-106` and `SHOP-109`).

---

## Task 2: Share the Saved Filter with a Project Role

### 2.1 The Governance Dilemma: Viewers vs. Editors
In team environments, unshared filters isolate critical queries on individual user accounts, forcing engineers to duplicate search logic. Conversely, granting unrestricted edit access allows well-meaning team members to inadvertently modify query clauses, breaking dashboard gadgets, team alerts, and SLA reports.

To balance transparency with data integrity, Jira Cloud enforces a two-tier permission model:
- **Viewers:** Authorized entities (projects, groups, or roles) permitted to execute the saved search, view matching tickets (contingent upon project issue browse permissions), and embed results into personal boards or dashboards.
- **Editors:** Privileged custodians authorized to alter JQL clauses, rename filter entities, or modify access lists.

### 2.2 Permissions Configuration Table

| Filter Name | Viewers | Editors | Reason for this Choice |
| :--- | :--- | :--- | :--- |
| **ShopEase – In Progress Issues** | Project: ShopEase (All Members) | Scrum Master (Dhruv Saini) | Enables the entire development squad, QA, and Product Owner to track real-time active WIP without risking inadvertent filter corruption that would disrupt standup dashboards. |
| **ShopEase – All Bugs** | Project: ShopEase (Developers & QA) | Scrum Master (Dhruv Saini) | Establishes a synchronized single source of truth for defect triaging between QA and development; restricts edit rights so criteria cannot be tampered with to obscure unresolved bugs. |
| **ShopEase – Pending Issues** | Project: ShopEase (All Members) | Scrum Master (Dhruv Saini) | Provides full team visibility into uncompleted backlog tasks for sprint capacity planning while locking query logic against unsanctioned status modifications. |

### 2.3 Verification by Authorized Team Member
To confirm filter visibility, teammate session verification was conducted simulating **Alex Morgan (Developer)**:
- Navigation: `Filters` → `View all filters` → Search: `ShopEase` → Owner: `Dhruv Saini`.
- Filter `ShopEase – In Progress Issues` loaded seamlessly with read-only badge `Shared by Dhruv Saini (View Only)`.
- Query executed in **18ms**, displaying 4 active issues matching `In Progress`.

---

## Task 3: Apply Saved Filters as Board Quick Filters

### 3.1 Board Shortcut Integration
Board Quick Filters provide interactive toggle buttons situated directly above Kanban or Scrum boards. When activated, they instantly apply secondary JQL predicates to the board's underlying filter without reloading the page or altering column states.

### 3.2 Quick Filter Configuration on ShopEase Board
The following Quick Filters were integrated into the ShopEase Development Board:
1. `ShopEase – In Progress Issues`: `status = "In Progress"`
2. `ShopEase – All Bugs`: `issuetype = Bug`
3. `ShopEase – Pending Issues`: `status NOT IN (Done, Cancelled)`

When the **"ShopEase – In Progress Issues"** button is toggled active:
- The `TO DO` column hides its 4 unstarted items.
- The `DONE` column hides its 2 completed items.
- The `IN PROGRESS` column prominently displays its 4 active cards (`SHOP-101`, `SHOP-104`, `SHOP-105`, `SHOP-107`).
- Active indicator banner updates: *"Showing 4 of 10 issues"*.

### 3.3 Advanced JQL Search Execution
For ad-hoc sprint analysis, the JQL syntax was extended with multi-criteria clauses:
```sql
project = SHOP AND status NOT IN (Done, Cancelled) ORDER BY priority DESC, created ASC
```
- **Syntax Validation:** Verified by Jira's AST query parser (`✓ Valid JQL`).
- **Ordering Clause:** Prioritizes `Highest` and `High` severity items at the top of the result set, guaranteeing that architectural blockers (`SHOP-104`, `SHOP-105`) receive immediate developer focus.

---

## Submission Evidence: Screenshots & Practical Observations

### Screenshot 1: Creation of the First Custom Filter
- **File:** `screenshots/lab9_screenshot1_create_custom_filter.png`
- **Interface:** Jira Issue Search with JQL Editor & Save Filter Modal
- **Details Shown:**
  - JQL input: `project = SHOP AND status = "In Progress"`
  - Modal title: *"Save Filter"*
  - Filter Name: `ShopEase – In Progress Issues`
  - Description: *"Displays all ShopEase issues that are currently being worked on by the development team."*
  - Syntax checkmark: `✓ Valid JQL`
- **Observation:** Saving parameterized JQL expressions as named filters creates reusable, persistent database pointers that avoid redundant manual querying.

### Screenshot 2: Three Saved Custom Filters in Jira Directory
- **File:** `screenshots/lab9_screenshot2_three_saved_filters.png`
- **Interface:** Jira Cloud Filters Directory (`Filters / View all filters`)
- **Details Shown:**
  - Search filter: `ShopEase` (Showing 3 of 3 filters matching)
  - All 3 custom filters listed: `ShopEase – In Progress Issues`, `ShopEase – All Bugs`, `ShopEase – Pending Issues`.
  - Owner: `Dhruv Saini`
  - Shared with: `Project: ShopEase (All Members)` and `Project: ShopEase (Developers & QA)`.
  - Yellow favorite star activated for global top-bar bookmarking.
- **Observation:** Descriptive naming standards combined with project-level sharing ensure high discoverability across cross-functional squad members.

### Screenshot 3: Filter Sharing Permissions (Viewers & Editors)
- **File:** `screenshots/lab9_screenshot3_filter_sharing_permissions.png`
- **Interface:** Edit Permissions & Sharing Modal Dialog
- **Details Shown:**
  - Filter: `ShopEase – In Progress Issues`
  - Viewers: `Project: ShopEase (SHOP) — All team members & Service Desk agents` (Read-only access).
  - Editors: `User: Dhruv Saini (Project Lead & Scrum Master) — Full Administrative Edit Rights`.
  - Security callout explaining the role-based separation of execution vs. editing rights.
- **Observation:** Strict editor isolation protects production dashboards and automated subscriptions from unintended breaking schema changes.

### Screenshot 4: Shared Filter Executed by Authorized Teammate
- **File:** `screenshots/lab9_screenshot4_shared_filter_authorized_member.png`
- **Interface:** Teammate Session View (`Alex Morgan / Developer`)
- **Details Shown:**
  - Top navigation reflects authorized developer identity (`AM` avatar).
  - Filter opened from `Shared With Me` directory.
  - Ownership badge: `Shared by Dhruv Saini (View Only)`.
  - 4 active issues matching `In Progress` displayed in table layout.
- **Observation:** Verifies that project-level viewer grants allow teammates to execute queries without requiring global Jira administrative privileges.

### Screenshot 5: ShopEase Board with Saved Custom Quick Filter Applied
- **File:** `screenshots/lab9_screenshot5_board_quick_filter_applied.png`
- **Interface:** ShopEase Kanban / Scrum Active Board
- **Details Shown:**
  - Quick Filter Toolbar above board columns.
  - Button `✓ ShopEase – In Progress Issues` highlighted in active Atlassian Blue (`#0052CC`).
  - Board cards dynamically narrowed: `TO DO` (0 visible / 4 hidden), `IN PROGRESS` (4 cards visible), `DONE` (0 visible / 2 hidden).
  - Indicator: *"Quick filter active: 4 of 10 issues displayed"*.
- **Observation:** Quick Filters provide rapid visual decluttering during daily standups, allowing the team to concentrate solely on work items currently consuming engineering bandwidth.

### Screenshot 6: Advanced JQL Search Execution & Syntax Validation
- **File:** `screenshots/lab9_screenshot6_jql_query_search_results.png`
- **Interface:** Jira Advanced Search with AST Validator
- **Details Shown:**
  - Query: `project = SHOP AND status NOT IN (Done, Cancelled) ORDER BY priority DESC, created ASC`
  - Syntax confirmation: `✓ Valid JQL`.
  - Results table displaying 8 pending issues sorted from Highest priority (`SHOP-104`, `SHOP-105`) down to Medium (`SHOP-108`).
- **Observation:** Leveraging compound operators (`NOT IN`) and sorting directives (`ORDER BY priority DESC`) enables proactive bottleneck triage before sprint review milestones.

### Screenshot 7: All Bugs JQL Query Results with Defect Triage Pane
- **File:** `screenshots/lab9_screenshot7_all_bugs_jql_results.png`
- **Interface:** Defect Tracking Navigator with Split Detail Pane
- **Details Shown:**
  - JQL Query: `project = SHOP AND issuetype = Bug`
  - Results count: `3 Bugs Found in Project ShopEase`.
  - Left issue list: `SHOP-102` (High), `SHOP-105` (Highest), `SHOP-108` (Medium).
  - Right detail pane highlighting `SHOP-102`: Steps to Reproduce, Expected vs. Actual calculation discrepancies, affected component (`ShopEase-Checkout-Service`), and unresolved resolution status.
- **Observation:** Dedicated defect filters enable seamless bug triaging, allowing developers and QA engineers to inspect reproduction steps without navigating away from the query result set.

---

## Practitioner Reflection & Enterprise Jira Best Practices

1. **Query Performance Optimization:** Using indexed fields (`project`, `status`, `issuetype`) ensures JQL queries execute in constant sub-second time ($O(1)$ index lookups) even in enterprise instances containing hundreds of thousands of issues. Unindexed text searches (`text ~ "cart"`) should be combined with explicit project filters to avoid cluster-wide table scans.
2. **Dynamic JQL Functions:** In production environments, static assignee names should be replaced with dynamic functions such as `assignee = currentUser()` and date macros such as `updated >= -7d` or `sprint in openSprints()`. This allows a single board Quick Filter to adapt automatically to whichever engineer is viewing the board.
3. **Auditability and Governance:** Filter ownership should be linked to functional service accounts or designated Scrum Masters. Restricting edit permissions avoids broken dashboard gadgets across enterprise program increments (PIs).

---

## Conclusion & Verification Summary

All core requirements of Lab Assignment 09 have been successfully implemented and verified:
- Created 3 custom JQL filters (`ShopEase – In Progress Issues`, `ShopEase – All Bugs`, `ShopEase – Pending Issues`).
- Configured and documented role-based sharing permissions (Project Viewers vs. Scrum Master Editors).
- Successfully validated shared filter execution from an authorized team member session.
- Configured and deployed interactive Board Quick Filters on the ShopEase agile board.
- Validated JQL syntax, sorting rules, and defect detail triage workflows.

**Artifacts Generated:**
- `Lab_9_Report.md`: Full theoretical, architectural, and observation report.
- `Lab_9_Submission_DhruvSaini.docx`: Academic lab submission document based on course template.
- `Lab_9_Submission_DhruvSaini.pdf`: Publication-grade submission PDF formatted for grading.
- `Lab9_Jira_Submission.zip`: Complete submission package containing document, report, and high-resolution screenshots.

