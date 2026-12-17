
# Meow — Hack The Box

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
| Status | Completed |

## Objectives

- Verify network connectivity.
- Identify exposed network services.
- Understand the Telnet protocol.
- Identify insecure authentication configurations.
- Analyze security risks and defensive measures.

## Tools Used

- Kali Linux
- OpenVPN
- Ping
- Nmap
- Telnet

## Service Enumeration

The investigation began by verifying connectivity with the target machine using ICMP.

Nmap was then used to identify accessible network services.

The scan revealed the following open port:

| Port | Protocol | Service |
|---|---|---|
| 23 | TCP | Telnet |

Telnet is a remote access protocol that does not provide encrypted communication.

## Vulnerability Analysis

The Telnet service allowed access to the root account without requiring a password.

This insecure authentication configuration provided administrative access to the Linux system, allowing files to be accessed without proper authentication.

The laboratory objective was successfully completed.

## Security Impact

In a real corporate environment, this configuration could result in:

- Unauthorized administrative access.
- Exposure of sensitive information.
- System configuration changes.
- Compromise of system integrity and confidentiality.

## Defensive Recommendations

- Replace Telnet with SSH.
- Disable direct remote root login where possible.
- Enforce strong authentication.
- Restrict remote administrative access using firewall rules.
- Apply the principle of least privilege.

## Detection and Monitoring

From a Blue Team perspective, the following activities should be monitored:

- Unexpected connections to TCP port 23.
- Unauthorized remote administrative sessions.
- Suspicious authentication events.
- Unexpected privileged account activity.

## Lessons Learned

This lab demonstrated how insecure network services and weak authentication configurations can introduce significant security risks.

It also reinforced the importance of service enumeration, secure remote administration, and proper access control.

## References

- [Hack The Box Starting Point](https://app.hackthebox.com/starting-point)

[Return to main repository](../README.md)
