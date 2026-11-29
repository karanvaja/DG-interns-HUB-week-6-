# Vulnerability Cheat Sheet

This cheat sheet provides a quick reference guide for common web application vulnerabilities, testing techniques/payloads, tools used, and their corresponding fixes.

| Vulnerability | Test Payload or Technique | Tool | Fix |
| :--- | :--- | :--- | :--- |
| **1. SQL Injection (In-Band)** | `' OR 1=1 --` or `1' UNION SELECT user, password FROM users #` | Burp Suite, SQLmap | Use Parameterized Queries (Prepared Statements). |
| **2. SQL Injection (Blind/Time-based)** | `admin' AND SLEEP(5) --` (MySQL) | SQLmap, Manual | Validate input types and use Prepared Statements. |
| **3. Reflected XSS** | `<script>alert('XSS')</script>` in a URL parameter or search field. | Burp Suite, OWASP ZAP | Context-aware Output Encoding (HTML entities) & CSP. |
| **4. Stored XSS** | `<script>alert(document.cookie)</script>` in a comment/guestbook field. | Manual, Burp Suite | Sanitize input on server-side and apply Output Encoding. |
| **5. OS Command Injection** | `127.0.0.1; whoami` or `8.8.8.8 && ls -la` | Burp Suite, Commix | Avoid OS commands; use safe APIs & strict Allow-list validation. |
| **6. Unrestricted File Upload** | Uploading `shell.php` with `<?php system($_GET['cmd']); ?>` | Burp Suite, Manual | Validate file extensions (Allow-list), rename files, store outside web root. |
| **7. Local File Inclusion (LFI)** | `?page=../../../../etc/passwd` | Burp Suite, Manual | Use a fixed allow-list of files; avoid passing user input to include functions. |
| **8. Brute Force (Auth)** | Trying multiple passwords (`admin`, `password`, `123456`) using a wordlist. | Burp Suite Intruder, Hydra | Implement Rate Limiting, Account Lockout, CAPTCHA, and MFA. |
| **9. Missing Anti-CSRF Token** | Replaying a valid request without the `user_token` parameter. | Burp Suite, OWASP ZAP | Implement Synchronizer Token Pattern (Anti-CSRF Tokens) & SameSite Cookies. |
| **10. Missing Security Headers** | Checking response headers for `X-Frame-Options` and `CSP`. | OWASP ZAP, Nikto | Configure the server to send `X-Frame-Options: DENY`, `CSP`, `X-Content-Type-Options`. |
| **11. Cross-Site Request Forgery (CSRF)** | Crafting an HTML form that submits a state-changing request to the vulnerable site. | Burp Suite | Use Anti-CSRF tokens and set cookies to `SameSite=Lax` or `Strict`. |
| **12. Insecure Direct Object Reference (IDOR)** | Changing a URL parameter (e.g., `/api/user?id=123` to `id=124`). | Burp Suite, Manual | Implement proper server-side Access Control checks (Deny by default). |
| **13. Directory Traversal** | `?file=../../../../windows/win.ini` | Burp Suite, DotDotPwn | Sanitize file paths; use `basename()` in PHP; restrict file access. |
| **14. Weak Session IDs** | Analyzing cookie entropy or guessing sequential IDs (`sess-1001`). | Burp Suite Sequencer | Generate long, random session IDs using a cryptographically secure PRNG. |
| **15. Missing Cookie Flags** | Inspecting `Set-Cookie` header for missing `HttpOnly`, `Secure`, or `SameSite`. | OWASP ZAP, Browser DevTools | Set `HttpOnly`, `Secure`, and `SameSite=Strict` on all session cookies. |
