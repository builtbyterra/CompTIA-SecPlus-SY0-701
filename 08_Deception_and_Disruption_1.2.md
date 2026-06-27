# Deception and Disruption
**Professor Messer – CompTIA Security+ SY0-701 – Objective 1.2**

## Overview
Deception and disruption technologies are proactive security tools that trick attackers into revealing themselves, gather intelligence about their techniques, and slow down or misdirect attacks. This video covers honeypots, honeynets, honeyfiles, honeytokens, and other deception-based defenses.

## Key Topics Covered

### The Philosophy of Deception-Based Security
Rather than only blocking attackers, deception technologies *let attackers in* — but into fake environments designed to:
- Detect intrusions early (before real assets are reached).
- Gather intelligence on attacker techniques, tools, and goals.
- Waste attacker time and resources.
- Trigger alerts when accessed (since no legitimate user should touch decoy assets).

### Honeypots
A **honeypot** is a deliberately vulnerable or enticing fake system designed to attract attackers.

- **Purpose:** Detect, observe, and study attacker behavior.
- **Placement:** Usually on a network segment that legitimate users would never access — any connection is suspicious.
- **Types:**
  - **Low-interaction honeypots** – Simulate services/responses without a full OS. Easy to deploy, limited attacker engagement.
  - **High-interaction honeypots** – Full real systems (or VMs) that allow deep attacker interaction. More intelligence gathered but more risk/complexity.
- **Risk:** If not properly isolated, a compromised honeypot can become a launchpad for attacking real systems.

### Honeynets
A **honeynet** is a network of multiple honeypots designed to simulate an entire organizational network.

- Provides a more realistic environment for advanced attackers.
- Allows observation of lateral movement, network scanning, and multi-stage attacks.
- Requires careful network isolation to prevent pivot to production systems.

### Honeyfiles
A **honeyfile** is a fake file placed in a location where an attacker might look for sensitive data (e.g., `passwords.txt`, `creditcards.xlsx`).

- If accessed, it triggers an alert — no legitimate user should touch it.
- Useful for detecting insider threats and external attackers who have gained file system access.
- Can contain tracking mechanisms (e.g., "canary tokens" that phone home when opened).

### Honeytokens
A **honeytoken** is a fake digital asset (credential, API key, database record, email address) planted within real data or systems.

- **Examples:**
  - A fake username in Active Directory — if someone attempts to authenticate with it, an alarm triggers.
  - A fake API key in code that alerts when used.
  - A fake credit card number in a database — if it appears in a transaction, the DB was breached.
- **Canary tokens** are a popular honeytoken implementation (free service at canarytokens.org).

### DNS Sinkholes
A **DNS sinkhole** redirects DNS queries for known malicious domains to a controlled IP address instead of the real malicious server.

- Used to detect infected hosts that are trying to reach C2 (Command and Control) servers.
- Any host querying a sinkholed domain is flagged as potentially compromised.
- Commonly implemented in enterprise DNS servers or using threat intelligence feeds.

### Disruption Technologies
Beyond detection, disruption tools actively interfere with attacker activities:
- **Tarpits** – Slow down network scanners and automated attacks by artificially delaying responses.
- **Fake vulnerability responses** – Respond to vulnerability scans with false positives to confuse attackers about the real attack surface.

## Why This Topic Matters
Deception technologies are a growing area of cybersecurity and are explicitly tested on the SY0-701 exam. Know the definitions and purposes of honeypots, honeynets, honeyfiles, honeytokens, and DNS sinkholes. A key exam takeaway: any access to a deception asset is inherently suspicious because legitimate users would never interact with it.
