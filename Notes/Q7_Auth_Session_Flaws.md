# Q7 – Authentication & Session Flaws

## Overview

Authentication and session flaws allow attackers to bypass login controls or hijack active sessions. This note covers three common weaknesses—**brute force susceptibility**, **weak session IDs**, and **missing cookie flags**—and explains how a SOC analyst detects each in logs and monitoring data.

---

## 1. Brute Force

### What It Is

Brute force occurs when an attacker repeatedly attempts authentication with different credentials (password guessing, credential stuffing, or password spraying) until access is gained. The vulnerability lies in the application or infrastructure lacking **rate limiting, account lockout, or CAPTCHA** protections.

### Why It Is Dangerous

A successful brute force attack grants the attacker valid credentials, leading to **account takeover**, access to sensitive data, and potentially lateral movement. Automated tools can test thousands of passwords per minute against exposed login endpoints.

### SOC Analyst Detection

A SOC analyst detects brute force by correlating **failed authentication events** across log sources and looking for patterns that deviate from normal behavior.

| Detection Signal | Log Source / Query Logic | Alert Threshold (Example) |
| :--- | :--- | :--- |
| **High volume of failed logons** | Windows Security EventCode 4625; SSH `Failed password`; web app auth logs | 10–15 failures from same source within 5–10 minutes |
| **Failures followed by success** | Correlate failed (4625) then successful (4624) from same IP/user | Any success after 5+ failures in short window |
| **Password spraying** | Count distinct usernames targeted from a single IP | >10 unique accounts from one source |
| **Geographic anomaly** | Failed logins from unusual country/IP not seen in baseline | Impossible travel or new ASN for privileged user |

**Example Splunk SPL query** (adapt field names to environment):
``` index=* EventCode=4625
| stats count, dc(Account_Name) as unique_accounts by IpAddress
| where count > 20 OR unique_accounts > 10
| sort -count

```

**MITRE ATT&CK mapping**: T1110 (Brute Force), sub-techniques T1110.001 (Password Guessing), T1110.003 (Password Spraying).

---

## 2. Weak Session IDs

### What It Is

A weak session ID is one that is **predictable, sequential, or generated with insufficient entropy**. Attackers who can predict or guess valid session IDs can hijack active user sessions without needing credentials. OWASP recommends at least **128 bits of entropy** from a cryptographically secure pseudorandom number generator (CSPRNG).

### Why It Is Dangerous

If session IDs follow a recognizable pattern (e.g., `sess-1000`, `sess-1001`), an attacker can enumerate valid sessions and impersonate other users. This is especially dangerous for privileged accounts. Weak generation often stems from using `Math.random()`, timestamps, or sequential counters instead of `crypto.randomBytes()`.

### SOC Analyst Detection

Detecting weak session IDs in real time is challenging because the flaw is **structural** rather than behavioral. A SOC analyst relies on application-level monitoring and anomaly detection.

| Detection Approach | What to Monitor | Indicator |
| :--- | :--- | :--- |
| **Session ID enumeration attempts** | Multiple requests with different session IDs from same IP | High volume of 401/403 responses or invalid session errors from one source |
| **Session ID entropy analysis** | Sample session cookies issued to different users | Sequential patterns, short length, or embedded predictable data (username, timestamp) |
| **Anomalous session usage** | Same session ID used from different IPs/User-Agents | Session token appearing from two geographic locations simultaneously |
| **Failed session validation spikes** | Server logs for "invalid session" or "session not found" | Sudden increase suggesting guessing attempts |

**Key limitation**: Most SOC tools cannot automatically detect "weak" ID generation from logs alone. This typically requires **code review or dynamic testing** (e.g., Burp Suite Sequencer). The SOC's role is to detect the **exploitation attempts** (enumeration, anomalous reuse), not the flaw itself.

---

## 3. Missing Cookie Flags (HttpOnly, Secure, SameSite)

### What It Is

Session cookies should carry three security flags:

| Flag | Purpose | Risk if Missing |
| :--- | :--- | :--- |
| **HttpOnly** | Prevents JavaScript from reading the cookie via `document.cookie` | XSS can steal the session token |
| **Secure** | Cookie only sent over HTTPS | Token exposed to network sniffing/MITM on HTTP |
| **SameSite** | Restricts cross-site cookie sending (`Lax` or `Strict`) | CSRF attacks can use the session cookie cross-origin |

### Why It Is Dangerous

Missing flags **amplify the impact** of other vulnerabilities. A missing `HttpOnly` flag turns any XSS into full session hijacking. A missing `SameSite` flag re-opens CSRF attack surface. These are typically **Medium severity** when affecting session cookies, and Low for non-session cookies (analytics, preferences).

### SOC Analyst Detection

Cookie flags are set in the `Set-Cookie` HTTP response header. A SOC analyst typically detects their absence through **periodic configuration audits** rather than real-time log analysis.

| Detection Method | What to Check | Tool / Approach |
| :--- | :--- | :--- |
| **HTTP response header monitoring** | Inspect `Set-Cookie` headers from application responses | Proxy logs (if headers are logged), synthetic monitoring |
| **Automated security scanning** | Regular scans for missing flags | OWASP ZAP, Burp Suite, custom scripts checking `Set-Cookie` |
| **WAF / reverse proxy rules** | Enforce flag presence via header rewriting | WAF can add `HttpOnly; Secure; SameSite=Lax` to session cookies |
| **Anomalous cookie usage** (indirect) | Session cookie appearing in cross-site request contexts | Referer/Origin header analysis combined with session activity |

**Example vulnerable header**:  
 ```   Set-Cookie: session=abc123; Path=/
```

**Correct header**:
``` 
 Set-Cookie: session=abc123; HttpOnly; Secure; SameSite=Lax; Path=/; Max-Age=3600
```


**Important SOC note**: Real-time detection of missing flags from logs is difficult unless the SOC ingests HTTP response headers. The practical control is **preventive** (WAF rewriting, CI/CD checks) rather than **detective**.

---

## Summary Table

| Flaw | Root Cause | SOC Detection Method | Primary Detection Signal |
| :--- | :--- | :--- | :--- |
| **Brute Force** | No rate limiting / lockout | Log correlation (failed → success) | High failure volume from single source; success after failures |
| **Weak Session IDs** | Insufficient entropy / predictable generation | Anomaly detection + manual testing | Session enumeration attempts; reuse from different IPs |
| **Missing Cookie Flags** | Developer oversight / misconfiguration | Header audit / scanning / WAF | `Set-Cookie` header lacking `HttpOnly`, `Secure`, or `SameSite` |

---

## References

1. MITRE ATT&CK – Brute Force Detection Strategy (DET0463)
2. OWASP Session Management Cheat Sheet
3. GitHub – Insecure Cookie Configuration Specialist Agent
4. GitHub – HTTP Cookies Misconfiguration (vulnapi)
5. GitHub – Common Detection Searches (Splunk SPL)
6. Elastic Detection Rules – Multiple Logon Failure Followed by Logon Success
7. GitHub – Session Token Insufficient Entropy (OC-033)
8. OWASP Wiki – Session Attacks Detection (archived)
9. OWASP Wiki – Session Management Cheat Sheet (WAF section)

