# Web Application Security Assessment

## Project Overview
This beginner-level web application security assessment was performed on OWASP Juice Shop, an intentionally vulnerable web application used for cybersecurity practice.

The objective was to understand web application security testing, inspect HTTP traffic, identify potential security weaknesses, and review scanner findings.

## Lab Environment
- **Target:** OWASP Juice Shop (local lab)
- **Operating System:** Windows 10 and Kali Linux
- **Tools:** Nmap, Burp Suite Community Edition, Wireshark, OWASP ZAP, cURL

## Practical Work Performed
- Set up and accessed OWASP Juice Shop locally.
- Performed basic reconnaissance using Nmap.
- Inspected HTTP requests and responses using Burp Suite.
- Captured and examined network traffic using Wireshark.
- Performed automated web application scanning using OWASP ZAP.
- Reviewed ZAP alerts and generated an HTML scan report.
- Manually tested selected inputs and reviewed server responses.
- Checked HTTP security headers, including Content Security Policy.

## Key Observations
- The application returned database error messages for selected unusual search inputs.
- The Content-Security-Policy header was absent from the inspected root response.
- ZAP reported additional security alerts that require context and manual validation.

**Note:** Scanner alerts are not automatically confirmed vulnerabilities. We reviewed findings with their risk and confidence levels.

## Evidence
Screenshots and the ZAP HTML report are organized in the project folders.

## Learning Outcomes
- Basic web application reconnaissance.
- Understanding HTTP requests and responses.
- Using common web security testing tools.
- Reviewing automated scan results.
- Understanding the importance of manual validation and security headers.

## Disclaimer
This project was performed in a local, intentionally vulnerable practice environment for educational purposes only.
