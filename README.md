# 🏫 School Management System (SMS)

> A modern, secure and AI-assisted **School Management Platform** built with **Java 25**, **Spring Boot 4.2.x** and **Angular 22**.
> Manage admissions, students, staff, classes, timetables, attendance, exams, report cards, fees and parent communication, all in one place. 🚀

👨‍💻 **Created and authored by [Asoh Yannick](#-author)**, Full Stack Java Developer (Spring Boot, Angular & Flutter).

![Java](https://img.shields.io/badge/Java-25-orange?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.2.x-6DB33F?logo=springboot&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16+-336791?logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-Cache-DC382D?logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Ready-2496ED?logo=docker&logoColor=white)
![Angular](https://img.shields.io/badge/Angular-22-DD0031?logo=angular&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue)

---

## 📑 Table of Contents

1. [📖 Overview](#-overview)
2. [🎯 Business Requirements](#-business-requirements)
3. [🧰 Tech Stack](#-tech-stack)
4. [🏗️ Architecture](#️-architecture)
5. [📂 Project Structure](#-project-structure)
6. [⚙️ Getting Started](#️-getting-started)
7. [🔧 Configuration](#-configuration)
8. [🗄️ Database Migrations (Flyway)](#️-database-migrations-flyway)
9. [🔐 Security & Data Privacy](#-security--data-privacy)
10. [🤖 AI Features (Spring AI)](#-ai-features-spring-ai)
11. [📚 API Documentation](#-api-documentation)
12. [🧪 Testing](#-testing)
13. [🐳 Docker](#-docker)
14. [🤝 Developer Onboarding & Contribution Guide](#-developer-onboarding--contribution-guide)
15. [🩹 Troubleshooting](#-troubleshooting)
16. [🗺️ Roadmap](#️-roadmap)
17. [👨‍💻 Author](#-author)
18. [📄 License](#-license)

---

## 📖 Overview

SMS centralises everything a nursery, primary or secondary school, college or group of schools needs to run day to day: admissions, student records, staff, classes and subjects, timetables, attendance, exams, grading, report cards, fees, communication with parents, and more. It replaces paper registers, scattered spreadsheets and chat groups with a single, auditable and secure platform, for one school or several.

| Actor | 🎭 What they do |
|---|---|
| 🛡️ **Super Admin** | Configures the whole system, manages schools (tenants), roles and global settings |
| 🏫 **School Admin / Principal** | Manages the school, staff, classes, terms, reports and approvals |
| 🗂️ **Registrar** | Handles admissions, student records, transfers and transcripts |
| 👩‍🏫 **Teacher** | Takes attendance, records marks, sets homework, writes remarks, messages parents |
| 🧑‍🏫 **Head of Department / Class Teacher** | Oversees a department or class, reviews results and discipline |
| 🧑‍🎓 **Student** | Views timetable, homework, attendance, results and announcements |
| 👨‍👩‍👧 **Parent / Guardian** | Follows one or more children: attendance, grades, fees, messages |
| 💰 **Accountant / Bursar** | Manages fee structures, invoices, payments, refunds and finance reports |
| 📚 **Librarian** *(optional)* | Manages the library catalogue, loans and returns |
| 🚌 **Transport Officer** *(optional)* | Manages routes, vehicles, drivers and student transport |
| 🩺 **School Nurse** *(optional)* | Records health information and incidents |

---

## 🎯 Business Requirements

> 📝 This section is the **source of truth** for the product scope. Each module maps to a package/feature in the backend and a feature area in the Angular app. Mark items with ✅ when done. More modules will be added later.

### 🔐 1. Authentication & Authorization
- [ ] Email/password login with **JWT** access + refresh tokens 🔑
- [ ] Optional **Google sign-in** through Firebase Authentication 🔵
- [ ] Account activation by invitation (staff, parents) and forgot / reset password flow (email via Resend) 📧
- [ ] **Role-based access control (RBAC)**: `SUPER_ADMIN`, `SCHOOL_ADMIN`, `REGISTRAR`, `TEACHER`, `STUDENT`, `PARENT`, `ACCOUNTANT`, `LIBRARIAN`, `TRANSPORT_OFFICER`, `NURSE`
- [ ] Method-level security (`@PreAuthorize`) and data-scope rules (a teacher sees **only their own classes**, a parent sees **only their own children**, a student sees **only their own records**)
- [ ] Account lock after repeated failed logins, logout and token revocation
- [ ] Optional 2FA (future)

### 👤 2. Users & Profiles
- [ ] Create, update, search and deactivate users
- [ ] Profile: name, photo, contact details, language, time zone
- [ ] Staff profile with qualifications, subjects taught and contract details
- [ ] Notification preferences per user
- [ ] Profile photos and documents (MinIO) 🖼️
- [ ] Bulk import/export of students, staff and parents (CSV / Excel)

### 🏛️ 3. School & Academic Structure
- [ ] Schools / campuses (optional multi-tenancy)
- [ ] Academic years, terms / semesters and holidays 📅
- [ ] Levels / grades (e.g. Form 1 to Upper Sixth), classes and streams
- [ ] Departments and subjects, with subject-to-class assignment
- [ ] Class teacher and subject teacher allocation
- [ ] Rooms, labs and facilities
- [ ] Branding: logo, colours, school stamp and signature (for documents)

### 📝 4. Admissions & Student Records
- [ ] Online application form with document upload (birth certificate, previous reports)
- [ ] Application lifecycle: `SUBMITTED → UNDER_REVIEW → ACCEPTED / WAITLISTED / REJECTED → ENROLLED`
- [ ] Entrance exam or interview scheduling
- [ ] Student record: personal data, guardians, medical notes, emergency contacts
- [ ] Class placement, promotion to the next level and repetition
- [ ] Transfers in and out, withdrawals and graduation
- [ ] Unique student ID / matricule generation
- [ ] Sibling linking and parent-to-many-children relationships

### 🗓️ 5. Timetable & Scheduling
- [ ] Weekly timetable per class, teacher and room
- [ ] Conflict detection (teacher, room or class double-booked)
- [ ] Substitute teachers and cover lessons
- [ ] Exam timetable and invigilation roster
- [ ] School calendar: events, holidays, meetings, sports days 🎉

### ✅ 6. Attendance
- [ ] Daily or per-period attendance for students (`PRESENT`, `ABSENT`, `LATE`, `EXCUSED`)
- [ ] Absence justification by parents, with document upload
- [ ] Staff attendance and leave requests
- [ ] Automatic alert to parents when a child is absent 🔔
- [ ] Attendance reports and chronic-absence detection

### 📖 7. Curriculum, Lessons & Homework
- [ ] Syllabus and scheme of work per subject and level
- [ ] Lesson plans and teaching resources (MinIO)
- [ ] Homework / assignments with due dates and attachments
- [ ] Student submissions (files and text), teacher feedback and marks
- [ ] Learning materials shared with a class
- [ ] Late-submission policy

### 🧠 8. Examinations & Grading
- [ ] Assessments: continuous assessment, tests, mock and final exams
- [ ] Grading scales, grade boundaries and weighted assessment categories
- [ ] Marks entry by teachers with validation (min/max, absent, excused)
- [ ] **Mark lock and approval workflow**: teacher → head of department → principal
- [ ] Automatic computation of averages, ranks and class positions
- [ ] Grade-change audit trail (who changed what, and when)
- [ ] Exam results release control (hidden until approved)

### 🧾 9. Report Cards & Transcripts
- [ ] Configurable report card templates per level or school
- [ ] Teacher and principal remarks, behaviour and skills ratings
- [ ] Automatic **PDF report card generation**, stored in MinIO 📄
- [ ] Bulk generation per class with download as a ZIP
- [ ] Academic transcripts and certificates (with unique verification ID)
- [ ] Parent access to published report cards only

### 💳 10. Fees & Finance
- [ ] Fee structures per level, term and student category (scholarship, sibling discount)
- [ ] Invoice generation, instalments and due dates
- [ ] Online payments via a payment gateway (e.g. **Stripe**) 💵 and manual payments (cash, bank, mobile money)
- [ ] Receipts and invoices (PDF) stored in MinIO 🧾
- [ ] Discounts, scholarships, penalties and refunds
- [ ] Outstanding balance tracking and automatic reminders
- [ ] Idempotent payment handling and webhooks
- [ ] Income, expense and fee-collection reports

### 💬 11. Communication & Notifications
- [ ] Transactional emails via **Resend** (invitation, absence alert, report card ready, fee reminder, payment receipt)
- [ ] In-app notifications 🔔
- [ ] Announcements to the whole school, a level, a class or selected parents
- [ ] Parent-teacher messaging with moderation rules
- [ ] Parent-teacher meeting booking
- [ ] SMS / WhatsApp and push notifications (future)

### 🎭 12. Discipline & Welfare
- [ ] Behaviour records: merits, demerits and incidents
- [ ] Disciplinary actions and parent notification
- [ ] Counsellor notes (restricted access)
- [ ] Health records, allergies and medical incidents (restricted, encrypted) 🩺
- [ ] Safeguarding reports with strict confidentiality

### 📚 13. Library *(optional)*
- [ ] Book catalogue with categories and copies
- [ ] Loans, returns, renewals and reservations
- [ ] Overdue alerts and fines
- [ ] Member cards (students and staff)

### 🚌 14. Transport *(optional)*
- [ ] Routes, stops, vehicles and drivers
- [ ] Student-to-route assignment and transport fees
- [ ] Pick-up / drop-off logs
- [ ] Live tracking integration (future)

### 🏠 15. Hostel & Inventory *(optional, future)*
- [ ] Boarding rooms, beds and allocation
- [ ] Inventory and asset register (equipment, uniforms, books)

### 👥 16. Human Resources & Payroll *(optional, future)*
- [ ] Staff contracts, leave balances and approvals
- [ ] Payroll and payslips (PDF)
- [ ] Teacher workload and performance appraisal

### 🤖 17. AI-Powered Features (Spring AI)
- [ ] Draft report card comments for teachers (always reviewed before publishing) ✍️
- [ ] Lesson plan and quiz generator for teachers
- [ ] Homework feedback suggestions for teachers
- [ ] Natural-language search over school policies and handbooks for staff and parents 💬
- [ ] At-risk student detection (attendance, grades, behaviour) *(future)*
- [ ] Timetable optimisation suggestions *(future)*

### 📊 18. Reporting & Analytics
- [ ] Enrolment, attendance and promotion statistics
- [ ] Academic performance by subject, class, teacher and term
- [ ] Fee collection, arrears and revenue dashboards
- [ ] Teacher and staff reports
- [ ] Statutory / ministry reports
- [ ] Export to CSV / Excel / PDF

### 🛠️ 19. System Administration
- [ ] Manage roles, permissions and system settings
- [ ] Configurable grading scales, languages, currencies and email templates
- [ ] **Audit logs** of every sensitive action, such as grade changes, role changes, student record edits and refunds (who changed what, and when) 📜
- [ ] Data backup and retention policies
- [ ] Year-end rollover: promote students and create the next academic year
- [ ] SSO integration settings (future)

### 🧱 20. Non-Functional Requirements
- [ ] **Security**: OWASP Top 10, input validation, rate limiting, CORS, secrets from environment
- [ ] **Privacy**: encryption of sensitive fields, least-privilege access, GDPR-style export/erasure, and extra care for minors' data (e.g. COPPA, FERPA where applicable)
- [ ] **Performance**: Redis caching, pagination, indexed queries
- [ ] **Reliability**: transactional admissions, grading and payments, idempotent operations
- [ ] **Accessibility**: WCAG 2.2 AA and keyboard navigation
- [ ] **Internationalisation**: multi-language UI and localised dates and currencies
- [ ] **Observability**: structured logging, Actuator health and metrics
- [ ] **Quality**: ≥ 80 % unit-test coverage on services
- [ ] **Scalability**: stateless API, horizontally scalable via Docker

### ➕ 21. Future Modules *(to be added)*
- [ ] _Reserved for upcoming business requirements_

---

## 🧰 Tech Stack

| Layer | 🔧 Technology | 🎯 Purpose |
|---|---|---|
| ☕ Language | **Java 25** | Core language |
| 🌱 Framework | **Spring Boot 4.2.x** | Application framework |
| 🛡️ Security | **Spring Security + JWT** | AuthN / AuthZ |
| 🔵 Social login | **Firebase** | Google authentication (optional) |
| 🐘 Database | **PostgreSQL** | Primary datastore |
| 🛫 Migrations | **Flyway** | Versioned schema changes |
| ⚡ Cache | **Redis** | Caching & rate-limit counters |
| 🗂️ Storage | **MinIO** (S3-compatible) | Student documents, photos, homework, report cards, receipts |
| 💳 Payments | **Stripe** (optional) | Online fee payments and refunds |
| 📧 Email | **Resend API** | Transactional email |
| 🤖 AI | **Spring AI** | Teacher assistant & content tools |
| 📘 API docs | **OpenAPI / Swagger UI** (springdoc) | Interactive documentation |
| ✂️ Boilerplate | **Lombok** | Reduce getters/setters/builders |
| 🧪 Testing | **JUnit 6 + Mockito** | Unit & slice tests |
| 🐳 DevOps | **Docker / Docker Compose** | Local & deployment environments |
| 🅰️ Frontend | **Angular 22** | Admin, teacher, student and parent portals |
| 🔨 Build | **Maven** (wrapper included) | Build & dependencies |

---

## 🏗️ Architecture

```
                    ┌──────────────────────────────┐
                    │        Angular 22 SPA        │
                    │ (Admin/Teacher/Student/Parent)│
                    └──────────────┬───────────────┘
                                   │ HTTPS + JWT
                    ┌──────────────▼───────────────┐
                    │     Spring Boot 4.2 API      │
                    │  Controller → Service →      │
                    │  Repository (+ DTO/Mapper)   │
                    └───┬─────┬─────┬─────┬────────┘
        ┌───────────────┘     │     │     └───────────────┐
 ┌──────▼─────┐  ┌────────────▼┐ ┌──▼─────────┐   ┌───────▼────────┐
 │ PostgreSQL │  │    Redis    │ │   MinIO    │   │ External APIs  │
 │  + Flyway  │  │   (cache)   │ │  (files)   │   │ Resend·Firebase│
 └────────────┘  └─────────────┘ └────────────┘   │ Stripe·AI LLM  │
                                                  └────────────────┘
```

**Layered design:** `controller` (HTTP) → `service` (business rules, transactions) → `repository` (Spring Data JPA) → `entity` (database). Data crosses the API boundary only as `dto` objects, converted by `mapper` classes.

---

## 📂 Project Structure

```
school-management-system/
├── 📁 .mvn/                          # Maven wrapper config
├── 📁 src/
│   ├── 📁 main/
│   │   ├── 📁 java/com/asohComplex/sms/
│   │   │   ├── 📁 config/            # Security, CORS, Redis, MinIO, OpenAPI, Stripe, AI beans
│   │   │   ├── 📁 constant/          # Enums & constants (roles, attendance/application status, etc.)
│   │   │   ├── 📁 controller/        # REST controllers (thin, no business logic)
│   │   │   ├── 📁 dto/               # Request / response objects
│   │   │   ├── 📁 entity/            # JPA entities
│   │   │   ├── 📁 exception/         # Custom exceptions + global exception handler
│   │   │   ├── 📁 mapper/            # Entity ⇄ DTO mappers
│   │   │   ├── 📁 repository/        # Spring Data JPA repositories
│   │   │   ├── 📁 service/           # Business logic (interfaces + implementations)
│   │   │   ├── 📁 utils/             # Helpers (JWT, date, file, grade & ranking calculators…)
│   │   │   └── 📄 SmsApplication.java
│   │   └── 📁 resources/
│   │       ├── 📁 db/migration/      # Flyway SQL scripts (V1__init.sql, ...)
│   │       ├── 📁 static/
│   │       ├── 📁 templates/         # Email, report card, receipt & invoice templates
│   │       ├── 📄 application.yaml           # Shared config
│   │       ├── 📄 application-local.yaml     # Developer machine
│   │       ├── 📄 application-dev.yaml       # Shared dev server
│   │       ├── 📄 application-test.yaml      # Automated tests
│   │       └── 📄 application-prod.yaml      # Production
│   └── 📁 test/                      # JUnit 6 + Mockito tests (mirrors main packages)
├── 📄 pom.xml
├── 📄 mvnw / mvnw.cmd
└── 📄 README.md
```

> 🅰️ The Angular app lives in its **own folder/repository** (for example `sms-ui/`) and talks to this API over REST.
> 📌 Adjust the base package (`com.asohComplex.sms`) and application class name to match your project.

---

## ⚙️ Getting Started

### ✅ Prerequisites

| Tool | Version | Check |
|---|---|---|
| ☕ JDK | **25** | `java -version` |
| 🔨 Maven | 3.9+ (or use `./mvnw`) | `mvn -v` |
| 🐳 Docker & Compose | latest | `docker -v` |
| 🌿 Node.js (frontend) | version required by Angular 22 | `node -v` |
| 🔧 Git | latest | `git --version` |
| 💡 IDE | IntelliJ IDEA (Lombok plugin + annotation processing **enabled**) | |

### 🚀 Quick Start

```bash
# 1️⃣ Clone
git clone <your-repository-url>
cd school-management-system

# 2️⃣ Start infrastructure (PostgreSQL, Redis, MinIO)
docker compose up -d postgres redis minio

# 3️⃣ Create your local env file
cp .env.example .env        # then fill in the values (see Configuration)

# 4️⃣ Run the API with the "local" profile
./mvnw spring-boot:run -Dspring-boot.run.profiles=local
```

Windows PowerShell:

```powershell
.\mvnw.cmd spring-boot:run "-Dspring-boot.run.profiles=local"
```

The API starts on **http://localhost:8080** 🎉

| 🔗 Service | URL |
|---|---|
| API | http://localhost:8080 |
| Swagger UI | http://localhost:8080/swagger-ui.html |
| OpenAPI JSON | http://localhost:8080/v3/api-docs |
| MinIO Console | http://localhost:9001 |

### 🅰️ Run the Frontend

```bash
cd sms-ui
npm install
ng serve          # http://localhost:4200
```

### ▶️ Running from IntelliJ
1. Open **Run → Edit Configurations → your Spring Boot application**
2. Set **Active profiles** to `local`
3. Load environment variables from your `.env` (EnvFile plugin) or paste them into **Environment variables**

---

## 🔧 Configuration

Configuration is driven by **Spring profiles** and **environment variables**. 🔒 **Never commit secrets.**

### 🌍 Profiles

| Profile | Use |
|---|---|
| `local` | Your laptop with Docker services |
| `dev` | Shared development server |
| `test` | Automated tests |
| `prod` | Production |

> ⚠️ If the app stops with *"Failed to determine a suitable driver class"*, no datasource was configured. Activate a profile (for example `local`) or set the `DB_*` variables below.

### 🔑 Environment Variables

```dotenv
# 🐘 Database
DB_HOST=localhost
DB_PORT=5432
DB_NAME=sms
DB_USER=postgres
DB_PASSWORD=change_me

# ⚡ Redis
REDIS_HOST=localhost
REDIS_PORT=6379
REDIS_PASSWORD=

# 🗂️ MinIO
MINIO_ENDPOINT=http://localhost:9000
MINIO_ACCESS_KEY=minioadmin
MINIO_SECRET_KEY=change_me
MINIO_BUCKET=sms-files

# 🔐 JWT
JWT_SECRET=use_a_long_random_base64_secret
JWT_ACCESS_EXPIRATION_MS=900000
JWT_REFRESH_EXPIRATION_MS=604800000

# 🔒 Field-level encryption key for sensitive data (national IDs, health records, payroll details)
DATA_ENCRYPTION_KEY=use_a_32_byte_random_key

# 💳 Stripe (optional)
STRIPE_SECRET_KEY=sk_test_xxx
STRIPE_WEBHOOK_SECRET=whsec_xxx

# 📧 Resend
RESEND_API_KEY=re_xxx
MAIL_FROM=no-reply@yourdomain.com

# 🔵 Firebase (optional, service account JSON path)
FIREBASE_CREDENTIALS_PATH=./secrets/firebase-service-account.json

# 🤖 Spring AI (example: OpenAI-compatible provider)
SPRING_AI_API_KEY=xxx
```

> 💡 Add `.env` and `secrets/` to `.gitignore`. Commit only `.env.example` with fake values.

---

## 🗄️ Database Migrations (Flyway)

- Scripts live in `src/main/resources/db/migration`
- Naming: `V<version>__<description>.sql` → e.g. `V1__create_classes_students_attendance.sql`
- ✅ **Never edit** a migration that has been merged; create a new version instead
- ✅ Hibernate DDL should be `validate` (or `none`), never `update`
- ✅ One logical change per migration; include indexes and constraints

The example below shows how to **prevent a student from sitting in two active classes in the same academic year** with a partial unique index, and how to **prevent duplicate attendance records** for the same student, date and period:

```sql
-- V1__create_classes_students_attendance.sql
CREATE TABLE academic_years (
    id         BIGSERIAL PRIMARY KEY,
    name       VARCHAR(30) NOT NULL UNIQUE,      -- e.g. '2026/2027'
    start_date DATE        NOT NULL,
    end_date   DATE        NOT NULL,
    CHECK (end_date > start_date)
);

CREATE TABLE school_classes (
    id               BIGSERIAL PRIMARY KEY,
    academic_year_id BIGINT       NOT NULL REFERENCES academic_years(id),
    name             VARCHAR(100) NOT NULL,      -- e.g. 'Form 3 Science A'
    level            VARCHAR(30)  NOT NULL,
    capacity         INT          NOT NULL DEFAULT 40,
    class_teacher_id BIGINT,
    UNIQUE (academic_year_id, name)
);

CREATE TABLE students (
    id             BIGSERIAL PRIMARY KEY,
    student_number VARCHAR(30)  NOT NULL UNIQUE,  -- generated matricule
    first_name     VARCHAR(100) NOT NULL,
    last_name      VARCHAR(100) NOT NULL,
    date_of_birth  DATE         NOT NULL,
    status         VARCHAR(30)  NOT NULL DEFAULT 'ACTIVE',
    created_at     TIMESTAMP    NOT NULL DEFAULT NOW()
);

CREATE TABLE class_enrollments (
    id               BIGSERIAL PRIMARY KEY,
    student_id       BIGINT      NOT NULL REFERENCES students(id),
    class_id         BIGINT      NOT NULL REFERENCES school_classes(id),
    academic_year_id BIGINT      NOT NULL REFERENCES academic_years(id),
    status           VARCHAR(30) NOT NULL DEFAULT 'ACTIVE',
    enrolled_at      TIMESTAMP   NOT NULL DEFAULT NOW(),
    left_at          TIMESTAMP
);

-- a student can have only one active class per academic year
CREATE UNIQUE INDEX uq_active_class_enrollment
    ON class_enrollments (student_id, academic_year_id)
    WHERE status = 'ACTIVE';

CREATE TABLE attendance_records (
    id          BIGSERIAL PRIMARY KEY,
    student_id  BIGINT      NOT NULL REFERENCES students(id),
    class_id    BIGINT      NOT NULL REFERENCES school_classes(id),
    date        DATE        NOT NULL,
    period      SMALLINT    NOT NULL DEFAULT 0,   -- 0 = whole day
    status      VARCHAR(20) NOT NULL,             -- PRESENT, ABSENT, LATE, EXCUSED
    recorded_by BIGINT      NOT NULL,
    recorded_at TIMESTAMP   NOT NULL DEFAULT NOW(),
    UNIQUE (student_id, date, period)
);
```

---

## 🔐 Security & Data Privacy

Student records, grades, health and payment information are sensitive, and most students are **minors**. 🛡️ Treat all of it accordingly.

- 🔑 **JWT**: short-lived access token + refresh token; stateless sessions
- 🛡️ **RBAC + data scoping**: roles enforced with `@PreAuthorize`, plus ownership checks in services (teacher ↔ own classes, parent ↔ own children, student ↔ self)
- 👨‍👩‍👧 **Parent-child verification**: a parent account is linked to a student only after the school confirms the relationship
- 🧾 **Results integrity**: marks go through a lock and approval workflow; released results are immutable except through an audited correction
- 🔒 **Encryption**: national IDs, health records, counsellor notes and payroll details encrypted at rest (field-level)
- 🩺 **Restricted data**: health, welfare and safeguarding records visible only to authorised roles, with every access logged
- 💳 **Card data**: never store raw card numbers or CVV; use the payment gateway's tokens
- 🧂 Passwords hashed with **BCrypt**
- 🌐 CORS restricted to known frontend origins
- ✅ Bean Validation on every request DTO
- 📤 Validate uploads: type, size and file signature; scan if possible; never serve user uploads as executable content
- 🧹 Sanitise rich text and messages to prevent XSS
- 📜 **Audit trail** for grade changes, attendance edits, student-record edits, role changes, refunds and document issuance
- 🚫 Never log tokens, passwords, grades, health data or personal identifiers
- 🧯 Rate limiting on login, password-reset and messaging endpoints (Redis counters)
- 🪝 Verify payment webhook signatures and process them idempotently
- 🧒 **Minors' data**: collect the minimum, restrict messaging, obtain consent where required (COPPA, FERPA, GDPR and local law as applicable)
- 🗑️ Support data export and erasure requests in line with privacy regulations, while keeping records that must be retained (e.g. transcripts, financial records)

---

## 🤖 AI Features (Spring AI)

- Provider and model are configured through `spring.ai.*` properties and environment variables
- Keep prompts in dedicated classes/resources, not scattered in services
- ⚠️ **Never send identifiable student data (names, grades, health, behaviour notes) to an external model** unless it is anonymised and approved by the school; for minors, apply the strictest policy
- AI output is **assistive only**: teachers review and approve generated comments, lesson plans and feedback; AI never assigns or changes official grades, attendance or discipline records
- Ground the policy assistant in the school's own documents (retrieval) and make it say when it does not know
- Label AI-generated content clearly in the UI
- Wrap AI calls with timeouts and graceful fallbacks, since AI must never block attendance, marks entry or report cards

---

## 📚 API Documentation

Interactive docs are generated automatically by **springdoc OpenAPI**:

- 🌐 Swagger UI → `http://localhost:8080/swagger-ui.html`
- 📄 OpenAPI spec → `http://localhost:8080/v3/api-docs`

Annotate controllers with `@Tag`, `@Operation` and `@ApiResponse` so every endpoint is documented. Click **Authorize** in Swagger UI and paste your JWT to test protected endpoints. 🔓

---

## 🧪 Testing

```bash
./mvnw test                 # run all unit tests
./mvnw verify               # tests + packaging checks
./mvnw test -Dtest=AttendanceServiceTest   # a single class
```

**Guidelines**
- 🧱 Unit-test the **service layer** with **JUnit 6 + Mockito** (`@ExtendWith(MockitoExtension.class)`, `@Mock`, `@InjectMocks`)
- 🧾 Name tests clearly: `shouldRejectEnrollment_whenClassIsAtCapacity()`
- 📐 Follow **Arrange → Act → Assert**
- 🧮 Test grading, weighted averages, ranking and report card calculations with many edge cases (ties in rank, absent or excused marks, rounding, missing assessments, grade boundaries)
- 🗓️ Test timetable rules: teacher, room and class conflicts, substitutions
- ✅ Test attendance rules: duplicate records, edits after lock, parent alerts
- 🔐 Test access rules: a parent cannot read another family's child, a teacher cannot edit marks for a class they do not teach, a student cannot see unreleased results
- 🔁 Test concurrent admissions, double payments and double-submit attempts
- 🚫 No real network calls (Resend, Firebase, Stripe and AI must be mocked)
- 🎯 Target **≥ 80 %** coverage on services
- 🌐 Use `application-test.yaml` for test configuration

---

## 🐳 Docker

Example `docker-compose.yml` for the local infrastructure:

```yaml
services:
  postgres:
    image: postgres:16
    environment:
      POSTGRES_DB: sms
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: change_me
    ports: ["5432:5432"]
    volumes: [pgdata:/var/lib/postgresql/data]

  redis:
    image: redis:7
    ports: ["6379:6379"]

  minio:
    image: minio/minio
    command: server /data --console-address ":9001"
    environment:
      MINIO_ROOT_USER: minioadmin
      MINIO_ROOT_PASSWORD: change_me
    ports: ["9000:9000", "9001:9001"]
    volumes: [miniodata:/data]

volumes:
  pgdata:
  miniodata:
```

Build the API image:

```bash
./mvnw clean package -DskipTests
docker build -t sms-api .
```

---

## 🤝 Developer Onboarding & Contribution Guide

Welcome to the team! 🎉 Follow this guide to get productive quickly.

### 🗓️ Your First Day Checklist

- [ ] ☕ Install JDK 25, Docker, Git, IntelliJ IDEA
- [ ] 🔌 Install IntelliJ plugins: **Lombok**, **EnvFile**, **Docker**
- [ ] 🔓 Enable **Annotation Processing** (*Settings → Build → Compiler → Annotation Processors*)
- [ ] 📥 Clone the repository and start Docker services
- [ ] 🔑 Ask a teammate for your `.env` values (Resend key, Stripe test key, Firebase service account, AI key…)
- [ ] ▶️ Run the app with the `local` profile and open Swagger UI
- [ ] 🧪 Run `./mvnw test` and make sure everything is green
- [ ] 📖 Read the [Business Requirements](#-business-requirements) and this guide
- [ ] 🐞 Pick a ticket labelled `good first issue`

### 🌿 Branching Strategy

| Branch | Purpose |
|---|---|
| `main` | Production-ready code 🚦 |
| `develop` | Integration branch |
| `feature/<ticket>-short-name` | New features, e.g. `feature/SMS-21-attendance-alerts` |
| `bugfix/<ticket>-short-name` | Bug fixes |
| `hotfix/<ticket>-short-name` | Urgent production fixes |

### 💬 Commit Convention ([Conventional Commits](https://www.conventionalcommits.org))

```
feat(attendance): notify parents when a student is marked absent
fix(auth): refresh token not rotated on login
docs(readme): update setup guide
test(grading): cover weighted categories and rank ties
refactor(report): extract report card calculator
chore(deps): bump springdoc version
```

### 🔄 Contribution Workflow

1. 🍴 Create a branch from `develop`
2. 💻 Implement the change, following the standards below
3. 🧪 Add or update **unit tests**
4. 🗄️ Add a **new Flyway migration** if the schema changes
5. 📚 Update Swagger annotations and this README if behaviour changes
6. ✅ Run `./mvnw clean verify` locally
7. 📤 Push and open a **Pull Request** into `develop`
8. 👀 Get at least **1–2 approvals**, resolve comments
9. 🔀 Squash-merge once CI is green

### 🧑‍💻 Coding Standards

- 🧱 **Layering**: controllers stay thin; business logic belongs in `service`; no repositories in controllers
- 📦 **Never expose entities** in API responses; always use DTOs
- ✂️ Use Lombok (`@Getter`, `@Builder`, `@RequiredArgsConstructor`); avoid `@Data` on JPA entities
- 💉 Prefer **constructor injection**, never field `@Autowired`
- 🚨 Throw **custom exceptions** handled by the global `@RestControllerAdvice`
- ✅ Validate input with `@Valid` and Bean Validation annotations
- 🔄 Use `@Transactional` on service methods that modify data
- 🧮 Use `BigDecimal` for fees and payments, and for marks where rounding matters, never `double`
- 🌍 Store timestamps in UTC (convert to the school's time zone for display); use `LocalDate` for dates without a time, such as attendance days and birthdays
- 🔎 Check **who is asking** in every service method that returns student data (teacher, parent and self-scope checks)
- 🔁 Make admission, payment and marks-submission operations **idempotent**
- 🏷️ Naming: classes `PascalCase`, methods/variables `camelCase`, constants `UPPER_SNAKE_CASE`, tables `snake_case`
- 📝 Keep methods small; comment the *why*, not the *what*
- 🔒 Never hard-code secrets or commit credentials

### 🌐 API Conventions

- Base path: `/api/v1/...`
- Nouns, plural resources: `/api/v1/students`, `/api/v1/classes/{id}/attendance`
- Correct HTTP verbs and status codes (`201` on create, `204` on delete, `404`, `409` for conflicts such as duplicate enrolment, `422`)
- Paginate lists: `?page=0&size=20&sort=createdAt,desc`
- Consistent error body:

```json
{
  "timestamp": "2026-12-08T17:00:00Z",
  "status": 409,
  "error": "Conflict",
  "message": "Student 'STU-2026-0042' already has an active class in academic year '2026/2027'",
  "path": "/api/v1/class-enrollments"
}
```

### ⚡ Caching Rules (Redis)

- Cache **read-heavy, rarely changing** data (academic years, levels, subjects, grading scales, school settings)
- Always set a **TTL**
- **Evict** the cache when the underlying data changes (`@CacheEvict` / `@CachePut`)
- Never cache grades, attendance, health or fee data without a user-scoped key
- Never cache pre-signed URLs beyond their expiry

### 🗂️ File Upload Rules (MinIO)

- Validate content type, extension and size before upload
- Store files under structured keys: `students/{studentId}/documents/{uuid}.pdf`, `report-cards/{academicYearId}/{termId}/{studentId}/{uuid}.pdf`
- Use opaque keys: no personal names in file paths
- Save only the object key in the database
- Serve private files (report cards, medical documents, receipts) through **pre-signed URLs** with short expiry, after an access check

### ✅ Pull Request Checklist

- [ ] The code compiles and `./mvnw clean verify` passes
- [ ] Unit tests added or updated
- [ ] No secrets, debug prints or commented-out code
- [ ] Flyway migration added (if the schema changed)
- [ ] Swagger documentation updated
- [ ] Access rules (roles and ownership scope) reviewed for new endpoints
- [ ] Marks, admissions and payment flows checked for concurrency and idempotency
- [ ] README or docs updated (if needed)
- [ ] PR description explains **what** and **why**, with linked ticket

### 🏁 Definition of Done

A task is done when it is **implemented**, **tested**, **documented**, **reviewed**, **merged**, and the acceptance criteria in its ticket are met. ✅

### 🆘 Getting Help

- 💬 Ask in the team chat channel before being blocked for more than 30 minutes
- 🐞 Report bugs with: steps to reproduce, expected vs actual result, logs
- 🔐 Report security issues **privately** to the maintainers, not in public issues

---

## 🩹 Troubleshooting

| ❗ Problem | 💡 Fix |
|---|---|
| `Failed to configure a DataSource` / app exits with code 1 | No active profile or missing DB variables. Run with `-Dspring-boot.run.profiles=local` and check `DB_*` values |
| Maven cannot resolve dependencies / HTTP 500 from a corporate Nexus | Build with a Central-only settings file: `mvn -s %USERPROFILE%\.m2\settings-central.xml clean install -U` |
| `[WARNING] ... failed to transfer ... HTTP Status: 401` for Flyway/GitHub/Red Gate feeds | Harmless; Maven falls back to Maven Central |
| Lombok getters/builders not found | Install the Lombok plugin and enable annotation processing |
| Flyway checksum mismatch | A merged migration was edited. Restore it and add a new migration instead |
| `409 Conflict` when enrolling a student | The student already has an active class in that academic year |
| Attendance save rejected as duplicate | A record already exists for that student, date and period; update it instead of creating a new one |
| Marks cannot be edited | The assessment is locked or approved; request an audited correction from the head of department or principal |
| Parent cannot see a child's results | The parent-child link is not confirmed yet, or the results have not been released |
| Report card or receipt URL returns `403` / expired | Pre-signed URLs are short-lived; request a fresh URL and confirm the user has access |
| Stripe webhook returns 400 | Check `STRIPE_WEBHOOK_SECRET` and that the raw request body is used for signature verification |
| Port 5432/6379/9000 already in use | Stop the conflicting service or change the mapped port in `docker-compose.yml` |
| 403 when pushing to GitHub | Git is using another cached account. Clear the credential in Windows Credential Manager and sign in with the right one |
| 401 on Swagger requests | Click **Authorize** and paste a valid JWT |

---

## 🗺️ Roadmap

- [ ] 🧱 Foundation: security, users, roles, global error handling, audit logs
- [ ] 🏛️ School structure: academic years, terms, levels, classes and subjects
- [ ] 📝 Admissions and student records
- [ ] 🗓️ Timetable and ✅ attendance
- [ ] 🧠 Exams, grading and 🧾 report cards
- [ ] 💳 Fees, invoices and payments
- [ ] 💬 Notifications, announcements and parent messaging
- [ ] 🎭 Discipline and welfare
- [ ] 📚 Library and 🚌 transport
- [ ] 🤖 AI teacher assistant
- [ ] 📊 Analytics & reporting
- [ ] 👥 HR and payroll
- [ ] 📱 Flutter mobile app for parents and students
- [ ] 🚢 CI/CD pipeline & production deployment
- [ ] ➕ _More business requirements to be added_

---

## 👨‍💻 Author

**Asoh Yannick**: Full Stack Java Developer (Spring Boot, Angular and Flutter), creator and author of this project. 🌟

| 🔗 | Details |
|---|---|
| 🧑‍💻 Role | Creator, author & lead developer |
| 🛠️ Expertise | Spring Boot · Angular · Flutter |
| 🐙 GitHub | `https://github.com/asohyannick/` |
| 💼 LinkedIn | `https://linkedin.com/in/asohyannickk/` |
| 📧 Contact | `<your-email>` |

> 🙌 Contributions are welcome. Follow the [contribution guide](#-developer-onboarding--contribution-guide) to join the project.

---

## 📄 License

Distributed under the **MIT License**. See `LICENSE` for details.

---

<p align="center">Built with ❤️ by <strong>Asoh Yannick</strong> using Spring Boot & Angular · Happy coding! 🚀</p>