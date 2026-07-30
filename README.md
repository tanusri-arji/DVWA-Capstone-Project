# 🔐 DVWA Web Application Penetration Testing & Incident Response

## 📌 Project Overview

This capstone project demonstrates a complete web application security assessment and incident response process using a controlled laboratory environment. The assessment was performed against Damn Vulnerable Web Application (DVWA) running on Metasploitable2, with Kali Linux used as the attacker machine.

The project covers reconnaissance, vulnerability exploitation, log analysis, incident response, mitigation recommendations, and final documentation.

---

## 🎯 Objectives

- Perform reconnaissance and vulnerability assessment.
- Identify and exploit common web application vulnerabilities.
- Analyze attack traces using server logs.
- Simulate an incident response lifecycle.
- Document findings with evidence and mitigation strategies.

---

## 🖥️ Lab Environment

| Component | Description |
|-----------|-------------|
| Attacker Machine | Kali Linux |
| Target Machine | Metasploitable2 |
| Vulnerable Application | DVWA (Damn Vulnerable Web Application) |
| Virtualization | Oracle VirtualBox |

---

## 🛠️ Tools Used

- Nmap
- Firefox
- Burp Suite
- Linux Terminal
- Apache Web Server
- SSH
- iptables
- DVWA

---

## 🔍 Assessment Activities

### Reconnaissance
- Network discovery
- Service enumeration using Nmap

### Vulnerability Assessment

- SQL Injection
- Cross-Site Scripting (XSS)
- Command Injection
- Brute Force Authentication

### Log Analysis

- Apache access log review
- Detection of attack attempts
- Identification of malicious requests

### Incident Response

- Detection
- Containment
- Eradication
- Recovery
- Lessons Learned

---

## 📂 Repository Structure

```
DVWA-Capstone-Project
│
├── Report
│   ├── Capstone_Report.docx
│   └── Capstone_Report.pdf
│
├── Screenshots
│   ├── Reconnaissance
│   ├── SQL Injection
│   ├── XSS
│   ├── Command Injection
│   ├── Brute Force
│   ├── Log Analysis
│   └── Incident Response
│
└── README.md
```

---

## 📈 Key Findings

- SQL Injection vulnerability successfully exploited.
- Reflected Cross-Site Scripting identified.
- OS Command Injection confirmed.
- Weak authentication enabled brute-force attacks.
- Apache logs contained evidence of attack activity.
- Incident response procedures successfully simulated.

---

## 🛡️ Mitigation Recommendations

- Validate and sanitize all user inputs.
- Use parameterized SQL queries.
- Implement strong password policies.
- Enable account lockout and rate limiting.
- Deploy Web Application Firewall (WAF).
- Monitor logs continuously using SIEM solutions.
- Apply regular security patches and updates.

---

## ✅ Project Outcome

The project successfully demonstrated the complete penetration testing lifecycle, documented identified vulnerabilities with supporting evidence, analyzed attack logs, and performed a structured incident response including containment, eradication, and recovery.

---

## 👤 Author

**Name:** Tanu Sri Arji

**Course:** Cyber Security Internship – Task 5 (Capstone Project & Incident Response)

**Organization:** ApexPlanet Software Pvt. Ltd.

---

## 📜 Disclaimer

This project was performed in a controlled laboratory environment for educational purposes only. No unauthorized systems or networks were targeted.