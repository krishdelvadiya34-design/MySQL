# Hospital Management System (MySQL Practical Test)

A MySQL practical project that models a small hospital: patients, doctors, appointments, medical records, billing and departments. It includes table definitions, sample data and a set of SQL queries for reporting.

- **Database name:** `practical_test`
- **Database engine:** MySQL (InnoDB)
- **All sample data is fictional**, for practice only.

---

## Database Structure

### Tables

| # | Table | Purpose |
|---|-------|---------|
| 1 | `Patients` | Patient details (name, DOB, contact, address, registration date) |
| 2 | `Doctors` | Doctor details (specialization, contact, available date, consultation fee) |
| 3 | `Appointments` | Links patients to doctors with a date and status |
| 4 | `Medical_Records` | Diagnosis and prescription for each treatment |
| 5 | `Billing` | Invoices for appointments with payment status |
| 6 | `Departments` | List of hospital departments |
| 7 | `Doctor_Department` | Mapping table between doctors and departments |

### Relationships

```
Patients ──< Appointments >── Doctors
Patients ──< Medical_Records >── Doctors
Patients ──< Billing >── Appointments
Doctors  ──< Doctor_Department >── Departments
```

- All foreign keys use `ON UPDATE CASCADE` and `ON DELETE CASCADE`.
- Deleting a patient or doctor also deletes their appointments, records and invoices (and deleting an appointment deletes its invoice).

### Column Summary

**Patients:** `Patient_id` (PK), `Name`, `DOB`, `Gender`, `Phone_Number`, `Email`, `Address`, `Registration_date`

**Doctors:** `Doctor_id` (PK), `Name`, `Specialization`, `Phone_Number`, `Email`, `Available_days` (DATE), `Consultation_fee`

**Appointments:** `Appointment_id` (PK), `Patient_id` (FK), `Doctor_id` (FK), `Appointment_date`, `Status` (Scheduled / Completed / Cancelled)

**Medical_Records:** `Record_id` (PK), `Patient_id` (FK), `Doctor_id` (FK), `Diagnosis`, `Prescription`, `Treatment_date`

**Billing:** `Invoice_id` (PK), `Patient_id` (FK), `Appointment_id` (FK), `Amount`, `Payment_Status` (Paid / Pending / Cancelled), `Payment_date`

**Departments:** `Department_id` (PK), `Department_Name`

**Doctor_Department:** `Doctor_id` (FK), `Department_id` (FK)

---

## Sample Data

| Table | Rows |
|-------|------|
| Patients | 20 |
| Doctors | 8 |
| Appointments | 20 |
| Medical_Records | 12 |
| Billing | 14 |
| Departments | 8 |
| Doctor_Department | 8 |

Patient registration dates and appointment dates are spread across 2023-2026.

---

## How to Run

1. Open the MySQL command line or a client such as MySQL Workbench.
2. Create and select the database:
   ```sql
   CREATE DATABASE practical_test;
   USE practical_test;
   ```
3. Create the tables in this order, so foreign keys resolve:
   `Patients` → `Doctors` → `Appointments` → `Medical_Records` → `Billing` → `Departments` → `Doctor_Department`
4. Insert the data in the same order.
5. Verify with `SELECT * FROM <table_name>;`.

---

## Tasks and Queries

### 1. Data setup
- Created all 7 tables and inserted sample data.
- Updated the address of patient 9:
  ```sql
  UPDATE Patients SET Address = 'Kalpvan c-2 1205,Korat chowk,Rajkot' WHERE Patient_id = 9;
  ```
- Deleted old cancelled appointments:
  ```sql
  DELETE FROM Appointments
  WHERE MONTH(CURDATE()) - MONTH(Appointment_date) > 6 AND Status = "Cancelled";
  ```
  > Note: this compares only month numbers and ignores the year. A safer version is
  > `WHERE Appointment_date < DATE_SUB(CURDATE(), INTERVAL 6 MONTH) AND Status = 'Cancelled';`

### 2. Filtering and sorting
- Patients registered in 2025:
  ```sql
  SELECT * FROM Patients WHERE YEAR(Registration_date) = 2025;
  ```
- Top 5 highest bills:
  ```sql
  SELECT * FROM Billing ORDER BY Amount DESC LIMIT 5;
  ```
- Doctors with a consultation fee above 1000:
  ```sql
  SELECT * FROM Doctors WHERE Consultation_fee > 1000;
  ```

### 3. Conditions and subqueries
- Scheduled appointments for doctor 3:
  ```sql
  SELECT * FROM Appointments WHERE Status = "Scheduled" AND Doctor_id = 3;
  ```
- Cardiology or Neurology doctors:
  ```sql
  SELECT * FROM Doctors WHERE Specialization = "Cardiology" OR Specialization = "Neurology";
  ```
- Patients who have NOT visited in the past year:
  ```sql
  SELECT * FROM Patients
  WHERE Patient_id NOT IN (
      SELECT Patient_id FROM Appointments
      WHERE Appointment_date >= DATE_SUB(CURDATE(), INTERVAL 1 YEAR)
        AND Appointment_date <= CURDATE()
  );
  ```

### 4. Sorting, grouping and joins
- All doctors sorted by specialization:
  ```sql
  SELECT * FROM Doctors ORDER BY Specialization;
  ```
- Number of appointments per doctor:
  ```sql
  SELECT D.Name, A.Doctor_id, COUNT(Patient_id) AS Patients
  FROM Doctors AS D
  JOIN Appointments AS A ON D.Doctor_id = A.Doctor_id
  GROUP BY D.Name, A.Doctor_id;
  ```
- Total revenue per department:
  ```sql
  SELECT DEP.Department_Name, SUM(B.Amount)
  FROM Departments AS DEP
  JOIN Doctor_Department AS DD ON DEP.Department_id = DD.Department_id
  JOIN Appointments AS A ON DD.Doctor_id = A.Doctor_id
  JOIN Billing AS B ON A.Appointment_id = B.Appointment_id
  WHERE B.Payment_Status = 'Paid'
  GROUP BY DEP.Department_Name;
  ```

### 5. Aggregate functions
- Total revenue collected (Paid invoices only): **7850**
  ```sql
  SELECT SUM(Amount) AS Total_Revenue FROM Billing WHERE Payment_Status = 'Paid';
  ```
- Doctor with the most appointments (Dr. Ramesh Mehta, 3 appointments):
  ```sql
  SELECT D.Name, A.Doctor_id, COUNT(Patient_id) AS Patients
  FROM Doctors AS D
  JOIN Appointments AS A ON D.Doctor_id = A.Doctor_id
  GROUP BY D.Name, A.Doctor_id
  ORDER BY COUNT(Patient_id) DESC
  LIMIT 1;
  ```
- Average consultation fee: **800**
  ```sql
  SELECT AVG(Consultation_fee) AS AVG_FEE FROM Doctors;
  ```

---

## Concepts Practiced

- `CREATE TABLE` with primary and foreign keys
- `ON UPDATE CASCADE` / `ON DELETE CASCADE`
- `INSERT`, `UPDATE`, `DELETE`
- `WHERE`, `AND`, `OR`, `ORDER BY`, `LIMIT`
- Date functions: `YEAR()`, `MONTH()`, `CURDATE()`, `DATE_SUB()`
- Subqueries with `NOT IN`
- `JOIN`, `GROUP BY`, `COUNT()`, `SUM()`, `AVG()`

---

## Notes and Known Limitations

- `Doctors.Available_days` is a `DATE` column, so it stores a single date per doctor, not weekdays. Change it to `VARCHAR` if you want values like `Mon, Wed, Fri`.
- `Billing` contains no invoices for appointments 3, 6, 10, 14 and 18.
- Always run a `SELECT` with the same `WHERE` clause before running a `DELETE`, or wrap the delete in `START TRANSACTION;` so it can be rolled back.
- Because of `ON DELETE CASCADE`, deleting a parent row silently removes related rows in child tables.
