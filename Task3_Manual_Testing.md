# Task 3: Manual Testing in DVWA

## Objective
To manually identify and exploit at least 6 vulnerabilities in DVWA (at Low security level) across different categories including SQL Injection, XSS, Command Injection, File Upload, and Brute Force. Document the payload, evidence, impact, fix, and CVSS score for each finding.

**Target:** http://127.0.0.1/DVWA/

---

## 1. SQL Injection (SQL Injection Module)
- **Vulnerability Type:** In-Band SQL Injection (UNION-based)
- **Payload Used:** Used `sqlmap` tool for automated dumping. 
  `sqlmap -u "http://127.0.0.1/DVWA/vulnerabilities/sqli/index.php?id=3&Submit=Submit#" --cookie="PHPSESSID=...; security=low" -D dvwa -T users --dump --batch`
- **Evidence:** 
  *(Ahiya screenshot 4 nakho jema users table dump thayelu dekhay che)*
  ![SQLi Evidence](/Findings/task%203/task3_sqli_sqlmap.png)
  ![SQLi Evidence](/Findings/task%203/task3%20_%20sqlmap.png)
- **Impact:** Critical exposure of sensitive data. Tamara screenshot ma dekhay che ke badha users na passwords crack thai gaya (jethi `admin` no password `password` che).
- **Recommended Fix:** Use prepared statements (parameterized queries) to separate code from data.
- **CVSS v3.1 Score:** **9.8 (Critical)**
  *(Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H)*

---

## 2. Reflected Cross-Site Scripting (XSS Reflected Module)
- **Vulnerability Type:** Reflected XSS
- **Payload Used:** `<script>alert('XSS')</script>`
- **Evidence:** 
  *(Ahiya screenshot 7 nakho jema browser ma alert aavto dekhay che)*
  ![Reflected XSS Evidence](/Findings/task%203/task3_xss_reflected.png)
- **Impact:** An attacker can execute arbitrary JavaScript in the victim's browser, leading to session hijacking or phishing.
- **Recommended Fix:** Implement context-aware output encoding (HTML entity encoding) and Content Security Policy (CSP).
- **CVSS v3.1 Score:** **6.1 (Medium)**
  *(Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:N)*

---

## 3. Stored Cross-Site Scripting (XSS Stored Module)
- **Vulnerability Type:** Stored XSS
- **Payload Used:** `<script>alert(document.cookie)</script>`
- **Evidence:** 
  *(Ahiya screenshot 10 nakho jema guestbook ma script store thayelu dekhay che)*
  ![Stored XSS Evidence](/Findings/task%203/task3_xss_stored.png)
- **Impact:** The malicious script is saved in the database and executes every time a user visits the guestbook page, causing mass compromise.
- **Recommended Fix:** Sanitize and validate input on the server side. Use HTML entity encoding before rendering any stored data to the user.
- **CVSS v3.1 Score:** **8.2 (High)**
  *(Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:L/A:N)*

---

## 4. Command Injection (Command Injection Module)
- **Vulnerability Type:** OS Command Injection
- **Payload Used:** `8.8.8.8 && whoami` (or similar)
- **Evidence:** 
  *(Ahiya screenshot 11 nakho jema command execute thai ne output aavyu che)*
  ![Command Injection Evidence](/Findings//task%203/task3_command_injection.png)
- **Impact:** Remote Code Execution (RCE). An attacker can execute arbitrary system commands on the web server.
- **Recommended Fix:** Avoid system shell calls. Use built-in language APIs and strict input validation (allow-list).
- **CVSS v3.1 Score:** **9.8 (Critical)**
  *(Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H)*

---

## 5. Unrestricted File Upload (File Upload Module)
- **Vulnerability Type:** Unrestricted File Upload (Web Shell)
- **Payload Used:** Uploaded a `shell.php` file containing PHP code to execute system commands.
- **Evidence:** 
  *(Ahiya screenshot 12 nakho jema shell.php upload thato dekhay che)*
  ![File Upload Evidence](/Findings/task%203/task3_file_upload.png
  )
- **Impact:** Complete server compromise via Remote Code Execution. The attacker can upload a backdoor and execute commands.
- **Recommended Fix:** Validate file extensions (allow-list), check MIME types, store uploads outside the web root, and disable script execution in upload directories.
- **CVSS v3.1 Score:** **9.8 (Critical)**
  *(Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H)*

---

## 6. Brute Force (Brute Force Module)
- **Vulnerability Type:** Authentication Bypass via Brute Force (using Burp Suite Intruder)
- **Payload Used:** Custom payload list containing common passwords (`password`, `12345`, `12345678`, etc.).
- **Evidence:** 
  *(Ahiya screenshot 14 nakho jema Burp Intruder ma Response Length alag dekhay che)*
  ![Brute Force Evidence](/Findings/task%203/task3_brut_force.png)
  ![Brute Force Evidence](/Findings/task%203/task3_brut_force1.png)
- **Impact:** Attackers can repeatedly guess passwords and gain unauthorized access to user accounts.
- **Recommended Fix:** Implement account lockout policies, rate limiting, CAPTCHA, and require strong passwords with Multi-Factor Authentication (MFA).
- **CVSS v3.1 Score:** **7.5 (High)**
  *(Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N)*

---

## Summary Table

| # | Vulnerability | Module | CVSS Score | Severity |
| :--- | :--- | :--- | :--- | :--- |
| 1 | SQL Injection | SQL Injection | 9.8 | Critical |
| 2 | Reflected XSS | XSS (Reflected) | 6.1 | Medium |
| 3 | Stored XSS | XSS (Stored) | 8.2 | High |
| 4 | Command Injection | Command Injection | 9.8 | Critical |
| 5 | File Upload | File Upload | 9.8 | Critical |
| 6 | Brute Force | Brute Force | 7.5 | High |