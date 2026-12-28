# Web Application Security Assessment

## Project Overview
Beginner-level web application security assessment performed on OWASP Juice Shop in a local lab to inspect HTTP traffic, review scanner alerts, and practise basic validation.

## Lab Environment
- **Target:** OWASP Juice Shop (local lab)
- **Operating System:** Windows 10 and Kali Linux
- **Tools:** Nmap, Burp Suite Community Edition, Wireshark, OWASP ZAP, cURL

## Practical Work Performed
- Set up and accessed OWASP Juice Shop locally.
- Performed basic reconnaissance using Nmap.
- Inspected HTTP requests and responses using Burp Suite.
- Captured and examined network traffic using Wireshark.
- Performed automated web application scanning using OWASP ZAP, reviewed alerts, and exported `Juice-Shop-ZAP-Final-Scan.html`.
- Manually tested selected inputs, checked response headers (including CSP), and reviewed server responses.

## Key Observations
- Unusual search inputs triggered database error messages.
- `Content-Security-Policy` was absent from the inspected root response.
- ZAP reported additional alerts requiring context and manual validation (scanner alerts are not automatically confirmed vulnerabilities).

## Evidence
- `02-Lab-Setup/`, `03-Reconnaissance/`, `04-Burp-Suite/`, `05-Wireshark/`, `06-OWASP-ZAP/`, `08-Vulnerability-Evidence/`
- `Juice-Shop-ZAP-Final-Scan.html`

## Learning Outcomes
- Basic reconnaissance, HTTP inspection, packet capture, automated scanning, header checks, and manual validation.

## Repository Structure
```text
Web-Application-Security-Assessment/
├── 01-Project-Documentation/
├── 02-Lab-Setup/
├── 03-Reconnaissance/
├── 04-Burp-Suite/
├── 05-Wireshark/
├── 06-OWASP-ZAP/
│   └── Juice-Shop-ZAP-Final-Scan.html
├── 07-API-Assessment/
├── 08-Vulnerability-Evidence/
├── 09-Remediation-Retesting/
├── 10-Final-Report/
└── 11-GitHub/
