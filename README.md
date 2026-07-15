# 🏠 PG / Hostel Mess & Rent Settlement System

**A layered Java desktop application for automating hostel/PG administration — student registration, room allocation, rent & mess billing, payment tracking, and monthly settlement reports.**

![Java](https://img.shields.io/badge/Java-17%2B-orange?logo=openjdk)
![Swing](https://img.shields.io/badge/UI-Java%20Swing-blue)
![MySQL](https://img.shields.io/badge/Database-MySQL-4479A1?logo=mysql&logoColor=white)
![JDBC](https://img.shields.io/badge/Data%20Access-JDBC-yellow)
![Architecture](https://img.shields.io/badge/Architecture-Model--DAO--Service--UI-9cf)
![License](https://img.shields.io/badge/License-MIT-green)

---

## 📖 Table of Contents

- [Overview](#-overview)
- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Architecture](#-architecture)
- [Project Structure](#-project-structure)
- [Database Schema](#-database-schema)
- [Getting Started](#-getting-started)
- [How It Works](#-how-it-works)
- [Default Login](#-default-login)
- [Design Decisions](#-design-decisions)
- [Roadmap](#-roadmap)
- [License](#-license)

---

## 🎯 Overview

Running a PG or hostel usually means tracking room occupancy, monthly rent, mess charges, and who's paid what — by hand, in registers or spreadsheets. This project replaces that with a proper **desktop application backed by a real relational database**, so admins get:

- One source of truth for students, rooms, bills, and payments
- Automated, consistent bill calculation instead of manual math
- A month-end settlement report that shows exactly who owes what — instantly

It's built the way a real production tool would be structured: a clean **Model → DAO → Service → UI** layered architecture, not a single monolithic Swing class.

---

## ✨ Features

| Module | What it does |
|---|---|
| 🔐 **Authentication** | Login screen backed by a `users` table; passwords hashed with SHA-256. A default admin account is auto-created on first run. |
| 🧑‍🎓 **Student Management** | Register, update, check-out, and delete students — with contact info, address, and join date. |
| 🛏️ **Room Management** | Add/edit rooms with bed capacity and rent-per-bed. Occupancy is tracked and enforced automatically — no overbooking. |
| 💵 **Rent Billing** | Generate a month's rent bills for every active, room-allocated student in one click, pulled straight from their room's rate. Duplicate bills are blocked. |
| 🍽️ **Mess Billing** | Generate mess bills from days-present × rate-per-day — per student, or in bulk for the whole hostel. |
| 💳 **Payment Tracking** | Record payments against any rent or mess bill (cash / UPI / card / bank transfer / cheque), with a full payment history table. |
| 📊 **Settlement Report** | For any month, see every student's total charged, total paid, and balance due — plus grand totals — in one table. |

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Language | Java (JDK 17+) |
| UI | Java Swing (JTable, GridBagLayout forms, JTabbedPane) |
| Data Access | JDBC — raw `PreparedStatement` SQL, no ORM |
| Database | MySQL 8.x (or compatible, e.g. MariaDB) |
| Driver | MySQL Connector/J |
| Auth | SHA-256 password hashing (`java.security.MessageDigest`) |

---

## 🏗️ Architecture

The application follows a strict **layered architecture** — each layer only talks to the one directly below it. The UI never touches SQL directly, and DAOs never contain business rules.

```
┌─────────────────────────────────────────────────────────┐
│                          UI LAYER                        │
│   LoginFrame · MainFrame · StudentPanel · RoomPanel       │
│   BillingPanel · PaymentPanel · ReportPanel                │
│   (Swing components — call Services only)                  │
└───────────────────────────┬─────────────────────────────┘
                             │
┌───────────────────────────▼─────────────────────────────┐
│                       SERVICE LAYER                       │
│   AuthService · StudentService · RoomService                │
│   BillingService · ReportService                             │
│   (validation, occupancy rules, bill math, auth logic)       │
└───────────────────────────┬─────────────────────────────┘
                             │
┌───────────────────────────▼─────────────────────────────┐
│                         DAO LAYER                          │
│   UserDAO · StudentDAO · RoomDAO                             │
│   RentBillDAO · MessBillDAO · PaymentDAO                     │
│   (raw JDBC — PreparedStatement CRUD, one class per table)   │
└───────────────────────────┬─────────────────────────────┘
                             │
┌───────────────────────────▼─────────────────────────────┐
│                        MySQL DATABASE                      │
│   users · rooms · students · rent_bills                    │
│   mess_bills · payments                                     │
└─────────────────────────────────────────────────────────┘
```

**Why this matters:** business rules (like "a room can't be over-allocated" or "don't bill the same student twice for the same month") live *only* in the Service layer — so the UI and the database schema can both change independently without breaking the logic.

---

## 📁 Project Structure

```
PGHostelSystem/
├── src/com/pghostel/
│   ├── model/       Student, Room, User, RentBill, MessBill, Payment, SettlementRecord
│   ├── dao/         UserDAO, StudentDAO, RoomDAO, RentBillDAO, MessBillDAO, PaymentDAO
│   ├── service/      AuthService, StudentService, RoomService, BillingService, ReportService
│   ├── ui/           LoginFrame, MainFrame, StudentPanel, RoomPanel,
│   │                  BillingPanel, PaymentPanel, ReportPanel
│   ├── util/          DBConnection, PasswordUtil
│   └── Main.java      Application entry point
├── db/
│   └── schema.sql     MySQL table definitions
├── lib/                MySQL Connector/J jar goes here (not bundled)
└── README.md
```

---

## 🗄️ Database Schema

```
users            id · username · password_hash · role
rooms            room_id · room_number · capacity · rent_per_bed · occupancy
students         student_id · name · phone · email · address · room_id (FK) · join_date · active
rent_bills       rent_bill_id · student_id (FK) · bill_month · bill_year · amount · generated_date
mess_bills       mess_bill_id · student_id (FK) · bill_month · bill_year ·
                 days_present · rate_per_day · amount · generated_date
payments         payment_id · student_id (FK) · bill_type (RENT/MESS) · bill_id ·
                 amount · payment_date · mode · remarks
```

Full DDL with foreign keys, unique constraints (no duplicate bills per student/month), and indexes is in [`db/schema.sql`](db/schema.sql).

---

## 🚀 Getting Started

### Prerequisites
- JDK 17+
- MySQL Server running locally (or reachable remotely)

### 1. Create the database
```bash
mysql -u root -p < db/schema.sql
```

### 2. Get the JDBC driver
Download **MySQL Connector/J** from
[dev.mysql.com/downloads/connector/j](https://dev.mysql.com/downloads/connector/j/)
(Platform Independent → ZIP Archive), then drop the `.jar` into the project's `lib/` folder.

### 3. Set your DB credentials
Edit `src/com/pghostel/util/DBConnection.java`:
```java
private static final String DEFAULT_URL =
        "jdbc:mysql://localhost:3306/pg_hostel_db?useSSL=false&serverTimezone=UTC";
private static final String DEFAULT_USER = "root";
private static final String DEFAULT_PASS = "your_mysql_password";
```

### 4. Compile
```bash
mkdir -p bin
javac -cp "lib/*" -d bin $(find src -name "*.java")
```

### 5. Run
```bash
java -cp "bin:lib/*" com.pghostel.Main
```
*(Windows: use `bin;lib/*` instead of `bin:lib/*`)*

---

## ⚙️ How It Works

### 1. Set up your hostel
Add every physical room in the **Rooms** tab — room number, number of beds, and rent charged per bed. The system tracks occupancy against capacity automatically from this point on.

### 2. Register students
In the **Students** tab, register each student and assign them to a room from a live dropdown. `StudentService` checks bed availability before allocating — you physically cannot overbook a room.

### 3. Generate monthly bills
In the **Billing** tab, at the start of each month:
- Click **Generate Rent Bills for Period** → `BillingService` loops through every *active* student who has a room, looks up that room's rent, and creates one rent bill each — skipping anyone already billed for that month.
- Enter days-present and a rate, then **Generate Mess Bill(s)** → does the same for mess charges, either for one student or the whole active roster at once.

Bill amounts are **snapshotted** at generation time — so if you later change a room's rent, bills already issued stay exactly as they were, matching how real billing works.

### 4. Collect and record payments
As students pay, open the **Payments** tab, pick the bill type (RENT/MESS) and the bill ID (shown in the Billing tab), enter the amount and payment mode, and record it. Every payment is timestamped and kept in a running ledger.

### 5. Reconcile with the settlement report
The **Settlement Report** tab pulls everything together for a chosen month:

```
charged  =  rent_bills.amount + mess_bills.amount   (for that month)
paid     =  SUM(payments.amount)                    (recorded that month)
balance  =  charged − paid
```

`ReportService` aggregates this per student and hands back a table with grand totals — the same number a warden would previously have worked out by hand at month-end.

---

## 🔑 Default Login

| Username | Password |
|---|---|
| `admin` | `admin123` |

Auto-created on first successful database connection if the `users` table is empty — no manual SQL insert needed.

---

## 🧠 Design Decisions

- **No ORM, raw JDBC** — deliberately explicit `PreparedStatement` SQL in the DAO layer, so every query is visible and auditable.
- **Service layer owns business rules** — occupancy limits, duplicate-bill prevention, and validation live in `service/`, never in the UI or DAO.
- **Bills are immutable snapshots** — a bill's amount is fixed at generation time, not recalculated live from current room rent.
- **Settlement "paid" = payments recorded in that calendar month** — matching how a cashier reconciles a month's collections, regardless of which month the underlying bill was for.
- **SHA-256 password hashing** — kept dependency-free for easy compilation; a production deployment would upgrade to a salted scheme like bcrypt.

---

## 🗺️ Roadmap

- [ ] Update/delete existing payment records from the UI
- [ ] Per-student ledger view (all bills + payments for one student)
- [ ] Exportable PDF/CSV settlement reports
- [ ] Multi-user roles beyond ADMIN/STAFF with permission checks
- [ ] Configurable mess rate presets instead of manual entry each month

---

## 📄 License

MIT — free to use, modify, and extend for personal or academic projects.
