# Task 1: Deploy Targets & Network Configuration

## Objective
To deploy Damn Vulnerable Web Application (DVWA) and Metasploitable 2 on a Host-only network, confirm connectivity via Nmap from Kali Linux, and ensure the targets are isolated from the internet. 

## 1. Network Configuration & Target Details
- **Hypervisor:** Oracle VirtualBox
- **Network Adapter Type:** Host-Only Adapter
- **Kali Linux IP:** `192.168.56.101` *(Note: Ahiya tamaru actual Kali IP lakho jo alag hoy)*
- **Metasploitable 2 IP:** `192.168.56.102` (Hosts the default DVWA installation)

### Evidence: Metasploitable 2 IP Configuration
Metasploitable 2 ma `ifconfig` command run kari ne IP address confirm karyo.
![Metasploitable IP](/Findings/task-1/metasploitable_ip.png)

---

## 2. Target Confirmation (Connectivity & Scanning)
Kali Linux thi Metasploitable 2 vachche network connectivity check karva mate `ping` ane `nmap` no upyog karyo.

### A. Ping Test
**Command:** 
```bash
ping 192.168.56.102
```

* Result: 0% packet loss. Target successfully reachable che ane Host-Only network barabar kaam kari rahyu che.
![ping_test ](/Findings/task-1/ping_test.png)


### B. Nmap Scan
**Command:**
```bash 
nmap -sV 192.168.56.102
```
* Result: Metasploitable 2 par ghana vulnerable services open joya. (e.g., Port 21 FTP, Port 22 SSH, Port 23 Telnet, Port 80 HTTP/Apache, Port 3306 MySQL, etc.).

![nmap_scan](/Findings/task-1/nmap_scan.png)

## 3. DVWA Setup
* Metasploitable 2 server par already installed DVWA ne Kali Linux na browser ma open karyu.

 * URL: http://192.168.56.102/dvwa/

* Default Credentials Used: Username: admin | Password: password

* Login thaya baad, database initialize karva mate "Create / Reset Database" button par click karyu ane setup successfully complete karyu.

## Evidence: DVWA Login & Setup
![dvwa_login](/Findings/task-1/dvwa_login.png)
![dvwa_setup](/Findings/task-1/dvwa_setup.png)

## 4. Security Level Configuration
* Aagal na hands-on penetration testing tasks (SQLi, XSS, Command Injection, etc.) karva mate DVWA nu security level default "High" thi "Low" par set karyu, jethi beginner level na vulnerabilities easily test thai sake.

## Evidence: Security Level Low
![security_low](/Findings/task-1/security_low.png)

## 5. Isolation Confirmation (Bonus Check)
* Aa step assignment ma strictly na hoy to pan, Host-Only network perfect che e prove karva mate:
Kali Linux ma internet (e.g., ping 8.8.8.8) ping karva ni koshish kari, toh te fail thayu. Aathi confirm thay che ke aa lab environment internet thi 100% isolated che ane safe che.

![ping 8.8.8.8](/Findings/task-1/ping.png)

