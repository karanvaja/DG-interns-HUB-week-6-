# Task 2: Automated Scan with OWASP ZAP

## Objective
To run an OWASP ZAP Spider and Active Scan against DVWA, export the HTML report, analyze the top 5 alerts, determine if they are True Positives or False Positives, and map them to the OWASP Top 10.

## 1. Scan Setup & Execution
- **Tool Used:** OWASP ZAP (Zed Attack Proxy)
- **Target URL:** `http://127.0.0.1/DVWA/` *(Note: Based on the ZAP report)*
- **Scan Type:** Automated Scan (Spider + Active Scan)
- **Date of Scan:** 28 Nov 2026

*(Ahiya ZAP ma Automated Scan run thato hoy tenu screenshot nakho)*
![ZAP Scan Running](/Findings/task%202/7_zap_scan_running.png)

*(Ahiya ZAP Report export karelu tenu thumbnail nakho)*
![ZAP Report](/Findings/task%202/8_zap_report_export.png)


---

## 2. Top 5 Alerts Analysis

Tamara ZAP report ma total 8 alerts hatya, jema thi Top 5 (Medium ane High confidence/severity) na analysis niche aapya che:

### Alert 1: Content Security Policy (CSP) Header Not Set
- **Severity:** Medium
- **Confidence:** High
- **URL and Parameter Affected:** `GET http://127.0.0.1/robots.txt` (Missing Header)
- **True or False Positive:** **True Positive**
  - **Justification:** Server e response ma `Content-Security-Policy` header set nathi karyu. Aa kharekhar ek misconfiguration che, jethi XSS attacks no risk vadhe che.
- **OWASP Top 10 Category:** A05:2021 - Security Misconfiguration

### Alert 2: Missing Anti-clickjacking Header
- **Severity:** Medium
- **Confidence:** Medium
- **URL and Parameter Affected:** `GET http://127.0.0.1/DVWA/` (Missing `X-Frame-Options` or CSP `frame-ancestors`)
- **True or False Positive:** **True Positive**
  - **Justification:** DVWA na login page par anti-clickjacking headers nathi. Aa vastav ma ek vulnerability che jethi attacker page ne iframe ma load kari shakay.
- **OWASP Top 10 Category:** A05:2021 - Security Misconfiguration

### Alert 3: Server Leaks Version Information via "Server" HTTP Response Header Field
- **Severity:** Low
- **Confidence:** High
- **URL and Parameter Affected:** `GET http://127.0.0.1/DVWA/dvwa/css/login.css` (Header: `Server`)
- **True or False Positive:** **True Positive**
  - **Justification:** Response header ma `Server: Apache/2.4.71 (Debian)` dekhay che. Aa information disclosure che je attacker ne specific version na known exploits shodhva ma madad kare che.
- **OWASP Top 10 Category:** A05:2021 - Security Misconfiguration

### Alert 4: Cookie without SameSite Attribute
- **Severity:** Low
- **Confidence:** Medium
- **URL and Parameter Affected:** `GET http://127.0.0.1/DVWA/` (Parameter/Cookie: `security`)
- **True or False Positive:** **True Positive**
  - **Justification:** `security` cookie set thay che tyare tena ma `SameSite` attribute nathi. Aa CSRF (Cross-Site Request Forgery) attacks ne janm aapi shakay che.
- **OWASP Top 10 Category:** A01:2021 - Broken Access Control (specifically CSRF related)

### Alert 5: X-Content-Type-Options Header Missing
- **Severity:** Low
- **Confidence:** Medium
- **URL and Parameter Affected:** `GET http://127.0.0.1/DVWA/dvwa/images/login_logo.png` (Missing Header)
- **True or False Positive:** **True Positive**
  - **Justification:** `X-Content-Type-Options: nosniff` header nathi. Aa older browsers ne MIME-sniffing karva mate allow kare che, jethi te image ne biji rite interpret kari shake (e.g., script tarike).
- **OWASP Top 10 Category:** A05:2021 - Security Misconfiguration

---

## 3. Evidence (Screenshots)
*(Aa badha screenshots tamara "Findings" folder ma save karva)*
1. ZAP Scan Running
2. ZAP HTML Report Export
3. ZAP Alerts Summary (Screenshot showing Medium and Low alerts)
4. Details for Alert 1 & 2 (Medium Severity)
5. Details for Alerts 3, 4, & 5 (Low Severity)

## 4. Conclusion
Automated scanning thi DVWA ma multiple misconfigurations madi. Aa badha alerts **True Positives** che. Real-world scenario ma, aa headers (CSP, X-Frame-Options, etc.) server configuration ma add karine fix karva joiye.