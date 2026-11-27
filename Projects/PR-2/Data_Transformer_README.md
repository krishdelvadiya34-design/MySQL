# 🔄 PR-2: Data Transformer (MySQL)

> 📚 A hands-on SQL practice project covering **joins, subqueries, date functions, string functions, window functions and CASE logic** using three simple tables: Customers, Orders and Employees.

---

## 📑 Table of Contents

- [🛠️ Database Setup](#️-database-setup)
- [🗂️ Tables](#️-tables)
  - [👥 Customers](#-customers)
  - [🛒 Orders](#-orders)
  - [💼 Employees](#-employees)
- [🔗 Joins (Q1–Q4)](#-joins-q1q4)
- [🔍 Subqueries (Q5–Q6)](#-subqueries-q5q6)
- [📅 Date Functions (Q7–Q9)](#-date-functions-q7q9)
- [🔤 String Functions (Q10–Q13)](#-string-functions-q10q13)
- [📈 Window Functions (Q14–Q15)](#-window-functions-q14q15)
- [🧠 CASE Statements (Q16–Q17)](#-case-statements-q16q17)
- [📝 Quick Cheat Sheet](#-quick-cheat-sheet)

---

## 🛠️ Database Setup

```sql
CREATE DATABASE DATA_TRANSFORMER;
USE DATA_TRANSFORMER;
```

🏗️ Creates a new database and switches into it so all tables are created inside it.

---

## 🗂️ Tables

### 👥 Customers

Stores basic details of every registered customer.

```sql
CREATE TABLE CUSTOMERS(
    CustomerID INT PRIMARY KEY AUTO_INCREMENT,
    FirstName VARCHAR(30),
    LastName VARCHAR(30),
    Email VARCHAR(50),
    RegistrationDate DATE
);
```

| Column | Type | Meaning |
|---|---|---|
| 🆔 CustomerID | INT (PK) | Unique ID of the customer |
| 🙂 FirstName | VARCHAR(30) | First name |
| 🙂 LastName | VARCHAR(30) | Last name |
| 📧 Email | VARCHAR(50) | Email address |
| 📆 RegistrationDate | DATE | Date the customer signed up |

📊 **8 customers** inserted (IDs 101–108).

---

### 🛒 Orders

Stores every order placed by customers.

```sql
CREATE TABLE ORDERS(
    OrderID INT PRIMARY KEY AUTO_INCREMENT,
    CustomerID INT,
    OrderDate DATE,
    TotalAmount FLOAT
);
```

| Column | Type | Meaning |
|---|---|---|
| 🆔 OrderID | INT (PK) | Unique ID of the order |
| 🔗 CustomerID | INT | Which customer placed the order |
| 📆 OrderDate | DATE | When the order was placed |
| 💰 TotalAmount | FLOAT | Total bill of the order |

📊 **12 orders** inserted (IDs 1001–1012).
⚠️ Customers **104 (Priya)** and **108 (Jay)** have **no orders**, which is useful for testing joins.

---

### 💼 Employees

Stores employee details and salaries.

```sql
CREATE TABLE EMPLOYEES(
    EmployeeID INT PRIMARY KEY AUTO_INCREMENT,
    FirstName VARCHAR(30),
    LastName VARCHAR(30),
    Department VARCHAR(30),
    HireDate DATE,
    Salary FLOAT
);
```

| Column | Type | Meaning |
|---|---|---|
| 🆔 EmployeeID | INT (PK) | Unique ID of the employee |
| 🙂 FirstName / LastName | VARCHAR(30) | Employee name |
| 🏢 Department | VARCHAR(30) | IT, HR, Sales, Finance, Marketing |
| 📆 HireDate | DATE | Joining date |
| 💵 Salary | FLOAT | Monthly/annual salary |

📊 **10 employees** inserted (IDs 101–110).

---

## 🔗 Joins (Q1–Q4)

> 💡 A **JOIN** combines rows from two tables using a common column (here, `CustomerID`).

### 1️⃣ INNER JOIN: orders with their customer details

```sql
SELECT O.OrderID, C.CustomerID, C.FirstName, C.LastName, C.Email, C.RegistrationDate
FROM ORDERS AS O
INNER JOIN CUSTOMERS AS C
ON O.CustomerID = C.CustomerID;
```

✅ Returns **only matching rows** (customers who have orders).
📊 Result: **12 rows**. Priya and Jay are missing because they have no orders.

---

### 2️⃣ LEFT JOIN: all customers, with orders if any

```sql
SELECT C.CustomerID, C.FirstName, C.LastName, O.OrderID, O.TotalAmount
FROM CUSTOMERS AS C
LEFT JOIN ORDERS AS O
ON C.CustomerID = O.CustomerID;
```

⬅️ Keeps **every customer** from the left table.
🕳️ Customers without orders show `NULL` in order columns.
📊 Result: **14 rows** (104 and 108 appear with `NULL`).

---

### 3️⃣ RIGHT JOIN: all orders, with customer if any

```sql
SELECT C.CustomerID, C.FirstName, C.LastName, O.OrderID, O.TotalAmount
FROM CUSTOMERS AS C
RIGHT JOIN ORDERS AS O
ON C.CustomerID = O.CustomerID;
```

➡️ Keeps **every order** from the right table.
📊 Result: **12 rows**. Every order has a valid customer, so no `NULL`s here.

---

### 4️⃣ FULL OUTER JOIN (using UNION)

```sql
SELECT C.CustomerID, C.FirstName, C.LastName, O.OrderID, O.OrderDate, O.TotalAmount
FROM CUSTOMERS AS C
LEFT JOIN ORDERS AS O ON C.CustomerID = O.CustomerID

UNION

SELECT C.CustomerID, C.FirstName, C.LastName, O.OrderID, O.OrderDate, O.TotalAmount
FROM CUSTOMERS AS C
RIGHT JOIN ORDERS AS O ON C.CustomerID = O.CustomerID;
```

🔄 MySQL **does not support `FULL OUTER JOIN`** directly, so we combine a LEFT JOIN and a RIGHT JOIN with `UNION`.
🧹 `UNION` automatically removes duplicate rows.
📊 Result: **14 rows**, including every customer and every order.

---

## 🔍 Subqueries (Q5–Q6)

> 💡 A **subquery** is a query inside another query. The inner one runs first and its result is used by the outer one.

### 5️⃣ Orders above the average order amount

```sql
SELECT C.CustomerID, C.FirstName, C.LastName, O.OrderID, O.TotalAmount
FROM CUSTOMERS AS C
LEFT JOIN ORDERS AS O
ON C.CustomerID = O.CustomerID
WHERE TotalAmount > (SELECT AVG(TotalAmount) FROM ORDERS);
```

🧮 Inner query calculates the **average order amount** (≈ 761.96).
📊 Result: **4 orders** above average.

| CustomerID | Name | OrderID | TotalAmount |
|---|---|---|---|
| 107 | RIYA TRIVEDI | 1004 | 1200 |
| 101 | KRISH DELVADIYA | 1006 | 900.5 |
| 102 | RAHUL PATEL | 1007 | 1500 |
| 106 | KARAN MEHTA | 1009 | 1500 |

---

### 6️⃣ Employees earning above the average salary

```sql
SELECT * FROM EMPLOYEES
WHERE SALARY > (SELECT AVG(SALARY) FROM EMPLOYEES);
```

🧮 Average salary = **52,200**.
📊 Result: **4 employees**: Aarav (55k), Ananya (65k), Isha (60k), Arjun (58k). 💰

---

## 📅 Date Functions (Q7–Q9)

### 7️⃣ Extract year and month from a date

```sql
SELECT OrderID, OrderDate,
       YEAR(OrderDate)  AS Order_Year,
       MONTH(OrderDate) AS Order_Month
FROM ORDERS;
```

📆 `YEAR()` pulls out the year → `2025`
🗓️ `MONTH()` pulls out the month number → `7`, `8`

---

### 8️⃣ Days passed since each order

```sql
SELECT CURDATE(), OrderDate,
       DATEDIFF(CURDATE(), OrderDate) AS Difference
FROM ORDERS;
```

⏰ `CURDATE()` gives **today's date**.
➖ `DATEDIFF(a, b)` returns the **number of days** between two dates (a − b).
ℹ️ Results change every day because they depend on the current date.

---

### 9️⃣ Format date as DD-MM-YYYY

```sql
SELECT DATE_FORMAT(OrderDate, '%d-%m-%Y') AS Formated_Date
FROM ORDERS;
```

🎨 `DATE_FORMAT()` changes how a date looks.

| Code | Meaning |
|---|---|
| `%d` | Day (01–31) |
| `%m` | Month (01–12) |
| `%Y` | 4-digit year |

✨ `2025-07-01` → `01-07-2025`

---

## 🔤 String Functions (Q10–Q13)

### 🔟 Combine first and last name

```sql
SELECT CONCAT(FirstName, ' ', LastName) AS FullName
FROM Customers;
```

🧩 `CONCAT()` joins strings together → `KRISH DELVADIYA`

---

### 1️⃣1️⃣ Replace a value in text

```sql
SELECT REPLACE(FirstName, "AMIT", "AMITABH") AS ReNamed
FROM Customers;
```

🔁 `REPLACE(text, find, replace_with)` swaps matching text.
✨ `AMIT` → `AMITABH`; all other names stay the same.
ℹ️ This only changes the **output**, not the actual table data.

---

### 1️⃣2️⃣ Change letter case

```sql
SELECT UPPER(FirstName) AS FirstName,
       LOWER(LastName)  AS LastName
FROM Customers;
```

🔠 `UPPER()` → ALL CAPS
🔡 `LOWER()` → all small
✨ `KRISH | delvadiya`

---

### 1️⃣3️⃣ Remove extra spaces from emails

```sql
SELECT Email, TRIM(Email) AS TRIMED_Email
FROM Customers;
```

✂️ `TRIM()` removes **leading and trailing spaces**.
✨ `"   krish1429@gamil.com    "` → `"krish1429@gamil.com"`
ℹ️ Some emails were updated with extra spaces before this query to demonstrate `TRIM()`.

---

## 📈 Window Functions (Q14–Q15)

> 💡 **Window functions** calculate values across rows **without merging them into one row** (unlike `GROUP BY`).

### 1️⃣4️⃣ Running total of order amounts

```sql
SELECT *,
       SUM(TotalAmount) OVER (ORDER BY OrderDate) AS RunningTotal
FROM ORDERS;
```

➕ Adds each order's amount to all previous ones, in date order.

| OrderID | TotalAmount | RunningTotal |
|---|---|---|
| 1001 | 250.25 | 250.25 |
| 1002 | 500.5 | 750.75 |
| 1003 | 750.75 | 1501.5 |
| … | … | … |
| 1012 | 690 | **9143.5** 🏁 |

---

### 1️⃣5️⃣ Rank orders by amount

```sql
SELECT *,
       RANK() OVER (ORDER BY TotalAmount DESC) AS RANKING
FROM ORDERS;
```

🏆 Highest amount gets rank **1**.
🤝 Ties get the **same rank**, and the next rank is **skipped**.

| OrderID | TotalAmount | RANKING |
|---|---|---|
| 1007 | 1500 | 🥇 1 |
| 1009 | 1500 | 🥇 1 |
| 1004 | 1200 | 🥉 3 ← rank 2 skipped |

💡 Use `DENSE_RANK()` instead if you don't want ranks to be skipped.

---

## 🧠 CASE Statements (Q16–Q17)

> 💡 `CASE` works like **if / else** in SQL. It checks conditions top to bottom and returns the first match.

### 1️⃣6️⃣ Assign discount based on order amount

```sql
SELECT *,
CASE
    WHEN TotalAmount < 500 THEN "0%"
    WHEN TotalAmount >= 500 AND TotalAmount < 1000 THEN "5%"
    WHEN TotalAmount >= 1000 THEN "10%"
    ELSE "NULL"
END AS "DISCOUNT"
FROM ORDERS;
```

| Order Amount | Discount |
|---|---|
| Below 500 | 🚫 0% |
| 500 – 999.99 | 🏷️ 5% |
| 1000 and above | 🎉 10% |

📊 Result: 3 orders get 0%, 6 get 5%, 3 get 10%.

---

### 1️⃣7️⃣ Categorize employee salaries

```sql
SELECT *,
CASE
    WHEN SALARY < 50000 THEN "LOW"
    WHEN SALARY >= 50000 AND SALARY < 60000 THEN "MEDIUM"
    WHEN SALARY >= 60000 THEN "HIGH"
    ELSE "NULL"
END AS "CATEGORIZE SALARY"
FROM Employees;
```

| Salary Range | Category |
|---|---|
| Below 50,000 | 🔻 LOW |
| 50,000 – 59,999 | ➖ MEDIUM |
| 60,000 and above | 🔺 HIGH |

📊 Result: 4 LOW, 4 MEDIUM, 2 HIGH.

---

## 📝 Quick Cheat Sheet

| Concept | Keyword | What it does |
|---|---|---|
| 🔗 Inner Join | `INNER JOIN` | Only matching rows |
| ⬅️ Left Join | `LEFT JOIN` | All rows from left table |
| ➡️ Right Join | `RIGHT JOIN` | All rows from right table |
| 🔄 Full Join | `LEFT JOIN UNION RIGHT JOIN` | All rows from both tables |
| 🔍 Subquery | `(SELECT ...)` | Query inside a query |
| 📆 Year / Month | `YEAR()`, `MONTH()` | Extract parts of a date |
| ⏰ Today | `CURDATE()` | Current date |
| ➖ Day gap | `DATEDIFF()` | Days between two dates |
| 🎨 Date format | `DATE_FORMAT()` | Change date display |
| 🧩 Join text | `CONCAT()` | Combine strings |
| 🔁 Replace text | `REPLACE()` | Swap part of a string |
| 🔠 Case change | `UPPER()`, `LOWER()` | Change letter case |
| ✂️ Trim | `TRIM()` | Remove extra spaces |
| ➕ Running total | `SUM() OVER()` | Cumulative sum |
| 🏆 Ranking | `RANK() OVER()` | Rank rows with gaps on ties |
| 🧠 Conditions | `CASE WHEN` | If / else logic |

---

⭐ **Happy Querying!** 🚀
