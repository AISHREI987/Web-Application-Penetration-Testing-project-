# 🛡️ MEDIROZA HOSPITAL
## Web Application Penetration Testing & Security Assessment

<p align="center">

  <img src="https://img.shields.io/badge/CYBERSECURITY-PENETRATION%20TESTING-red?style=for-the-badge&logo=kalilinux&logoColor=white" />
  <img src="https://img.shields.io/badge/ASSESSMENT-BLACK%20BOX-black?style=for-the-badge" />
  <img src="https://img.shields.io/badge/PROJECT-2026-darkred?style=for-the-badge" />

</p>

<p align="center">
  <b>🔴 THINK LIKE AN ATTACKER. SECURE LIKE A DEFENDER. 🔴</b>
</p>

---

## 👩‍💻 Project Information

| Field | Details |
|---|---|
| **Project Name** | Mediroza Hospital — Web Application Penetration Testing |
| **Author** | Ayesha Ramzan |
| **Organization** | Networkwalks.com |
| **Program** | Cybersecurity Internship |
| **Batch** | B084L — Week 04 |
| **Assessment Type** | Black-Box Penetration Testing |
| **Target Website** | https://medirozahospital.com/ |
| **Report** | `Mediroza_Hospital_Penetration_Test_Report-v3.docx` |

---

## 🧠 About The Project

This project demonstrates a practical approach to **Web Application Penetration Testing**, focusing on identifying, analyzing, and documenting security vulnerabilities in a web application.

The assessment follows a black-box security testing methodology, simulating the perspective of an external attacker while operating within the stated authorization scope.

The primary objective is to identify security weaknesses, evaluate their potential business impact, document technical findings, and recommend effective security improvements.

**This project covers:**

- 🔍 Information Gathering & Reconnaissance
- 💉 SQL Injection & Authentication Security
- 🔐 PDF Encryption & Password Security Auditing
- 📂 Directory Enumeration & Information Disclosure
- 🗄️ Database Backup Exposure Assessment
- 🛡️ Security Risk Analysis & Remediation

---

## 🎯 Project Objectives

1. Perform domain and infrastructure reconnaissance.
2. Identify exposed directories and potentially sensitive resources.
3. Assess authentication mechanisms for SQL injection vulnerabilities.
4. Evaluate password protection on encrypted PDF documents.
5. Identify publicly exposed database backup artifacts.
6. Assess potential confidentiality and privacy impacts.
7. Develop actionable security recommendations.

---

## ⚔️ Security Assessment Modules

### 🔍 Module 01 — Reconnaissance & Information Gathering

**Objective:** Collect publicly available information about the target infrastructure and identify exposed web directories.

**Tools Used:**
- WHOIS
- DIG
- CURL
- FFUF v2.3.0

**Reported Discoveries:**

| Resource | HTTP Status |
|---|---|
| `/wp-admin` | 200 |
| `/old` | 301 |
| `/robots.txt` | 403 |

**Focus Areas:**
- Domain registration information
- DNS infrastructure
- Web server response headers
- Directory and endpoint discovery

### 💉 Module 02 — SQL Injection Assessment

<kbd>SEVERITY: CRITICAL</kbd>

**Affected Endpoint:**
`/patient/login.php`

**Vulnerability:** SQL Injection Authentication Bypass

The assessment notes report that improperly handled user input triggered verbose MySQL errors and allowed authentication bypass behavior.

**Potential Security Impact:**
- Unauthorized portal access
- Authentication control bypass
- Potential exposure of sensitive application data
- Possible compromise of database confidentiality

**Recommended Mitigation:**
- Prepared statements
- Parameterized SQL queries
- Server-side input validation
- Least-privilege database permissions
- Secure error handling

### 🔐 Module 03 — Cryptographic & PDF Password Security

<kbd>SEVERITY: MEDIUM</kbd>

**Assessment Focus:** Password protection of patient PDF reports.

**Tools Used:**
- OnlineHashCrack PDF Hash Extractor
- NetworkWalks Password Cracker
- rockyou.txt

The supplied assessment notes report successful password recovery attempts against three encrypted PDF documents.

**Security Recommendations:**
- Use strong, unique encryption passwords.
- Enforce authenticated document access.
- Protect encryption keys.
- Avoid common and dictionary-based passwords.

### 📂 Module 04 — Directory Enumeration & Database Exposure

<kbd>SEVERITY: HIGH</kbd>

**Reported Exposed Resource:**

`/old/mediroza_db_backup_2019.sql`

The assessment notes describe a publicly accessible legacy SQL backup containing sensitive organizational information.

**Reported Exposure Summary:**

| Data Category | Reported Records |
|---|---:|
| Employee Records | 30 |
| Shareholder Records | 10 |
| Database Backup | 1 |

**Potential Impact:**
- Employee privacy exposure
- Salary confidentiality risks
- Business information disclosure
- Potential exposure of personal identifiers

Sensitive personal information is intentionally excluded from this repository.

### 🛡️ Module 05 — HTTP Security Headers Assessment

<kbd>SEVERITY: LOW</kbd>

The assessment notes identify potentially missing protective HTTP response headers.

**Headers Reviewed:**
- Content-Security-Policy (CSP)
- X-Frame-Options
- X-Content-Type-Options
- Strict-Transport-Security (HSTS)

**Recommendation:** Configure and validate appropriate HTTP security headers to improve browser-side defense-in-depth.

---

## 🚨 Vulnerability Risk Summary

| Vulnerability | Severity | Status |
|---|---|---|
| SQL Injection Authentication Bypass | 🔴 CRITICAL | Reported Finding |
| Legacy SQL Backup Exposure | 🔴 HIGH | Reported Finding |
| Weak PDF Password Protection | 🟠 MEDIUM | Reported Finding |
| Missing HTTP Security Headers | 🟢 LOW | Reported Finding |

*Severity ratings are based on the supplied assessment findings and should be confirmed against the final evidence.*

---

## 🧰 Tools & Technologies

| Tool | Purpose |
|---|---|
| Kali Linux | Security Testing Environment |
| WHOIS | Domain Reconnaissance |
| DIG | DNS Information Gathering |
| CURL | HTTP Header Analysis |
| FFUF | Directory Enumeration |
| OnlineHashCrack | PDF Hash Extraction |
| NetworkWalks Password Cracker | Password Security Audit |
| rockyou.txt | Dictionary-Based Password Audit |

---

## 🛠️ Recommended Security Improvements

| Security Area | Recommended Action |
|---|---|
| SQL Injection | Implement prepared statements and parameterized queries. |
| Authentication | Strengthen login validation and session management. |
| Database Security | Remove publicly accessible backup files. |
| Directory Security | Disable directory indexing. |
| PDF Protection | Enforce strong encryption and access controls. |
| HTTP Security | Configure appropriate security response headers. |
| Monitoring | Enable security logging and continuous monitoring. |

---

## 📁 Repository Structure

```text
MEDIROZA-HOSPITAL-PENTEST/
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

## 📸 Evidence & Documentation

The `evidence/` directory is organized into separate folders for each assessment module.

It is intended to contain:
- Reconnaissance screenshots
- Redacted SQL injection test evidence
- PDF password audit summaries
- Directory enumeration results
- Redacted database exposure evidence

**Main Deliverable:**

📄 `Mediroza_Hospital_Penetration_Test_Report-v3.docx`

The Word report contains the assessment overview, technical findings, risk ratings, and remediation recommendations.

---

## 🎓 Skills Demonstrated

Through this project, the following cybersecurity skills were practiced and documented:

- Ethical Hacking
- Web Application Security Testing
- Black-Box Penetration Testing
- Information Gathering
- SQL Injection Assessment
- Cryptographic Security Analysis
- Password Security Auditing
- Directory Enumeration
- Sensitive Data Exposure Assessment
- Vulnerability Documentation
- Risk Assessment
- Security Remediation

---

## ⚠️ Disclaimer & Responsible Disclosure

This project is documented as an authorized cybersecurity assessment under the stated Networkwalks internship engagement.

All testing activities must remain within the formally approved scope and authorization period.

This repository is intended for educational and professional cybersecurity documentation.

**Privacy Notice:** No real patient records, passwords, national identification numbers, session tokens, or unredacted personal information should be uploaded to this public repository.

Unauthorized access, exploitation, or distribution of confidential information is not supported or encouraged.

---

## 👩‍💻 Author

<p align="center">

  <b>AYESHA RAMZAN</b>

  Cybersecurity Enthusiast | Ethical Hacking | Web Application Security

  🔐 Learning to identify vulnerabilities and build stronger digital defenses.

</p>

---

<p align="center">

  <b>🛡️ SECURE THE DIGITAL WORLD — ONE VULNERABILITY AT A TIME.</b>

  <br/>

  <img src="https://img.shields.io/badge/MADE%20WITH-PASSION%20FOR%20CYBERSECURITY-red?style=for-the-badge" />

</p>
