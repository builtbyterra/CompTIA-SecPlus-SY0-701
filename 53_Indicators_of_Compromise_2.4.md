# Indicators of Compromise (IoC)
**Professor Messer – CompTIA Security+ SY0-701 – Objective 2.4**

## Overview
Indicators of Compromise (IoCs) are pieces of forensic data that suggest a system or network may have been breached. Security professionals use IoCs to detect, investigate, and respond to security incidents. This video covers the key IoC categories and how to recognize malicious activity on systems and networks.

## Key Topics Covered

### What Is an Indicator of Compromise?
- **IoC:** An observable artifact that suggests a system or network has been compromised.
- IoCs are used to:
  - Detect intrusions (both real-time and after the fact).
  - Investigate and scope incidents.
  - Share threat intelligence with other organizations.
  - Develop detection rules for SIEM and IDS/IPS.
- IoCs can be **host-based** (on the endpoint) or **network-based** (in network traffic).

### Account-Related IoCs

#### Impossible Travel
- User logs in from New York at 8:00 AM and from London at 9:00 AM — physically impossible.
- Strong indicator that the account is compromised and used by someone in a different location.
- **Detection:** UEBA (User and Entity Behavior Analytics), cloud identity providers (Azure AD, Okta).

#### Multiple Failed Logins
- A large number of failed authentication attempts in a short period.
- Indicates brute-force or password spraying attack in progress.
- **Detection:** SIEM correlation rules; account lockout logs.

#### Login at Unusual Times
- Account used at 3:00 AM when the user typically works 9-5.
- Employee account active while employee is on vacation.
- May indicate a compromised account.

#### Logins from Unusual Locations
- Account accessed from an IP address in a country the user has never accessed from before.
- Especially suspicious if combined with other IoCs.

#### Privilege Escalation
- A standard user account suddenly performs administrative functions.
- Unexpected changes to group memberships or permissions.

#### New/Unexpected User Accounts
- Account creation without corresponding HR activity.
- Could indicate an attacker creating persistence via a backdoor account.

### Resource and System IoCs

#### Unusual Processes
- Processes running that are unexpected for the system's function.
- System processes running from unusual directories (e.g., `svchost.exe` running from `C:\Temp\` instead of `C:\Windows\System32\`).
- **Detection:** Process monitoring; EDR; endpoint visibility tools.

#### High CPU/Memory Usage
- Cryptominer activity — unusual, sustained high CPU usage.
- Memory-intensive malware (exploiting memory).
- A server that suddenly starts using 95% CPU for no apparent reason.

#### Unusual Services or Scheduled Tasks
- New services installed that weren't there before.
- Scheduled tasks created to execute malware at regular intervals (persistence mechanism).
- **Detection:** Baseline comparison; integrity monitoring.

#### File System Changes
- Unexpected files appearing (malware binaries, web shells).
- Critical system files modified (altered, replaced, or deleted).
- Large numbers of files renamed/encrypted (ransomware activity).
- **Detection:** File Integrity Monitoring (FIM) — e.g., Tripwire, OSSEC, Windows built-in integrity monitoring.

#### Unusual Registry Activity (Windows)
- New registry keys for persistence (e.g., `HKCU\Software\Microsoft\Windows\CurrentVersion\Run`).
- Changes to system configurations.
- Registry-based living-off-the-land malware.

### Network IoCs

#### Unusual Outbound Traffic
- Traffic to IPs or domains not previously seen.
- Connections to known malicious IPs/domains (threat intel feeds).
- Large outbound data transfers (exfiltration).
- Traffic at unusual times (e.g., large transfers at 3:00 AM).

#### Beaconing
- Regular, periodic outbound connections to the same IP/domain.
- Characteristic of malware checking in with C2 infrastructure.
- Example: A host connects to `203.0.113.1:443` every 60 seconds.
- May look like normal HTTPS but is actually malware beaconing.
- **Detection:** Network traffic analysis; SIEM; NTA (Network Traffic Analysis) tools.

#### DNS Anomalies
- Unusual DNS query patterns (high volume, strange domain names, DNS tunneling indicators).
- Queries to newly registered domains.
- NXDOMAIN responses to many different domains (DGA — Domain Generation Algorithm used by malware).
- **DGA:** Malware generates pseudo-random domain names; attacker registers only one and waits. Infected host queries many domains until it finds the active one.

#### Port Scanning
- Internal host scanning many hosts and ports — may indicate lateral movement by an attacker.
- **Detection:** IDS/IPS signature for port scan patterns; network flow analysis.

#### Unexpected Protocol Usage
- IRC traffic from a corporate workstation (old C2 method).
- DNS traffic on non-standard ports.
- HTTPS traffic to unusual ports.

#### Data Volume Anomalies
- Endpoint suddenly transferring terabytes when it normally transfers gigabytes.
- **Exfiltration indicator:** Large amounts of data leaving the network.
- **Detection:** DLP (Data Loss Prevention) systems; network monitoring; SIEM.

### Log-Based IoCs

#### Log Gaps / Cleared Logs
- Logs that are missing, cleared, or have suspicious gaps.
- Attackers often clear logs to cover their tracks — clearing the event log is itself an IoC.
- **Detection:** Forward logs to a centralized SIEM/log server in real-time; tamper-evident logging.

#### Suspicious Log Entries
- Failed authentication attempts.
- Unusual commands executed (especially privileged ones).
- Security policy changes.
- Account modifications.

### Threat Intelligence and IoC Sharing

#### Threat Intelligence Feeds
- Organizations subscribe to feeds of known IoCs: malicious IPs, domains, hashes, URLs.
- **STIX/TAXII:** Standardized formats for sharing threat intelligence.
- **MISP (Malware Information Sharing Platform):** Open-source IoC sharing platform.
- **Commercial feeds:** CrowdStrike, Recorded Future, Mandiant.
- **Free feeds:** AlienVault OTX, VirusTotal, CISA advisories.

#### IoC Types in Threat Feeds
- **Hashes (MD5, SHA1, SHA256):** File fingerprints of known malware.
- **IP addresses:** Known C2 servers, scanning hosts, malicious IPs.
- **Domain names/URLs:** Phishing sites, malware distribution sites, C2 domains.
- **Email indicators:** Phishing email headers, malicious attachment names.
- **TTPs (Tactics, Techniques, and Procedures):** Behavioral patterns (MITRE ATT&CK framework).

#### Indicators of Attack (IoA) vs. IoC
- **IoC:** Evidence of a past or present compromise (reactive).
- **IoA:** Indicators that an attack is in progress or being attempted (proactive); behavioral-based.
- Modern security focuses on IoAs (catch attacks before they complete) rather than only IoCs (detect after the fact).

## Why This Topic Matters
IoCs are a critical concept for security analysts and are tested on Security+. The exam expects knowledge of common IoC categories (account, system, network, log-based), specific examples (impossible travel, beaconing, DGA, cleared logs), and how IoCs are shared (STIX/TAXII). Know how SIEM tools correlate IoCs to detect attacks and why real-time log forwarding prevents attackers from covering their tracks by clearing local logs.
