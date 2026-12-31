# Web Application Security Assessment

## Project Overview

A beginner-level web application security assessment performed on OWASP Juice Shop in a local lab. The project focused on reconnaissance, HTTP traffic inspection, network traffic analysis, automated security scanning, and manual validation of selected observations.

## Lab Environment

- **Target:** OWASP Juice Shop (local lab)
- **Operating Systems:** Windows 10 and Kali Linux
- **Tools:** Nmap, Burp Suite Community Edition, Wireshark, OWASP ZAP, cURL

## Practical Work Performed

- Set up and accessed OWASP Juice Shop locally.
- Performed basic reconnaissance using Nmap.
- Inspected HTTP requests and responses using Burp Suite Community Edition.
- Captured and examined network traffic using Wireshark.
- Performed automated web application scanning using OWASP ZAP.
- Reviewed ZAP alerts and exported the final scan report.
- Manually tested selected inputs and examined server responses.
- Checked HTTP response headers, including Content-Security-Policy.

## Key Observations

- Unusual search input triggered a database error response during testing.
- The inspected root response did not include a Content-Security-Policy header.
- OWASP ZAP reported additional alerts, including observations requiring manual validation and contextual review.
- Scanner alerts were treated as findings requiring validation rather than automatically confirmed vulnerabilities.

## Repository Evidence

| Folder | Contents |
|---|---|
| `03-Reconnaissance/` | Nmap scan evidence |
| `04-Burp-Suite/` | HTTP request and response inspection screenshots |
| `05-Wireshark/` | Network traffic capture evidence |
| `06-OWASP-ZAP/` | ZAP screenshots and exported HTML scan report |
| `08-Vulnerability-Evidence/` | SQL injection validation and CSP header evidence |
| `Report/` | Final assessment report (DOCX) |

## Main Scan Report

`06-OWASP-ZAP/Juice-Shop-ZAP-Final-Scan.html`

## Learning Outcomes

- Basic web application reconnaissance.
- HTTP request and response analysis.
- Network traffic capture and inspection.
- Automated vulnerability scanning.
- Manual validation of selected security observations.
- Understanding the importance of verifying scanner alerts before reporting vulnerabilities.

## Limitations

- Testing was performed in a local lab environment.
- Only selected inputs and observations were manually validated.
- No claim of complete application security coverage is made.

## Final Report
See Report/Web-Application-Security-Assessment-Final-Report.docx for the detailed assessment report.
