# Task 5: Scanner vs Manual Testing

## 1. What ZAP Missed and Why?

OWASP ZAP ek excellent automated tool che, pan te **manual penetration testing ne replace nathi kari shakatu**. Tamara Task 2 (ZAP Scan) ane Task 3 (Manual DVWA Testing) na results sarkhavta, ZAP e ghana mahatv na vulnerabilities chukavya, jena 3 main karan che:

1. **Business Logic Flaws:** ZAP business logic samjhi nathi shakatu. Jem ke DVWA ma Brute Force attack. ZAP crawl kari shakse che pan te 1000+ passwords try karine login bypass nathi kari shakatu (rate limiting/CSRF na lidhe).
2. **Stored XSS (Persistent Attacks):** ZAP ek page ne scan kare che. Jyare Stored XSS ma payload database ma save thay che ane bija page par execute thay che, ZAP automated rite te "second-order" behavior track nathi kari shakatu.
3. **Chained Attacks:** ZAP ne khabar nathi hoy ke "File Upload" ni vulnerability ne "Command Injection" sathe kevi rite combine karvu. Manual tester aa logic jode che.
4. **CSRF Tokens & Authentication:** ZAP jyare Brute Force attack karvani koshish kare che, tyare te CSRF token na lidhe block thai jay che. Manual ma tame Burp Suite thi token bypass kari ne attack kari sako.

Aakhi rite, ZAP fakt "Surface-level" misconfigurations ane known CVEs shodhe che, jyare Manual Testing thi "Deep-level" logic flaws male che.

---

## 2. Findings Missed by ZAP (Scored with CVSS v3.1)

Ahiya te 3 major findings che je ZAP e miss karya (ke detect na kari sakyo) ane manual testing thi malya. Te badha ne FIRST CVSS v3.1 calculator no upyog kari ne score karyu che.

### Finding 1: Stored XSS (Cross-Site Scripting)
- **Description:** DVWA na Guestbook (XSS Stored) ma malicious script `<script>alert(document.cookie)</script>` save thai gayu. Aa script database ma permanently save thay che ane je pan user page visit karshe tena browser ma execute thashe.
- **Why ZAP Missed:** ZAP e page ne scan karyu pan te payload ne persist (save) kari ne biji request ma execute thato detect nathi kari shakatu.
- **CVSS v3.1 Vector String:** `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:L/A:N`
- **Base Score:** **8.2 (High)**
  *(Ahiya tamaru screenshot nakho jema Stored XSS thayelu dekhay che)*
  ![Stored XSS Evidence](/Findings/task%203/task3_xss_stored.png)

### Finding 2: Command Injection (OS Command Injection)
- **Description:** DVWA na Command Injection module ma input field ma `8.8.8.8 && whoami` nakhi ne system command execute karvama aavi. Aa thi Remote Code Execution (RCE) thay che.
- **Why ZAP Missed:** ZAP e koti koti requests mokli ne time-based ke error-based injection shodhi hoy, pan te `&&` jeva OS operators ne specifically target nathi kari shakatu jyare tak server response ma clear error na aave.
- **CVSS v3.1 Vector String:** `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H`
- **Base Score:** **9.8 (Critical)**
  *(Ahiya tamaru screenshot nakho jema whoami execute thayelu dekhay che)*
  ![Command Injection Evidence](/Findings/task%203/task3_command_injection.png)

### Finding 3: Brute Force (Authentication Bypass)
- **Description:** Burp Suite Intruder no upyog kari ne DVWA na login page par brute force attack karyo ane `12345678` password shodhi kadhyo.
- **Why ZAP Missed:** ZAP automated scan ma login form par 1000+ passwords try nathi kari shakatu, karan ke te CSRF tokens thi block thai jay che ke te "Account Lockout" trigger kari deshe.
- **CVSS v3.1 Vector String:** `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N`
- **Base Score:** **7.5 (High)**
  *(Ahiya tamaru screenshot nakho jema Burp Intruder ma length alag dekhay che)*
  ![Brute Force Evidence](/Findings/task%203/task3_brut_force.png)
  ![Brute Force Evidence](/Findings/task%203/task3_brut_force1.png)

---

## Summary Table

| Finding | Vulnerability Type | ZAP Detected? | CVSS v3.1 Vector | Base Score |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Stored XSS | No | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:L/A:N` | 8.2 (High) |
| 2 | Command Injection | No | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` | 9.8 (Critical) |
| 3 | Brute Force | No | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` | 7.5 (High) |