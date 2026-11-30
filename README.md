# CSET-455: Agile Software Development — Laboratory Submissions

**Institution:** Bennett University (Times of India Group)  
**School:** School of Computer Science Engineering and Technology  
**Student Name:** Dhruv Saini  
**Enrollment Number:** S24CSEU0818  
**Program:** B.Tech Computer Science & Engineering (Elective-II)  
**Academic Year:** 2026–2027 (ODD Semester)  
**Course Code:** CSET-455  
**Faculty Evaluator:** Sachin Kumar  
**Atlassian Jira Cloud Domain:** `https://dhruv213112.atlassian.net`

---

## Repository Overview

This repository contains official laboratory reports, submission documents (`.pdf`, `.docx`, `.pptx`), and submission bundles (`.zip`) for **CSET-455: Agile Software Development**. All experiments have been executed and verified on Atlassian Jira Cloud.

---

## Term Course Project: Campus Lost & Found Management System (CLFM)

**Project Title:** Campus Lost & Found Management System  
**Keys / Board IDs:** Jira Key `CLF` / `CLFM` • Scrum Board `109` • Kanban Board `110` • Dashboard `10001`  
**Scope:** 4 Sprints, 5 Epics, 15 User Stories, 49 Story Points Delivered (100% Acceptance Rate)

| Project Deliverable | Format | Direct Repository Link | Description |
| :--- | :---: | :--- | :--- |
| **Final Presentation (PPT)** | `.pptx` | [Campus_Lost_Found_Agile_Final_Presentation.pptx](Campus_Lost_Found_Agile_Final_Presentation.pptx) | **12 widescreen (16:9) slides** covering executive summary, dual-board architecture, CFD/velocity charts, automation, custom workflows, security tests, and viva guide. |
| **Official Mini-Project Report (Template)** | `.docx` | [Campus_Lost_Found_Mini_Project_Report.docx](Campus_Lost_Found_Mini_Project_Report.docx) | **Bennett University Mini-Project Report format** adhering strictly to `Mini Project Report Template (1).docx` (Declaration, Acknowledgement, Abstract, Ch 1–5, Tables 1–3, Figures 1–8). |
| **Official Mini-Project Report (PDF)** | `.pdf` | [Campus_Lost_Found_Mini_Project_Report.pdf](Campus_Lost_Found_Mini_Project_Report.pdf) | Publication-grade 14-page PDF matching the Bennett University template with high-resolution diagrams, tables, and test matrix. |
| **Phase 2 Comprehensive Report** | `.pdf` | [Project_Phase_2_Submission_Dhruv_Saini.pdf](Project_Phase_2_Submission_Dhruv_Saini.pdf) | **39-page master report** adhering strictly to Bennett University SCSET evaluation guidelines (Product Backlog, Sprints 1–4, Labs 1–8 coverage, Jira evidence). |
| **Phase 2 Editable Report** | `.docx` | [Project_Phase_2_Submission_Dhruv_Saini.docx](Project_Phase_2_Submission_Dhruv_Saini.docx) | Full editable Microsoft Word report with all embedded high-resolution Jira screenshots and tables. |
| **Phase 1 Inception Report** | `.pdf` | [Project_Phase_1_Submission_Dhruv_Saini.pdf](Project_Phase_1_Submission_Dhruv_Saini.pdf) | **8-page Phase 1 report** covering Problem Identification, Research Gap, Client Discovery, and User Personas. |
| **Phase 2 Evaluation Form** | `.docx` | [Agile_Phase2_Evaluation_Report_Dhruv_Saini.docx](Agile_Phase2_Evaluation_Report_Dhruv_Saini.docx) | Formal academic evaluation report sheet with student declaration and lab-by-lab verification checklist. |

---

## Lab Assignments Index

| Lab No. | Topic / Experiment Name | Key Deliverables & Reports | Status |
| :---: | :--- | :--- | :---: |
| **02** | Introduction to Jira Software, Project Spaces & Work Item Creation | [Lab 2 Report](Lab_2_Report.md) • [PDF](Lab_2_Submission_DhruvSaini.pdf) • [DOCX](Lab_2_Submission_DhruvSaini.docx) • [ZIP](Lab2_Jira_Submission.zip) | Completed |
| **04** | Kanban Board Configuration, WIP Limits & Workflow Transitions | [Lab 4 Report](Lab_4_Report.md) • [PDF](Lab_4_Submission_DhruvSaini.pdf) • [DOCX](Lab_4_Submission_DhruvSaini.docx) • [ZIP](Lab4_Jira_Kanban_Submission.zip) | Completed |
| **06** | Scrum Sprint Planning, Backlog Estimation & Story Point Velocity | [Lab 6 Report](Lab_6_Report.md) • [PDF](Lab_6_Submission_DhruvSaini.pdf) • [DOCX](Lab_6_Submission_DhruvSaini.docx) • [ZIP](Lab6_Jira_Sprint_Planning_Submission.zip) | Completed |
| **09** | JQL Custom Filters, Filter Governance & Board Quick Filters | [Lab 9 Report](Lab_9_Report.md) • [PDF](Lab_9_Submission_DhruvSaini.pdf) • [DOCX](Lab_9_Submission_DhruvSaini.docx) • [PPTX](Lab_9_Submission_DhruvSaini.pptx) • [ZIP](Lab9_Jira_Submission.zip) | Completed |
| **10** | Jira Issue Types, Sub-tasks Decomposition & Bi-directional Issue Linking | [Lab 10 Report](Lab_10_Report.md) • [PDF](Lab_10_Submission_DhruvSaini.pdf) • [DOCX](Lab_10_Submission_DhruvSaini.docx) • [PPTX](Lab_10_Submission_DhruvSaini.pptx) • [ZIP](Lab10_Jira_Submission.zip) | Completed |

---

## Experiment Summaries

### Lab 02: Introduction to Jira Software
- Basic workspace setup, company-managed vs. team-managed project creation.
- Initial issue creation, user account setup, and project settings configuration.

### Lab 04: Kanban Board Configuration & WIP Limits
- Implementation of Kanban board columns (`Backlog`, `Selected for Development`, `In Progress`, `Done`).
- Configuration of Work-in-Progress (WIP) constraints to minimize context switching and prevent pipeline bottlenecks.

### Lab 06: Scrum Sprint Planning & Story Point Estimation
- Backlog creation, sprint backlog prioritization, and Fibonacci story pointing.
- Sprint lifecycle management from planning to active sprint execution and velocity burndown tracking.

### Lab 09: JQL Custom Filters & Board Quick Filters
- Construction of reusable Jira Query Language (JQL) queries:
  - `project = EC AND status = "In Progress"`
  - `project = EC AND issuetype = Bug`
  - `project = EC AND status NOT IN (Done, Cancelled)`
- Multi-tiered filter sharing governance (Project Viewers vs. Scrum Master Editors).
- Integration of custom filters as interactive Board Quick Filters on active sprint boards.

### Lab 10: Jira Issue Types, Sub-tasks & Issue Linking
- Project: **Campus Event Management System (CEMS)** (`https://dhruv213112.atlassian.net`).
- Default issue type configuration (Story).
- 3-level issue hierarchy: Epic (`CEMS-1`), Stories (`CEMS-2`–`CEMS-7`), Task (`CEMS-8`), Sub-tasks (`CEMS-9`–`CEMS-14`), and Defect Bugs (`CEMS-15`–`CEMS-20`).
- Bi-directional defect linkage (`relates to` / `is blocked by`) for end-to-end quality traceability.
- Executive Dashboards with Pie Charts (Types & Priorities), Two Dimensional Matrix Statistics, and Created vs. Resolved velocity burndown charts.

---

## Course Outcome (CO) Mapping

- **CO1:** Understand and apply Agile methodologies, values, principles, and frameworks (Scrum and Kanban).
- **CO2:** Utilize Agile project management and collaboration platforms (Atlassian Jira Software Cloud).
- **CO3:** Plan, estimate, and execute sprints, monitor burndown metrics, govern JQL filters, and manage defect lifecycles.
