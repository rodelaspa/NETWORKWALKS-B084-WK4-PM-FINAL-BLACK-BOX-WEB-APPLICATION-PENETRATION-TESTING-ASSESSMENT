# 🌐 Black-Box Web Application Penetration Testing Assessment
Conducting Black-Box Web Application Security Testing, Vulnerability Chaining, Offline Password Auditing, and Risk Remediation Analysis on a Healthcare Target (`medirozahospital.com`) within an authorized penetration testing scope.

---

## 📌 Project Overview
This repository documents the **Week 4 Practical Assessment** for the Networkwalks Cybersecurity & Ethical Hacking Internship (Batch **B084**), led by **Rodel Aspa**.

Following formal written authorization and rules of engagement, a black-box web application penetration test was conducted against `https://medirozahospital.com` using a structured methodology aligned with the **OWASP Web Security Testing Guide (WSTG)** and **CVSS** scoring. The engagement demonstrates how lower-severity reconnaissance and configuration flaws can chain together into authentication bypass and critical data exposure across patient records, staff records, and shareholding data.

All testing activities were executed strictly within authorized scope and documented using sanitized/ethical reporting practices.

---

## 🎯 Objectives
The main objectives of this Week 4 engagement are to:
- **Reconnaissance & Attack Surface Mapping:**
  - Perform passive reconnaissance (WHOIS, DNS lookups, IP ownership analysis) and active reconnaissance (Wafw00f, Nmap, `robots.txt` and `sitemap.xml` inspection, directory enumeration).
  - Identify server technology (LiteSpeed web server/WAF, PHP, MySQL), exposed directories (`/patient/`, `/staff/`, `/old/`), and directory listing misconfigurations.
- **Vulnerability Identification & Exploitation:**
  - Assess authentication flows and input handling on `/patient/login.php`, identifying SQL injection (CWE-89), username enumeration (CWE-204), and verbose SQL error disclosure (CWE-209).
  - Demonstrate authentication bypass to access restricted patient portal resources and download encrypted pathology report PDFs.
  - Identify exposed sensitive files on the web server, including a publicly accessible SQL database backup (`/old/mediroza_db_backup_2019.sql`, CWE-538).
- **Cryptographic Analysis & Password Auditing:**
  - Inspect encryption metadata using ExifTool (`Standard V2.3`, 128-bit RC4), extract hashes with `pdf2john`, and audit weak passwords using **John the Ripper (`john`)** and the `rockyou.txt` wordlist.
- **Impact & Remediation Planning:**
  - Evaluate real-world business, privacy, and regulatory impacts (including data protection obligations such as POPIA) and prioritize immediate, short-, medium-, and long-term remediation actions.

---

## 🛡️ Scope & Authorization
This assessment covers **Week 4** under strict rules of engagement:
- **Target Scope:** `https://medirozahospital.com` (target domain only)
- **Permitted Activities:** Non-destructive black-box reconnaissance, vulnerability identification, proof-of-concept exploitation, and risk reporting under formal written authorization.
- **Prohibited Activities:** Social engineering, Denial of Service (DoS), and testing outside the agreed scope.

> **⚠️ Liability Disclaimer:** All materials, findings, and methodologies documented in this repository are strictly for educational, authorized security testing, and defensive research purposes. Unauthorized access or testing against systems or data without explicit written permission is illegal. Neither the author nor Networkwalks assumes liability for misuse of this information.

---

## 🏗️ Assessment Architecture
The assessment follows a five-phase penetration testing workflow combining reconnaissance, web application exploitation, and offline password auditing on **Kali Linux**:
- **Reconnaissance & Enumeration:** Uses `whois`, `dig`, `wafw00f`, `nmap`, `curl`, and browser inspection to map the hosting environment (`199.188.201.16`, LiteSpeed WAF/web server) and uncover hidden paths and directory listings.
- **Web Application & Data Exposure Testing:** Uses a browser and HTTP inspection tools to test `/patient/login.php` for SQL injection, error leakage, and authentication bypass, and to verify access controls on `/old/mediroza_db_backup_2019.sql`.
- **Offline Cryptographic Auditing:** Uses `exiftool`, `pdf2john`, and `john` with `rockyou.txt` to test the strength of passwords protecting downloaded patient report PDFs.

---

## ⚙️ Engagement & Environment Configuration

| 🧩 Component | ⚙️ Configuration |
| :--- | :--- |
| **👤 Lead Assessor** | Rodel Aspa |
| **🎓 Program / Batch** | B084 – Networkwalks Cybersecurity Internship |
| **📅 Assessment / Report Year** | 2026 (Version 1.0 – Final) |
| **🎯 Target** | `https://medirozahospital.com` (IP: `199.188.201.16`) |
| **🖥️ Web & App Stack** | LiteSpeed Web Server / WAF, PHP, MySQL |
| **🐉 Assessment OS** | Kali Linux |
| **🧰 Tools Used** | `whois`, `dig`, `wafw00f`, `nmap`, `WhatWeb`, `Gobuster`, `Burp Suite`, `curl`, `pdf2john`, `john`, `ExifTool`, Browser |

---

## 🪜 Attack Walkthrough & Key Findings

### Milestone 1 – Initial Access: Patient Portal Breach
- **Passive & Active Reconnaissance:** WHOIS and DNS lookups identified domain registration and shared hosting at `199.188.201.16` (`server274.web-hosting.com`), while `wafw00f` and `nmap` detected a LiteSpeed WAF and standard web/mail/FTP services.
- **Sensitive Path Disclosure (`robots.txt` – Finding 4, CVSS 5.3, Medium):** Inspecting `robots.txt` revealed `Disallow` entries for `/patient/`, `/staff/`, and `/old/` alongside `sitemap.xml`, acting as a roadmap to internal directories without enforcing access controls.
- **Directory Listing Enabled (Finding 5, CVSS 5.3, Medium):** Browsing `/patient/` and `/old/` exposed directory contents—revealing `login.php`, `portal.php`, `download.php`, `error_log`, and `reports/` under `/patient/`, as well as `mediroza_db_backup_2019.sql` under `/old/`.
- **Verbose SQL Errors & Username Enumeration (Finding 7, CVSS 3.1, Low | Finding 6, CVSS 5.3, Medium):** Malformed input on `/patient/login.php` returned verbose `mysqli_query()` MySQL syntax errors revealing database details, while distinct `"Invalid username"` vs. `"Invalid password"` responses allowed account enumeration.
- **SQL Injection Authentication Bypass (Finding 1, CVSS 9.8, Critical):** Unsanitized input in `/patient/login.php` allowed a boolean-based payload (`' OR 1=1--`) to bypass authentication and access the patient portal dashboard (`portal.php`), exposing three patient pathology report PDFs (`patient_report_1.pdf`, `patient_report_2.pdf`, `patient_report_3.pdf`).

### Milestone 2 – Cryptographic Analysis: PDF Password Recovery
- **Weak PDF Encryption Passwords (Finding 3, CVSS 7.5, High):** `exiftool` identified `Standard V2.3 (128-bit)` RC4 encryption on the downloaded reports. Extracting hashes with `pdf2john` and running `john` with `rockyou.txt` recovered weak passwords (`123456`, `password`, and `!@#$%^&`) and exposed confidential patient medical records (names, IDs, dates of birth, referring physicians, and lab results).

### Milestone 3 – Critical Data Exposure: Exposed Database Backup
- **Exposed Database Backup File (Finding 2, CVSS 9.1, Critical):** `/old/mediroza_db_backup_2019.sql` was publicly downloadable without authentication, exposing 30 employee records (including national IDs, contact details, roles, join dates, and monthly salaries in ZAR) and 10 shareholder records (shareholder names, share percentages, shares held, and share classes).

---

## 🔎 Findings Summary Table

| # | Finding | CWE | CVSS | Severity |
| :-: | :--- | :--- | :---: | :---: |
| **1** | SQL Injection – Authentication Bypass (`/patient/login.php`) | CWE-89 | 9.8 | **Critical** |
| **2** | Exposed Database Backup File (`/old/mediroza_db_backup_2019.sql`) | CWE-538 | 9.1 | **Critical** |
| **3** | Weak / Easily Cracked PDF Encryption Passwords | CWE-521 | 7.5 | **High** |
| **4** | Sensitive Path Disclosure via `robots.txt` | CWE-538 | 5.3 | **Medium** |
| **5** | Directory Listing Enabled on Multiple Directories | CWE-548 | 5.3 | **Medium** |
| **6** | Username Enumeration on Login Form | CWE-204 | 5.3 | **Medium** |
| **7** | Verbose SQL Error Messages Exposed to End User | CWE-209 | 3.1 | **Low** |

---

## 💻 Representative CLI Commands Used During Assessment
```bash
# Passive & active reconnaissance / HTTP inspection
whois medirozahospital.com
dig medirozahospital.com
wafw00f https://medirozahospital.com
nmap -sV 199.188.201.16
curl -s https://medirozahospital.com/robots.txt
curl -s https://medirozahospital.com/sitemap.xml

# PDF encryption inspection & offline hash cracking
exiftool patient_report_1.pdf
pdf2john patient_report_1.pdf > hashed_patient_report_1.txt
john --wordlist=/usr/share/wordlists/rockyou.txt hashed_patient_report_1.txt
john --show --format=PDF hashed_patient_report_1.txt
```

---

## 🛡️ Prioritized Remediation Roadmap

### Immediate Actions (Within 24–48 Hours)
- **Patch SQL Injection (Finding 1):** Replace raw `mysqli_query()` string concatenation with parameterized queries (prepared statements), enforce strict input validation, and restrict access to `/patient/login.php` until patched.
- **Remove Exposed Backup (Finding 2):** Delete `mediroza_db_backup_2019.sql` from the web root immediately, audit the server for other exposed files, and move backups to secure, non-web-accessible storage.
- **Disable Verbose Errors (Finding 7):** Set `display_errors = Off` and `log_errors = On` in `php.ini` so detailed database and PHP errors are logged server-side rather than shown to users.

### Short-Term Actions (Within 1–2 Weeks)
- **Strengthen PDF & File Protection (Finding 3):** Enforce strong passwords (minimum 12+ characters with mixed character types, rejecting common/breached passwords) or serve reports strictly through authenticated, session-controlled portal views.
- **Sanitize `robots.txt` & Enforce Access Controls (Finding 4):** Remove sensitive paths from `robots.txt` and enforce server-side authentication and authorization across all sensitive directories.
- **Eliminate Username Enumeration (Finding 6):** Return uniform, generic authentication failure messages (e.g., `"Invalid username or password."`) and add rate limiting, CAPTCHA, or account lockout controls.

### Medium- & Long-Term Actions
- **Disable Directory Listing (Finding 5):** Set `Options -Indexes` in LiteSpeed configuration or `.htaccess` across all directories.
- **Defense in Depth & Governance:** Tune WAF rules, enforce multi-factor authentication (MFA), apply least privilege across application and database accounts, maintain an incident response plan, and schedule regular penetration testing and secure SDLC training.

---

## 📦 Week 4 Deliverables Checklist
- [x] Completed passive and active reconnaissance against the authorized target (`medirozahospital.com`).
- [x] Identified and documented all 7 findings with CVSS scores, CWE mappings, descriptions, impacts, and remediation steps.
- [x] Demonstrated the end-to-end attack chain from `robots.txt` and directory listing to SQL injection authentication bypass, PDF password cracking, and exposed database backup analysis.
- [x] Compiled the final penetration testing report and remediation roadmap.

---

## 🐞 Problems Encountered & Solutions

### Problem 1. Compressed Wordlist (`rockyou.txt.gz`) on Fresh Kali Linux Builds
On fresh Kali Linux installations, `/usr/share/wordlists/rockyou.txt.gz` is compressed by default, which causes `john` to fail if pointed directly to an unextracted `rockyou.txt` path.

**Solution:**
Extract `rockyou.txt.gz` before running dictionary attacks against extracted PDF hashes:
```bash
sudo gunzip /usr/share/wordlists/rockyou.txt.gz
john --wordlist=/usr/share/wordlists/rockyou.txt hashed_patient_report_1.txt
```

### Problem 2. Formatting & Filename Prefix in `pdf2john` Output
When saving `pdf2john` output directly to a file, the output includes the target filename prefix alongside the hash string, which can interfere with tools or scripts expecting only the standalone `$pdf$...` hash value.

**Solution:**
Use `cut -d':' -f2` when extracting a standalone `$pdf$` hash string while preserving the full `pdf2john` output when passing hash files into John the Ripper:
```bash
# Clean hash string starting with $pdf$
pdf2john patient_report_1.pdf | cut -d':' -f2
```

### Problem 3. Verbose Error Output & Public Exposure During Testing
Displaying raw database errors (`mysqli_query()`) and leaving backup archives in web-accessible directories can expose internal implementation details and sensitive records if left active on production systems.

**Solution:**
Document each finding with reproducible evidence, ensure testing stays strictly within authorized scope and non-destructive rules of engagement, and provide clear remediation steps (such as setting `display_errors = Off` in `php.ini`, removing exposed backups from web roots, and using parameterized queries).
