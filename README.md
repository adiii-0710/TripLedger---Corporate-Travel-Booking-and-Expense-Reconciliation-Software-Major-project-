# TripLedger

**Corporate Travel Booking and Expense Reconciliation**

Case Study 47 | Software Engineering & Project Management | B.Tech CSE, Semester III (2025–2029)

**Developed by:** Aditya Khare

## Overview

TripLedger is an academic full-stack project designed to simplify corporate travel booking and expense reconciliation. The case study describes a company with 6,000 employees, two travel agencies and corporate card payments. Its finance team currently spends 11 days each month reconciling booking records, card transactions and employee expense claims.

TripLedger aims to enforce travel policies before booking, automatically reconcile reliable three-way matches and direct exceptions to finance reviewers. It is a student-level prototype, not a production financial system.

## Features

- Role-based access for employees, finance reviewers and administrators
- Booking-time travel policy checks
- Expense claim submission and receipt photograph uploads
- Corporate card transaction input and duplicate detection
- Automatic three-way matching of bookings, card transactions and claims
- Exception review and recorded manual decisions
- Configurable amount and date tolerances with rule-version tracking
- Reconciliation reporting and audit history in the demonstration application

Receipt verification is manual in the current demo. Automated OCR, live third-party agency/card integrations and full operational close reporting are proposed capabilities.

## Technology Stack

| Layer | Technology |
|---|---|
| Frontend | Angular 20, TypeScript, HTML, CSS |
| Backend | Java 17, Spring Boot 3.3.5, Maven |
| Database | PostgreSQL, Spring Data JPA / Hibernate |
| API | REST |
| Security | Spring Security, BCrypt password hashing |
| Testing | JUnit 5, Mockito, Spring MockMvc, Angular testing tools |
| Design and documentation | UML, Markdown, PDF |

## System Architecture

```mermaid
flowchart LR
    U[Employee / Finance / Admin] --> UI[Angular Frontend]
    UI --> API[Spring Boot REST API]
    API --> P[Policy and Claim Services]
    API --> M[Matching Engine]
    M --> E[Exception Review]
    P --> DB[(PostgreSQL)]
    M --> DB
    E --> DB
    API --> R[Reporting and Audit]
    R --> DB
```

## Three-Way Matching Logic

TripLedger compares one eligible, confirmed booking with a unique corporate card transaction and a submitted expense claim. All conditions must pass for automatic reconciliation:

| Condition | Baseline rule |
|---|---|
| Amount | Both transaction and claim amounts must differ from the booking amount by strictly less than the greater of 2% of the booking amount or ₹200. |
| Date | The span between the earliest and latest of the three business dates must be at most 3 calendar days. |
| Vendor | All three canonical vendor identifiers must align. |
| Evidence | Records must be complete, unique, policy-compliant and supported by verified receipt evidence. |

```text
Tolerance = max(0.02 × BookingAmount, 200)

abs(TransactionAmount - BookingAmount) < Tolerance
abs(ClaimAmount - BookingAmount) < Tolerance
DateSpan <= 3 days
BookingVendor == TransactionVendor == ClaimVendor
```

The crossover occurs at ₹10,000 because 2% of ₹10,000 equals ₹200. At that booking amount, a ₹199.99 difference passes the amount predicate, while a ₹200.00 difference fails. Missing, inconsistent, ambiguous or conflicting records are routed to review instead of being automatically matched.

## Repository Structure

The full TripLedger project is organized as follows. Include the `Deliverables/PDF/` folder with the latest six reports when uploading the repository.

```text
TripLedger/
├── 01_Earned_Value_Report/
├── 02_SRS/
├── 03_Test_Design/
├── 04_Design_Pack/
├── 05_Project_Management/
├── 06_Metrics_Specification/
├── 07_Implementation/
│   ├── frontend/
│   └── backend/
├── 08_Database/
├── 09_Validation_Evidence/
├── 10_Viva_Preparation/
├── 11_Final_Deliverables/
├── Deliverables/
│   └── PDF/
├── scripts/
└── README.md
```

## Getting Started

### Prerequisites

- Java 17 or 21 LTS
- Maven 3.9+
- Node.js 22 LTS and npm
- PostgreSQL 16+ (including `initdb`, `pg_ctl` and `psql` on PATH)
- Bash and network access for dependency installation

Run the following commands from the root of the full TripLedger repository. These commands are intended for a normal developer machine; full integration is still pending validation.

### 1. Initialize the demonstration database

```bash
export DB_PASSWORD='replace-with-local-demo-password'
./scripts/init_demo_db.sh
```

The script uses a dedicated local PostgreSQL cluster with the `tripledger` database on port `5547`. It does not require modifying an existing production database. Do not use or commit real credentials.

### 2. Start the backend (Terminal 1)

```bash
cd 07_Implementation/backend
export DB_PASSWORD='replace-with-local-demo-password'
export DEMO_PASSWORD='replace-with-demo-login-password'
export DEMO_SEED=true
export UPLOAD_DIR="$PWD/../../.runtime/uploads"
mvn spring-boot:run
```

Backend API: `http://localhost:8080`

### 3. Start the frontend (Terminal 2)

```bash
cd 07_Implementation/frontend
npm install
npm start
```

Open `http://127.0.0.1:4200` in your browser. The frontend's development proxy forwards API requests to the backend.

### 4. Demo accounts

When demo seeding is enabled on a fresh database, these synthetic accounts use the configured `DEMO_PASSWORD`:

| Username | Role |
|---|---|
| `employee` | Create bookings, submit claims and receipts |
| `finance` | Import card transactions, reconcile records and review exceptions |
| `admin` | Manage matching rule versions |

## Testing and Validation

```bash
# Backend (from repository root)
cd 07_Implementation/backend
mvn test
```

```bash
# Frontend (from repository root, in a separate terminal)
cd 07_Implementation/frontend
npm run build
npm test
```

Recorded validation evidence confirms successful backend packaging and 47 passing isolated JUnit 5 tests using the Jupiter engine. Standard Maven test execution, Angular build/test, PostgreSQL initialization and end-to-end acceptance were blocked in the earlier restricted environment. Therefore, production readiness and full-stack execution are not claimed.

## Project Objectives and Success Metrics

| Metric | Baseline / target |
|---|---|
| Financial close duration | 11 days baseline; proposed target of 3 days or less |
| Automatic match rate | At least 85% |
| Incorrect automatic match rate | Strictly below 0.5% |

These targets require representative, independently labelled acceptance evidence. They are not measured production results.

The project-management case is at month 7 of 12, with a budget at completion of ₹1.44 crore. The EVM report calculates SPI = 0.8571, CPI = 0.8000 and conditional EAC = ₹1.80 crore. The proposed management decision is to allow schedule flexibility rather than compromise matching accuracy and core requirements.

## Academic Deliverables

| Report | PDF |
|---|---|
| Earned Value Management Report | [View PDF](Deliverables/PDF/01_Earned_Value_Management_Report.pdf) |
| Software Requirements Specification | [View PDF](Deliverables/PDF/02_Software_Requirements_Specification.pdf) |
| Software Test Design | [View PDF](Deliverables/PDF/03_Software_Test_Design.pdf) |
| Software Design and UML Pack | [View PDF](Deliverables/PDF/04_Software_Design_and_UML_Pack.pdf) |
| Rebaselined Project Management Plan | [View PDF](Deliverables/PDF/05_Rebaselined_Project_Management_Plan.pdf) |
| Metrics Specification | [View PDF](Deliverables/PDF/06_Metrics_Specification.pdf) |

## Scope and Future Improvements

- OCR-based receipt extraction and confidence validation
- Live travel agency and corporate card integrations
- Expanded configurable policy and vendor mapping governance
- Independent accuracy testing and finance acceptance
- Production-level security, backups, scalability and close reporting

## Safe Repository Upload

Use synthetic data only. Do not commit `.env` files, credentials, real receipts, personal information, logs, `.runtime/`, `node_modules/`, Maven `target/` or generated frontend build files. Review the existing `.gitignore` before committing and use a private repository if it contains academic identifiers or non-public project evidence.

## Author

**Aditya Khare** — B.Tech Computer Science and Engineering, Semester III

Developed as an academic case study for Software Engineering & Project Management.
