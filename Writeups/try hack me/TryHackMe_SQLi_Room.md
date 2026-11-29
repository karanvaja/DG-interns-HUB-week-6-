# TryHackMe: SQL Injection Room Writeup

## Room Overview
- **Platform:** TryHackMe
- **Room Name:** SQL Injection
- **Difficulty:** Easy/Medium
- **Objective:** Learn the basics of databases and SQL, understand how SQL injection vulnerabilities work (In-Band, Blind, Out-of-Band), exploit them, and learn how to remediate them.

---

## Task 1: Brief
**Q: What does SQL stand for?**
**Answer:** `Structured Query Language`

---

## Task 2: What is a Database?
A database is an organized collection of data controlled by a DBMS (Database Management System). Data is stored in Tables (grid-like structures) consisting of Columns (fields/data types) and Rows (records).

**Q: What is the acronym for the software that controls a database?**
**Answer:** `DBMS`

**Q: What is the name of the grid-like structure which holds the data?**
**Answer:** `table`

---

## Task 3: What is SQL?
SQL is used to query databases. Key commands learned:
- `SELECT`: Retrieve data.
- `UNION`: Combine results from multiple SELECT statements.
- `INSERT`: Add new data.
- `UPDATE`: Modify existing data.
- `DELETE`: Remove data.

**Q: What SQL statement is used to retrieve data?**
**Answer:** `SELECT`

**Q: What SQL clause can be used to retrieve data from multiple tables?**
**Answer:** `UNION`

**Q: What SQL statement is used to add data?**
**Answer:** `INSERT`

---

## Task 4: What is SQL Injection?
SQL Injection occurs when user-provided data is included in an SQL query without proper validation, allowing attackers to manipulate the query logic.

**Q: What character signifies the end of an SQL query?**
**Answer:** `;`

---

## Task 5: In-Band SQL Injection (Level 1)
In-Band SQLi uses the same communication channel to both launch the attack and gather results. We explored **Error-Based** and **Union-Based** SQLi.

**Exploitation Steps:**
1. Discovered a vulnerability using a single quote (`'`), which threw an SQL error.
2. Used `UNION SELECT` to determine the number of columns: `1 UNION SELECT 1,2,3`.
3. Extracted the database name: `0 UNION SELECT 1,2,database()`.
4. Enumerated tables and columns using `information_schema`.
5. Extracted Martin's password from the `staff_users` table.

**Q: What is the flag after completing level 1?**
**Answer:** `THM{SQL_INJECTION_3840}`

---

## Task 6: Blind SQLi - Authentication Bypass (Level 2)
Blind SQLi happens when we receive little to no feedback from the database, but the injection still works. Authentication bypass is the simplest form, where we trick the login form into returning true.

**Exploitation Steps:**
We used the payload `' OR 1=1;--` in the password field. 
The query `SELECT * FROM users WHERE username='' AND password='' OR 1=1;--` becomes true because 1=1 is always true, bypassing the password check.

**Q: What is the flag after completing level two? (and moving to level 3)**
**Answer:** `THM{SQL_INJECTION_9581}`

---

## Task 7: Blind SQLi - Boolean Based (Level 3)
Boolean-based SQLi relies on true/false responses (like a "taken" username field changing to "false").

**Exploitation Steps:**
1. Confirmed the number of columns: `admin123' UNION SELECT 1,2,3;--`.
2. Discovered the database name character by character (e.g., checking if it starts with 'a', then 's', etc.): `admin123' UNION SELECT 1,2,3 where database() like 's%';--`.
3. Found the database name: `sql_three`.
4. Enumerated tables and columns to eventually find the `admin` username and password (`3845`).

**Q: What is the flag after completing level three?**
**Answer:** `THM{SQL_INJECTION_1093}`

---

## Task 8: Blind SQLi - Time Based (Level 4)
Time-based SQLi uses response delays to infer if a query is true or false, using functions like `SLEEP(x)`.

**Exploitation Steps:**
We used the payload `admin123' UNION SELECT SLEEP(5);--`. If the response is delayed by 5 seconds, it confirms the query executed. We can append conditions to this to extract data.

**Q: What is the final flag after completing level four?**
**Answer:** `THM{SQL_INJECTION_MASTER}`

---

## Task 9: Out-of-Band SQLi
Out-of-Band SQLi requires different channels for launching the attack and gathering results (e.g., using DNS or HTTP requests to an attacker-controlled server).

**Q: Name a protocol beginning with D that can be used to exfiltrate data from a database.**
**Answer:** `DNS`

---

## Task 10: Remediation
Protecting against SQL injection is crucial. The main methods are:
1. **Prepared Statements (Parameterized Queries):** The SQL structure is defined first, and data is added later. This prevents the database from confusing data with executable code.
2. **Input Validation:** Using allow-lists to restrict input to only expected characters or formats.
3. **Escaping User Input:** Prepending backslashes to special characters (less preferred than prepared statements).

**Q: Name a method of protecting yourself from an SQL Injection exploit.**
**Answer:** `Prepared Statements`