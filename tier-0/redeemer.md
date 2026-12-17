# Redeemer — Hack The Box Write-Up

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
| Vulnerability | Unauthenticated Database Access |
| Status | Completed |

## Objectives

- Perform network reconnaissance and service enumeration.
- Identify exposed database services.
- Understand Redis data storage.
- Exploit insecure database authentication.
- Enumerate and retrieve stored information.
- Analyze security impact and defensive countermeasures.

## Tools Used

- Kali Linux
- OpenVPN
- Ping
- Nmap
- Redis CLI

## 1. Reconnaissance

Network connectivity was verified before investigating exposed services on the authorized Hack The Box target.

```bash
ping <TARGET_IP>
```

## 2. Service Enumeration

Nmap was used to perform a TCP port scan.

```bash
nmap -p- -T4 --min-rate 5000 <TARGET_IP>
```

The following parameters were used:

| Parameter | Description |
|---|---|
| -p- | Scan all TCP ports |
| -T4 | Use an aggressive timing template |
| --min-rate 5000 | Request a minimum packet transmission rate |

The scan identified an accessible Redis service.

| Port | State | Service |
|---|---|---|
| 6379/tcp | Open | Redis |

![Nmap service enumeration](../images/redeemer-nmap.png)

*Figure 1 — Identification of the exposed Redis service.*

A retransmission warning was observed during the scan. Therefore, the results confirm the detected Redis service but should not be interpreted as a guarantee that every port was reliably assessed.

Redis is an in-memory data store commonly used for caching, session management, and real-time application data.

## 3. Exploitation

After identifying the Redis service, a connection was established using Redis CLI.

```bash
redis-cli -h <TARGET_IP>
```

![Redis connection](../images/redeemer-connection.png)

*Figure 2 — Connection to the exposed Redis service.*

The server accepted subsequent database commands without requiring authentication.

## 4. Database Enumeration

The INFO command was used to inspect database information.

```redis
INFO keyspace
```

The response indicated that database 0 contained four keys.

| Parameter | Value |
|---|---|
| Database | db0 |
| Keys | 4 |
| Keys with expiration | 0 |

![Redis database information](../images/redeemer-database-info.png)

*Figure 3 — Identification of stored database keys.*

## 5. Key Enumeration

The available keys were enumerated.

```redis
KEYS *
```

Four keys were identified:

- numb
- temp
- flag
- stor

![Redis key enumeration](../images/redeemer-key-enumeration.png)

*Figure 4 — Enumeration of accessible Redis keys.*

This confirmed that stored information could be inspected without authentication.

## 6. Data Retrieval and Validation

The GET command was used to retrieve the value associated with the flag key.

```redis
GET flag
```

The requested value was successfully retrieved, completing the laboratory objective.

The flag value has been intentionally omitted from this documentation.

The screenshots were captured across different lab sessions, which explains the different target IP addresses.

## 7. Vulnerability Analysis

The primary vulnerability was an exposed Redis service that allowed unauthenticated database access.

The insecure configuration permitted remote clients to enumerate keys and retrieve stored information without providing credentials.

The security issue was related to insufficient authentication and network access restrictions.

## 8. Security Impact

In a real corporate environment, similar misconfigurations could result in:

- Unauthorized access to application data.
- Exposure of cached sensitive information.
- Potential exposure of session data.
- Unauthorized data modifications or deletion.
- Compromise of application integrity and availability.

The actual impact depends on the permissions and commands available to the connected client.

## 9. Defensive Recommendations

- Restrict Redis access to authorized hosts.
- Configure authentication and Access Control Lists (ACLs).
- Avoid exposing Redis directly to the public internet.
- Apply firewall rules and network segmentation.
- Use encrypted connections where appropriate.
- Restrict unnecessary administrative commands.
- Regularly review database security configurations.

## 10. Detection and Monitoring

From a Blue Team perspective, potential indicators include:

- Unexpected connections to TCP port 6379.
- Database access from unauthorized hosts.
- Unusual key enumeration activity.
- Unexpected data retrieval or modifications.
- Abnormal connection volumes and resource usage.

Potential data sources include:

- Redis server logs and available telemetry.
- Firewall logs.
- Network traffic monitoring.
- SIEM alerts.

These are proposed defensive monitoring measures rather than detection tests performed during this lab.

## 11. Lessons Learned

This laboratory demonstrated how insecure database configurations can expose sensitive information without requiring complex exploitation techniques.

The practical exercise reinforced knowledge of:

- Network reconnaissance and service enumeration.
- Nmap scanning parameters.
- Redis database fundamentals.
- Key-value data structures.
- Unauthenticated service exploitation.
- Database security and access control.
- Defensive monitoring and mitigation.
