
# Redeemer — Hack The Box

## Lab Overview

| Parameter | Information |
|---|---|
| Platform | Hack The Box |
| Category | Starting Point |
| Tier | 0 — Foundations |
| Difficulty | Very Easy |
| Operating System | Linux |
| Identified Service | Redis |
| Port | TCP 6379 |
| Status | Completed |

## Objectives

- Identify exposed database services.
- Understand the Redis data storage model.
- Investigate unauthenticated database access.
- Analyze information exposure risks.
- Identify appropriate database security controls.

## Tools Used

- Kali Linux
- OpenVPN
- Ping
- Nmap
- Redis CLI

## Service Enumeration

Network connectivity was verified before performing TCP port enumeration using Nmap.

The investigation identified an accessible Redis service.

| Port | Protocol | Service |
|---|---|---|
| 6379 | TCP | Redis |

Redis is an in-memory data store commonly used for caching, session management, and real-time application data.

Unlike traditional relational databases, Redis commonly stores information using key-value structures.

## Vulnerability Analysis

Redis CLI was used to investigate the exposed database service.

The server allowed unauthenticated access to stored information. Database inspection revealed accessible keys and their associated values.

The laboratory objective was successfully completed by retrieving the required information.

The primary security issue was the exposure of a database service without adequate authentication and access restrictions.

## Security Impact

In a real corporate environment, an insecure Redis configuration could result in:

- Unauthorized access to application data.
- Exposure of cached sensitive information.
- Unauthorized modification or deletion of data.
- Compromise of application availability and integrity.

## Defensive Recommendations

- Restrict Redis access to trusted networks.
- Configure authentication and Access Control Lists (ACLs).
- Avoid exposing Redis directly to the public internet.
- Apply firewall rules and network segmentation.
- Use encrypted connections where appropriate.
- Regularly review database security configurations.

## Detection and Monitoring

From a Blue Team perspective, the following activities should be monitored:

- Unexpected connections to TCP port 6379.
- Database access from unauthorized hosts.
- Unusual command execution patterns.
- Unexpected modifications to stored data.
- Abnormal connection volumes and resource usage.

## Lessons Learned

This lab demonstrated that database security depends not only on application-level controls but also on proper service configuration and network access restrictions.

It introduced Redis key-value storage and reinforced the importance of authentication, network segmentation, and database security monitoring.
