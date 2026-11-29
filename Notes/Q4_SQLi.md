# Q4 – SQL Injection (In-Band, Blind, Time-Based)

## 1. What is SQL Injection?

SQL Injection (SQLi) occurs when an application concatenates untrusted input directly into a SQL query. The database cannot distinguish between the developer's intended SQL code and the attacker's injected input, allowing the attacker to alter the query's logic or extract arbitrary data [citation:4][citation:8].

The root cause is always the same: **string concatenation into a query**. The fix is always the same: **parameterized queries (prepared statements)** [citation:8].

---

## 2. Types of SQL Injection & Payload Examples

SQL injection is commonly classified into three major categories: **In-band**, **Blind (Inferential)**, and **Out-of-band** [citation:12]. The assignment focuses on the first two.

### 2.1 In-Band SQL Injection

In-band SQLi uses the **same communication channel** for both launching the attack and retrieving results. The attacker can see the output directly in the HTTP response [citation:12].

**Error-Based SQLi**: Relies on database error messages to reveal information about the database structure. An unfiltered single quote (`'`) is often enough to trigger a syntax error [citation:1][citation:12].

| Payload | Context | Expected Effect |
| :--- | :--- | :--- |
| `'` | String parameter | Causes syntax error revealing database type/version |
| `' OR '1'='1` | Login form (username field) | Bypasses authentication by making condition always true [citation:2][citation:6] |
| `admin' --` | Login form | Comments out password check, logs in as admin [citation:2] |

**Union-Based SQLi**: Uses the `UNION` operator to append a second `SELECT` statement, retrieving data from other tables in the same response [citation:1][citation:12].

| Payload | Context | Expected Effect |
| :--- | :--- | :--- |
| `' UNION SELECT null, null --` | String parameter with 2 columns | Tests column count |
| `' UNION SELECT username, password FROM users --` | String parameter with 2 columns | Extracts credentials from `users` table |
| `1 UNION SELECT table_name, null FROM information_schema.tables --` | Numeric parameter | Enumerates database tables (MySQL) |

### 2.2 Blind SQL Injection (Inferential)

In blind SQLi, **no data is returned** in the response. The attacker infers information by observing behavioral differences (Boolean) or response timing (Time-based) [citation:1][citation:12].

**Boolean-Based Blind SQLi**: The attacker sends queries that force a TRUE or FALSE condition. The page content changes depending on the result, allowing character-by-character extraction [citation:1][citation:12].

| Payload | Context | Expected Effect |
| :--- | :--- | :--- |
| `' AND 1=1 --` | String parameter | Page loads normally (TRUE) |
| `' AND 1=2 --` | String parameter | Page content differs or shows empty (FALSE) |
| `' AND SUBSTRING(database(),1,1)='d' --` | String parameter | Tests if first character of DB name is 'd' |

**Time-Based Blind SQLi**: The attacker injects a query that forces a **time delay** only if a condition is TRUE. If the response is delayed, the condition was true [citation:1][citation:12].

| Payload | Context | Expected Effect |
| :--- | :--- | :--- |
| `' AND SLEEP(5) --` | MySQL string parameter | Response delayed by 5 seconds if injectable |
| `'; WAITFOR DELAY '0:0:5' --` | MSSQL string parameter | Response delayed by 5 seconds |
| `' AND IF(1=1, SLEEP(5), 0) --` | MySQL string parameter | Delays only if condition is true |

> **Note**: These payloads are for educational use in DVWA/Metasploitable labs only. Never test on systems without written authorization.

---

## 3. Prevention Using Prepared Statements

### Why Prepared Statements Work

Prepared statements (parameterized queries) **separate the SQL structure from the data values**. The query template is sent to the database first, and the user input is bound as a parameter afterward. The database driver ensures the input is treated **strictly as data**, never as SQL code [citation:4][citation:8][citation:14].

This is fundamentally different from escaping or sanitization—it is a **structural separation** that makes injection impossible for bound values, regardless of what characters they contain [citation:8].

### Vulnerable Code vs. Safe Code

**Vulnerable (Java)** – String concatenation [citation:4]:
```java
// UNSAFE: user input is concatenated directly
String query = "SELECT account_balance FROM user_data WHERE user_name = '"
    + request.getParameter("customerName") + "'";
Statement statement = connection.createStatement();
ResultSet results = statement.executeQuery(query);

```

## The input tom' or '1'='1 is treated as a literal username to match, not as SQL syntax 

### Additional Defenses (Defense in Depth)

| **Defense** | **Purpose** |
|---|---|
| **Allow-list input validation** | For structural parts that cannot be parameterized (table names, column names, `ORDER BY` direction), map user input to a fixed list of permitted values. |
| **Least-privilege database accounts** | The application's DB account should only have the permissions it needs (e.g., no `DROP`, no admin access). This limits the blast radius if injection occurs. |
| **Disable verbose error messages** | Detailed SQL errors help attackers confirm injectability and learn the schema. Return generic errors and log details server-side. |
| **WAF (Web Application Firewall)** | Blocks low-effort scanners but can be bypassed with encoding. Never treat it as the primary fix. |



## 4. Summary Table

| **Injection Type** | **Channel** | **Attacker Sees Output?** | **Key Characteristic** | **Example Payload** |
|---|---|---|---|---|
| **In-band (Error)** | Same | Yes (error messages) | Database errors reveal structure | `'` |
| **In-band (Union)** | Same | Yes (query results) | `UNION` appends data to response | `' UNION SELECT username, password FROM users --` |
| **Blind (Boolean)** | Same | No (only TRUE/FALSE behavior) | Page content changes based on condition | `' AND 1=1 --` vs `' AND 1=2 --` |
| **Blind (Time-based)** | Same | No (only timing) | Response delayed if condition true | ` AND SLEEP(5) --` |


## References
* OWASP SQL Injection Prevention Cheat Sheet 

* Zenodo – SQL Injection: A Summary of the Possibilities 

* Acunetix – Types of SQL Injection 

* SAP MaxDB Security Guide – Prepared Statements 

* Armour Infosec – SQL Injection Payload List 

* Safeguard.sh – SQLi Cheat Sheet: Detection and Defensive Patterns


