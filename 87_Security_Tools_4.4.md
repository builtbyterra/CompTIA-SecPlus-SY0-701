# Security Tools
**Professor Messer – CompTIA Security+ SY0-701 – Objective 4.4**

## Overview
Security professionals use a wide range of tools to monitor, assess, investigate, and respond to security events. This video provides an overview of essential security tools including network analysis tools, vulnerability assessment tools, forensic tools, and security monitoring platforms — with focus on how and when each is used.

## Key Topics Covered

### Network Analysis Tools

#### Wireshark
- Graphical network protocol analyzer (packet capture and analysis).
- Captures live network traffic or reads pcap files.
- **Uses:** Troubleshoot network issues, analyze suspicious traffic, investigate incidents, validate encrypted connections.
- **Filters:** Powerful display filters to isolate specific protocols, IP addresses, conversations.
- **Forensic use:** Reconstruct sessions, extract transferred files, identify C2 traffic patterns.

#### tcpdump
- Command-line packet capture tool for Linux/Unix systems.
- Lightweight; commonly used in scripts and automated capture.
- Captures to pcap format that Wireshark can read.
- **Example use:** Capture traffic on a specific interface, filter by IP or port, save to file for later analysis.

#### Nmap (Network Mapper)
- Open-source network scanning tool.
- **Capabilities:**
  - Host discovery: Determine which hosts are alive.
  - Port scanning: Identify open ports and services.
  - OS fingerprinting: Guess the operating system.
  - Service version detection: Identify software and version.
  - Scripting engine (NSE): Run custom scripts for vulnerability detection.
- **Use cases:** Network inventory, perimeter assessment, pre-attack reconnaissance, post-incident scoping.
- **Common scan types:** SYN scan (-sS), UDP scan (-sU), aggressive scan (-A).

#### netstat
- Command-line tool to display active network connections, listening ports, and routing tables.
- **Security use:** Identify unexpected listening services; detect connections to unknown IPs (potential C2); verify that firewall changes took effect.
- Available on Windows and Linux.

#### netcat (nc)
- "Swiss army knife" of networking — reads and writes data across network connections.
- **Legitimate uses:** Port scanning, banner grabbing, file transfer, network testing.
- **Attacker uses:** Reverse shells, backdoors, data exfiltration.
- A security tool that is dual-use — understanding it helps both offense and defense.

### Vulnerability Assessment Tools

#### Nessus
- Industry-leading vulnerability scanner.
- Credentialed and non-credentialed scanning.
- Large plugin library for detecting known vulnerabilities across OS, applications, network devices.
- Outputs prioritized vulnerability reports with CVSS scores and remediation guidance.
- **Tenable.io/Tenable.sc:** Enterprise versions with centralized management.

#### OpenVAS
- Open-source vulnerability scanner (fork of Nessus when it became commercial).
- Part of the Greenbone Vulnerability Management (GVM) suite.
- Good free alternative for organizations with budget constraints.

#### Nikto
- Open-source web server scanner.
- Tests for: Dangerous files/CGIs, outdated server software, version-specific vulnerabilities, misconfigurations.
- Not stealthy — generates significant web server log entries.
- **Use case:** Quick web application vulnerability scan; part of a broader web assessment.

#### Burp Suite
- The standard tool for web application security testing.
- **Components:**
  - Proxy: Intercept and modify HTTP requests/responses.
  - Scanner (Pro): Automated vulnerability scanning.
  - Intruder: Automated attack tool (fuzzing, brute force).
  - Repeater: Manually resend and modify requests.
  - Decoder, Comparer, Sequencer: Utility tools.
- **Use cases:** Web application pen testing, API testing, manual vulnerability validation.
- Community edition is free; Professional version has automated scanner.

### Password and Credential Tools

#### Hashcat
- GPU-accelerated password cracking tool.
- Supports many hash types: MD5, SHA-1, SHA-256, NTLM, bcrypt, etc.
- **Attack modes:** Dictionary attack, brute force, rule-based, hybrid.
- **Legitimate uses:** Penetration testing, password policy audits, recovering lost passwords.
- Demonstrates why strong, salted hashing and long passwords matter.

#### John the Ripper
- Classic CPU-based password cracking tool.
- Works well for many hash types; supports custom rules.
- **Use cases:** Audit /etc/shadow on Linux, crack captured NTLM hashes.

#### Mimikatz
- Tool that extracts credentials (passwords, hashes, Kerberos tickets) from Windows memory.
- **Attack uses:** Pass-the-hash, pass-the-ticket, DCSync (dump AD credentials).
- **Defensive value:** Understanding what attackers can extract from memory.
- Windows Credential Guard is the primary defense against Mimikatz-style attacks.

### Wireless Security Tools

#### Aircrack-ng Suite
- Suite of tools for 802.11 wireless network security assessment.
- **Components:**
  - airmon-ng: Enable monitor mode on wireless adapter.
  - airodump-ng: Capture wireless packets.
  - aireplay-ng: Inject packets (deauthentication attacks).
  - aircrack-ng: Crack WEP/WPA/WPA2 keys from captured data.
- **Use cases:** Wireless penetration testing, demonstrating WEP/WPA2-PSK weaknesses.

### Forensic and Incident Response Tools

#### Autopsy / The Sleuth Kit
- Open-source digital forensic platform.
- Analyze disk images, recover deleted files, examine file system artifacts.
- **Use cases:** Incident investigation, malware artifact recovery, evidence collection.

#### Volatility
- Memory forensics framework.
- Analyze RAM dumps to identify: running processes, network connections, injected code, encryption keys, credentials.
- **Use case:** Examine memory captured from a compromised system during incident response.

#### FTK (Forensic Toolkit) / EnCase
- Commercial forensic investigation platforms.
- Chain of custody management, evidence preservation, court-admissible analysis.
- Used in law enforcement and formal forensic investigations.

#### dd / dc3dd
- Linux command-line tool for creating forensic disk images.
- Bit-for-bit copy of a disk or partition.
- **Forensic use:** Create evidence image without altering original; hash the image for integrity verification.

### SIEM and Monitoring Tools

#### Splunk
- Market-leading SIEM and data analytics platform.
- Ingests log data from virtually any source.
- Powerful query language (SPL - Splunk Processing Language).
- Dashboards, alerts, correlation searches.

#### Microsoft Sentinel
- Cloud-native SIEM built on Azure.
- Integrates natively with Microsoft 365, Azure AD, Defender products.
- Built-in AI/ML analytics.

#### Elastic Stack (ELK)
- Elasticsearch (storage/search) + Logstash (ingestion) + Kibana (visualization).
- Open-source; widely used for log aggregation and analysis.
- Elastic Security adds SIEM functionality.

### Threat Intelligence Tools

#### VirusTotal
- Online file and URL scanner using 70+ antivirus engines.
- **Use:** Check if a file/URL is known malicious; get malware analysis.
- **Caution:** Files uploaded to VirusTotal are shared with AV vendors — don't upload sensitive proprietary files.

#### MISP (Malware Information Sharing Platform)
- Open-source threat intelligence platform.
- Shares IoCs between organizations.
- Supports STIX/TAXII formats.

## Why This Topic Matters
Security+ tests knowledge of common security tools and their appropriate use cases. Key exam concepts: Wireshark/tcpdump for packet analysis, Nmap for network scanning, Nessus for vulnerability scanning, Burp Suite for web application testing, password cracking tools (Hashcat/John) for understanding password security, and forensic tools for incident investigation. Know what each tool does, when to use it, and the key distinction between tools designed for assessment vs. tools designed for exploitation.
