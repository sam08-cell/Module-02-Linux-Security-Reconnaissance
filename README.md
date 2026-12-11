# Module 02 – Linux, Security Tools & Reconnaissance

A hands-on cybersecurity practical project covering Linux fundamentals, essential security tools, passive and active reconnaissance, network traffic analysis, and web security assessment in a controlled lab environment.

---

## 1. Project Overview

Module 02 focuses on developing practical knowledge of Linux systems, cybersecurity tools, network reconnaissance, and basic web application security assessment.

The practical work involved using industry-relevant security tools to explore network information, inspect HTTP traffic, analyze packets, and assess web security configurations.

All active testing was conducted against a locally hosted lab application (`127.0.0.1:8000`) in a controlled environment.

## 2. Learning Objectives

- Understand Linux fundamentals, including files, directories, permissions, users, groups, and basic system operations.
- Understand passive and active reconnaissance techniques.
- Perform basic DNS and domain information gathering.
- Learn network discovery and enumeration using Nmap.
- Capture and analyze network traffic using Wireshark and TShark.
- Inspect HTTP requests and responses using Burp Suite.
- Perform passive web security assessment using OWASP ZAP.
- Generate and organize technical evidence and security assessment reports.

## 3. Tools and Technologies Used

| Tool | Purpose |
|---|---|
| Kali Linux (WSL) | Linux-based cybersecurity environment |
| Nmap | Network scanning and reconnaissance |
| Wireshark | Network packet capture and analysis |
| TShark | Command-line packet analysis |
| Burp Suite Community Edition | HTTP request and response inspection |
| OWASP ZAP | Web application security assessment |
| GitHub | Project documentation and evidence management |

## 4. Practical Activities

### A. Linux Fundamentals

Covered basic Linux commands and filesystem operations.

Activities included:
- Working with Linux directories and files.
- Creating and managing folders.
- Viewing and organizing files.
- Practicing basic Linux commands.
- Maintaining learning notes and backup files.

Evidence: `Linux-Fundamentals/`

### B. Network Reconnaissance – Nmap

Performed localhost network reconnaissance using Nmap.

Activities included:
- Conducting a localhost scan.
- Examining scan output.
- Reviewing network service information.
- Saving scan results for documentation.

Evidence:
- `Security-Tools/Nmap/nmap-localhost.txt`
- `Reconnaissance/Active-Recon/nmap-localhost.txt`

### C. Network Traffic Analysis – Wireshark / TShark

Performed packet capture and inspection of local network traffic.

Activities included:
- Capturing local TCP traffic.
- Identifying TCP connection establishment and termination.
- Filtering HTTP traffic.
- Inspecting HTTP response packets.
- Saving packet capture evidence.

Evidence:
- `Security-Tools/Wireshark-TShark/http-traffic.pcapng`
- `Reconnaissance/http-traffic.pcapng`

### D. Web Security Testing – Burp Suite

Used Burp Suite Community Edition to inspect HTTP communication with the local lab application.

Activities included:
- Configuring and using the local proxy.
- Exploring Active-Recon and Passive-Recon paths.
- Using Repeater to manually send HTTP requests.
- Inspecting HTTP request headers and server responses.
- Observing server responses and directory listings.

The inspected local application responded successfully to the tested HTTP requests.

Evidence:
- `Security-Tools/Burp-Suite/burp-analysis.txt`

### E. Web Security Assessment – OWASP ZAP

Used OWASP ZAP to conduct a passive web security assessment of the local lab application.

Activities included:
- Exploring the locally hosted application.
- Inspecting HTTP requests and responses.
- Reviewing passive security alerts.
- Examining HTTP security headers.
- Generating an HTML security assessment report.
- Organizing supporting report assets.

The assessment displayed informational and configuration-related findings, including observations involving Content Security Policy, anti-clickjacking protection, cookie attributes, and server information disclosure.

These alerts represent scanner observations and should be validated before treating them as confirmed exploitable vulnerabilities.

Evidence:
- `Security-Tools/OWASP-ZAP/Module02_ZAP_Security_Report.html`
- `Reconnaissance/Module02_ZAP_Security_Report.html`

## 5. Repository Structure

```text
Module-02-Linux-Security-Reconnaissance/
│
├── Linux-Fundamentals/
│   ├── backup/
│   ├── TestFolder/
│   ├── linux-backup.txt
│   └── notes.txt
│
├── Security-Tools/
│   ├── Burp-Suite/
│   │   └── burp-analysis.txt
│   │
│   ├── Nmap/
│   │   ├── nmap-localhost.txt
│   │   └── http-headers.txt
│   │
│   ├── Wireshark-TShark/
│   │   └── http-traffic.pcapng
│   │
│   └── OWASP-ZAP/
│       └── Module02_ZAP_Security_Report.html
│
├── Reconnaissance/
│   ├── Active-Recon/
│   │   ├── nmap-localhost.txt
│   │   └── http-headers.txt
│   │
│   ├── Passive-Recon/
│   │   └── passive-recon-evidence.txt
│   │
│   ├── passive-results.txt
│   ├── http-traffic.pcapng
│   └── Module02_ZAP_Security_Report.html
│
├── Screenshots/
│   ├── Module02_Evidence.md
│   ├── Module02_Organized_Screenshots.zip
│   └── Module02_Screenshot_Evidence.pdf
│
├── Module_02_Linux_Security_Reconnaissance_Report.docx
│
└── README.md
```

## 6. Practical Evidence and Documentation

This repository contains the practical outputs and supporting documentation generated during Module 02.

| Evidence | Description |
|---|---|
| Linux notes | Linux learning and command practice |
| Nmap outputs | Localhost reconnaissance results |
| PCAPNG file | Captured network traffic |
| Burp analysis | HTTP inspection observations |
| ZAP HTML report | Web security assessment findings |
| Screenshot PDF | Organized practical screenshots |
| Screenshot ZIP | Compressed screenshot collection |
| Evidence Markdown | Summary of practical evidence |
| DOCX report | Module 02 practical report |

### Screenshot Evidence

- [View Screenshot Evidence PDF](Screenshots/Module02_Screenshot_Evidence.pdf)
- [View Organized Screenshots ZIP](Screenshots/Module02_Organized_Screenshots.zip)
- [View Practical Evidence Notes](Screenshots/Module02_Evidence.md)

## 7. Key Learning Outcomes

Through this module, the following practical skills were developed:

1. Basic Linux command-line and filesystem operations.
2. Understanding active and passive reconnaissance.
3. Basic network scanning and enumeration.
4. Network packet capture and traffic inspection.
5. HTTP request and response analysis.
6. Using security tools for web application assessment.
7. Identifying and documenting security configuration observations.
8. Generating technical reports and maintaining organized security evidence.

## 8. Conclusion

Module 02 provided practical exposure to Linux fundamentals, network reconnaissance, packet analysis, and web security assessment.

Working with Nmap, Wireshark, Burp Suite, and OWASP ZAP helped develop an understanding of how cybersecurity professionals inspect systems, analyze network communication, and document potential security weaknesses.

The practical activities were performed in a controlled local lab environment, and the outputs were organized into a structured GitHub repository for documentation and future reference.

---

## 9. Project Information

**Project:** Module 02 – Linux, Security Tools & Reconnaissance

**Domain:** Cybersecurity

**Environment:** Kali Linux through WSL

**Testing Environment:** Localhost (`127.0.0.1:8000`)

**Repository:** [Module-02-Linux-Security-Reconnaissance](https://github.com/sam08-cell/Module-02-Linux-Security-Reconnaissance)

**Status:** Practical activities completed and evidence documented.

---

*This repository is intended for educational purposes and documents cybersecurity practical activities performed in an authorized, controlled lab environment.*
