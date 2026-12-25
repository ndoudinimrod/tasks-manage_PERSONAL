# 📋✅ Task Manager (Excel)

**🇬🇧 English** | [🇫🇷 Français](README.fr.md)

An interactive Excel workbook to structure daily work: one task register, automatic topic and domain detection, overdue and period tracking, and a dashboard that shows at a glance what is done and what remains. Built with formulas only, no macros.

> All data in the workbook is **fictitious** (a generic cybersecurity and compliance workload) and serves only to illustrate the structure.

![Dashboard](dashboard.png)
![summary](summary.png)
![Task list](task-list.png)

## 🎯 Key features

- **Single task register** (`LIST TASKS`): one row per task, with status, priority, attribution, completion and due dates, requester, evolution and notes. Capacity: about 1,300 tasks.
- **Automatic topics**: the topic is read from the text before the colon in the task name (`INTERNAL AUDIT: Review controls`). Tasks without a colon fall under `OTHERS`.
- **Automatic domains**: each topic is mapped to a domain (GovSec, SOC, Awareness, etc.) through a lookup table in `OPTIONS`.
- **Overdue and period tracking**: every open task is classified as Overdue, This week, Next week, This month, Later, Recurring or No date, based on `TODAY()`.
- **Recurring tasks**: enter text such as `EVERYDAY` or `EVERY WEEK` in the date columns and the task is tracked as recurring.
- **Colour-coded statuses**: To do, In progress, On hold, Done, Cancelled / obsolete and Delegated, with a dedicated highlight for overdue items.
- **Dashboard**: 10 key figures and 4 charts (status, tasks by period, top 5 topics, tasks by domain).
- **Summary matrix**: tasks by domain and priority, with completion rate.

## 🏗️Workbook structure

| Sheet | Purpose |
|---|---|
| `SUMMARY` | Matrix of tasks by domain and priority (HIGH / MEDIUM / LOW), totals and % done |
| `DASHBOARD` | Key figures and charts |
| `LIST TASKS` | The register: the only sheet where tasks are entered |
| `DATA` | Calculation sheet feeding the dashboard charts (do not edit) |
| `RESOURCES` | Reference table of useful tools and sites (placeholders in this version) |
| `DOMAIN OWNERS` | Lead, backup and observer per domain (placeholders in this version) |
| `OPTIONS` | Status, priority and domain lists, plus the topic-to-domain mapping |
| `Description` | In-workbook overview |

## ▶️ Quick start

1. Open `Task_Manager_Template.xlsx` in Excel 365 or Excel 2021.
2. In `LIST TASKS`, replace the sample rows with your own tasks. Start each task name with `TOPIC:` to get automatic grouping.
3. Pick a status and a priority, then fill the dates (`ATTRIBUTION DATE`, `DUE DATE`, `DATE DONE`).
4. Do not type in the calculated columns `TOPICS`, `Domain`, `OVERDUE` and `PERIOD`.
5. When you introduce a new topic, open `OPTIONS` and make sure column `K` gives it the right domain (see the note below).
6. Open `DASHBOARD` and `SUMMARY`: everything updates automatically.

## ⚠️ Good to know

- **Topic-to-domain mapping**: column `J` of `OPTIONS` lists the topics in order of first appearance and column `K` holds the domain of each one. If you insert a task with a brand-new topic above existing rows, the order in `J` can shift, so check that `K` still lines up.
- **Dates**: the sample dates are fixed, while overdue and period indicators depend on today's date. Figures on the screenshots are as of 24 December 2026 and will change as time passes.

## 🛠️ Stack technique

![Excel](https://img.shields.io/badge/Microsoft_Excel-217346?style=flat&logo=microsoft-excel&logoColor=white)

## ⚙️ Compatibility

Requires **Excel 365 or Excel 2021** (dynamic arrays and functions such as `XLOOKUP`, `UNIQUE`, `FILTER`, `SORT`, `LET`). Older Excel versions and LibreOffice earlier than 24.8 do not support these functions.

## 👤 Author

**Nimrod NDOUDI** — [LinkedIn](https://www.linkedin.com/in/nimrod-ndoudi) · [Portfolio](https://ndoudinimrod.github.io/) 

## License

Add the license of your choice (for example MIT) before publishing.
