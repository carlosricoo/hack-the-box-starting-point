
# Sequel — Hack The Box

## Lab Overview

| Parameter | Information |
|---|---|
| Platform | Hack The Box |
| Category | Starting Point |
| Tier | 1 — Foundations of Exploitation |
| Difficulty | Very Easy |
| Operating System | Linux |
| Identified Service | MySQL / MariaDB |
| Port | TCP 3306 |
| Status | Completed |

## Objectives

- Identify exposed relational database services.
- Understand MySQL client connections.
- Investigate insecure database authentication.
- Explore database structures using SQL.
- Identify database security risks and defensive controls.

## Tools Used

- Kali Linux
- OpenVPN
- Ping
- Nmap
- MySQL Client

## Service Enumeration

Network connectivity was verified before performing port and service enumeration with Nmap.

The investigation identified an accessible relational database service.

| Port | Protocol | Service |
|---|---|---|
| 3306 | TCP | MySQL |

MySQL and MariaDB are relational database management systems that use SQL to manage and retrieve structured information.

## Vulnerability Analysis

The database service allowed administrative access without requiring a password.

The MySQL Client was used to inspect the available database structures and retrieve information through SQL queries.

The laboratory objective was successfully completed.

The primary security issue was inadequate database authentication combined with insufficient network access restrictions.

## Security Impact

In a real corporate environment, an insecure database configuration could result in:

- Unauthorized access to confidential records.
- Exposure of personal and corporate information.
- Unauthorized modification or deletion of records.
- Loss of data integrity.
- Disruption of business applications.

## Defensive Recommendations

- Enforce strong database authentication.
- Remove unnecessary administrative and anonymous accounts.
- Apply least privilege to database users.
- Restrict database access to authorized hosts.
- Avoid exposing database services directly to external networks.
- Enable database auditing and security monitoring.
- Use encrypted database connections where appropriate.

## Detection and Monitoring

From a Blue Team perspective, the following activities should be monitored:

- Unexpected connections to TCP port 3306.
- Administrative access from unusual hosts.
- Abnormal database authentication activity.
- Unusual SQL query patterns.
- Unexpected data extraction or modifications.

Relevant data sources include database audit logs, firewall logs, and network monitoring systems.

## Lessons Learned

This lab demonstrated that insecure database configurations can expose sensitive information without requiring complex exploitation techniques.

It reinforced the importance of authentication, database permissions, SQL knowledge, and network access restrictions.
