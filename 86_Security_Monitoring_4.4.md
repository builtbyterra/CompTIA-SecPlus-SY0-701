# Security Monitoring
**Professor Messer – CompTIA Security+ SY0-701 – Objective 4.4**

## Overview
Security monitoring is the continuous process of collecting, analyzing, and acting on security-relevant data from across the IT environment. Effective monitoring enables detection of threats, compliance verification, and incident investigation. This video covers monitoring strategies, data sources, tools, and how to build an effective monitoring program.

## Key Topics Covered

### Why Security Monitoring Matters
- Attackers who breach a network often go undetected for weeks or months.
- The **dwell time** (time between breach and detection) averages over 200 days in many industry reports.
- Security monitoring reduces dwell time by detecting malicious activity as it happens.
- Compliance requirements (PCI-DSS, HIPAA, SOX) often mandate logging and monitoring.
- Monitoring provides the evidence trail needed for incident investigation and forensics.

### What to Monitor

#### Network Traffic
- Inbound and outbound connections.
- Unusual volume spikes (potential DDoS or data exfiltration).
- Connections to known malicious IPs/domains (threat intel feeds).
- Lateral movement between internal systems.
- Unusual ports or protocols being used.

#### Endpoint Activity
- Process execution: Unusual processes, processes spawned from unusual parents.
- File system changes: New executables, modifications to system files.
- Registry changes (Windows): Persistence mechanisms often modify registry.
- Login events: Successful and failed authentication.
- Privilege use: Use of admin-level rights.

#### Authentication Events
- Failed login attempts (brute force indicator).
- Successful logins at unusual times or from unusual locations.
- Impossible travel: Login from New York, then Tokyo 30 minutes later.
- Account lockouts.
- New account creation or privilege escalation.

#### Application and Web Server Logs
- HTTP error codes (high rate of 404s may indicate scanning; 403s may indicate probing).
- SQL error messages in web logs (SQL injection attempts).
- Unusual URL patterns or query strings.
- Large response sizes (potential data exfiltration via web).

#### Cloud Environment Monitoring
- API calls: Who is calling which APIs and with what parameters?
- Management console logins: Especially from unfamiliar IPs or new regions.
- Resource creation/deletion: Especially large compute instances (cryptomining indicator).
- Permission changes: New IAM policies or role assignments.
- Storage access: Who is accessing sensitive S3 buckets?

### Security Monitoring Tools

#### SIEM (Security Information and Event Management)
- Centralized platform for collecting, correlating, and analyzing security events.
- **Key functions:**
  - Log aggregation from multiple sources.
  - Event correlation — linking related events across systems.
  - Alerting based on correlation rules.
  - Long-term log storage for forensics and compliance.
  - Dashboards and reporting.
- **Examples:** Splunk, Microsoft Sentinel, IBM QRadar, Elastic SIEM, ArcSight.
- **SIEM components:**
  - **Log collectors / forwarders:** Agents or syslog receivers that send data to the SIEM.
  - **Correlation engine:** Applies rules to detect patterns across events.
  - **Alert manager:** Routes alerts to analysts.
  - **Case management integration:** Feeds confirmed incidents to ticketing systems.

#### SOAR (Security Orchestration, Automation, and Response)
- Extends SIEM by automating response actions.
- **Playbooks:** Automated workflows that respond to specific alert types.
  - Example: When a phishing email alert fires → automatically quarantine the email, block the sender domain, and create an incident ticket.
- Reduces analyst workload; speeds up response time.
- **Examples:** Splunk SOAR (Phantom), Palo Alto XSOAR, IBM Resilient.

#### EDR (Endpoint Detection and Response)
- Agent-based monitoring on endpoints.
- Captures: Process events, file changes, network connections, registry changes.
- Enables: Detection of malicious activity, threat hunting, forensic investigation.
- **Examples:** CrowdStrike Falcon, Microsoft Defender for Endpoint, SentinelOne, Carbon Black.

#### NDR (Network Detection and Response)
- Monitors network traffic for anomalies and threats.
- Uses behavioral analytics and machine learning.
- Detects: Lateral movement, C2 beaconing, data exfiltration.
- **Examples:** Darktrace, ExtraHop, Vectra AI.

#### XDR (Extended Detection and Response)
- Integrates telemetry from endpoints, network, cloud, email, and identity.
- Unified detection and response across all attack surfaces.
- Reduces siloed visibility — correlates across multiple data sources automatically.

### Log Management

#### Log Sources
- **Syslog:** Standard protocol for forwarding logs from network devices, Linux/Unix systems.
- **Windows Event Logs:** Security, System, Application, PowerShell logs.
- **Firewall logs:** Connection allow/deny records.
- **DHCP logs:** IP assignment records — useful for mapping IP to device.
- **DNS logs:** Query records — detect DNS tunneling, DGA domains.
- **Web server logs:** Access and error logs.
- **VPN logs:** Who connected, from where, for how long.
- **Cloud logs:** AWS CloudTrail, Azure Activity Log, GCP Audit Log.

#### Log Retention
- Retain logs long enough for forensics and compliance.
- PCI-DSS: 12 months minimum.
- HIPAA: 6 years.
- General best practice: 90 days hot (searchable), 1+ years cold storage.
- Immutable log storage — logs should not be modifiable after write (prevents tampering).

#### Log Integrity
- Logs are evidence — they must be trustworthy.
- Centralize logs so attackers can't delete local copies after a breach.
- Cryptographic integrity: Hash log files; alerts if logs are modified.
- Forward logs immediately — don't wait; a breach could delete local logs before transfer.

### Continuous Monitoring vs. Periodic Monitoring
- **Continuous:** Real-time collection and alerting; catches threats as they happen.
- **Periodic:** Scheduled review of logs and reports; may miss fast-moving attacks.
- Best practice: Continuous monitoring for critical systems; at minimum periodic for others.
- **NIST SP 800-137:** Guidelines for continuous monitoring programs (ISCM).

### Alerts and Tuning

#### Alert Fatigue
- Too many low-quality alerts → analysts stop paying attention → real threats missed.
- **Solution:** Tune SIEM rules to reduce false positives; prioritize high-fidelity alerts.
- Focus monitoring on high-risk systems and behaviors.

#### Baselines
- Establish normal behavior for users, systems, and networks.
- Anomaly-based detection compares current activity to the baseline.
- **UEBA (User and Entity Behavior Analytics):** ML-based detection of anomalous user behavior.

## Why This Topic Matters
Security monitoring is central to the Security+ exam's security operations domain. Key exam concepts: SIEM (log aggregation + correlation + alerting), SOAR (automated response playbooks), EDR (endpoint monitoring), the difference between SIEM and SOAR, log sources and retention requirements, alert fatigue and tuning, and the importance of centralized log storage for forensics. Understand the monitoring lifecycle: collect → correlate → alert → investigate → respond.
