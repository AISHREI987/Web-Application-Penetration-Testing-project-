```text
███╗   ███╗███████╗██████╗ ██╗██████╗  ██████╗ ███████╗ █████╗
████╗ ████║██╔════╝██╔══██╗██║██╔══██╗██╔═══██╗╚══███╔╝██╔══██╗
██╔████╔██║█████╗  ██║  ██║██║██████╔╝██║   ██║  ███╔╝ ███████║
██║╚██╔╝██║██╔══╝  ██║  ██║██║██╔══██╗██║   ██║ ███╔╝  ██╔══██║
██║ ╚═╝ ██║███████╗██████╔╝██║██║  ██║╚██████╔╝███████╗██║  ██║
╚═╝     ╚═╝╚══════╝╚═════╝ ╚═╝╚═╝  ╚═╝ ╚═════╝ ╚══════╝╚═╝  ╚═╝
```

<h1 align="center">☠ MEDIROZA HOSPITAL ☠</h1>

<h3 align="center">[ WEB APPLICATION PENETRATION TESTING ]</h3>

<p align="center">
  <img src="https://img.shields.io/badge/ROOT-SECURITY%20ASSESSMENT-red?style=for-the-badge&logo=kalilinux&logoColor=white">
  <img src="https://img.shields.io/badge/MODE-BLACK%20BOX-black?style=for-the-badge">
  <img src="https://img.shields.io/badge/STATUS-REPORT%20DOCUMENTED-darkred?style=for-the-badge">
</p>

<p align="center">
  <b>◢ ACCESS THE SYSTEM. ANALYZE THE WEAKNESS. SECURE THE NETWORK. ◣</b>
</p>

---

## `root@ayesha:~# whoami`

```bash
┌──(ayesha㉿kali)-[~/mediroza-pentest]
└─$ whoami

> Ayesha Ramzan
> Cybersecurity Enthusiast
> Ethical Hacking | Web Security | Penetration Testing
> Networkwalks Cybersecurity Internship
```

## `root@ayesha:~# cat project_info.txt`

| SYSTEM ATTRIBUTE | INFORMATION |
|---|---|
| PROJECT | Mediroza Hospital Security Assessment |
| TARGET | `medirozahospital.com` |
| AUTHOR | Ayesha Ramzan |
| ORGANIZATION | Networkwalks.com |
| BATCH | B084L |
| PROJECT WEEK | Week 04 |
| TESTING MODE | Black-Box Assessment |
| AUTHORIZATION | 24–29 November 2026 |
| REPORT | `Mediroza_Hospital_Penetration_Test_Report-v3.docx` |

---

## `01 // MISSION BRIEFING`

> Initializing security assessment...
>
> Loading reconnaissance modules...
>
> Analyzing attack surface...
>
> Reviewing application security...

This project documents a black-box web application penetration testing assessment of Mediroza Hospital.

The objective was to examine the target application's external attack surface, identify potential security weaknesses, evaluate their impact, and document appropriate defensive recommendations.

**MISSION OBJECTIVES**

- Identify exposed web directories and endpoints.
- Assess authentication security.
- Investigate SQL injection indicators.
- Evaluate encrypted PDF password strength.
- Identify exposed database backup artifacts.
- Analyze HTTP security configurations.
- Document vulnerabilities and remediation strategies.

---

## `02 // ATTACK SURFACE RECON`

<kbd>MODULE 01</kbd> `INFORMATION GATHERING`

**Tools Loaded:**

```bash
whois
dig
curl -I
ffuf v2.3.0
```

**Reported Discovery Results:**

| DISCOVERED PATH | RESPONSE |
|---|---|
| `/wp-admin` | `200 OK` |
| `/old` | `301 Redirect` |
| `/robots.txt` | `403 Forbidden` |

**Reconnaissance Focus:**

- Domain intelligence
- DNS configuration
- HTTP response headers
- Directory enumeration
- Exposed web resources

---

## `03 // SQL INJECTION ANALYSIS`

<kbd>MODULE 02</kbd> <kbd>CRITICAL</kbd>

```text
[!] VULNERABILITY DETECTED
[!] TYPE: SQL INJECTION
[!] ENDPOINT: /patient/login.php
[!] RISK LEVEL: CRITICAL
```

**Reported Vulnerability:**

The assessment notes describe improperly handled SQL input and verbose MySQL error messages on the patient login endpoint.

The report also describes an authentication bypass using a SQL injection proof of concept.

**Potential Impact:**

- Authentication bypass
- Unauthorized portal access
- Sensitive data exposure
- Database confidentiality risks

**DEFENSIVE COUNTERMEASURES**

```sql
-- Recommended secure development approach

PREPARED STATEMENTS
PARAMETERIZED QUERIES
SERVER-SIDE VALIDATION
LEAST PRIVILEGE
SECURE ERROR HANDLING
```

---

## `04 // CRYPTOGRAPHIC SECURITY LAB`

<kbd>MODULE 03</kbd> <kbd>MEDIUM RISK</kbd>

```text
[+] PDF HASH ANALYSIS
[+] PASSWORD STRENGTH AUDIT
[+] DICTIONARY-BASED TESTING
```

**Tools:**

- OnlineHashCrack PDF Hash Extractor
- NetworkWalks Password Cracker
- rockyou.txt

The supplied assessment notes report that three password-protected PDF documents were successfully unlocked during password-strength testing.

**Security Focus:**

- Weak password identification
- PDF encryption assessment
- Dictionary attack resistance
- Document access control

---

## `05 // DATABASE EXPOSURE INVESTIGATION`

<kbd>MODULE 04</kbd> <kbd>HIGH RISK</kbd>

```text
[!] EXPOSED RESOURCE REPORTED

/old/mediroza_db_backup_2019.sql

[!] DATABASE BACKUP EXPOSURE
[!] PERSONAL DATA RISK
[!] BUSINESS CONFIDENTIALITY RISK
```

**Reported Exposure Summary:**

| DATA CATEGORY | RECORD COUNT |
|---|---:|
| Employee Records | 30 |
| Shareholder Records | 10 |
| SQL Backup Files | 1 |

**Potentially Exposed Information:**

- Employee details
- Department information
- Salary information
- Contact details
- Shareholder information
- Personal identification data

All personal and confidential information is excluded from this public documentation.

---

## `06 // SECURITY HEADER ANALYSIS`

<kbd>MODULE 05</kbd> <kbd>LOW RISK</kbd>

**Reported Missing Security Headers:**

```http
Content-Security-Policy
X-Frame-Options
X-Content-Type-Options
Strict-Transport-Security
```

**Recommended Security Configuration:**

- Implement Content Security Policy.
- Configure anti-clickjacking protection.
- Enable MIME-type sniffing protection.
- Enforce HTTPS using HSTS where appropriate.

---

## `07 // THREAT LEVEL MATRIX`

| VULNERABILITY | RISK |
|---|---|
| SQL Injection Authentication Bypass | 🔴 CRITICAL |
| Exposed Legacy Database Backup | 🔴 HIGH |
| Weak PDF Password Protection | 🟠 MEDIUM |
| Missing HTTP Security Headers | 🟢 LOW |

```text
╔══════════════════════════════════════════╗
║          SECURITY ASSESSMENT             ║
╠══════════════════════════════════════════╣
║  CRITICAL  ██████████  SQL INJECTION     ║
║  HIGH      ████████    DATABASE EXPOSURE ║
║  MEDIUM    █████       PDF SECURITY      ║
║  LOW       ██          HTTP HEADERS      ║
╚══════════════════════════════════════════╝
```

---

## `08 // DEFENSE & REMEDIATION`

```bash
[+] PATCH SQL INJECTION
[+] REMOVE EXPOSED BACKUPS
[+] DISABLE DIRECTORY INDEXING
[+] STRENGTHEN PDF ENCRYPTION
[+] IMPLEMENT SECURITY HEADERS
[+] ENABLE SECURITY MONITORING
[+] REVIEW ACCESS LOGS
```

**Priority:** Address the reported SQL injection and exposed database backup findings first.

---

## `09 // PROJECT FILE SYSTEM`

```text
MEDIROZA-PENTEST/
│
├── README.md
│
├── Mediroza_Hospital_Penetration_Test_Report-v3.docx
│
└── evidence/
    │
    ├── recon_dns_whois_headers/
    │
    ├── sqli_auth_bypass/
    │
    ├── pdf_hash_audit_and_reports/
    │
    └── ffuf_and_exposed_backup/
```

---

## `10 // SKILLS & TECHNOLOGIES`

<p align="center">
  <img src="https://img.shields.io/badge/KALI%20LINUX-black?style=flat-square&logo=kalilinux">
  <img src="https://img.shields.io/badge/WHOIS-red?style=flat-square">
  <img src="https://img.shields.io/badge/FFUF-black?style=flat-square">
  <img src="https://img.shields.io/badge/SQL%20INJECTION-red?style=flat-square">
  <img src="https://img.shields.io/badge/WEB%20SECURITY-black?style=flat-square">
  <img src="https://img.shields.io/badge/ETHICAL%20HACKING-red?style=flat-square">
</p>

- Ethical Hacking
- Web Application Penetration Testing
- Black-Box Security Assessment
- Information Gathering
- SQL Injection Assessment
- Password Security Auditing
- Directory Enumeration
- Vulnerability Analysis
- Security Reporting

---

## `11 // ABOUT THE OPERATOR`

```text
╔══════════════════════════════════════╗
║             OPERATOR PROFILE         ║
╠══════════════════════════════════════╣
║                                      ║
║  NAME     : AYESHA RAMZAN            ║
║  ROLE     : CYBERSECURITY ENTHUSIAST ║
║  DOMAIN   : ETHICAL HACKING          ║
║  FOCUS    : WEB APPLICATION SECURITY ║
║  PROGRAM  : NETWORKWALKS B084L       ║
║                                      ║
╚══════════════════════════════════════╝
```

**My Mission:** Learn how vulnerabilities work, understand attacker techniques, and use that knowledge to build a safer digital world.

---

## `12 // LEGAL DISCLAIMER`

This project documents an assessment described as authorized under the Networkwalks cybersecurity internship engagement.

All security testing must remain within the written authorization and approved scope.

This repository is intended for educational and professional cybersecurity documentation.

No patient records, passwords, national identification numbers, session tokens, or unredacted personal information should be published.

---

<p align="center">

### `CONNECTION TERMINATED...`

**[ THINK LIKE A HACKER. ACT LIKE A PROFESSIONAL. DEFEND LIKE AN EXPERT. ]**

<img src="https://img.shields.io/badge/BUILT%20BY-AYESHA%20RAMZAN-red?style=for-the-badge&logo=github">

</p>
