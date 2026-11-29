# PortSwigger SQLi Lab 2 – SQL injection vulnerability allowing login bypass

## 1. Objective
The goal of this lab is to exploit a SQL injection vulnerability in the login function to bypass authentication and log in to the application as the `administrator` user.

## 2. Vulnerability Type
- **Type:** In-Band SQL Injection (Authentication Bypass).
- **Context:** The application inserts user-supplied input (username and password) directly into the backend SQL query without proper sanitization or parameterization.

## 3. Steps to Exploit
**Step 1:** Navigate to the "My Account" login page of the lab.
**Step 2:** Enter the target username (as specified in the lab description) and any random password.
- Username: `administrator`
- Password: `password123` (or anything)

**Step 3:** Modify the `username` parameter to inject a SQL payload. 
- We add a single quote `'` to break out of the string literal.
- We add a double dash `--` to comment out the rest of the SQL query (specifically, the password check part).

**Payload used in Username field:** 
`administrator'--`

*(Note: In SQL, `--` starts a comment. A space after `--` is required in some databases, but the browser/backend usually handles it or it's already present in the application logic).*

**Step 4:** Leave the Password field empty or type anything (e.g., `123`), and click "Log in".

**Resulting SQL Query (Theoretical):**
```sql
SELECT * FROM users WHERE username = 'administrator'--' AND password = '123'

```

* Because -- comments out the password check, the query effectively becomes just:
  ```  SELECT * FROM users WHERE username = 'administrator'   ``` 

* The database finds the user administrator, ignores the password validation, and successfully logs the attacker in.

## 4. Evidence
(Tamara screenshots mujab)

Screenshot 3: Shows the login form where the payload administrator'-- is entered in the Username field.


Screenshot 2: Shows the successful result — the lab is marked as "Solved" in green, and the page displays "My Account" with the message "Your username is: administrator".

## 5. Remediation (How to Fix)
Parameterized Queries (Prepared Statements): This is the primary fix. The login query should use placeholders:
SELECT * FROM users WHERE username = ? AND password = ?
The application must bind the user input to these placeholders. The database will treat administrator'-- as a literal string, not as SQL code, and the login will fail.

Input Sanitization/Validation: While not a complete fix, validating that the username only contains expected characters can help reduce the attack surface.

