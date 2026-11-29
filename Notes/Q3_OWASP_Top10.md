# Q3 – OWASP Top 10 (2021)

## OWASP Top 10 2021 Categories

The OWASP Top 10 is a standard awareness document representing the most critical security risks to web applications. The 2021 edition is used in the labs, though the current edition should be verified at owasp.org [citation:2][citation:4].

| Category | Example | Impact | Fix |
| :--- | :--- | :--- | :--- |
| **A01:2021 – Broken Access Control** | Modifying a URL parameter (`/api/users/1234` → `/api/users/1235`) to access another user's data (IDOR). | Unauthorized access to other users' accounts, data disclosure, privilege escalation. 94% of tested applications had some form of access control failure [citation:2]. | Deny by default; implement server-side access control checks; use indirect references (UUIDs); log and alert on access control failures [citation:3][citation:9]. |
| **A02:2021 – Cryptographic Failures** | Storing passwords with unsalted MD5 or SHA1 hashes; transmitting sensitive data over HTTP instead of HTTPS. | Exposure of sensitive data (credentials, PII, financial data) leading to account takeover or regulatory breach. | Use strong algorithms (bcrypt/Argon2 for passwords, TLS 1.3 for transit); encrypt data at rest; use cryptographically secure random values [citation:3][citation:9]. |
| **A03:2021 – Injection** | SQL injection payload `' OR '1'='1` in a login form bypassing authentication; XSS payload `<script>alert(document.cookie)</script>` in a comment field. | Data theft, authentication bypass, session hijacking, remote code execution (in command injection). XSS now falls under this category [citation:2][citation:4]. | Use parameterized queries/prepared statements; validate and sanitize input; escape output based on context; use CSP headers [citation:3]. |
| **A04:2021 – Insecure Design** | A ticket booking app with no rate limiting on purchases, allowing bots to exhaust inventory. Missing threat modeling during design phase. | Business logic abuse, resource exhaustion, fraud. This is a new 2021 category focusing on design-level flaws [citation:2][citation:4]. | Establish secure development lifecycle; perform threat modeling; integrate security requirements into user stories; implement plausibility checks [citation:9]. |
| **A05:2021 – Security Misconfiguration** | Debug mode enabled in production; default admin credentials (`admin/admin`) still active; verbose error messages exposing stack traces. | Information disclosure, unauthorized access, system compromise. 90% of tested applications had some misconfiguration [citation:2]. | Repeatable automated hardening process; remove unnecessary features; change default credentials; use security headers; review configurations regularly [citation:3][citation:10]. |
| **A06:2021 – Vulnerable and Outdated Components** | Using Apache Struts with a known CVE (e.g., CVE-2017-5638) months after a patch was available (as in Equifax breach). | Full system compromise, data breach, remote code execution. The only category without CVE-to-CWE mappings, so default threat/impact weights are 5.0 [citation:2][citation:4]. | Maintain component inventory; monitor CVE/NVD; remove unused dependencies; use software composition analysis tools; obtain components from official sources only [citation:9]. |
| **A07:2021 – Identification and Authentication Failures** | No rate limiting on login allowing brute force; session tokens that never expire; missing MFA on privileged accounts. | Account takeover, credential stuffing, session hijacking. | Enforce MFA; implement account lockout with exponential back-off; use short-lived session tokens with server-side invalidation; strong password policies [citation:1][citation:7]. |
| **A08:2021 – Software and Data Integrity Failures** | CI/CD pipeline pulls dependencies from public npm without pinning versions or verifying checksums; unsigned firmware updates accepted. | Supply chain attack (e.g., SolarWinds), malicious code injection, system compromise. New 2021 category; insecure deserialization merged here [citation:2][citation:4]. | Pin dependency versions and verify checksums; use digital signatures; restrict CI/CD permissions; avoid deserializing untrusted data [citation:1][citation:7]. |
| **A09:2021 – Security Logging and Monitoring Failures** | No logging on authentication endpoints; 200,000 credential-stuffing attempts over two weeks go undetected until customer complaints. | Breaches go undetected for weeks/months; no forensic evidence; regulatory non-compliance (e.g., CERT-In requires 180-day log retention) [citation:1]. | Log authentication events, privilege escalation, and API errors; ship to centralized SIEM; alert on anomalous patterns; test detection coverage [citation:1]. |
| **A10:2021 – Server-Side Request Forgery (SSRF)** | Submitting `http://169.254.169.254/latest/meta-data/iam/security-credentials/` to an RSS feed URL field, causing the server to fetch AWS credentials. | Access to internal services, cloud metadata credentials, firewall bypass. Ranked #1 in industry survey despite lower testing data [citation:2][citation:4]. | Allowlist permitted URL destinations; block private IP ranges (10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16, 169.254.0.0/16); use IMDSv2 on AWS [citation:1]. |

---

## Key Changes in 2021 Edition

- **Three new categories**: A04 (Insecure Design), A08 (Software and Data Integrity Failures), A10 (SSRF) [citation:2][citation:4].
- **XSS moved**: Cross-Site Scripting is now part of A03 (Injection) rather than a standalone category [citation:2].
- **XXE moved**: XML External Entities now falls under A05 (Security Misconfiguration) [citation:2].
- **Renamed/refocused**: A02 was "Sensitive Data Exposure," now "Cryptographic Failures" (root cause focus); A07 was "Broken Authentication," now includes identification failures [citation:2][citation:4].
- **A01 (Broken Access Control)** moved from #5 to #1; 94% of tested applications had some form of access control failure [citation:2].

---

## References

1. OWASP Top 10 2021 Official Introduction (owasp.org) [citation:2][citation:4]
2. OWASP Top 10 2021 Reference Guide (curiositech GitHub) [citation:3]
3. OWASP Top 10 2021 Detailed Reference (outfitter-dev GitHub) [citation:10]
4. Beagle Security – OWASP Top 10 2021 [citation:7]
5. Bachao.AI – OWASP Top 10 Explained [citation:1]
6. OWASP Top 10 2021 Threat Modeling Toolkit [citation:9]