# CSET-455: Agile Software Development — Lab Assignment 10 Report
**Course:** B.Tech (CSE) Elective-II | **Semester:** ODD (2026-27) | **Institution:** Bennett University  
**Student Name:** Dhruv Saini | **Enrollment No:** S24CSEU0818 | **Faculty Evaluator:** Sachin Kumar  
**Jira Cloud Instance:** `dhruv213112.atlassian.net` | **Project:** Campus Event Management System (`CEMS`, ID: 10109)

---

## 1. Executive Summary & Lab Objectives
Lab Assignment 10 explores work item management and agile issue hierarchies using Atlassian Jira Cloud. The assignment focuses on the **Campus Event Management System (CEMS)**, where students view upcoming events, register, check real-time seat availability, and receive ticket confirmation.

### Core Objectives:
1. **Identify Default Issue Types & Configure Default:** Examine Jira's 3-level issue hierarchy (Epic, Story, Task, Bug, Sub-task) and configure Story as project default.
2. **Instantiate Core Hierarchy:** Create Epics (L2), Stories/Tasks/Bugs (L1), and Sub-tasks (L0) with complete metadata.
3. **Decompose Stories & Link Defect Work Items:** Decompose 6 user stories into technical sub-tasks and link software bugs using bi-directional `relates to` links.
4. **Advanced Search & Board Quick Filters:** Author custom JQL filters and deploy board quick filters on CEMS Kanban Board (ID: 113).
5. **Dashboard Analytics:** Deploy `Campus Event Management Dashboard` (ID: 10002) with Pie Charts, Two Dimensional Filter Statistics, and Created vs. Resolved velocity charts.

---

## 2. Issue Hierarchy & Project Architecture

| Issue Type | Hierarchy Level | Standard Agile Purpose | CEMS Implementation Example |
| :--- | :--- | :--- | :--- |
| **Epic** | Level 2 (Container) | Large body of work spanning sprints | `CEMS-1`: Campus Event Registration and Management |
| **Story** | Level 1 (Deliverable) | User need delivering functional value | `CEMS-2`: Register for a campus event successfully |
| **Task** | Level 1 (Deliverable) | Standalone technical engineering unit | `CEMS-8`: Create the event registration database table |
| **Bug** | Level 1 (Deliverable) | Defect or deviation from expected behavior | `CEMS-15`: Event registration count displays incorrectly |
| **Sub-task** | Level 0 (Child) | Decomposed technical implementation step | `CEMS-9`: Validate event capacity and registration count |

---

## 3. Story, Sub-task, and Defect Traceability Matrix

| Story Key | Functional Story Summary | Child Sub-task Key & Scope | Linked Defect (Bug) Key & Summary |
| :--- | :--- | :--- | :--- |
| **CEMS-2** | Register for a campus event successfully | `CEMS-9`: Validate event capacity & registration count | `CEMS-15`: Event registration count displays incorrectly |
| **CEMS-3** | View upcoming college events and schedules | `CEMS-10`: Responsive calendar grid & list UI | `CEMS-16`: Event date sorting renders past events |
| **CEMS-4** | Check real-time available seats for popular events | `CEMS-11`: WebSocket telemetry endpoint | `CEMS-17`: Race condition overbooking final seat |
| **CEMS-5** | Receive automated email confirmation with QR ticket | `CEMS-12`: SendGrid API transactional integration | `CEMS-18`: QR code attachments broken on mobile clients |
| **CEMS-6** | Filter campus events by category and department | `CEMS-13`: Category & department compound indexed search | `CEMS-19`: Department filter dropdown fails to refresh |
| **CEMS-7** | Cancel event registration and release seat reservation | `CEMS-14`: Atomic seat replenishment & rollback | `CEMS-20`: Seat count delayed increment after cancellation |

---

## 4. JQL Queries & Board Quick Filters

### Saved Custom JQL Filters:
1. **CEMS – All Stories:** `project = CEMS AND issuetype = Story` (Filter ID: 10125)
2. **CEMS – All Bugs:** `project = CEMS AND issuetype = Bug` (Filter ID: 10126)
3. **CEMS – High Priority Work Items:** `project = CEMS AND priority = High ORDER BY created DESC` (Filter ID: 10127)
4. **CEMS – In Progress Issues:** `project = CEMS AND status = "In Progress"` (Filter ID: 10128)
5. **CEMS – Linked Bugs to Stories:** `project = CEMS AND issuetype = Bug AND issueLinkType is not EMPTY` (Filter ID: 10129)

### Board Quick Filters (CEMS Board ID: 113):
- **Only Stories:** `issuetype = Story`
- **Only Bugs:** `issuetype = Bug`
- **High Priority:** `priority = High`
- **Assigned to Me:** `assignee = currentUser()`

---

## 5. Dashboard Analytical Metrics (Dashboard ID: 10002)
- **Work Items by Issue Type (Pie Chart):** Stories (30%), Bugs (30%), Sub-tasks (30%), Tasks (5%), Epics (5%).
- **Work Items by Priority (Pie Chart):** High (50%), Medium (35%), Low (15%).
- **Two Dimensional Filter Statistics:** Status (TO DO: 55%, IN PROGRESS: 35%, DONE: 10%) correlated against issue types.
- **Created vs. Resolved Chart:** Evaluates sprint startup velocity across 20 created items versus initial resolved deliverables.

---

## 6. Submission Sign-Off
- **Submitted by:** Dhruv Saini (Enrollment No: S24CSEU0818)
- **Faculty Evaluator:** Sachin Kumar
- **Submission Date:** *(Left blank per explicit instruction)*
