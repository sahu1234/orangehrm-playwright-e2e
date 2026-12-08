# OrangeHRM Open Source (Starter Edition)

**OrangeHRM Starter** is a free, open-source Human Resource Management System (HRMS) designed for small businesses and growing teams. Used by over 5 million active users worldwide, it provides essential HR functionality with zero licensing fees.

---

## Key Details & Licensing

* **Official Edition Name:** OrangeHRM Starter
* **License:** GNU General Public License v3.0 (GPL-3.0)
* **Source Code Repository:** [github.com/orangehrm/orangehrm](https://github.com/orangehrm/orangehrm)
* **Cost:** Free (no license fees; self-hosting incurs standard server/infrastructure costs)
* **Developer:** OrangeHRM Inc. (Founded in 2005)

---

## Core Modules & Features

1. **HR Administration**
   * Role-based access control (Admin, Supervisor, and Employee Self-Service / ESS roles).
   * Organization structure setup, job titles, pay grades, and work shifts.
2. **Employee Information Management (PIM)**
   * Centralized employee database storing personal details, job history, emergency contacts, and custom fields.
   * Corporate directory for quick employee lookups.
3. **PTO / Leave Management**
   * Automated leave requests, multi-level approval workflows, and balance tracking.
   * Configurable leave types, accrual rules, and holiday calendars.
4. **Time & Attendance Tracking**
   * Punch-in / punch-out web and mobile attendance logging.
   * Project-based timesheets and billable hours tracking.
5. **Recruitment (ATS)**
   * Job vacancy creation, applicant tracking, resume management, and interview scheduling.
6. **Performance Management**
   * 180-degree performance reviews, KPI definitions, and standardized evaluation cycles.
7. **Reporting & Analytics**
   * Pre-built and customizable reports covering headcount, turnover, attendance, and leave balances.
8. **Mobile App (iOS & Android)**
   * Companion app for employees to clock in/out, submit PTO requests, and check leave balances on the go.
9. **REST API (v2)**
   * OAuth 2.0 authenticated API supporting integrations across Admin, PIM, Leave, Time, Attendance, and Recruitment modules.

---

## Deployment Options

| Option | Description | Best For |
| :--- | :--- | :--- |
| **Self-Hosted (On-Premise / Cloud VM)** | Download the source package or use the official Docker image to host on your own Linux/Windows infrastructure. Provides full access to source code and database. | Teams with IT support wanting full data control and heavy code customization. |
| **Starter on the Cloud** | Free managed cloud environment hosted by OrangeHRM with zero technical setup and periodic upgrades. | Small teams wanting immediate setup without managing servers. |

---

## Technical Requirements (Self-Hosted)

* **Web Server:** Apache HTTP Server 2.2+ (with `mod_rewrite` enabled)
* **Backend Language:** PHP (7.4+ / 8.x depending on the specific 5.x release)
* **Database:** MySQL 5.5+ or MariaDB 5.5+
* **Containerization:** Official `Dockerfile` and Docker Compose support available for rapid deployment.

---

## Open Source (Starter) vs. Commercial (Advanced)

* **Starter (Open Source):** Covers core HR operations, basic 180° reviews, leave/time tracking, and basic ATS. Community-supported via GitHub and forums.
* **Advanced (Commercial):** Adds 360° performance feedback, compensation & salary benchmarking, employee engagement surveys, onboarding workflows, and dedicated 24/7 vendor support.
