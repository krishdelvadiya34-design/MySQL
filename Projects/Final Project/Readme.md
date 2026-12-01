# 🎓 Final Project: Student Course Management Database (MySQL)

A MySQL project that models a small college system with **students, courses, departments, instructors and enrollments**. It covers table design, foreign keys, data manipulation (`INSERT`, `UPDATE`, `DELETE`), joins, subqueries, aggregate functions, window functions and `CASE` logic.

---

## 📑 Table of Contents

- [🗂️ Database Overview](#️-database-overview)
- [🧱 Schema](#-schema)
- [🔗 Entity Relationships](#-entity-relationships)
- [⚙️ Setup](#️-setup)
- [🛠️ Data Manipulation](#️-data-manipulation)
- [🔍 Queries](#-queries)
- [🧠 Concepts Covered](#-concepts-covered)
- [📝 Notes](#-notes)

---

## 🗂️ Database Overview

| Item | Details |
|------|---------|
| 🏷️ Database name | `Final_Project` |
| 🐬 DBMS | MySQL 8.0+ (window functions are used) |
| 📊 Tables | `Students`, `Courses`, `Departments`, `Instructors`, `Enrollment` |

---

## 🧱 Schema

### 👨‍🎓 Students

| Column | Type | Notes |
|--------|------|-------|
| `StudentID` | `INT` | 🔑 Primary key |
| `FirstName` | `VARCHAR(30)` | |
| `LastName` | `VARCHAR(30)` | |
| `Email` | `VARCHAR(100)` | |
| `BirthDate` | `DATE` | |
| `EnrollmentDate` | `DATE` | |

### 📚 Courses

| Column | Type | Notes |
|--------|------|-------|
| `CourseID` | `INT` | 🔑 Primary key |
| `CourseName` | `VARCHAR(50)` | |
| `DepartmentID` | `INT` | Links to `Departments` |
| `Credits` | `INT` | |

### 🏛️ Departments

| Column | Type | Notes |
|--------|------|-------|
| `DepartmentID` | `INT` | 🔑 Primary key |
| `DepartmentName` | `VARCHAR(50)` | |

### 👩‍🏫 Instructors

| Column | Type | Notes |
|--------|------|-------|
| `InstructorID` | `INT` | 🔑 Primary key |
| `FirstName` | `VARCHAR(30)` | |
| `LastName` | `VARCHAR(30)` | |
| `Email` | `VARCHAR(100)` | |
| `DepartmentID` | `INT` | 🔗 FK → `Departments` (`ON UPDATE CASCADE`, `ON DELETE CASCADE`) |
| `SALARY` | `INT` | Added later with `ALTER TABLE` |

### 📝 Enrollment

| Column | Type | Notes |
|--------|------|-------|
| `EnrollmentID` | `INT` | 🔑 Primary key |
| `StudentID` | `INT` | 🔗 FK → `Students` (cascade) |
| `CourseID` | `INT` | 🔗 FK → `Courses` (cascade) |
| `EnrollmentDate` | `DATE` | |

---

## 🔗 Entity Relationships

```
Departments ──< Instructors
Departments ──< Courses
Students    ──< Enrollment >── Courses
```

- 🏛️ One department has many instructors and many courses.
- 👨‍🎓 Students and courses form a **many-to-many** relationship, resolved by the `Enrollment` table.
- ♻️ Foreign keys use `ON UPDATE CASCADE` and `ON DELETE CASCADE`, so changes and deletions flow to child rows.

---

## ⚙️ Setup

```sql
CREATE DATABASE Final_Project;
USE Final_Project;
```

Then create the tables in this order, so foreign keys can resolve:

1. `Students`
2. `Courses`
3. `Departments`
4. `Instructors`
5. `Enrollment`

```sql
CREATE TABLE Students (
    StudentID INT PRIMARY KEY,
    FirstName VARCHAR(30),
    LastName VARCHAR(30),
    Email VARCHAR(100),
    BirthDate DATE,
    EnrollmentDate DATE
);

CREATE TABLE Courses (
    CourseID INT PRIMARY KEY,
    CourseName VARCHAR(50),
    DepartmentID INT,
    Credits INT
);

CREATE TABLE Departments (
    DepartmentID INT PRIMARY KEY,
    DepartmentName VARCHAR(50)
);

CREATE TABLE Instructors (
    InstructorID INT PRIMARY KEY,
    FirstName VARCHAR(30),
    LastName VARCHAR(30),
    Email VARCHAR(100),
    DepartmentID INT,
    FOREIGN KEY (DepartmentID) REFERENCES Departments(DepartmentID)
        ON UPDATE CASCADE
        ON DELETE CASCADE
);

CREATE TABLE Enrollment (
    EnrollmentID INT PRIMARY KEY,
    StudentID INT,
    CourseID INT,
    EnrollmentDate DATE,
    FOREIGN KEY (StudentID) REFERENCES Students(StudentID)
        ON UPDATE CASCADE
        ON DELETE CASCADE,
    FOREIGN KEY (CourseID) REFERENCES Courses(CourseID)
        ON UPDATE CASCADE
        ON DELETE CASCADE
);

ALTER TABLE Instructors ADD COLUMN SALARY INT;
```

### 🌱 Seed Data

| Table | Initial rows |
|-------|--------------|
| `Students` | 10 students (IDs 1-10) |
| `Courses` | 7 courses (IDs 101-107) |
| `Departments` | 3 departments (Computer Science, Mathematics, Science) |
| `Instructors` | 5 instructors |
| `Enrollment` | 10 enrollments |

---

## 🛠️ Data Manipulation

### 1️⃣ Task 1: `INSERT`, `UPDATE`, `DELETE` on every table

| Table | Operations performed |
|-------|----------------------|
| 👨‍🎓 `Students` | Updated Vikram's email, deleted student 3, inserted students 11-20 |
| 📚 `Courses` | Set course 103 credits to 3, deleted course 105 |
| 🏛️ `Departments` | Inserted `ECONOMICS`, renamed it to `ECO`, then deleted it |
| 👩‍🏫 `Instructors` | Moved instructor 5 to department 3, inserted then deleted instructor 6, added `SALARY` column and filled salaries |
| 📝 `Enrollment` | Changed several `CourseID` values and inserted enrollments 11-23 |

```sql
UPDATE Students SET Email = "viky2549@gmail.com" WHERE StudentID = 6;
DELETE FROM Students WHERE StudentID = 3;
UPDATE Courses SET Credits = 3 WHERE CourseID = 103;
DELETE FROM Courses WHERE CourseID = 105;
UPDATE Instructors SET SALARY = 50000 WHERE InstructorID = 1;
```

---

## 🔍 Queries

### 2️⃣ Students enrolled after 2022 📅

```sql
SELECT * FROM Students
WHERE EnrollmentDate > "2022-12-31"
ORDER BY StudentID;
```

### 3️⃣ Courses in department 2, limited to 5 🔢

```sql
SELECT * FROM Courses
WHERE DepartmentID = 2
LIMIT 5;
```

### 4️⃣ Courses with more than 5 students 📈

```sql
SELECT E.CourseID, C.CourseName, COUNT(E.StudentID) AS Total_Student
FROM Enrollment AS E
JOIN Courses AS C ON E.CourseID = C.CourseID
GROUP BY E.CourseID, C.CourseName
HAVING COUNT(E.StudentID) > 5;
```

| CourseID | CourseName | Total_Student |
|----------|------------|---------------|
| 101 | Introduction to SQL | 12 |
| 102 | Data Structures | 7 |

### 5️⃣ Students enrolled in **both** course 101 and 102 🤝

```sql
SELECT S.StudentID, S.FirstName, S.LastName
FROM Students AS S
JOIN Enrollment AS E ON E.StudentID = S.StudentID
WHERE E.CourseID IN (101, 102)
GROUP BY S.StudentID, S.FirstName, S.LastName
HAVING COUNT(E.CourseID) = 2;
```

✅ Result: **Krish Delvadiya** and **Aarav Shah**.

### 6️⃣ Students enrolled in **either** course 101 or 102 🔀

```sql
SELECT S.StudentID, S.FirstName, S.LastName
FROM Students AS S
JOIN Enrollment AS E ON S.StudentID = E.StudentID
WHERE E.CourseID = 101 OR E.CourseID = 102;
```

> 💡 Students in both courses appear twice. Use `SELECT DISTINCT` to remove duplicates.

### 7️⃣ Average credits per course (window function) 🪟

```sql
SELECT CourseID, CourseName,
       AVG(Credits) OVER (PARTITION BY CourseName) AS AVG_Credits
FROM Courses;
```

### 8️⃣ Highest-paid instructor in course 101's department 💰

```sql
SELECT I.InstructorID, I.FirstName, I.LastName, C.CourseName, I.Salary
FROM Instructors AS I
JOIN Courses AS C ON I.DepartmentID = C.DepartmentID
WHERE C.CourseID = 101
  AND I.SALARY = (
      SELECT MAX(I1.SALARY)
      FROM Instructors AS I1
      WHERE I1.DepartmentID = C.DepartmentID
  );
```

✅ Result: **Jack William** with a salary of **50000**.

### 9️⃣ Number of students enrolled in each department 🏛️

```sql
SELECT D.DepartmentName, COUNT(E.StudentID) AS Total_Students
FROM Departments AS D
JOIN Courses AS C ON D.DepartmentID = C.DepartmentID
JOIN Enrollment AS E ON E.CourseID = C.CourseID
GROUP BY D.DepartmentName;
```

| DepartmentName | Total_Students |
|----------------|----------------|
| Computer Science | 13 |
| Mathematics | 7 |

### 🔟 `INNER JOIN`: students and their courses 🔗

```sql
SELECT S.StudentID, S.FirstName, S.LastName, C.CourseID, C.CourseName
FROM Students AS S
INNER JOIN Enrollment AS E ON S.StudentID = E.StudentID
INNER JOIN Courses AS C ON C.CourseID = E.CourseID;
```

> 💡 Returns 20 rows. Students enrolled in two courses (Krish and Aarav) appear twice, once per course.

### 1️⃣1️⃣ `LEFT JOIN`: all students and their courses, if any ⬅️

```sql
SELECT S.StudentID, S.FirstName, S.LastName, C.CourseID, C.CourseName
FROM Students AS S
LEFT JOIN Enrollment AS E ON S.StudentID = E.StudentID
LEFT JOIN Courses AS C ON C.CourseID = E.CourseID;
```

> 💡 Returns 21 rows. The extra row is **Isha Gupta**, who has no enrollment, so her course columns show `NULL`.

### 1️⃣2️⃣ Subquery: students in courses with more than 10 students 🧩

```sql
SELECT S.StudentID, S.FirstName, S.LastName, C.CourseID, C.CourseName
FROM Students AS S
INNER JOIN Enrollment AS E ON S.StudentID = E.StudentID
INNER JOIN Courses AS C ON C.CourseID = E.CourseID
WHERE C.CourseID IN (
    SELECT CourseID
    FROM Enrollment
    GROUP BY CourseID
    HAVING COUNT(StudentID) > 10
);
```

✅ Only course **101** (12 students) qualifies.

### 1️⃣3️⃣ Extract the year from `EnrollmentDate` 🗓️

```sql
SELECT StudentID, FirstName, LastName, YEAR(EnrollmentDate) AS EnrollmentYear
FROM Students;
```

### 1️⃣4️⃣ Full name using `CONCAT` ✍️

```sql
SELECT StudentID, CONCAT(FirstName, " ", LastName) AS Full_Name
FROM Students;
```

### 1️⃣5️⃣ Running total of students enrolled in courses 🏃

```sql
SELECT C.CourseID, C.CourseName,
       COUNT(E.StudentID) AS Enrolled_Students,
       SUM(COUNT(E.StudentID)) OVER (ORDER BY C.CourseID) AS Running_Total
FROM Courses AS C
LEFT JOIN Enrollment AS E ON E.CourseID = C.CourseID
GROUP BY C.CourseID, C.CourseName;
```

| CourseID | CourseName | Enrolled_Students | Running_Total |
|----------|------------|-------------------|---------------|
| 101 | Introduction to SQL | 12 | 12 |
| 102 | Data Structures | 7 | 19 |
| 103 | Database Management Systems | 1 | 20 |
| 104 | Operating Systems | 0 | 20 |
| 106 | Computer Networks | 0 | 20 |
| 107 | Python Programming | 0 | 20 |

### 1️⃣6️⃣ `CASE`: classify students as Senior or Junior 🏅

```sql
SELECT StudentID, FirstName, LastName, EnrollmentDate,
       CASE
           WHEN YEAR(CURDATE()) - YEAR(EnrollmentDate) >= 4 THEN 'Senior'
           WHEN YEAR(CURDATE()) - YEAR(EnrollmentDate) < 4 THEN 'Junior'
           ELSE NULL
       END AS Ranking
FROM Students;
```

> 💡 A student is a **Senior** if they enrolled 4 or more years ago, otherwise a **Junior**.

---

## 🧠 Concepts Covered

| Concept | Used in |
|---------|---------|
| 🏗️ `CREATE`, `ALTER`, constraints | Setup |
| ✏️ `INSERT`, `UPDATE`, `DELETE` | Task 1 |
| 🔎 `WHERE`, `ORDER BY`, `LIMIT` | 2, 3 |
| 📊 `GROUP BY`, `HAVING`, aggregates | 4, 5, 9 |
| 🔗 `INNER JOIN`, `LEFT JOIN` | 10, 11 |
| 🧩 Subqueries (including correlated) | 8, 12 |
| 🪟 Window functions (`OVER`, `PARTITION BY`) | 7, 15 |
| 📅 Date functions (`YEAR`, `CURDATE`) | 13, 16 |
| 🔤 String functions (`CONCAT`) | 14 |
| 🔀 `CASE` expressions | 16 |

---

## 📝 Notes

- ⚠️ Student `3` and course `105` were **deleted** in Task 1, so they no longer appear in the results. Their enrollments were removed too, through `ON DELETE CASCADE`.
- ⚠️ The `Students` insert for IDs 11-15 and the `Enrollment` insert for IDs 11-23 each need a comma between the first row and the next one. A missing comma causes a syntax error.
- ⚠️ In query 8, joining `Instructors` to `Courses` by department links instructors to every course in their department, not necessarily the course they teach.
- ⚠️ Queries 9 and 15 only count departments and courses that have enrollments. Use `LEFT JOIN` if empty groups should be included.
- 📆 Queries 13 and 16 depend on the current date (`CURDATE()`), so the Senior/Junior results change over time.

---

## ▶️ How to Run

```bash
mysql -u root -p
```

```sql
SOURCE path/to/your_script.sql;
```

Or paste the statements in order into the MySQL command line or MySQL Workbench. ✨

---

Made with 💙 for learning SQL.
