
# Crocodile — Hack The Box

## Lab Overview

| Parameter | Information |
|---|---|
| Platform | Hack The Box |
| Category | Starting Point |
| Tier | 1 — Foundations of Exploitation |
| Difficulty | Very Easy |
| Operating System | Linux |
| Identified Services | FTP and HTTP |
| Ports | TCP 21 and 80 |
| Vulnerability | Credential Exposure |
| Status | Completed |

## Objectives

- Identify multiple exposed network services.
- Investigate insecure file transfer configurations.
- Understand the risks of credential exposure.
- Perform web resource enumeration.
- Analyze the combined impact of multiple security misconfigurations.

## Tools Used

- Kali Linux
- OpenVPN
- Ping
- Nmap
- FTP Client
- Gobuster
- Firefox

## Service Enumeration

Network connectivity was verified before performing port and service enumeration with Nmap.

The investigation identified two accessible services.

| Port | Protocol | Service |
|---|---|---|
| 21 | TCP | FTP |
| 80 | TCP | HTTP |

The presence of multiple services required further investigation to understand their relationship and potential security risks.

## Vulnerability Analysis

The FTP server permitted anonymous authentication and exposed files containing user credentials.

The web application was subsequently investigated through web resource enumeration.

The exposed credentials allowed successful authentication to the web application, completing the laboratory objective.

The compromise resulted from a combination of insecure FTP access, sensitive credential exposure, and insufficient authentication security.

## Security Impact

In a real corporate environment, similar misconfigurations could result in:

- Account compromise.
- Unauthorized access to web applications.
- Exposure of sensitive corporate information.
- Compromise of additional services through credential reuse.
- Increased risk of privilege abuse and lateral movement.

## Defensive Recommendations

- Disable unnecessary anonymous FTP access.
- Never store credentials in publicly accessible files.
- Rotate exposed or compromised credentials.
- Enforce multi-factor authentication where supported.
- Use secure credential storage mechanisms.
- Apply appropriate file permissions.
- Implement network segmentation and access restrictions.
- Perform periodic credential exposure assessments.

## Detection and Monitoring

From a Blue Team perspective, the following activities should be investigated:

- Anonymous FTP authentication events.
- Unexpected downloads of sensitive files.
- Unusual web resource enumeration activity.
- Suspicious authentication attempts.
- Successful authentication from unexpected sources.

Relevant data sources include FTP server logs, web server logs, authentication logs, firewall logs, and SIEM alerts.

## Lessons Learned

This lab demonstrated how multiple security weaknesses can be combined to compromise an application.

It reinforced the importance of protecting credentials, reviewing exposed services, and correlating security events across different systems.

The exercise also strengthened independent investigation and problem-solving skills.
