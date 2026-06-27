# Log Data
**Professor Messer – CompTIA Security+ SY0-701 – Objective 4.9**

## Overview
Logs are the foundation of security visibility — they provide the record of what happened on systems, networks, and applications. This video covers log generation, aggregation, analysis, correlation, and how security teams leverage log data for threat detection, incident investigation, and compliance reporting.

## Key Topics Covered

### The Role of Logs in Security
- Logs capture events: Who did what, when, from where, and with what result.
- **Security uses:**
  - **Detection:** Identify malicious activity as it happens.
  - **Investigation:** Reconstruct what happened during an incident.
  - **Compliance:** Prove that security controls are operating as required.
  - **Audit:** Demonstrate accountability for actions taken on systems.
- Without logs, there is no visibility — attackers can operate undetected for extended periods.

### Types of Logs

#### OS and System Logs

**Windows Event Logs:**
- **Security log:** Authentication events, object access, privilege use, policy changes.
  - Event ID 4624: Successful logon.
  - Event ID 4625: Failed logon.
  - Event ID 4648: Logon with explicit credentials.
  - Event ID 4672: Special privileges assigned (admin logon).
  - Event ID 4720: User account created.
  - Event ID 4732: Member added to a security-enabled group.
  - Event ID 4740: Account lockout.
- **System log:** OS events — services starting/stopping, driver loading, hardware events.
- **Application log:** Application-generated events and errors.
- **PowerShell logs:** Script block logging (captures executed commands); module logging.

**Linux/Unix Logs (commonly in /var/log/):**
- **/var/log/auth.log or /var/log/secure:** Authentication events (SSH logins, sudo use, PAM events).
- **/var/log/syslog or /var/log/messages:** General system events.
- **/var/log/kern.log:** Kernel messages.
- **auditd logs (/var/log/audit/audit.log):** Kernel-level audit records — file access, system calls, user actions.
- **cron logs:** Scheduled task execution.

#### Network Logs

**Firewall Logs:**
- Record every connection: Source IP, destination IP, port, protocol, action (allow/deny).
- Critical for: Detecting port scans, unauthorized access attempts, suspicious outbound connections.
- Firewall deny logs: Show what was blocked; firewall allow logs: Show what got through.

**Router/Switch Logs:**
- Interface status changes, routing updates, authentication events.
- **NetFlow:** Traffic metadata — flow records summarizing connections.

**DNS Logs:**
- Every query and response.
- **Value:** Detect DGA domains (malware), DNS tunneling, connections to malicious domains.
- Enable retroactive searches for known-bad domains using threat intelligence.

**DHCP Logs:**
- IP address assignments — maps IP address to MAC address at a specific time.
- Essential for incident investigation: "Which device used IP 192.168.1.50 at 2:00 PM?"

**VPN Logs:**
- Who connected, from what source IP, when, for how long.
- Detect: Unusual login times, connections from unexpected countries, impossible travel.

**Proxy/Web Filter Logs:**
- All HTTP/HTTPS requests — URL, user, response code, bytes transferred.
- Detect: Malware C2 communication, policy violations, data exfiltration via HTTP.

#### Application Logs

**Web Server Logs (Apache/IIS/Nginx):**
- HTTP access log: Every request — IP, URL, HTTP method, status code, response size, user agent.
- HTTP error log: Errors, crashes.
- **Security indicators:** High rate of 404 (scanning), SQL in URLs (injection attempts), large POST requests.

**Database Logs:**
- Query logs, connection logs, error logs.
- Detect: Unusual query patterns, bulk data extraction, SQL errors from injection.

**Application-Specific Logs:**
- Authentication, authorization events, errors, user activity.
- Critical for SaaS applications with sensitive data.

#### Cloud Logs
- **AWS CloudTrail:** API call logs — who called which API, from which IP, with what parameters. The most important cloud audit log.
- **AWS VPC Flow Logs:** Network traffic metadata for EC2 instances and VPCs.
- **AWS S3 Access Logs:** Who accessed which S3 objects.
- **Azure Activity Log / Audit Log:** Management plane and Azure AD activities.
- **GCP Cloud Audit Logs:** Admin activity and data access in GCP.
- **Microsoft 365 Unified Audit Log:** All user and admin activities across M365 services.

#### Security Tool Logs
- IDS/IPS alerts.
- EDR detection events.
- Vulnerability scanner results.
- Email security gateway logs.
- DLP alert logs.

### Log Collection and Aggregation

#### Syslog
- Standard protocol for transmitting logs from devices to a central collector.
- **Port:** UDP 514 (traditional); TCP 6514 with TLS (secure syslog).
- Used by: Linux systems, network devices (routers, switches, firewalls), printers.
- Syslog message contains: Facility, severity level, timestamp, hostname, message.
- **Severity levels:** Emergency (0) → Alert (1) → Critical (2) → Error (3) → Warning (4) → Notice (5) → Informational (6) → Debug (7).

#### SIEM (Security Information and Event Management)
- Central platform for collecting, storing, correlating, and analyzing logs.
- **Key functions:**
  - **Aggregation:** Collect logs from hundreds or thousands of sources.
  - **Normalization:** Convert logs from different formats into a common schema.
  - **Correlation:** Apply rules to identify patterns across events from multiple sources.
  - **Alerting:** Notify analysts when suspicious patterns are detected.
  - **Long-term storage:** Retain logs for forensics and compliance.
  - **Search:** Enable investigators to query historical log data.
- **Examples:** Splunk, Microsoft Sentinel, IBM QRadar, Elastic SIEM.

#### Log Normalization
- Converting logs from diverse formats into a consistent, queryable format.
- **Why:** A Windows Security event looks very different from a Linux auth log — normalization makes them comparable.
- SIEM platforms use parsers and connectors to normalize incoming logs.

### Log Analysis and Correlation

#### Correlation Rules
- Rules that detect patterns across multiple log events.
- **Example:** "Alert if: 10+ failed logins from the same IP within 5 minutes" → brute force detection.
- **Example:** "Alert if: login from an IP that is not in the usual geographic region" → impossible travel.
- **Example:** "Alert if: Process creation event matches known malware command line" → malware detection.
- Well-tuned rules = high-quality alerts. Poorly tuned rules = alert fatigue.

#### Baseline and Anomaly Detection
- Establish normal behavior patterns (baselines).
- Alert when activity deviates significantly from baseline.
- **UEBA (User and Entity Behavior Analytics):** ML-driven anomaly detection on user and entity behavior.

#### Log Retention
- Logs are only useful if they are retained long enough.
- **PCI-DSS:** 1 year (3 months immediately available).
- **HIPAA:** 6 years.
- General best practice: 90 days hot (searchable online); 1 year warm/cold (archived).
- Immutable log storage: Write-once storage that cannot be modified — critical for tamper-evident logging.

### Log Security
- Logs themselves are targets — attackers delete logs to cover their tracks.
- **Protect logs by:**
  - Forward logs immediately to a remote system (so even if local logs are deleted, the copy exists).
  - Restrict write access to log files and SIEM.
  - Use immutable/append-only log storage.
  - Hash log files to detect modification.
  - Monitor for log clearing events (Windows Event ID 1102: Audit log cleared).

## Why This Topic Matters
Log data is heavily tested across multiple Security+ domains. Key exam concepts: Windows Event IDs for common security events (4624 success logon, 4625 failed, 4740 lockout), Syslog as the network log transport protocol, SIEM functions (aggregation, normalization, correlation, alerting), NetFlow for network traffic metadata, DNS logs for detecting malicious domain activity, DHCP logs for mapping IP to device, cloud audit logs (CloudTrail), log retention requirements, and protecting logs from tampering. Scenario questions often involve identifying which log source contains specific evidence.
