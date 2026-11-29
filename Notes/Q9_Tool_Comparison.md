# Q9 – Tool Comparison Table

## Overview

This note compares six widely used security tools encountered in VAPT and web security labs. The comparison covers their **primary purpose**, whether they are **manual or automated**, and their **licensing model**. These tools span reconnaissance, web application testing, SQL injection exploitation, and authentication attacks.

---

## Tool Comparison Table

| Tool | Purpose | Manual or Automated | Free or Paid |
| :--- | :--- | :--- | :--- |
| **Burp Suite** | Web application security testing: intercepting proxy, scanner, repeater, intruder (brute force/fuzzing), decoder, comparer. Used for manual testing of web vulnerabilities (SQLi, XSS, auth flaws). | Both (manual proxy/repeater + automated scanner in Pro) | Community Edition: **Free**; Professional: **Paid** (annual license) |
| **OWASP ZAP** | Open-source web application security scanner and intercepting proxy. Automated scanning, spidering, passive/active scanning, fuzzing. Popular alternative to Burp Suite. | Both (automated scan + manual proxy/breakpoints) | **Free** (open source, Apache 2.0) |
| **Nmap** | Network discovery and security auditing: port scanning, service/version detection, OS fingerprinting, NSE script scanning. Foundation of reconnaissance and scanning phases. | Both (automated scan commands + manual analysis) | **Free** (open source, GPL); Nmap Pro/Enterprise: Paid |
| **Nikto** | Web server scanner: detects outdated server software, dangerous files/CGIs, default credentials, and misconfigurations. Focuses on server-level issues. | **Automated** (command-line scanner) | **Free** (open source, GPL) |
| **sqlmap** | Automated SQL injection detection and exploitation: identifies injection types (in-band, blind, time-based), enumerates databases, dumps tables, can achieve OS shell. | **Automated** (command-line with options for manual tuning) | **Free** (open source, GPL) |
| **Hydra** | Network login cracker: brute-force and dictionary attacks against authentication services (SSH, FTP, HTTP, RDP, etc.). Used in exploitation phase for credential attacks. | **Automated** (command-line with wordlists/rules) | **Free** (open source, AGPL) |

---

## Detailed Notes

### Burp Suite
- **Best for**: Manual web app testing with full control over requests/responses. The **Repeater** allows modifying and replaying individual requests; **Intruder** automates payload injection for fuzzing and brute force.
- **Limitation**: The Community Edition lacks the automated vulnerability scanner (available only in Professional).
- **Typical phase**: Scanning & Exploitation.

### OWASP ZAP
- **Best for**: Automated web app scanning with a free, open-source tool. Includes **spider** (crawling), **passive scan** (non-intrusive), **active scan** (intrusive), and **fuzzer**.
- **Limitation**: Active scan can be noisy and may trigger WAFs; manual verification of findings is recommended.
- **Typical phase**: Scanning & Exploitation.

### Nmap
- **Best for**: Network reconnaissance and enumeration. NSE (Nmap Scripting Engine) scripts can extend it to vulnerability detection (e.g., `--script vuln`).
- **Limitation**: Not a web application scanner; focuses on network-level discovery.
- **Typical phase**: Reconnaissance & Scanning.

### Nikto
- **Best for**: Quick web server-level checks (e.g., outdated Apache, exposed admin panels, default files).
- **Limitation**: Very noisy (detectable by IDS/WAF); produces many false positives; not a replacement for manual web testing.
- **Typical phase**: Scanning.

### sqlmap
- **Best for**: Confirming and exploiting SQL injection after manual detection. Supports all major database engines and injection types.
- **Limitation**: Automated exploitation can be destructive (e.g., `--dump` pulls entire tables); always use with caution and within scope.
- **Typical phase**: Exploitation.

### Hydra
- **Best for**: Credential attacks against login services. Supports over 50 protocols and allows custom wordlists.
- **Limitation**: Generates high-volume login attempts—can lock out accounts or trigger alerts; must be rate-limited in RoE.
- **Typical phase**: Exploitation.

---

## Summary: Manual vs Automated vs Paid

| Tool | Automation Level | License |
| :--- | :--- | :--- |
| Burp Suite | Hybrid (manual proxy + automated scan in Pro) | Free (Community) / Paid (Pro) |
| OWASP ZAP | Hybrid (automated scan + manual proxy) | Free |
| Nmap | Hybrid (automated scan + manual analysis) | Free (Pro/Enterprise paid) |
| Nikto | Automated | Free |
| sqlmap | Automated | Free |
| Hydra | Automated | Free |

**Key takeaway**: No single tool covers the full VAPT lifecycle. **Nmap** anchors reconnaissance; **Nikto/ZAP/Burp** handle web scanning; **Burp Repeater/Intruder** enable manual exploitation; **sqlmap** and **Hydra** automate specific attack classes. Automated tools **complement** manual testing—they do not replace it.

---

## References

1. Burp Suite Documentation (PortSwigger)
2. OWASP ZAP Official Documentation
3. Nmap Official Reference Guide
4. Nikto GitHub Repository
5. sqlmap Official Documentation
6. Hydra GitHub Repository


