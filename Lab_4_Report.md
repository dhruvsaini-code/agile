# Lab Assignment 04: Jira Kanban Board for Software Project Management

**Course:** B.Tech (Agile Software Development - CSET-455)  
**Project:** Customer Churn Project (CCP)  
**Domain:** Customer Success & Client Onboarding  

---

## Executive Summary

This report documents the setup, execution, and analysis of a Jira Kanban board designed for a **Customer Success Team** managing new client onboarding from signup to full activation. The goal of this implementation is to minimize client onboarding cycle time, enforce work-in-progress (WIP) constraints to prevent bottlenecks, measure throughput using Kanban metrics, and establish continuous improvement workflows to reduce client churn.

---

## Task 1: Kanban Board Setup & Configuration

### Objectives
1. Create and configure a Jira Kanban project named **"Customer Churn Project"** (Key: `CCP`).
2. Establish value-stream column stages representing client onboarding progression.
3. Configure swimlanes to categorize issues by Assignee / Issue Type.

### Configuration Details
- **Board Columns:**
  - `Backlog / Signups`: New client signup requests pending onboarding intake.
  - `Setup & Config`: Active technical configuration, API key generation, and account provisioning (In Progress).
  - `Done`: Fully activated client accounts with completed training.
- **Swimlane Categorization:** Grouped by **Assignee** (and Issue Type) to ensure clear task ownership across customer success managers.

![Task 1 - Kanban Board Setup](screenshots/task1_kanban_board_setup.png)

---

## Task 2: Visualize Workflow & Value Stream

### Objectives
1. Define the end-to-end value stream from client signup to full activation.
2. Populate the Kanban board with customer onboarding work items.
3. Track issue progression across workflow stages.

### Work Items Created
- **CCP-1:** `Onboard Client Acme Corp` (Category: Onboarding, Priority: High) -> *Stage: Setup & Config*
- **CCP-2:** `Configure API Keys & Webhooks` (Category: Technical, Priority: Highest) -> *Stage: Setup & Config*
- **CCP-3:** `Conduct Client Training Workshop` (Category: Training, Priority: Medium) -> *Stage: Backlog / Signups*
- **CCP-4:** `Account Activation & Handover` (Category: Activation, Priority: Low) -> *Stage: Done*

![Task 2 - Visualize Workflow](screenshots/task2_visualize_workflow.png)

---

## Task 3: Manage Work-In-Progress (WIP) Limits

### Objectives
1. Set column WIP limits to prevent overburdening the onboarding team.
2. Monitor WIP limit adherence and identify bottlenecks.
3. Demonstrate WIP limit enforcement and alert triggers.

### WIP Configuration & Enforcement
- **WIP Limit Set:** Maximum **2 issues** in the `Setup & Config` (In Progress) column.
- **Bottleneck Scenario:** When 3 active items (`CCP-1`, `CCP-2`, `CCP-6`) were placed into `Setup & Config`, Jira automatically highlighted the column header in **red/amber** with a **WIP: 3 / 2 MAX (EXCEEDED)** banner.
- **Action Taken:** Prioritized technical assistance to clear `CCP-2` to restore WIP limit compliance and maintain flow efficiency.

![Task 3 - Manage WIP Limits](screenshots/task3_manage_wip_limits.png)

---

## Task 4: Kanban Metrics & Flow Analysis

### Key Performance Indicators (KPIs)
- **Average Lead Time:** `4.2 Days` (Time elapsed from client signup to complete account activation).
- **Average Cycle Time:** `1.8 Days` (Time spent actively in `Setup & Config`).
- **Weekly Throughput:** `14 Client Onboardings / Week`.
- **WIP Efficiency:** `92%`.

### Metrics & Cumulative Flow Diagram (CFD)
The Cumulative Flow Diagram below illustrates smooth, parallel band expansion across `Backlog`, `Setup & Config`, and `Done`, confirming consistent throughput without long-term stagnation.

![Task 4 - Kanban Metrics](screenshots/task4_kanban_metrics.png)

---

## Task 5: Continuous Improvement & Waste Elimination

1. **Waste Elimination (Muda):**
   - *Waiting Waste:* Automated API key provisioning (`CCP-7`) to eliminate waiting periods between signup and technical setup.
   - *Rework Waste:* Standardized client onboarding checklists (`CCP-8`) to eliminate configuration errors.
2. **Process Optimization:**
   - Enforced a WIP limit of 2 items per onboarding engineer to focus on fast ticket closure.
   - Reduced overall client onboarding lead time from **6.0 Days** down to **4.2 Days** (30% reduction).

![Task 5 - Continuous Improvement](screenshots/task5_continuous_improvement.png)

---

## Submission Checklist
- [x] Task 1: Kanban Board Setup screenshot included (`task1_kanban_board_setup.png`)
- [x] Task 2: Visualize Workflow screenshot included (`task2_visualize_workflow.png`)
- [x] Task 3: Manage WIP Limits screenshot included (`task3_manage_wip_limits.png`)
- [x] Task 4: Kanban Metrics screenshot included (`task4_kanban_metrics.png`)
- [x] Complete report and screenshots archived in `Lab4_Jira_Kanban_Submission.zip`
