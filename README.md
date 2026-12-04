# 🏥 Networkwalks — Week 4 | Mediroza General Hospital Penetration Testing

![NETWORKWALKS-CYBERSECURITY](https://img.shields.io/badge/NETWORKWALKS-CYBERSECURITY-7C3AED?style=for-the-badge&logo=shield&logoColor=white)
![WEEK-04](https://img.shields.io/badge/WEEK-04-2563EB?style=for-the-badge)
![LEARNING-BY-DOING](https://img.shields.io/badge/LEARNING-BY_DOING-DB2777?style=for-the-badge)

**Cybersecurity & Ethical Hacking Program — Batch B084L**
A full black-box penetration test against a simulated hospital web application, from initial recon to a client-ready report.

> ⚠️ **Disclaimer:** This project was carried out in a controlled, authorised lab environment against a training target (`medirozahospital.com`) provided by Networkwalks for educational purposes only. These techniques must never be applied to any system without explicit written permission from the owner.

---

## 🌟 About This Project

Welcome to my **Week 4 Penetration Testing Lab Repository!**

This repository documents my end-to-end black-box penetration test of Mediroza General Hospital's patient portal, completed as part of the Networkwalks Cybersecurity & Ethical Hacking Program. The engagement covered initial access, encrypted file compromise, deep reconnaissance, and a full professional pentest report.

**Result:**
![CRITICAL-RISK-FOUND](https://img.shields.io/badge/OVERALL_RISK-CRITICAL-DC2626?style=flat-square)
![AUTH-BYPASS-SUCCESS](https://img.shields.io/badge/AUTH_BYPASS-SUCCESS-16A34A?style=flat-square)
![DATA_EXPOSURE-CONFIRMED](https://img.shields.io/badge/DATA_EXPOSURE-CONFIRMED-DC2626?style=flat-square)

---

## 🟣 Milestone 1 — Initial Access

**Objective:** Attack the website and retrieve 3 confidential patient PDF lab reports.

- 🔹 Found hidden folders (`/patient/`, `/staff/`, `/old/`) via `robots.txt` recon.
- 🔹 Identified a username enumeration flaw on the login form.
- 🔹 Confirmed SQL injection on the username field.
- 🔹 Bypassed authentication with `admin' --` and no valid password.
- 🔹 Downloaded all 3 patient lab reports from the compromised portal.

### 📸 Screenshots

| | |
|---|---|
| ![robots.txt recon](screenshots/m1_initial_access/01_robots_txt_output.png) | ![Login page](screenshots/m1_initial_access/02_login_page.png) |
| ![SQL injection error](screenshots/m1_initial_access/05_sqli_syntax_error.png) | ![Login bypass success](screenshots/m1_initial_access/06_login_bypass_success.png) |

---

## 🔵 Milestone 2 — Crack the Encryption

**Objective:** Crack the encryption on all 3 retrieved files.

- 🔹 Extracted PDF hashes using the Networkwalks Hash Calculator.
- 🔹 Cracked reports 1 and 2 instantly using the built-in 100-password wordlist.
- 🔹 Report 3 resisted the built-in list — built a custom symbol/keyboard-pattern wordlist.
- 🔹 Successfully recovered report 3's password: `!@#$%^&`.
- 🔹 Decrypted report 3 with `qpdf` for clean metadata analysis.

### 📸 Screenshots

| | |
|---|---|
| ![Hash generation](screenshots/m2_encryption_crack/08_hash_report1.png) | ![Crack success report 1](screenshots/m2_encryption_crack/11_crack_report1_success.png) |
| ![Built-in list exhausted](screenshots/m2_encryption_crack/13_crack_report3_builtin_failed.png) | ![Custom wordlist success](screenshots/m2_encryption_crack/14_crack_report3_custom_wordlist_success.png) |

---

## 🟢 Milestone 3 — Deep Reconnaissance

**Objective:** Find the critical data exposure on the client server.

- 🔹 Ran `exiftool` on the unlocked report 3 — revealed Author `j.malik` and a note pointing to `/old`.
- 🔹 Connected this clue back to the `/old/` folder flagged earlier in `robots.txt`.
- 🔹 Found directory listing enabled on `/old/`, exposing a full database backup.
- 🔹 Downloaded `mediroza_db_backup_2019.sql` with `wget`.
- 🔹 Extracted staff salaries (30 employees) and shareholder equity data (10 shareholders).
- 🔹 Traced the metadata clue back to IT Systems Administrator Jameel Malik in the staff table.

### 📸 Screenshots

| | |
|---|---|
| ![exiftool metadata](screenshots/m3_deep_recon/19_exiftool_output.png) | ![Directory listing](screenshots/m3_deep_recon/20_old_directory_listing.png) |
| ![SQL backup content](screenshots/m3_deep_recon/21_sql_backup_file_content.png) | ![wget download](screenshots/m3_deep_recon/21_wget_download_terminal.png) |

---

## 🔴 Milestone 4 — Penetration Testing Report

**Objective:** Write a professional penetration testing report for the client.

📄 **[View the full report →](Mediroza_Pentest_Report.docx)**

The report follows a professional structure:

1. Executive Summary
2. Scope and Methodology
3. Findings and Proof of Exploitation
4. Risk Rating
5. Recommendations and Remediation

**Findings Summary**

| # | Vulnerability | Risk |
|---|---|---|
| 1 | Username enumeration | 🟡 Medium |
| 2 | SQL injection / authentication bypass | 🔴 Critical |
| 3 | Encrypted PDFs accessible post-bypass | 🟠 High |
| 4 | Weak, crackable PDF passwords | 🟠 High |
| 5 | Sensitive metadata in patient files | 🟡 Medium |
| 6 | Forgotten backup folder, directory listing enabled | 🔴 Critical |
| 7 | Confidential staff salaries & shareholder data exposed | 🔴 Critical |

---

## 🧰 Tools & Technologies

![Kali_Linux](https://img.shields.io/badge/Kali_Linux-557C94?style=flat-square&logo=kalilinux&logoColor=white)
![SQL_Injection](https://img.shields.io/badge/SQL_Injection-DC2626?style=flat-square)
![Hash_Calculator](https://img.shields.io/badge/Hash_Calculator-2563EB?style=flat-square)
![Dictionary_Attacks](https://img.shields.io/badge/Dictionary_Attacks-DB2777?style=flat-square)
![qpdf](https://img.shields.io/badge/qpdf-16A34A?style=flat-square)
![exiftool](https://img.shields.io/badge/exiftool-F59E0B?style=flat-square)

---

## 💡 Key Learnings

- How small information leaks (verbose errors, metadata, `robots.txt`) chain together into a critical compromise.
- Practical SQL injection testing and authentication bypass technique (`' --`).
- Why a single wordlist is never enough, and how to build a targeted one when the first fails.
- Reading and acting on file metadata as a real reconnaissance source.
- Writing a professional, client-ready penetration testing report with risk ratings and remediation steps.

---

## 🙏 Special Thanks

A sincere thank you to **Waqas Karim (CCIE)** and **Networkwalks** for providing practical learning opportunities, cybersecurity resources, and guidance throughout this hands-on learning journey.

---

**💜 Learn • Practice • Secure 💙**
*Week 4 | Cybersecurity & Ethical Hacking*

#Networkwalks #Cybersecurity #PenetrationTesting #SQLInjection #KaliLinux #EthicalHacking
