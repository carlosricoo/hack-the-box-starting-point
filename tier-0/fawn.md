# Fawn — Hack The Box Write-Up

## Lab Overview

| Parameter | Information |
|---|---|
| Platform | Hack The Box |
| Category | Starting Point |
| Tier | 0 — Foundations |
| Difficulty | Very Easy |
| Operating System | Linux |
| Identified Service | FTP |
| Service Version | vsFTPd 3.0.3 |
| Port | TCP 21 |
| Vulnerability | Insecure Anonymous FTP Access |
| Status | Completed |

## Objectives

- Identify exposed network services.
- Understand the FTP protocol.
- Investigate anonymous authentication.
- Exploit insecure file access permissions.
- Analyze security risks and defensive countermeasures.

## Tools Used

- Kali Linux
- OpenVPN
- Ping
- Nmap
- FTP Client

## 1. Reconnaissance

The investigation began by verifying connectivity with the authorized Hack The Box target.

```bash
ping <TARGET_IP>
```

## 2. Service Enumeration

Nmap was used during the original lab to identify accessible network services.

```bash
nmap <TARGET_IP>
```

The enumeration revealed the following open port:

| Port | State | Service |
|---|---|---|
| 21/tcp | Open | FTP |

FTP (File Transfer Protocol) is used to transfer files between systems. Traditional FTP does not encrypt credentials or transferred data.

## 3. Exploitation

After identifying the FTP service, a connection was established using anonymous authentication.

```bash
ftp -a <TARGET_IP>
```

The server banner identified the FTP software as vsFTPd 3.0.3.

The server accepted the authentication attempt and returned the response code 230, indicating a successful login.

![Anonymous FTP authentication](../images/fawn-ftp-login.png)

*Figure 1 — Successful anonymous FTP authentication.*

## 4. File Enumeration

After establishing the FTP session, the available files were inspected.

```bash
ls
```

The directory listing revealed a file named flag.txt.

![FTP file enumeration](../images/fawn-file-enumeration.png)

*Figure 2 — Enumeration of accessible files on the FTP server.*

## 5. File Retrieval and Validation

The exposed file was downloaded to the local Kali Linux environment using the FTP client.

```bash
get flag.txt
```

The server returned response code 226, confirming successful completion of the file transfer.

![FTP file transfer](../images/fawn-file-transfer.png)

*Figure 3 — Successful retrieval of the exposed file.*

After downloading the file, its contents were inspected locally.

```bash
cat flag.txt
```

The laboratory objective was successfully completed.

The flag value has been intentionally omitted from this documentation.

## 6. Vulnerability Analysis

The FTP server permitted anonymous authentication and access to files that should have been protected.

Anonymous FTP access is not inherently a vulnerability when intentionally configured for public file distribution.

However, insufficient access restrictions allowed unauthorized retrieval of information in this laboratory.

The vulnerability was related to service configuration rather than an identified software-version exploit.

## 7. Security Impact

In a real corporate environment, this configuration could result in:

- Unauthorized access to sensitive information.
- Exposure of confidential corporate files.
- Data leakage.
- Unencrypted transmission of credentials and data.
- Loss of information confidentiality.

## 8. Defensive Recommendations

- Disable anonymous FTP access when unnecessary.
- Replace traditional FTP with SFTP or FTPS.
- Apply appropriate file and directory permissions.
- Restrict access through firewall rules and network segmentation.
- Apply the principle of least privilege.
- Regularly review accessible files and server configurations.

## 9. Detection and Monitoring

From a Blue Team perspective, potential indicators include:

- Anonymous FTP authentication events.
- Unexpected connections to TCP port 21.
- Unusual file download activity.
- Access to sensitive directories.
- Unauthorized file transfers.

Potential data sources include:

- FTP server logs.
- Firewall logs.
- Network traffic monitoring.
- SIEM alerts.

These are proposed defensive monitoring measures rather than detection tests performed during this lab.

## 10. Lessons Learned

This laboratory demonstrated how insecure file transfer configurations can expose information without requiring sophisticated exploitation techniques.

The practical exercise reinforced knowledge of:

- Network service enumeration.
- FTP authentication.
- File enumeration and retrieval.
- FTP response codes.
- Access control.
- Secure file transfer protocols.
- Vulnerability analysis and mitigation.
