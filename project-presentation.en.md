# Task Manager

**Excel · Formula-driven · No macros · Personal productivity**

## The problem

When starting a new role, tasks arrive from many people and in many forms: emails, meetings, audits, recurring duties. A plain to-do list does not show what is overdue, who asked for what, or how the workload is spread across topics.

## The solution

A single Excel register where each task is typed once. The workbook detects the topic from the task name, assigns a domain, flags overdue and upcoming tasks, and feeds a dashboard that makes the workload visible at a glance.

## How it works

- **One register**: status, priority, attribution, due and completion dates, requester, evolution and notes for every task.
- **Automatic classification**: the text before the colon in the task name becomes the topic, and a lookup table turns each topic into a domain.
- **Time awareness**: every open task is placed in a period (overdue, this week, next week, this month, later, recurring or undated) from today's date.
- **Dashboard**: 10 key figures and 4 charts covering status, periods, top topics and domains, plus a summary matrix by domain and priority.
- **Recurring duties**: typing `EVERYDAY` or `EVERY WEEK` in a date column is enough to track a routine task.

## Design choices

- Formulas only, so the file stays portable, auditable and safe to open in a corporate environment.
- A controlled vocabulary (6 statuses, 3 priorities, 14 domains) keeps the data clean and the charts reliable.
- Dynamic-array functions (`XLOOKUP`, `UNIQUE`, `FILTER`, `SORT`, `LET`) replace manual lists, so adding a task never requires touching the dashboard.

## Result

A reusable personal productivity tool, delivered with a fictitious cybersecurity and compliance workload of 45 tasks to demonstrate the structure.

## Skills demonstrated

Advanced Excel modelling, dynamic arrays, dashboard design, workload and priority management, documentation.

**Links**: GitHub repository (to add) · Download the template · [Portfolio](https://ndoudinimrod.github.io)

*All data shown is fictitious.*
