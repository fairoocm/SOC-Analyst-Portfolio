# Bilal Fairoos | SOC Analyst & Cybersecurity Portfolio

Welcome to my Cybersecurity and SOC Analyst Portfolio.

I'm Bilal Fairoos, a final-year BCA student developing practical cybersecurity skills through hands-on security labs, security investigations, network forensics, web application security assessments, and technical projects.

This repository documents my practical learning, investigation reports, security research, and cybersecurity projects.

My primary areas of interest are Security Operations Center (SOC) operations, Blue Team security, threat detection, incident investigation, and vulnerability assessment.

---

## Technical Skills

- Security Operations Center (SOC) Fundamentals
- SIEM Alert Investigation
- Network Traffic Analysis
- Network Forensics
- Security Incident Investigation
- Threat Detection and Analysis
- Indicators of Compromise (IOC) Identification
- Phishing Investigation
- Web Application Security Assessment
- Vulnerability Assessment and Penetration Testing (VAPT)
- HTTP Security Configuration Analysis
- TLS Configuration Analysis
- Blue Team Operations
- Security Documentation and Reporting

## Tools & Technologies

- **Network Analysis:** Wireshark
- **Security Analysis:** CyberChef
- **Operating Systems:** Kali Linux, Windows
- **Web Security Testing:** Nmap, WhatWeb, cURL, OpenSSL
- **Browser Analysis:** Firefox Developer Tools
- **Security Learning Platforms:** LetsDefend, CyberDefenders, TryHackMe, Hack The Box
- **Firewall Technology:** FortiGate

---

# Practical Labs & Investigations

## 1. CyberDefenders – HawkEye

- **Category:** Network Forensics
- **Difficulty:** Medium
- **Status:** Completed
- **Completion Date:** November 21, 2026
- **Tools:** Wireshark, CyberChef, Kali Linux

### Lab Overview

Completed a network forensics investigation involving a simulated HawkEye keylogger data-exfiltration incident.

The investigation involved analysing network traffic, reconstructing incident activities, identifying Indicators of Compromise (IOCs), and examining stolen credentials.

**Documentation & Evidence**

[View HawkEye Investigation Report](https://github.com/fairoocm/SOC-Analyst-Portfolio/blob/main/CyberDefenders/HawkEye/README.md)

## 2. TryHackMe Labs

**Category:** Security Operations and Blue Team Fundamentals

Completed practical learning activities covering:

- Junior Security Analyst Intro
- SOC Fundamentals
- SOC Role in Blue Team
- c4ptur3-th3-fl4g

**Documentation**

[View TryHackMe Lab Documentation](https://github.com/fairoocm/SOC-Analyst-Portfolio/blob/main/TryHackMe/README.md)

## 3. LetsDefend – SOC282 Phishing Alert Investigation

- **Platform:** LetsDefend
- **Category:** SOC / Phishing Investigation
- **Alert ID:** 257
- **Severity:** Medium
- **Difficulty:** Medium
- **Rule:** SOC282 - Phishing Alert - Deceptive Mail Detected
- **Playbook:** Phishing Playbook - Security Analyst
- **Result:** True Positive
- **Completion Date:** November 28, 2026

### Investigation Overview

Completed a simulated phishing alert investigation as part of the LetsDefend course, "How to Investigate a SIEM Alert?"

The scenario involved a deceptive email with the subject **Free Coffee Voucher**, containing a suspicious URL and a malicious ZIP attachment.

### Investigation Activities

- Reviewed SIEM alert details.
- Examined email sender and recipient information.
- Identified a suspicious URL and ZIP attachment.
- Reviewed email delivery status.
- Examined the provided malware analysis findings.
- Classified the alert as True Positive.

### Key Findings

- Device Action: Allowed
- Email Status: Delivered
- Attachment: Free_coffee.zip
- Attachment Verdict: Malicious (according to the training scenario)
- Final Classification: True Positive
- Playbook Success Rate: 75%

The exercise also helped me understand the importance of verifying email delivery status through the device action before completing an investigation.

### MITRE ATT&CK References

- T1566
- T1566.002
- T1059
- T1204

**Documentation & Evidence**

[View SOC282 Phishing Investigation Report](Investigations/LetsDefend-SOC282-Phishing/investigation-report.md)

---

# Web Application Security Assessment

## Authorized Web Application VAPT Assessment

- **Category:** Web Application Security / VAPT
- **Authorization:** Written institutional authorization
- **Date:** November 27, 2026
- **Status:** Assessment completed

### Project Overview

Conducted an authorized web application security assessment focusing on publicly accessible application security configurations, transport security, session management attributes, and client-side form controls.

### Assessment Areas

- DNS and hosting boundary analysis
- HTTP and HTTPS configuration
- HTTP security header inspection
- TLS certificate and protocol analysis
- Session cookie security attributes
- Client-side CAPTCHA and CSRF observations
- URL routing and response behaviour
- Front-end library identification

### Documented Findings

The assessment documented six findings:

| Finding ID | Security Observation                     | Severity      |
| ---------- | ---------------------------------------- | ------------- |
| VAPT-01    | Missing HTTP Security Headers            | Low           |
| VAPT-02    | Unhardened PHPSESSID Cookie              | Low           |
| VAPT-03    | Temporary HTTPS Redirect                 | Low           |
| VAPT-04    | Client-Side CAPTCHA & No CSRF Token      | Low           |
| VAPT-05    | Soft-200 Routing & OG Path Concatenation | Informational |
| VAPT-06    | Outdated Front-End Library               | Informational |

### Positive Security Observations

- Valid wildcard TLS certificate.
- Deprecated TLS 1.1 protocol disabled.
- Server version information suppressed.
- Contact form using HTTPS transport.

### Tools Used

Nmap, WhatWeb, cURL, OpenSSL, DNS utilities, WHOIS, Kali Linux, and Firefox Developer Tools.

**Documentation & Report**

[View Authorized Web Application VAPT Project](https://github.com/fairoocm/SOC-Analyst-Portfolio/tree/main/authorized-web-security-assessment)

---

# Security Projects & Research

## 1. Endpoint Malware Detection Lab

A practical endpoint malware detection and investigation lab documenting security analysis and safe malware simulation activities.

**Focus Areas:**

- Endpoint security
- Malware detection concepts
- Security monitoring
- Investigation documentation

[View GitHub Repository](https://github.com/fairoocm/endpoint-malware-detection-lab)

## 2. VulnCloud

A Python and Flask-based web security assessment project focusing on HTTP security headers, TLS configuration, security scoring, and assessment history.

**Focus Areas:**

- HTTP Security Headers
- TLS Configuration
- Security Assessment
- Python and Flask

[View GitHub Repository](https://github.com/fairoocm/VulnCloud)

## 3. KRAFTON / BGMI Security Research

An independent security research case study documenting an application security concern related to refund-to-UC entitlement handling and the associated responsible reporting process.

[View GitHub Repository](https://github.com/fairoocm/krafton-bgmi-security-research)

---

# Professional Development & Training

- Advanced Diploma in Purple Teaming (ADPT) – Skillmerge
- Cybersecurity Training – Internshala
- Cybersecurity with AI – Internshala
- Generative AI Mastermind – Outskill
- Fortinet NSE 1 – Completed
- LetsDefend – How to Investigate a SIEM Alert? – Completed

---

# Current Learning Goals

- Improving SOC alert investigation skills.
- Practising SIEM monitoring and log analysis.
- Learning firewall configuration and network security.
- Developing practical incident response skills.
- Improving threat detection and network forensic capabilities.
- Building hands-on Blue Team experience.

---

# Career Objective

My goal is to develop as a cybersecurity professional, with a particular interest in SOC operations, security monitoring, threat detection, incident response, and web application security.

I continuously work on improving my technical knowledge through practical labs, independent research, hands-on projects, and structured cybersecurity training.

I am interested in opportunities where I can apply my skills, learn from experienced security professionals, and contribute to real-world security operations.

---

# About Me

**Bilal Fairoos**

Bachelor of Computer Applications (BCA) | Cybersecurity Enthusiast | SOC Analyst Aspirant

I believe in learning cybersecurity through practical experience, responsible testing, technical investigation, and evidence-based documentation.

---

# Connect With Me

- **GitHub:** [github.com/fairoocm](https://github.com/fairoocm)
- **LinkedIn:** [Bilal Fairoos](https://www.linkedin.com/in/bilal-fairoos-cm-2b5892436/)

---

*This portfolio is continuously updated with cybersecurity labs, technical investigations, security research, and practical projects.*
