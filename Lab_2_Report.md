# Lab Assignment 02: Introduction to Jira & Software Project Management

**Course:** B.Tech (Agile Software Development - CSET-455)  
**Project:** AppCo Mobile App (Food Ordering Mobile Application)  
**Project Key:** `AMA`  
**Domain:** Mobile E-Commerce & On-Demand Services  

---

## 1. Summary of Jira Learnings & Core Functionalities

Jira Software is an industry-standard Agile project management platform designed to help software development teams plan, track, and release quality software. Through this lab assignment, we explored the core modules and capabilities of Jira:

- **Project Configuration & Schemes:** Jira allows customization of project settings, including unique key identifiers, lead assignment, issue type schemes (Epics, Stories, Tasks, Bugs, Sub-tasks), and custom permission settings.
- **Workflow & Lifecycle Management:** Workflows map physical development processes into digital status transitions (`To Do` ➔ `In Progress` ➔ `In Review` ➔ `Done`), ensuring strict state enforcement and visibility into active work.
- **Backlog & Sprint Planning:** Scrum and Kanban boards facilitate backlog refinement, story point estimation using Fibonacci sequence, and iterative sprint goal tracking.
- **Traceability & Issue Linking:** Jira links defects (Bugs) directly to affected user stories and technical dependencies (`is blocked by`, `relates to`), establishing end-to-end traceability.
- **Reporting & Dashboards:** Built-in analytics like Work Breakdown Structure (WBS) views, Velocity Charts, and Burndown Charts provide data-driven insights into project health and release readiness.

---

## 2. Project Overview & Scenario

### Scenario Context
You are the sole developer and project lead at **AppCo**, tasked with creating a cross-platform mobile application for online food ordering. The app enables users to browse nearby restaurants, select food items, customize orders, apply promotional discounts, and complete secure checkout with live delivery tracking.

### Project Details
- **Project Name:** AppCo Mobile App  
- **Project Key:** `AMA`  
- **Project Lead & Developer:** Dhruv Saini (dhruv.saini@appco.io)  
- **Target Releases:** `v1.0 MVP Release` (Oct 15, 2026), `v1.1 Enhancement` (Nov 30, 2026)  
- **Objectives:**
  1. Set up Jira project configuration, workflows, and issue type schemes.
  2. Plan Sprint 1 (`Mobile App Core MVP`) with 4 major Epics and 10 User Stories (26 Story Points).
  3. Manage issue resolution, linking, activity collaboration, and defect resolution.
  4. Construct a Work Breakdown Structure (WBS) to ensure 100% module coverage.

---

## 3. Work Breakdown Structure (WBS)

```
0.0 AppCo Food Ordering Mobile App (AMA)
 ├── 1.0 User Registration & Profile Management
 │    ├── 1.1 OTP Email/SMS Signup (AMA-1)
 │    ├── 1.2 User Profile & Saved Addresses (AMA-8)
 │    └── 1.3 Social Media Auth Integration (AMA-9)
 ├── 2.0 Food Menu & Search Engine
 │    ├── 2.1 Restaurant Category Grid (AMA-2)
 │    ├── 2.2 Food Item Search & Autocomplete (AMA-10)
 │    └── 2.3 Dietary Preference Filters (AMA-11)
 ├── 3.0 Order Placement & Checkout
 │    ├── 3.1 Cart State Management Redux (AMA-3)
 │    ├── 3.2 Checkout Screen & Address Selector (AMA-4)
 │    └── 3.3 Promo Code Discount Engine (AMA-5)
 └── 4.0 Payment Gateway & Order Tracking
      ├── 4.1 Credit Card Stripe SDK Integration (AMA-6)
      ├── 4.2 Firebase Push Notification Engine (AMA-7)
      └── 4.3 Live GPS Delivery Tracking (AMA-13)
```

---

## 4. Roles & Responsibilities Mapping

| WBS Module | Jira Issue Scope | Role / Lead | Developer | Status |
| :--- | :--- | :--- | :--- | :--- |
| **1.0 User Registration** | OTP Signup & User Profiles (`AMA-1`, `AMA-8`) | Project Lead | Dhruv Saini | IN PROGRESS |
| **2.0 Food Menu & Search** | Restaurant Categories & Search (`AMA-2`, `AMA-10`) | Full-Stack Dev | Dhruv Saini | IN PROGRESS |
| **3.0 Order Placement** | Redux Cart & Checkout Form (`AMA-3`, `AMA-4`, `AMA-5`) | Lead Developer | Dhruv Saini | IN REVIEW |
| **4.0 Payment & Tracking** | Stripe SDK & Push Alerts (`AMA-6`, `AMA-7`) | Systems Dev | Dhruv Saini | TO DO |
| **Faculty Assessment** | Academic Review & Evaluation | Faculty Evaluator | Sachin Kumar | EVALUATED |

---

## 5. Practical Implementation Tasks & Screenshots

### Task 1: Project Setup & Settings
- Configured Jira project **"AppCo Mobile App"** with key `AMA`.
- Created versions `v1.0 MVP Release` and `v1.1 Enhancement`.
- Defined issue types (`Epic`, `Story`, `Task`, `Bug`, `Sub-task`) and workflow transitions (`To Do` ➔ `In Progress` ➔ `In Review` ➔ `Done`).

![Task 1 - Project Setup](screenshots/lab2_task1_project_setup.png)

### Task 2: Project Planning & Execution
- Created 4 Epics representing major app components.
- Established **Sprint 1** (`Mobile App Core MVP`) with 26 story points.
- Populated user stories (`AMA-1` to `AMA-7`) assigned solely to **Dhruv Saini**.

![Task 2 - Planning & Execution](screenshots/lab2_task2_planning_execution.png)

### Task 3: Issue Management & Collaboration
- Logged critical bug `AMA-5` (*Fix Cart Total Calculation with Promo Code Discount*).
- Linked `AMA-5` to `AMA-4` (`is blocked by`) and `AMA-3` (`relates to`).
- Resolved defect and logged revision comments for code review.

![Task 3 - Issue Management](screenshots/lab2_task3_issue_management.png)

### Task 4: Work Breakdown Structure (WBS) & Analytics
- Formulated visual WBS hierarchy mapping software components to Jira work items.
- Analyzed Sprint 1 progress (65% completed, 26 Story Points, On Track for v1.0 release).

![Task 4 - WBS Diagram](screenshots/lab2_task4_wbs_diagram.png)

---

## 6. Summary of Learning & Reflection

By completing Lab Assignment 02, I gained practical experience in applying Agile project management principles using Jira Software Cloud as a single developer. Setting up the project for "AppCo Mobile App" demonstrated how breaking complex projects into Epics, User Stories, and Tasks provides personal workflow clarity. Enforcing issue linking ensures complete defect traceability, while WBS diagrams and Jira sprint metrics allow monitoring project health proactively.

---

## 7. Submission Checklist
- [x] Cover page with student and course metadata included
- [x] One-page summary of Jira learnings included
- [x] Project overview and WBS hierarchy documented
- [x] Task 1: Project Setup screenshot attached (`lab2_task1_project_setup.png`)
- [x] Task 2: Planning & Execution screenshot attached (`lab2_task2_planning_execution.png`)
- [x] Task 3: Issue Management screenshot attached (`lab2_task3_issue_management.png`)
- [x] Task 4: WBS Diagram screenshot attached (`lab2_task4_wbs_diagram.png`)
- [x] Generated PDF submission (`Lab_2_Submission_DhruvSaini.pdf`) and DOCX (`Lab_2_Submission_DhruvSaini.docx`)
