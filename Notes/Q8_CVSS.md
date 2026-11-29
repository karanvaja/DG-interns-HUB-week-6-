# Q8 – CVSS v3.1: Base Metrics, Severity Bands & Scoring Own Findings

## 1. What CVSS v3.1 Measures

CVSS (Common Vulnerability Scoring System) v3.1 provides a standardized way to score the **intrinsic severity** of a vulnerability. It is designed to measure severity, **not overall risk**—the Base Score should be supplemented with environmental context and threat intelligence for a complete risk assessment [citation:1][citation:13].

The Base Score is calculated from eight mandatory metrics that fall into two groups: **Exploitability** (how the vulnerability is accessed) and **Impact** (what happens if exploited).

---

## 2. The Eight Base Metrics

| Metric | Abbrev. | Values | Meaning |
| :--- | :--- | :--- | :--- |
| **Attack Vector** | AV | N / A / L / P | Network (remote), Adjacent (LAN), Local (shell), Physical (console) [citation:3][citation:5] |
| **Attack Complexity** | AC | L / H | Low (no special conditions) vs. High (race condition, specific timing) [citation:14] |
| **Privileges Required** | PR | N / L / H | None (unauthenticated), Low (regular user), High (admin) [citation:3] |
| **User Interaction** | UI | N / R | None (attacker alone) vs. Required (victim must click/open) [citation:14] |
| **Scope** | S | U / C | Unchanged (same component) vs. Changed (affects other components, e.g., container escape) [citation:14] |
| **Confidentiality** | C | N / L / H | Impact on data secrecy [citation:3] |
| **Integrity** | I | N / L / H | Impact on data accuracy/trustworthiness [citation:3] |
| **Availability** | A | N / L / H | Impact on service uptime [citation:3] |

A complete vector string looks like: `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` [citation:2].

---

## 3. Severity Bands

The numeric score (0.0–10.0) maps to qualitative ratings as follows [citation:13]:

| Rating | CVSS Score |
| :--- | :--- |
| **None** | 0.0 |
| **Low** | 0.1 – 3.9 |
| **Medium** | 4.0 – 6.9 |
| **High** | 7.0 – 8.9 |
| **Critical** | 9.0 – 10.0 |

These bands are optional but widely used for prioritization. A score of 4.0 is Medium; 9.8 is Critical [citation:2][citation:3].

---

## 4. Scoring Three Findings from Hands-On Labs

The following three findings are representative of vulnerabilities encountered in DVWA and Metasploitable 2. Each is scored using the FIRST CVSS v3.1 calculator methodology.

### Finding 1: SQL Injection in DVWA (Low Security)

**Description**: The `id` parameter on the SQL Injection page is vulnerable to in-band SQL injection. An attacker can extract the entire `users` table, including usernames and password hashes.

**Scoring rationale**:
- **AV:N** – Exploitable over the network via HTTP.
- **AC:L** – No special conditions; a simple `'` triggers the vulnerability.
- **PR:N** – No authentication required on the Low security setting.
- **UI:N** – Attacker acts alone.
- **S:U** – Only the database and application are affected.
- **C:H** – Full database read access (credentials, PII).
- **I:H** – Data can be modified or deleted via SQLi.
- **A:H** – Tables can be dropped, causing denial of service.

**Vector**: `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H`
**Base Score**: **9.8 (Critical)** [citation:3][citation:14]

---

### Finding 2: Reflected XSS in DVWA

**Description**: The `name` parameter on the XSS Reflected page reflects user input without encoding. An attacker can craft a URL that executes JavaScript in the victim's browser.

**Scoring rationale**:
- **AV:N** – Exploitable via a crafted URL over the network.
- **AC:L** – No special conditions.
- **PR:N** – No authentication required.
- **UI:R** – Victim must click the malicious link.
- **S:C** – Script executes in the victim's browser, affecting a component beyond the server (scope changed) [citation:14].
- **C:L** – Limited confidentiality impact (session token theft possible).
- **I:L** – Limited integrity impact (page defacement possible).
- **A:N** – No availability impact.

**Vector**: `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:N`
**Base Score**: **6.1 (Medium)** [citation:3][citation:5][citation:14]

---

### Finding 3: Command Injection in DVWA

**Description**: The `ip` parameter on the Command Injection page passes input to the system shell. An attacker can append commands (e.g., `; whoami`) to execute arbitrary OS commands as the web server user.

**Scoring rationale**:
- **AV:N** – Exploitable via HTTP request.
- **AC:L** – Simple metacharacter injection.
- **PR:N** – No authentication required on Low security.
- **UI:N** – Attacker acts alone.
- **S:U** – Command execution occurs within the same security authority as the vulnerable component.
- **C:H** – Full filesystem read access.
- **I:H** – Files and system configuration can be modified.
- **A:H** – Processes/services can be stopped.

**Vector**: `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H`
**Base Score**: **9.8 (Critical)** [citation:3][citation:14]

---

## 5. Summary of Scored Findings

| Finding | Vector | Base Score | Severity |
| :--- | :--- | :--- | :--- |
| SQL Injection (DVWA) | `AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` | 9.8 | Critical |
| Reflected XSS (DVWA) | `AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:N` | 6.1 | Medium |
| Command Injection (DVWA) | `AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` | 9.8 | Critical |

**Important note**: These scores reflect the **intrinsic severity** of the vulnerabilities in the lab environment. In a real engagement, the Environmental metrics (e.g., asset criticality, network exposure, compensating controls) would modify the final risk prioritization. The Base Score answers *"how bad is this flaw?"*—the Environmental Score answers *"how bad is it for us?"* [citation:1][citation:5].

---

## References

1. FIRST – CVSS v3.1 Specification Document [citation:2]
2. FIRST – CVSS v3.1 User Guide [citation:1]
3. CompTIA CySA+ Lab 16 – CVSS Scoring and Prioritization [citation:3][citation:5]
4. CVSS v3.1 Scoring Guide for Pentest Reports [citation:14]
5. Safeguard.sh – CVSS v3.1 Reference [citation:13]


