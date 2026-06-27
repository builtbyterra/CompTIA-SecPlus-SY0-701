# Threat Intelligence
**Professor Messer – CompTIA Security+ SY0-701 – Objective 4.3**

## Overview
Threat intelligence is the collection, analysis, and application of information about current and emerging threats to enable better security decisions. This video covers threat intelligence sources, types, sharing frameworks, and how organizations use intelligence to improve their security posture.

## Key Topics Covered

### What Is Threat Intelligence?
- **Threat intelligence (TI):** Analyzed information about threats — who is attacking, how they're attacking, what they're targeting, and what you can do about it.
- Transforms raw data into actionable knowledge.
- **Purpose:** Enable informed, proactive security decisions rather than purely reactive responses.

### Types of Threat Intelligence

#### Strategic Intelligence
- **Audience:** Executive leadership, board of directors.
- **Content:** High-level trends, geopolitical context, industry threat landscape.
- **Example:** "Nation-state APTs are increasingly targeting the healthcare sector using ransomware as cover for data exfiltration."
- **Use:** Business risk decisions, investment in security programs.

#### Tactical Intelligence
- **Audience:** Security managers, security architects.
- **Content:** Attacker TTPs (Tactics, Techniques, and Procedures).
- **Example:** "The threat actor uses spear phishing with malicious Word macros, then uses PowerShell for lateral movement via WMI."
- **Framework:** MITRE ATT&CK maps TTPs systematically.
- **Use:** Improve security architecture; implement defensive controls against specific TTPs.

#### Operational Intelligence
- **Audience:** SOC analysts, incident responders.
- **Content:** Specific, timely information about active attack campaigns or imminent threats.
- **Example:** "Campaign X is targeting financial institutions this week using CVE-2024-XXXX — apply this patch immediately."
- **Use:** Immediate defensive action.

#### Technical Intelligence
- **Audience:** SOC analysts, detection engineers.
- **Content:** IoCs (Indicators of Compromise) — specific technical artifacts.
- **Examples:** Malware file hashes, C2 server IP addresses, phishing domains, YARA rules.
- **Use:** Build detection rules; block known-bad IPs/domains; search for IoCs in SIEM.

### Threat Intelligence Sources

#### Open Source Intelligence (OSINT)
- Freely available information from public sources.
- **Sources:**
  - **CISA Advisories:** US government alerts and advisories.
  - **US-CERT / CISA Known Exploited Vulnerabilities (KEV) catalog.**
  - **MITRE ATT&CK:** Framework mapping attacker TTPs.
  - **Vendor threat reports:** CrowdStrike Global Threat Report, Mandiant M-Trends, Verizon DBIR.
  - **NVD (National Vulnerability Database):** CVE details.
  - **CIRCL, Abuse.ch, VirusTotal:** Malware and IoC sharing.
  - **Social media, dark web monitoring** (for specific intelligence).

#### Commercial Threat Intelligence Feeds
- Paid services providing curated, high-confidence threat data.
- Often include: IoC feeds, threat actor profiles, malware analysis reports.
- **Examples:** CrowdStrike Falcon Intelligence, Recorded Future, Mandiant Advantage, Palo Alto Unit42, IBM X-Force.
- Higher signal-to-noise ratio than free sources; dedicated research teams.

#### Industry-Specific Information Sharing Organizations (ISAOs/ISACs)
- **ISACs (Information Sharing and Analysis Centers):** Sector-specific organizations for sharing threat intelligence among peers in the same industry.
- Organizations share threat information with peers who face the same threats.
- **Examples:**
  - **FS-ISAC** – Financial Services
  - **H-ISAC** – Healthcare
  - **E-ISAC** – Energy (electricity grid)
  - **MS-ISAC** – Multi-State (government)
  - **Auto-ISAC** – Automotive
- **Value:** Timely, relevant, sector-specific intelligence from peers.

#### Government Intelligence
- **CISA (Cybersecurity and Infrastructure Security Agency):** Alerts, advisories, guides.
- **FBI Private Industry Notifications (PINs):** Alerts to specific industries.
- **NSA Cybersecurity Directorate:** Technical guidance and advisories.
- **JCDC (Joint Cyber Defense Collaborative):** Public-private intelligence sharing.

### Threat Intelligence Formats and Sharing

#### STIX (Structured Threat Information eXpression)
- A standardized JSON-based language for describing cyber threat information.
- Enables automated sharing and processing of threat intelligence.
- **Objects in STIX:** Threat actors, attack patterns, malware, tools, indicators, campaigns, vulnerabilities.

#### TAXII (Trusted Automated eXchange of Indicator Information)
- A transport protocol for sharing STIX content.
- Defines how threat intelligence is pushed or pulled between systems.
- Most threat intelligence platforms (TIPs) support STIX/TAXII.

#### MITRE ATT&CK Framework
- A knowledge base of adversary TTPs based on real-world observations.
- **Structure:** Tactics (what the attacker is trying to accomplish) → Techniques (how) → Sub-techniques (specific implementations).
- **Matrices:** Enterprise (Windows, macOS, Linux), Mobile, ICS.
- **Uses:**
  - Map detection coverage — which ATT&CK techniques does our SIEM detect?
  - Describe attacker behavior in incident reports.
  - Guide purple team exercises.
  - Evaluate security tool coverage.

#### OpenIOC
- An open framework for sharing IoCs.
- Used by incident responders to share forensic artifacts from investigations.

### Threat Intelligence Platforms (TIPs)
- Software platforms that aggregate, analyze, and distribute threat intelligence.
- **Functions:** Collect intelligence from multiple feeds, correlate IoCs, manage TI workflows, integrate with SIEM/SOAR.
- **Examples:** ThreatConnect, Anomali, MISP (open source), IBM X-Force IRIS.

### Confidence Levels and Data Quality
- Threat intelligence varies in quality and confidence.
- **Timeliness:** Intelligence must be current — an IoC from 2 years ago may be useless.
- **Relevance:** Intelligence must apply to your environment and industry.
- **Accuracy:** False IoCs cause false positives and wasted effort.
- **Confidence scoring:** Rate how confident the intelligence is (High/Medium/Low).

### Applying Threat Intelligence
1. **Feed IoCs into SIEM:** Automatically alert when IoCs appear in logs.
2. **Block IoCs at perimeter:** Add malicious IPs/domains to firewall and DNS blocklists.
3. **Hunt for IoCs in logs:** Retroactively search for signs of compromise.
4. **Update detection rules:** Create SIEM correlation rules based on TTPs.
5. **Prioritize patching:** Prioritize CVEs that are in active exploitation per threat intelligence.
6. **Inform red team exercises:** Use real TTP intelligence to make simulations realistic.

## Why This Topic Matters
Threat intelligence is tested on Security+ in the context of the intelligence cycle, different intelligence types (strategic/tactical/operational/technical), OSINT sources, ISACs, STIX/TAXII for sharing, and the MITRE ATT&CK framework. Key exam concepts: ISACs for sector-specific sharing, STIX format + TAXII transport, MITRE ATT&CK mapping TTPs, and the difference between IoCs (technical/specific) and TTPs (behavioral/general). Understand what each source provides and how it's used.
