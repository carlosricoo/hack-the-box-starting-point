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
| Ports | TCP 21 and TCP 80 |
| FTP Server | vsFTPd 3.0.3 |
| Vulnerability | Sensitive Credential Exposure |
| Attack Technique | Anonymous FTP Access and Credential Reuse |
| Status | Completed |

## Objectives

- Identify exposed network services.
- Investigate anonymous FTP authentication.
- Identify improperly exposed credential files.
- Perform web directory enumeration.
- Understand how multiple security misconfigurations can be combined.
- Evaluate credential management and defensive controls.

## Tools Used

- Kali Linux
- OpenVPN
- Ping
- Nmap
- FTP Client
- Gobuster
- Firefox
- Linux command-line utilities

## Attack Methodology

### 1. Network Reconnaissance

The investigation began by verifying network connectivity and performing a TCP port scan using Nmap.

```bash
nmap <TARGET_IP>
```

The scan identified two accessible network services:

| Port | Protocol | Service |
|---|---|---|
| 21 | TCP | FTP |
| 80 | TCP | HTTP |

The presence of both services provided two potential areas of investigation.

### 2. FTP Service Enumeration

Based on previous laboratory experience, anonymous authentication was investigated on the FTP service.

The connection was successful without requiring a personal account.

The FTP server identified itself as vsFTPd 3.0.3.

The available files were enumerated, revealing two interesting resources:

| File | Content |
|---|---|
| allowed.userlist | List of usernames |
| allowed.userlist.passwd | List of passwords |

Both files were accessible through the anonymous FTP session.

### 3. Sensitive Information Exposure

The exposed files were downloaded and inspected within the authorized laboratory.

The contents revealed usernames and plaintext passwords.

This demonstrated a significant security misconfiguration: sensitive authentication information was stored in files accessible to anonymous users.

The credential values are intentionally omitted from this documentation.

### 4. Web Application Enumeration

After identifying the exposed credentials, the HTTP service was investigated.

Gobuster was used to discover accessible web directories.

```bash
gobuster dir -u http://<TARGET_IP> -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt
```

The enumeration identified the following directories:

| Directory | HTTP Status |
|---|---|
| /assets/ | 301 |
| /css/ | 301 |
| /js/ | 301 |
| /fonts/ | 301 |
| /dashboard/ | 301 |

The dashboard directory was particularly relevant because it led to the application's authentication page.

### 5. Authentication and Credential Reuse

The credentials previously obtained from the FTP service were tested against the web application's authentication mechanism.

Valid credentials allowed successful access to the application's restricted dashboard.

The laboratory objective was successfully completed.

This attack did not require exploiting a software vulnerability, performing SQL Injection, or cracking passwords.

Instead, it combined anonymous FTP access, sensitive information exposure, web enumeration, and the use of exposed credentials.

## Attack Chain Summary

```mermaid
flowchart TD
    A[Network Reconnaissance] --> B[FTP and HTTP Discovery]
    B --> C[Anonymous FTP Access]
    C --> D[Credential Exposure]
    D --> E[Web Directory Enumeration]
    E --> F[Application Authentication]
    F --> G[Restricted Dashboard Access]
    G --> H[Laboratory Completed]
```

## Alternative Enumeration Techniques

After completing the laboratory independently, additional enumeration techniques were reviewed to improve future investigations.

### Nmap Scripting Engine

Nmap's default scripts can provide additional information about discovered network services.

```bash
nmap -sC <TARGET_IP>
```

The alternative scan documented in the study notes identified:

- Anonymous FTP authentication.
- Accessible FTP files.
- FTP server information.
- Plaintext FTP control and data connections.
- HTTP page title.

This approach can help identify security misconfigurations during the initial reconnaissance phase.

The `-sC` option executes the default NSE scripts rather than every available Nmap script.

### Web File Extension Enumeration

Gobuster also supports file extension enumeration.

Reviewing PHP file discovery provided an alternative approach to locating the application's authentication page.

The additional enumeration documented in the study notes identified:

| Resource | HTTP Status |
|---|---|
| login.php | 200 |
| logout.php | 302 |
| config.php | 200 |
| dashboard/ | 301 |

The discovery of a PHP resource does not, by itself, establish that its source code or sensitive configuration values are exposed.

These alternative techniques were studied after the original successful exploitation path.

## Vulnerability Analysis

| Security Weakness | Description |
|---|---|
| Anonymous FTP Access | Unauthenticated users could access exposed FTP resources |
| Sensitive Information Exposure | Credential files were stored in an accessible location |
| Plaintext Credential Storage | Passwords were exposed in readable text files |
| Credential Reuse Across Services | Exposed credentials remained valid for web authentication |
| Unencrypted Communication | FTP traffic was transmitted without encryption |

The primary security issue was not anonymous FTP access alone, but the exposure of sensitive credentials through that access.

The compromised credentials provided an additional attack path into the web application.

This laboratory demonstrated how multiple security weaknesses can be combined to compromise application access controls.

## Security Impact

In a real corporate environment, similar misconfigurations could result in:

- Unauthorized access to restricted applications.
- Compromise of user accounts.
- Exposure of sensitive authentication information.
- Account impersonation.
- Unauthorized access to business resources.
- Potential lateral movement if credentials are reused across additional systems.
- Compromise of data confidentiality and integrity.

The actual impact would depend on the privileges associated with the exposed accounts and the accessibility of other corporate resources.

## Defensive Recommendations

- Disable anonymous FTP access when it is not required.
- Restrict access to sensitive files.
- Never store plaintext passwords in publicly accessible directories.
- Use secure credential and secrets management solutions.
- Rotate exposed or compromised credentials immediately.
- Prevent password reuse across different systems.
- Enforce multi-factor authentication where supported.
- Replace unencrypted FTP with secure alternatives such as SFTP.
- Use HTTPS for web application communication.
- Apply network segmentation and firewall access controls.
- Enforce the principle of least privilege.
- Perform regular security configuration reviews.

## Detection and Monitoring

From a Blue Team perspective, the following activities should be monitored:

- Unexpected connections to TCP port 21.
- Anonymous FTP authentication events.
- Suspicious downloads of sensitive files.
- Unusual web directory enumeration activity.
- Repeated HTTP requests to multiple application paths.
- Authentication attempts from unusual hosts.
- Unexpected successful logins.
- Suspicious access to restricted application resources.

### Relevant Data Sources

| Data Source | Monitoring Objective |
|---|---|
| FTP Server Logs | Detect anonymous access and file downloads |
| Web Server Logs | Identify directory enumeration and unusual HTTP requests |
| Application Authentication Logs | Detect suspicious authentication activity |
| Firewall Logs | Monitor unexpected network connections |
| IDS/IPS | Identify suspicious network activity |
| SIEM | Correlate FTP, HTTP, and authentication events |

Correlating file access events with subsequent web authentication activity could help identify a multi-stage attack involving exposed credentials.

These detection and monitoring strategies are proposed defensive measures and were not implemented during this laboratory.

## Zero Trust Considerations

This laboratory also illustrates several fundamental Zero Trust principles.

- Never grant implicit trust based solely on network location.
- Restrict access to resources according to business requirements.
- Apply least privilege to users and services.
- Verify identities before granting access to protected applications.
- Protect credentials throughout their lifecycle.
- Continuously monitor authentication and resource access.

Applying these principles could help reduce the likelihood and potential impact of similar security incidents.

## Lessons Learned

This laboratory strengthened my understanding of:

- Network and service enumeration.
- Anonymous FTP authentication.
- Sensitive credential exposure.
- Web directory enumeration.
- Credential reuse and account compromise.
- Multi-stage attack chains.
- Secure credential management.
- Network access controls.
- Defensive monitoring and event correlation.

Crocodile was the first Hack The Box laboratory I completed independently using knowledge and personal notes from previous exercises, without relying on platform hints during the original exploitation process.

After completing the laboratory, I reviewed alternative enumeration techniques to further improve my methodology.

The exercise reinforced the importance of combining previously acquired knowledge, developing independent problem-solving skills, and evaluating vulnerabilities from both offensive and defensive perspectives.

## Documentation Note

This write-up was reconstructed from personal laboratory notes recorded during the original exercise.

Unlike the previous laboratories in this repository, screenshots are not included.

## Ethical Considerations

All activities were conducted within an authorized and controlled Hack The Box laboratory for educational purposes.
