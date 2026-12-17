
# Dancing — Hack The Box

## Lab Overview

| Parameter | Information |
|---|---|
| Platform | Hack The Box |
| Category | Starting Point |
| Tier | 0 — Foundations |
| Difficulty | Very Easy |
| Operating System | Windows |
| Identified Service | SMB |
| Port | TCP 445 |
| Status | Completed |

## Objectives

- Identify SMB services and network shares.
- Understand Windows file sharing.
- Investigate insecure share permissions.
- Analyze unauthorized file access risks.
- Understand defensive measures for shared resources.

## Tools Used

- Kali Linux
- OpenVPN
- Ping
- Nmap
- SMBClient

## Service Enumeration

Network connectivity was verified before performing service enumeration with Nmap.

The scan identified an accessible SMB service.

| Port | Protocol | Service |
|---|---|---|
| 445 | TCP | SMB |

Server Message Block (SMB) is a network protocol commonly used for sharing files, directories and printers in Windows environments.

SMBClient was used to inspect the available network shares.

## Vulnerability Analysis

The investigation identified a network share named WorkShares that allowed access without requiring a password.

The insecure share configuration permitted unauthorized access to stored files, allowing the laboratory objective to be completed.

SMB itself is not inherently insecure. The main issue identified in this lab was insufficient authentication and access control.

## Security Impact

In a real corporate environment, misconfigured SMB shares could result in:

- Unauthorized access to corporate documents.
- Exposure of sensitive or confidential information.
- Data leakage.
- Information gathering that could support lateral movement.

## Defensive Recommendations

- Disable unauthorized guest or anonymous access.
- Apply the principle of least privilege.
- Review both share and NTFS permissions.
- Restrict SMB access through firewalls and network segmentation.
- Disable obsolete SMB versions, such as SMBv1, when not required.
- Perform periodic access permission reviews.

## Detection and Monitoring

From a Blue Team perspective, the following activities should be monitored:

- Unexpected connections to TCP port 445.
- Anonymous or guest access to shared resources.
- Unusual file access activity.
- Windows Security Event ID 5140 — Network share access.
- Windows Security Event ID 5145 — Detailed network share access checks.

These events require the corresponding Windows audit policies to be enabled.

## Lessons Learned

This lab demonstrated how insufficient file share permissions can expose sensitive information within a network.

It reinforced the importance of authentication, access control, network segmentation, and security auditing in Windows corporate environments.
