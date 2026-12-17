# Dancing — Hack The Box Write-Up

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
| Vulnerability | Insecure File Share Access |
| Status | Completed |

## Objectives

- Perform network reconnaissance and service enumeration.
- Identify exposed SMB services.
- Enumerate Windows network shares.
- Investigate insecure authentication and access permissions.
- Analyze security impact and defensive countermeasures.

## Tools Used

- Kali Linux
- OpenVPN
- Ping
- Nmap
- SMBClient

## 1. Reconnaissance

Network connectivity was verified using ICMP before performing service enumeration.

```bash
ping <TARGET_IP>
```

## 2. Service Enumeration

Nmap was used to identify open TCP ports.

```bash
nmap <TARGET_IP>
```

The scan revealed four accessible ports:

| Port | State | Service |
|---|---|---|
| 135/tcp | Open | MSRPC |
| 139/tcp | Open | NetBIOS |
| 445/tcp | Open | SMB |
| 5985/tcp | Open | WSMAN |

![Nmap service enumeration](../images/dancing-nmap.png)

*Figure 1 — Identification of exposed Windows network services.*

TCP port 445 was selected for further investigation because it is commonly associated with Server Message Block (SMB).

SMB is a network protocol used to share files, directories, printers, and other resources.

## 3. SMB Share Enumeration

SMBClient was used to enumerate the available network shares.

```bash
smbclient -L <TARGET_IP>
```

The `-L` parameter requests a list of available shares.

The following resources were identified:

| Share | Type | Description |
|---|---|---|
| ADMIN$ | Disk | Remote administration |
| C$ | Disk | Default administrative share |
| IPC$ | IPC | Inter-process communication |
| WorkShares | Disk | File sharing resource |

![SMB share enumeration](../images/dancing-share-enumeration.png)

*Figure 2 — Enumeration of available SMB shares.*

An SMB1 workgroup discovery error appeared after the share listing, but it did not prevent the available shares from being identified.

## 4. Exploitation

The WorkShares resource was selected for further investigation.

A connection was established without supplying a password:

```bash
smbclient //<TARGET_IP>/WorkShares -N
```

The `-N` parameter prevents SMBClient from prompting for a password.

The connection succeeded, allowing the available directories to be listed.

```bash
ls
```

Two user directories were identified:

- Amy.J
- James.P

![SMB share access](../images/dancing-share-access.png)

*Figure 3 — Access to the WorkShares resource without supplying a password.*

## 5. Directory Enumeration and File Retrieval

The available user directories were investigated individually.

```bash
cd Amy.J
ls
```

The directory contained a file named worknotes.txt.

The investigation continued in the second directory.

```bash
cd ..
cd James.P
ls
```

The flag.txt file was identified inside the James.P directory.

The file was downloaded to the local environment using the SMBClient file transfer command.

```bash
get flag.txt
```

![SMB file retrieval](../images/dancing-file-transfer.png)

*Figure 4 — Directory enumeration and successful file retrieval.*

The laboratory objective was successfully completed.

The flag value has been intentionally omitted from this documentation.

## 6. Vulnerability Analysis

The primary vulnerability was insufficient authentication and access control on the WorkShares network share.

The insecure configuration allowed access to user directories and files without requiring a password.

SMB itself is not inherently insecure. The security issue was related to the configuration of authentication and resource permissions.

## 7. Security Impact

In a real corporate environment, similar misconfigurations could result in:

- Unauthorized access to corporate documents.
- Exposure of sensitive user information.
- Data leakage.
- Network reconnaissance through exposed files.
- Exposure of information that could support lateral movement.

## 8. Defensive Recommendations

- Disable unnecessary anonymous and guest access.
- Review SMB share and NTFS permissions.
- Apply the principle of least privilege.
- Restrict SMB access using firewall rules and network segmentation.
- Disable obsolete SMB versions when not required.
- Conduct periodic access permission reviews.

## 9. Detection and Monitoring

From a Blue Team perspective, potential indicators include:

- Unexpected connections to TCP port 445.
- Anonymous or guest SMB sessions.
- Unusual enumeration of network shares.
- Unexpected file access and download activity.

Relevant Windows Security Events:

| Event ID | Description |
|---|---|
| 5140 | Network share access |
| 5145 | Detailed network share access check |

These events require the corresponding Windows audit policies to be enabled.

Potential data sources include Windows Security logs, firewall logs, network traffic monitoring, and SIEM alerts.

These are proposed defensive monitoring measures rather than detection tests performed during this lab.

## 10. Lessons Learned

This laboratory demonstrated how insecure Windows file sharing configurations can expose sensitive information without requiring complex exploitation techniques.

The practical exercise reinforced knowledge of:

- Network service enumeration.
- SMB protocol fundamentals.
- Network share enumeration.
- Resource authentication.
- Directory navigation and file retrieval.
- Windows access control.
- Security monitoring and mitigation.
