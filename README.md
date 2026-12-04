# Virtual Penetration Testing Simulation

**Week 3 Task – Cybersecurity Internship (YuvaIntern)**
**Author:** Aditya Raj

## Overview
This project is a controlled penetration test of an isolated virtual lab, following the **PTES** methodology and the **OWASP Testing Guide**. It builds on the same target assessed in Week 1: a Linux web server (Metasploitable 2) hosting the DVWA web application. The goal was to move from *identifying* weaknesses to *actively validating* them through controlled exploitation.

**Testing type:** Controlled, authorised, grey-box | **Target:** Metasploitable 2 + DVWA

## 📄 Report
- [View report (PDF)](Week3_Penetration_Testing_Report_Aditya_Raj.pdf) – opens directly in the browser
- [Download report (DOCX)](Week3_Penetration_Testing_Report_Aditya_Raj.docx)

## Methodology
Testing followed the 7 phases of **PTES** (Penetration Testing Execution Standard), structured with the **OWASP Testing Guide v4** and scored with **CVSS v3.1**.

![PTES Methodology](images/fig1.png)

## Scope: Three Layers
As required by the task, testing covered:
- **Network layer** – exposed services (FTP, SMB, IRC, bind shells)
- **Application layer** – the DVWA web application (SQLi, file upload, command injection, XSS)
- **Access control layer** – authentication and privilege management

![Layered Attack Chain](images/fig2.png)

## Results
| Metric | Count |
|---|---|
| Tests attempted | 14 |
| Successfully exploited | 11 |
| Confirmed (not exploited, to avoid DoS) | 3 |

![Penetration Test Outcomes](images/fig3.png)

### Severity breakdown (CVSS v3.1)
| Severity | Count |
|---|---|
| Critical (9.0–10.0) | 5 |
| High (7.0–8.9) | 4 |
| Medium (4.0–6.9) | 4 |
| Low (0.1–3.9) | 1 |

![CVSS Severity Distribution](images/fig4.png)

## Key Exploits
- **vsftpd 2.3.4 backdoor** – unauthenticated root shell on port 6200
- **Open bind shell (port 1524)** – root access with zero authentication
- **Samba `usermap_script` injection** – remote code execution as root
- **PHP-CGI argument injection** – remote code execution via the web server
- **SQL Injection in DVWA** – full credential dump via `sqlmap`
- **Unrestricted file upload** – PHP web shell execution
- **Unrestricted sudo rights** – instant privilege escalation to root

## OWASP Top 10 (2021) Mapping
![OWASP Top 10 Mapping](images/fig5.png)

## Tools Used
Nmap, Nikto, OWASP ZAP, Burp Suite Community, sqlmap, Metasploit Framework, Hydra, John the Ripper

## Repository Structure
```
├── README.md
├── Week3_Penetration_Testing_Report_Aditya_Raj.pdf
├── Week3_Penetration_Testing_Report_Aditya_Raj.docx
└── images/   (diagrams and charts)
```

## Related Work
- [Week 1 – Threat Modeling and Vulnerability Assessment](../../Week1-Threat-Modeling-Report) (same target environment)
- [Week 2 – Security Incident Response Simulation](../../Week2-Incident-Response-Simulation)

## Disclaimer
This is a training exercise performed only on intentionally vulnerable virtual machines (Metasploitable 2, DVWA) in an isolated network, with no internet access and no third-party systems involved.
