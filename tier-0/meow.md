# Meow — Hack The Box Write-Up

## Lab Overview

| Parameter | Information |
|---|---|
| Platform | Hack The Box |
| Category | Starting Point |
| Tier | 0 — Foundations |
| Difficulty | Very Easy |
| Operating System | Linux |
| Identified Service | Telnet |
| Port | TCP 23 |
| Vulnerability | Missing Password Authentication |
| Status | Completed |

## Objectives

- Verify network connectivity.
- Identify exposed network services.
- Understand the Telnet protocol.
- Exploit an insecure authentication configuration.
- Validate privileged access.
- Analyze security risks and defensive measures.

## Tools Used

- Kali Linux
- OpenVPN
- Ping
- Nmap
- Telnet

## 1. Reconnaissance

The investigation began by verifying network connectivity with the target machine using ICMP.

```bash
ping <TARGET_IP>
```

The target responded successfully, with four packets received and 0% packet loss, confirming connectivity within the authorized lab environment.

![Connectivity verification](../images/meow-ping.png)

*Figure 1 — Network connectivity verification using ICMP.*

## 2. Service Enumeration

Nmap was used to identify open TCP ports and accessible network services.

```bash
nmap <TARGET_IP>
```

The scan performed during the original lab revealed the following open port:

| Port | State | Service |
|---|---|---|
| 23/tcp | Open | Telnet |

Telnet is a remote administration protocol that transmits information without encryption, including authentication credentials.

## 3. Exploitation

After identifying the exposed Telnet service, a remote connection was established with the target machine.

```bash
telnet <TARGET_IP> 23
```

![Telnet connection](../images/meow-telnet.png)

*Figure 2 — Successful connection to the exposed Telnet service.*

During authentication, the root username was accepted without requiring a password.

This insecure configuration allowed administrative access to the Linux system within the authorized training environment.

## 4. Access Validation

After establishing the remote session, the Linux command line was used to inspect available files.

```bash
ls
```

The root shell prompt indicated privileged access, and the flag.txt file was identified.

![Root access validation](../images/meow-root-access.png)

*Figure 3 — Successful administrative shell access and file enumeration.*

The laboratory objective was completed by reading the flag file.

```bash
cat flag.txt
```

The flag value has been intentionally omitted from this documentation.

## 5. Vulnerability Analysis

The primary vulnerability identified was missing password authentication for the root account.

This insecure authentication configuration allowed privileged access without adequate identity verification.

The use of Telnet also introduced an additional security risk because communication was not encrypted.

## 6. Security Impact

In a real corporate environment, this configuration could result in:

- Unauthorized administrative access.
- Exposure of sensitive information.
- Unauthorized system configuration changes.
- Compromise of data integrity.
- Disruption of system availability.

## 7. Defensive Recommendations

- Replace Telnet with SSH.
- Disable direct remote root login where possible.
- Enforce strong authentication.
- Restrict remote administrative access using firewall rules.
- Apply the principle of least privilege.
- Monitor privileged account activity.
- Regularly review exposed network services.

## 8. Detection and Monitoring

From a Blue Team perspective, the following activities should be investigated:

- Unexpected connections to TCP port 23.
- Unauthorized remote administrative sessions.
- Suspicious authentication events.
- Unexpected privileged account activity.

Potential data sources include:

- Linux authentication logs.
- Firewall logs.
- Network traffic monitoring.
- SIEM alerts.

These are proposed defensive monitoring measures rather than detection tests performed during this lab.

## 9. Lessons Learned

This lab demonstrated how insecure network services and weak authentication configurations can lead to system compromise.

The practical exercise reinforced knowledge of:

- Network reconnaissance.
- Service enumeration.
- Linux command-line operations.
- Remote administration protocols.
- Vulnerability exploitation.
- Authentication security.
- Defensive security and system hardening.
