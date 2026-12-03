# 🏥 Hospital Management System – MySQL Practical Test
 
A MySQL practical project that models a small hospital database and solves 12 SQL tasks covering **DDL, DML, joins, aggregation, window functions, constraints, and CASE-based business rules**.
 
![MySQL](https://img.shields.io/badge/Database-MySQL-blue?logo=mysql&logoColor=white)
![SQL](https://img.shields.io/badge/Language-SQL-orange)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)
 
---
 
## 📑 Table of Contents
 
- [📌 Overview](#-overview)
- [🗂️ Database Schema](#️-database-schema)
- [🔗 Relationships](#-relationships)
- [🚀 Getting Started](#-getting-started)
- [✅ Tasks Solved](#-tasks-solved)
- [📊 Sample Results](#-sample-results)
- [🧠 Business Rules](#-business-rules)
- [💡 Key Concepts Used](#-key-concepts-used)
- [📝 Notes](#-notes)
 
---
 
## 📌 Overview
 
| Item | Details |
|------|---------|
| 🗃️ Database name | `PRACTICAL_TEST` |
| 🛠️ RDBMS | MySQL 8.0+ (window functions required) |
| 📋 Tables | 8 |
| 👥 Patients | 20 |
| 👨‍⚕️ Doctors | 8 |
| 📅 Appointments | 20 |
 
---
 
## 🗂️ Database Schema
 
### 1️⃣ 🧑 Patients
| Column | Type | Notes |
|--------|------|-------|
| `Patient_id` | INT | 🔑 Primary Key |
| `Name` | VARCHAR(50) | |
| `DOB` | DATE | |
| `Gender` | VARCHAR(10) | |
| `Phone_Number` | VARCHAR(12) | |
| `Email` | VARCHAR(100) | |
| `Address` | VARCHAR(200) | |
| `Registration_date` | DATE | |
 
### 2️⃣ 👨‍⚕️ Doctors
| Column | Type | Notes |
|--------|------|-------|
| `Doctor_id` | INT | 🔑 Primary Key |
| `Name` | VARCHAR(50) | |
| `Specialization` | VARCHAR(50) | |
| `Phone_Number` | VARCHAR(12) | |
| `Email` | VARCHAR(100) | |
| `Available_days` | DATE | |
| `Consultation_fee` | INT | |
| `Experience_Years` | INT | ➕ Added later via `ALTER TABLE` |
 
### 3️⃣ 📅 Appointments
| Column | Type | Notes |
|--------|------|-------|
| `Appointment_id` | INT | 🔑 Primary Key |
| `Patient_id` | INT | 🔗 FK → Patients |
| `Doctor_id` | INT | 🔗 FK → Doctors |
| `Appointment_date` | DATE | |
| `Status` | VARCHAR(20) | Completed / Cancelled / Scheduled |
 
### 4️⃣ 📋 Medical_Records
| Column | Type | Notes |
|--------|------|-------|
| `Record_id` | INT | 🔑 Primary Key |
| `Patient_id` | INT | 🔗 FK → Patients |
| `Doctor_id` | INT | 🔗 FK → Doctors |
| `Diagnosis` | VARCHAR(100) | |
| `Prescription` | VARCHAR(100) | |
| `Treatment_date` | DATE | |
 
### 5️⃣ 💰 Billing
| Column | Type | Notes |
|--------|------|-------|
| `Invoice_id` | INT | 🔑 Primary Key |
| `Patient_id` | INT | 🔗 FK → Patients |
| `Appointment_id` | INT | 🔗 FK → Appointments |
| `Amount` | FLOAT | |
| `Payment_Status` | VARCHAR(20) | Paid / Pending / Cancelled |
| `Payment_date` | DATE | |
 
### 6️⃣ 🏢 Departments
| Column | Type | Notes |
|--------|------|-------|
| `Department_id` | INT | 🔑 Primary Key |
| `Department_Name` | VARCHAR(50) | |
 
### 7️⃣ 🔀 Doctor_Department *(junction table)*
| Column | Type | Notes |
|--------|------|-------|
| `Doctor_id` | INT | 🔗 FK → Doctors |
| `Department_id` | INT | 🔗 FK → Departments |
 
### 8️⃣ 🛏️ Admissions
| Column | Type | Notes |
|--------|------|-------|
| `Admission_id` | INT | 🔑 Primary Key |
| `Patient_id` | INT | 🔗 FK → Patients |
| `Doctor_id` | INT | 🔗 FK → Doctors |
| `admission_date` | DATE | |
| `discharge_date` | DATE | |
 
---
 
## 🔗 Relationships
 
```
Patients ──< Appointments >── Doctors
   │              │               │
   │              └──< Billing    ├──< Medical_Records >── Patients
   │                              │
   ├──< Medical_Records           ├──< Admissions >── Patients
   │                              │
   └──< Billing                   └──< Doctor_Department >── Departments
```
 
All foreign keys use **`ON UPDATE CASCADE`** and **`ON DELETE CASCADE`** 🔄, so changes to a parent row automatically propagate to child rows.
 
---
 
## 🚀 Getting Started
 
```sql
-- 1. Create and select the database
CREATE DATABASE PRACTICAL_TEST;
USE PRACTICAL_TEST;
 
-- 2. Create the tables (in this order, because of foreign keys)
--    Patients → Doctors → Appointments → Medical_Records
--    → Billing → Departments → Doctor_Department → Admissions
 
-- 3. Insert the sample data
-- 4. Run the task queries
```
 
▶️ **Run order matters:** parent tables (`Patients`, `Doctors`, `Departments`) must be created and populated before child tables.
 
---
 
## ✅ Tasks Solved
 
| # | 🎯 Topic | What It Covers |
|---|----------|----------------|
| 1 | ✏️ Data Manipulation | Insert data, `UPDATE` a patient address, `DELETE` old cancelled appointments |
| 2 | 🔍 Filtering & Sorting | Patients registered in 2025, top 5 bills (`ORDER BY` + `LIMIT`), doctors with fee > 1000 |
| 3 | 🎛️ Conditions & Subqueries | `AND` / `OR` filters, patients with no appointment in the last year (`NOT IN` subquery) |
| 4 | 📊 Grouping & Joins | Sort doctors, patients per doctor, revenue per department (multi-table join) |
| 5 | 🧮 Aggregate Functions | Total revenue, busiest doctor, average consultation fee |
| 6 | 🔒 Constraints | Primary/foreign keys, `DESCRIBE`, invalid insert tests that trigger FK errors |
| 7 | 🔗 Joins | `INNER`, `LEFT`, `RIGHT` and `FULL OUTER` (via `UNION`) joins |
| 8 | 🎯 HAVING & Nested Queries | Doctors with > 50 patients, top-spending patient, dermatology patients |
| 9 | 📆 Date Functions | Appointments per month, total hospital stay (`DATEDIFF`), `DATE_FORMAT` |
| 10 | 🔤 String & NULL Functions | `UPPER`, `TRIM`, replacing `NULL` phone numbers |
| 11 | 🪟 Window Functions | `RANK()`, cumulative revenue, running appointment totals |
| 12 | 🧠 CASE Logic | Patient risk level and doctor experience category |
 
---
 
## 📊 Sample Results
 
### 💵 Total Revenue (Paid invoices)
```sql
SELECT SUM(Amount) AS Total_Revenue FROM Billing WHERE Payment_Status = 'Paid';
```
➡️ **₹7,850**
 
### 🏆 Busiest Doctor
➡️ **Dr. Ramesh Mehta** (3 appointments; tied with Dr. Arjun Shah and Dr. Kavita Joshi)
 
### 💎 Top-Spending Patient
➡️ **Harsh Vora**, ₹1,000
 
### 📈 Revenue by Department (Paid)
| Department | Revenue |
|------------|---------|
| Cardiology | 2400 |
| Dermatology | 1800 |
| Orthopedics | 1400 |
| Neurology | 1000 |
| General Medicine | 800 |
| ENT | 550 |
| Pediatrics | 500 |
 
### 💰 Average Consultation Fee
➡️ **₹800**
 
---
 
## 🧠 Business Rules
 
### 🩺 Patient Risk Level (Task 12)
 
| Medical Records | Risk Level |
|-----------------|------------|
| More than 5 | 🔴 **High** |
| 3 to 5 | 🟡 **Medium** |
| Otherwise | 🟢 **Low** |
 
```sql
SELECT Patient_id,
       COUNT(*) AS Record_Count,
       CASE
           WHEN COUNT(*) > 5  THEN 'High'
           WHEN COUNT(*) >= 3 THEN 'Medium'
           ELSE 'Low'
       END AS Patient_Risk_Level
FROM Medical_Records
GROUP BY Patient_id
ORDER BY Record_Count DESC;
```
 
**Result:** Patient 1 → 🔴 High (6 records), Patient 16 → 🟡 Medium (5 records), all others → 🟢 Low.
 
### 👨‍⚕️ Doctor Category (Task 12)
 
| Experience | Category |
|------------|----------|
| More than 15 years | 🏅 **Senior** |
| 5 to 15 years | 🎖️ **Mid-Level** |
| Otherwise | 🌱 **Junior** |
 
```sql
SELECT Doctor_id, Name, Specialization, Experience_Years,
       CASE
           WHEN Experience_Years > 15 THEN 'Senior'
           WHEN Experience_Years >= 5 THEN 'Mid-Level'
           ELSE 'Junior'
       END AS Doctor_Category
FROM Doctors
ORDER BY Experience_Years DESC;
```
 
| Doctor | Years | Category |
|--------|-------|----------|
| Dr. Ramesh Mehta | 22 | Senior |
| Dr. Sunita Patel | 16 | Senior |
| Dr. Arjun Shah | 15 | Mid-Level |
| Dr. Meena Raval | 12 | Mid-Level |
| Dr. Nikhil Desai | 10 | Mid-Level |
| Dr. Kavita Joshi | 5 | Mid-Level |
| Dr. Pallavi Trivedi | 4 | Junior |
| Dr. Hitesh Vora | 2 | Junior |
 
---
 
## 💡 Key Concepts Used
 
- 🧱 **DDL:** `CREATE`, `ALTER`, `DESCRIBE`
- ✍️ **DML:** `INSERT`, `UPDATE`, `DELETE`
- 🔗 **Constraints:** `PRIMARY KEY`, `FOREIGN KEY`, `ON DELETE/UPDATE CASCADE`
- 🔍 **Querying:** `WHERE`, `ORDER BY`, `LIMIT`, `GROUP BY`, `HAVING`
- 🧮 **Aggregates:** `SUM`, `COUNT`, `AVG`, `MAX`
- 🤝 **Joins:** `INNER`, `LEFT`, `RIGHT`, `FULL OUTER` (via `UNION`)
- 🪆 **Subqueries:** nested queries and derived tables
- 📆 **Date functions:** `YEAR`, `MONTH`, `MONTHNAME`, `DATEDIFF`, `DATE_FORMAT`, `DATE_SUB`, `CURDATE`
- 🔤 **String functions:** `UPPER`, `TRIM`
- 🪟 **Window functions:** `RANK() OVER`, cumulative `SUM() OVER`
- 🧠 **Conditional logic:** `CASE WHEN`
 
---
 
## 📝 Notes
 
- ⚠️ MySQL has no native `FULL OUTER JOIN`, so it is simulated with `LEFT JOIN ... UNION ... RIGHT JOIN`.
- 🪟 Window functions (`RANK`, `SUM() OVER`) need **MySQL 8.0 or later**.
- 🧪 Extra `Medical_Records` rows were added for patients 1 and 16 so that the High and Medium risk tiers could be tested.
- ➕ The `Experience_Years` column was added to `Doctors` with `ALTER TABLE` to support the doctor categorization rule.
- 🛏️ The `Admissions` table was created separately for the date-function task (total stay per patient).
- 🔒 Invalid inserts (for example, a non-existent `Doctor_id = 9999`) correctly fail with **Error 1452** thanks to foreign key constraints.
 
---
 
## 👨‍💻 Author
 
Made with ❤️ and a lot of SQL for the **Hospital Management Practical Test** 🏥
 