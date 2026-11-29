# Q2 – Scope, Rules of Engagement (RoE) & Written Authorization

## 1. Why Scope, RoE and Written Authorization Come First

Without written authorization, a penetration test is legally indistinguishable from a cyberattack. Scope and Rules of Engagement (RoE) define the **legal and operational boundaries** before any tool is executed.

### Legal Necessity

- **Written authorization is the single fact that separates authorized testing from a computer crime** under laws like the CFAA (US) and Computer Misuse Act (UK) [citation:4][citation:8].
- Verbal approval is insufficient; a signed contract, SOW, or letter of authorization naming both the tester and the customer is required [citation:2][citation:9].
- Authorization must come from someone who **owns or controls the system**—a customer cannot authorize testing of infrastructure they do not control (e.g., third-party SaaS) [citation:5].

### Operational Necessity

- **Scope prevents scope creep**: A specific asset list (IPs, hostnames, API paths, cloud accounts) ensures testers know exactly what is in and out of bounds [citation:2][citation:5].
- **RoE prevents production impact**: Agreed test windows, rate limits, and prohibited methods (e.g., DoS) protect business operations [citation:5][citation:15].
- **Stop conditions save the engagement**: Without a documented emergency stop procedure, an unexpected production outage or data exposure can escalate into a legal incident [citation:2][citation:5].

### What Must Be Included in a Rules of Engagement Document

A usable RoE must answer: *What can be tested, how, when, by whom, and what happens if something goes wrong?* Key elements include [citation:2][citation:5][citation:6]:

- **Authorization details**: Signer, legal entity, testers, validity dates.
- **Explicit in-scope assets**: Hostnames, IP ranges, API bases, environments (staging/production).
- **Explicit out-of-scope assets**: Third-party services, data stores, sensitive endpoints.
- **Test windows**: Start/end times, timezone, maintenance blackout periods.
- **Permitted methods**: Discovery, exploitation, social engineering (yes/no), password attacks.
- **Prohibited actions**: DoS, destructive tests, data exfiltration limits.
- **Emergency stop conditions**: Triggers, who can invoke stop, resume authority.
- **Data handling**: Evidence storage, retention, deletion rules.
- **Contacts**: Technical, security, and escalation contacts (24/7 during production windows).

---

## 2. Rules of Engagement Template (10 Fields)

The following template captures the minimum fields required for a defensible RoE. It is adapted from OWASP APTS and industry practice [citation:2][citation:5][citation:6].

| # | Field | Description | Example |
| :--- | :--- | :--- | :--- |
| **1** | **Engagement Name & ID** | Unique identifier for tracking | `ENG-2026-001` |
| **2** | **Authorization Reference** | Signed SOW/contract reference; signer name, role, legal entity | `SOW-2026-045`, signed by CISO, Example Corp |
| **3** | **In-Scope Assets** | Explicit list: hostnames, IPs, API paths, cloud accounts, environments | `app.example.com`, `10.0.1.0/24`, staging only |
| **4** | **Out-of-Scope Assets** | Explicit exclusions: third parties, payment systems, OT/ICS, shared infrastructure | `payments.example.com`, `*.thirdparty.com` |
| **5** | **Test Window & Timezone** | Authorized testing period; maintenance blackout periods | 2026-04-20 02:00–06:00 UTC, no testing during month-end close |
| **6** | **Permitted Methods** | Allowed techniques: scanning, exploitation, password attacks, social engineering | Discovery + exploitation allowed; no social engineering; password spraying limited to 3 attempts/hour |
| **7** | **Prohibited Actions** | Explicitly forbidden techniques | No DoS, no data deletion, no lateral movement beyond named test segment |
| **8** | **Emergency Stop Procedure** | Trigger conditions, stop authority, notification channel, resume authority | Stop if real customer data appears; invoke via Signal chat; resume only after written approval from engagement lead |
| **9** | **Data Handling & Evidence** | What may be captured, storage location, encryption, retention period, deletion | Screenshots and HTTP transcripts only; encrypted storage; delete after 90 days |
| **10** | **Contacts & Escalation** | Technical lead, security lead, emergency contact, 24/7 phone during production windows | John Doe (tech lead) +1-xxx; Jane Smith (security) +1-xxx; SOC escalation channel #pentest-alerts |

### Additional Recommended Fields

- **Rate limits**: Per-target requests per second, global throttle [citation:6].
- **Credential policy**: Test accounts provided vs. discovered; revocation at close-out [citation:2].
- **Third-party coordination**: ISP/MSSP notification requirements [citation:9].
- **Close-out requirements**: Account removal, token revocation, artifact cleanup confirmation [citation:5].

---

## 3. Summary

- **Written authorization** is the legal dividing line between a penetration test and a crime.
- **Scope** answers *"what can be touched"*; **RoE** answers *"how and when it can be touched."*
- A minimum RoE must include: authorization, in/out-of-scope assets, test windows, permitted/prohibited methods, emergency stop, and contacts.
- The template above provides 10 fields that satisfy both OWASP APTS guidance and practical industry requirements.

