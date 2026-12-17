
# Appointment — Hack The Box

## Lab Overview

| Parameter | Information |
|---|---|
| Platform | Hack The Box |
| Category | Starting Point |
| Tier | 1 — Foundations of Exploitation |
| Difficulty | Very Easy |
| Operating System | Linux |
| Identified Service | HTTP |
| Port | TCP 80 |
| Vulnerability | SQL Injection |
| Status | Completed |

## Objectives

- Identify exposed web services.
- Understand HTTP requests and responses.
- Investigate web authentication mechanisms.
- Understand SQL Injection vulnerabilities.
- Identify web application security controls.

## Tools Used

- Kali Linux
- OpenVPN
- Nmap
- Gobuster
- Firefox Developer Tools

## Service Enumeration

Nmap was used to identify accessible network services and investigate the HTTP service running on the target machine.

| Port | Protocol | Service |
|---|---|---|
| 80 | TCP | HTTP |

Gobuster was also used to investigate available web resources and directories.

The web application presented a login form requiring a username and password.

## HTTP Request Analysis

Firefox Developer Tools were used to inspect the communication between the browser and the web server.

The authentication form submitted user input through an HTTP POST request.

| Parameter | Observation |
|---|---|
| HTTP Method | POST |
| Content-Type | application/x-www-form-urlencoded |
| Input Parameters | Username and password |
| Observed Response | HTTP 200 OK |

An important observation was that an HTTP 200 response does not necessarily indicate successful authentication.

The response content and application behavior must also be analyzed to determine the actual result.

## Vulnerability Analysis

The application was vulnerable to SQL Injection within its authentication mechanism.

Improper handling of user-controlled input allowed interference with the application's database query logic, resulting in an authentication bypass.

The vulnerability was successfully identified and the laboratory objective was completed.

## Security Impact

In a real corporate environment, SQL Injection could result in:

- Authentication bypass.
- Unauthorized access to application resources.
- Disclosure of sensitive database information.
- Unauthorized modification or deletion of data.
- Compromise of application confidentiality and integrity.

The actual impact depends on database permissions and application architecture.

## Defensive Recommendations

- Use parameterized SQL queries and prepared statements.
- Avoid constructing SQL queries through direct string concatenation.
- Apply server-side input validation.
- Enforce least privilege for database accounts.
- Avoid exposing detailed database errors to users.
- Perform regular application security testing.
- Use a Web Application Firewall as an additional protection layer.

## Detection and Monitoring

From a Blue Team perspective, the following activities should be investigated:

- Unusual input patterns in authentication requests.
- Unexpected database syntax errors.
- Repeated suspicious authentication attempts.
- Abnormal application and database query behavior.
- Web application firewall alerts related to SQL Injection.

Relevant data sources include web server logs, application logs, database logs, and WAF security events.

## Lessons Learned

This lab demonstrated the importance of understanding web application behavior before investigating potential vulnerabilities.

It also reinforced the importance of secure database query construction, HTTP request analysis, and application-level security monitoring.
