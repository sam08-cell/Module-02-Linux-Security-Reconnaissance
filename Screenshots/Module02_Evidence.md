# MODULE 02 - PRACTICAL EVIDENCE
## Linux, Security Tools & Reconnaissance

### 1. Nmap - Network Reconnaissance
- Performed localhost reconnaissance.
- Saved scan output in:
  Security-Tools/Nmap/nmap-localhost.txt
- Inspected the scan results.

### 2. Wireshark / TShark - Packet Analysis
- Captured local TCP traffic.
- Identified TCP connection establishment and termination.
- Filtered HTTP traffic.
- Inspected HTTP response packets.
- Packet capture:
  Security-Tools/Wireshark-TShark/http-traffic.pcapng

### 3. Burp Suite Community Edition
- Configured browser traffic through Burp Proxy.
- Inspected HTTP history.
- Intercepted HTTP requests.
- Used Repeater to manually send requests.
- Inspected Active-Recon and Passive-Recon paths.
- Examined HTTP request headers and server responses.
- Verified successful responses from the local application.

### 4. OWASP ZAP
- Configured ZAP as a local intercepting proxy.
- Performed manual application exploration.
- Inspected application responses.
- Reviewed passive security alerts.
- Observed findings involving:
  - Content Security Policy configuration
  - Missing anti-clickjacking protection
  - Missing security headers
  - Cookie security attributes
  - Server version disclosure
  - Private IP disclosure
  - Cross-domain JavaScript source inclusion
- Generated an HTML security assessment report.

Report:
Security-Tools/OWASP-ZAP/Module02_ZAP_Security_Report.html

### 5. Supporting Evidence
The practical outputs and reports are stored in their
respective tool directories.

Note:
This document records practical observations.
It is not a substitute for original screenshots.
