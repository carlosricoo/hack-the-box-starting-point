
# Sequel — Hack The Box

## Lab Overview

| Parameter | Information |
|---|---|
| Platform | Hack The Box |
| Category | Starting Point |
| Tier | 1 — Foundations of Exploitation |
| Difficulty | Very Easy |
| Operating System | Linux (Debian 10) |
| Identified Service | MySQL / MariaDB |
| Service Version | MariaDB 10.3.27 |
| Port | TCP 3306 |
| Vulnerability | Insecure Database Authentication |
| Attack Technique | Passwordless Administrative Access |
| Status | Completed |

## Objectives

- Identify exposed relational database services.
- Perform service enumeration using Nmap and NSE scripts.
- Understand MySQL client connections.
- Investigate insecure database authentication.
- Enumerate databases, tables, and columns.
- Retrieve information using SQL queries.
- Analyze database security risks and defensive controls.

## Tools Used

- Kali Linux
- OpenVPN
- Ping
- Nmap
- Nmap Scripting Engine (NSE)
- MySQL Client
- SQL

## Attack Methodology

### 1. Network and Service Enumeration

The initial investigation focused on identifying accessible network services on the target machine.

Nmap was used to investigate TCP port 3306, which is commonly associated with MySQL database services.

```bash
nmap -sV --version-light -p 3306 <TARGET_IP>
```

![Nmap service enumeration](../images/sequel-nmap.png)

The scan identified the following open port:

| Port | Protocol | Service |
|---|---|---|
| 3306 | TCP | MySQL |

The presence of an accessible database service provided an opportunity to investigate its configuration and authentication mechanisms.

### 2. Advanced Service Enumeration

Additional service information was collected using the Nmap Scripting Engine (NSE).

The `mysql-info` script was used to retrieve details about the database service.

```bash
nmap -p 3306 --script mysql-info <TARGET_IP>
```

![MySQL service information](../images/sequel-service-detection.png)

The enumeration revealed:

| Parameter | Information |
|---|---|
| Database Engine | MariaDB |
| Version | 10.3.27 |
| Distribution | Debian 10 |
| Protocol Version | 10 |
| Authentication Plugin | mysql_native_password |

This information helped identify the database technology and its authentication configuration.

### 3. Database Authentication Testing

The MySQL Client was used to test the authentication mechanism of the exposed database service.

Within the authorized laboratory, a remote connection was established using the database root account without supplying a password.

![Database connection](../images/sequel-connection.png)

The connection was successful, providing access to the MariaDB interactive console.

The root account is typically associated with administrative database privileges.

The connection also used the `--skip-ssl` option, meaning that TLS encryption was disabled for this particular session.

This does not establish that the database server lacks TLS support.

### 4. Database Enumeration

After establishing the database connection, the available databases were enumerated using SQL.

```sql
SHOW DATABASES;
```

![Database enumeration](../images/sequel-databases.png)

The following databases were identified:

| Database | Description |
|---|---|
| htb | Laboratory-specific database |
| information_schema | Database metadata |
| mysql | System accounts and privilege information |
| performance_schema | Database performance monitoring |

The `htb` database was selected for further investigation.

```sql
USE htb;
```

### 5. Table Enumeration

The selected database was inspected to identify its available tables.

```sql
SHOW TABLES;
```

![Table enumeration](../images/sequel-tables.png)

Two tables were identified:

- `config`
- `users`

These tables indicated that the database contained application configuration information and user records.

### 6. Database Schema Analysis

The structure of the configuration table was inspected to identify its columns and data types.

```sql
SHOW COLUMNS FROM config;
```

![Database column enumeration](../images/sequel-columns.png)

The following columns were identified:

| Column | Data Type | Description |
|---|---|---|
| id | bigint(20) unsigned | Primary key and record identifier |
| name | text | Configuration parameter name |
| value | text | Configuration parameter value |

This step demonstrated how database metadata can provide additional information about the structure and organization of stored records.

### 7. Data Access and Exploitation

SQL queries were executed within the laboratory to inspect the contents of the available tables.

The user records and application configuration information were successfully retrieved.

![Database query results](../images/sequel-query.png)

The retrieved information included:

- User identifiers.
- Usernames.
- Email addresses.
- Application configuration parameters.
- Authentication-related settings.
- The laboratory flag.

The laboratory objective was successfully completed.

The exploitation did not require SQL Injection, password cracking, or a software vulnerability. Instead, it relied on an insecure database authentication configuration that permitted remote access without a password.

## Vulnerability Analysis

| Parameter | Information |
|---|---|
| Vulnerability | Insecure Database Authentication |
| Related Weakness | CWE-306 — Missing Authentication for Critical Function |
| Affected Component | MariaDB authentication mechanism |
| Attack Vector | Remote database connection |
| Required Credentials | No password required |
| Security Impact | Unauthorized access to database information |

The primary security issue was that the database accepted a remote connection using the root account without requiring a password.

The accessibility of the database service from the laboratory network increased the potential exposure of stored information.

This configuration allowed database structures and records to be accessed without appropriate authentication.

The lack of TLS encryption in the demonstrated session represents an additional security concern, although the server's overall TLS configuration was not evaluated.

## Security Impact

In a real corporate environment, this configuration could result in:

- Unauthorized access to confidential database records.
- Exposure of personal and corporate information.
- Disclosure of application configuration settings.
- Compromise of database confidentiality.
- Unauthorized modification or deletion of records.
- Loss of data integrity.
- Disruption of business applications.

Depending on the privileges assigned to the database account, an attacker could potentially perform additional administrative operations.

No destructive database operations were performed during this laboratory.

## Defensive Recommendations

- Enforce strong authentication for all database accounts.
- Disable passwordless remote administrative access.
- Restrict remote access to the root account.
- Remove unnecessary and anonymous database accounts.
- Apply the principle of least privilege.
- Restrict TCP port 3306 to authorized hosts.
- Use network segmentation and firewall access control rules.
- Avoid exposing database services directly to untrusted networks.
- Enforce encrypted database connections using TLS.
- Enable database auditing and security monitoring.
- Maintain database software through regular security updates.

## Detection and Monitoring

From a Blue Team perspective, the following activities should be monitored:

- Unexpected connections to TCP port 3306.
- Database enumeration activity.
- Administrative account access from unusual hosts.
- Successful root logins from unauthorized network locations.
- Connections established without encryption.
- Unusual database query patterns.
- Unexpected access to sensitive records.
- Abnormal data extraction or modification activity.

### Relevant Data Sources

| Data Source | Monitoring Objective |
|---|---|
| Firewall Logs | Identify unauthorized database connections |
| Database Authentication Logs | Monitor successful and failed login attempts |
| Database Audit Logs | Track administrative activity and SQL operations |
| Network IDS/IPS | Identify suspicious database traffic |
| SIEM | Correlate network and database security events |

These monitoring strategies represent proposed defensive measures. They were not implemented or tested during this laboratory.

## Lessons Learned

This laboratory strengthened my understanding of:

- Network and service enumeration.
- Nmap Scripting Engine (NSE).
- MySQL and MariaDB services.
- Database authentication mechanisms.
- Database enumeration using SQL.
- Database schema analysis.
- Unauthorized data access.
- Database hardening.
- Network access restrictions.
- Security monitoring and auditing.

The exercise demonstrated that insecure database configurations can expose sensitive information without requiring complex exploitation techniques.

It reinforced the importance of combining strong authentication, network segmentation, least privilege, encryption, and continuous security monitoring to protect database environments.

## Ethical Considerations

All activities were conducted within an authorized and controlled Hack The Box laboratory for educational purposes.
