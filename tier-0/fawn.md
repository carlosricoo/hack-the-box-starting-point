
# Fawn — Hack The Box

## Lab Overview

| Parameter | Information |
|---|---|
| Platform | Hack The Box |
| Category | Starting Point |
| Tier | 0 — Foundations |
| Difficulty | Very Easy |
| Operating System | Linux |
| Identified Service | FTP |
| Port | TCP 21 |
| Status | Completed |

## Objectives

- Identify exposed file transfer services.
- Understand the FTP protocol.
- Investigate anonymous authentication.
- Analyze the risks of unauthorized file access.
- Identify appropriate defensive measures.

## Tools Used

- Kali Linux
- OpenVPN
- Ping
- Nmap
- FTP Client

## Service Enumeration

The investigation began by verifying network connectivity with the target machine.

Nmap was used to identify available network services, revealing an accessible FTP server.

| Port | Protocol | Service |
|---|---|---|
| 21 | TCP | FTP |

FTP (File Transfer Protocol) is used to transfer files between systems. Traditional FTP does not provide encryption for credentials or transferred data.

## Vulnerability Analysis

The FTP server was configured to allow anonymous authentication.

This configuration allowed access to available files without requiring an individual user account.

The exposed file was successfully retrieved, completing the laboratory objective.

Anonymous FTP is not inherently a vulnerability when intentionally configured for public file distribution. However, it represents a security risk when sensitive information is accessible to unauthorized users.

## Security Impact

In a real corporate environment, this configuration could result in:

- Unauthorized access to sensitive files.
- Exposure of confidential information.
- Unencrypted transmission of data and credentials.
- Loss of data confidentiality.

## Defensive Recommendations

- Disable anonymous FTP access when unnecessary.
- Replace traditional FTP with SFTP or FTPS.
- Apply appropriate file and directory permissions.
- Restrict access using firewall rules and network segmentation.
- Periodically review accessible files and server configurations.

## Detection and Monitoring

From a Blue Team perspective, the following activities should be monitored:

- Anonymous FTP authentication events.
- Unexpected connections to TCP port 21.
- Unusual file download activity.
- Transfers involving sensitive files.

## Lessons Learned

This lab demonstrated how insecure file transfer configurations can expose information without requiring sophisticated exploitation techniques.

It reinforced the importance of secure communication protocols, access control, and regular configuration reviews.
