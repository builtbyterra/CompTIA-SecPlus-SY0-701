# Incident Response
**Professor Messer – CompTIA Security+ SY0-701 – Objective 4.8**

## Overview
Incident response (IR) is the structured process organizations use to detect, contain, investigate, and recover from security incidents. A well-defined IR process minimizes damage, reduces recovery time, and helps prevent recurrence. This video covers the IR lifecycle, roles and responsibilities, and how to execute each phase of incident response effectively.

## Key Topics Covered

### What Is a Security Incident?
- An event that actually or potentially threatens the confidentiality, integrity, or availability of information systems.
- **Not all events are incidents:** A failed login attempt is an event; 10,000 failed login attempts from one IP is an incident.
- **Categories:**
  - Malware infection.
  - Unauthorized access or data breach.
  - Ransomware attack.
  - Denial of service.
  - Insider threat activity.
  - Policy violation with security implications.

### Incident Response Lifecycle (NIST SP 800-61)
NIST defines four phases:

#### Phase 1: Preparation
- Work done before an incident occurs.
- **Activities:**
  - Develop and document incident response policies and procedures.
  - Create incident response playbooks for common incident types.
  - Establish the Incident Response Team (IRT) — assign roles and responsibilities.
  - Implement detection capabilities (SIEM, EDR, IDS).
  - Conduct tabletop exercises and simulations.
  - Establish communication plans and contact lists.
  - Set up forensic investigation tools and jump bags.
  - Establish relationships with law enforcement, legal counsel, external IR firms.
- Good preparation is what enables fast, effective response when an incident occurs.

#### Phase 2: Detection and Analysis
- Identify that an incident has occurred and understand its scope.
- **Detection sources:**
  - SIEM alerts.
  - EDR detections.
  - User reports (phishing complaints, suspicious behavior).
  - Threat intelligence feeds.
  - Law enforcement notification.
  - Third-party notification (vendor, partner).
- **Analysis activities:**
  - Confirm the event is a genuine incident (not a false positive).
  - Determine the scope: Which systems are affected? How many users?
  - Identify the attack vector: How did the attacker get in?
  - Determine the timeline: When did it start? How long has it been going on?
  - Classify severity: Critical, High, Medium, Low.
- **Indicators of Compromise (IoCs):** File hashes, IP addresses, domains, registry keys that indicate compromise.

#### Phase 3: Containment, Eradication, and Recovery
Three sub-phases that overlap:

**Containment**
- Stop the incident from spreading further.
- **Short-term containment (immediate):**
  - Isolate affected systems (network isolation, pull the cable, use EDR to quarantine).
  - Block attacker's IPs and domains at firewall.
  - Disable compromised accounts.
  - Preserve evidence before taking containment actions (capture memory, take disk image).
- **Long-term containment:**
  - Implement more permanent workarounds while preparing for eradication.
  - Apply temporary patches or configuration changes.

**Eradication**
- Remove the threat from the environment.
- **Activities:**
  - Remove malware from infected systems.
  - Close the vulnerability or attack vector used for initial access.
  - Remove attacker persistence mechanisms (malicious scheduled tasks, registry run keys, backdoor accounts).
  - Change all compromised credentials.
  - Verify eradication with additional scanning.

**Recovery**
- Restore normal operations.
- **Activities:**
  - Restore systems from clean backups (if malware eradication is uncertain, rebuild from scratch).
  - Re-enable systems and reconnect to network.
  - Monitor closely after recovery for signs of re-compromise.
  - Verify that services are functioning normally.
  - Return to normal operations gradually, monitoring throughout.

#### Phase 4: Post-Incident Activity
- Learn from the incident to improve future response.
- **Lessons Learned Meeting / After-Action Review (AAR):**
  - Conducted within days to weeks after the incident.
  - Questions: What happened? Why? What did we do well? What do we need to improve?
  - Update: IR playbooks, detection rules, hardening configurations, staff training.
- **Incident Report:** Document the full incident timeline, actions taken, root cause, impact, and recommendations.
- **Metrics:** Track: Time to detect, time to contain, time to recover, total impact.

### Incident Response Team (IRT) / CSIRT

#### Core Roles
- **Incident Commander (IC):** Leads and coordinates the response; makes key decisions.
- **Security Analysts:** Investigate, analyze, and contain the incident.
- **Forensic Investigators:** Collect and analyze evidence.
- **Legal / Compliance:** Advise on legal obligations, evidence preservation, notification requirements.
- **Communications / PR:** Handle internal and external communications.
- **IT Operations:** Execute technical actions (isolate systems, restore from backup).
- **Management / Executives:** Make decisions on business impact; authorize significant actions.

#### External Resources
- **Cyber Insurance:** Provides IR support, legal support, breach notification coverage.
- **External IR Firm:** Augments internal team for major incidents (e.g., Mandiant, CrowdStrike).
- **Law Enforcement:** FBI, CISA — engage if criminal activity is confirmed.
- **Sector ISAC:** Share indicators with peers in the industry.

### Incident Classification and Prioritization

#### Severity Levels
- **Critical:** Major breach; significant data loss; systems down; executive notification.
- **High:** Confirmed malware; multiple systems affected; potential data exposure.
- **Medium:** Isolated incident; limited scope; no confirmed data loss.
- **Low:** Minor policy violation; single system; no evidence of data access.

#### Factors in Severity Assessment
- Number of systems affected.
- Sensitivity of data potentially accessed.
- Whether the attacker is still active.
- Business impact (production systems down?).
- Regulatory notification obligations.

### Communication During Incidents

#### Internal Communication
- Notify: Security leadership, executive management, legal, IT operations, PR.
- Use out-of-band communication if corporate email/systems are compromised (phone, Signal).
- Need-to-know: Limit incident details to those who need to respond.

#### External Communication
- **Regulatory notification:** Many regulations require breach notification within specific timeframes.
  - GDPR: 72 hours to supervisory authority.
  - HIPAA: 60 days to HHS and affected individuals (large breaches).
  - State breach notification laws: Vary by state.
- **Customer/user notification:** Required if their data was exposed.
- **Law enforcement:** Engage if criminal activity is involved.
- **Vendor notification:** If the attack originated from or involved a vendor.

### Evidence Handling

#### Chain of Custody
- Document every person who handles evidence, when, and what was done.
- Critical for: Legal proceedings, demonstrating evidence integrity, admissibility in court.
- Log: Collection time, collection method, who collected, storage location, transfers.

#### Evidence Preservation
- Collect volatile evidence first (memory, running processes, network connections).
- Image disks before making any changes to compromised systems.
- Hash all evidence to prove integrity (SHA-256 hash of disk image).
- Store evidence in a secure, access-controlled location.

## Why This Topic Matters
Incident response is a major domain on Security+. Key exam concepts: the four NIST IR phases (Preparation → Detection & Analysis → Containment/Eradication/Recovery → Post-Incident), what happens in each phase, the IR team roles, short-term vs. long-term containment, the order of operations (contain first, then eradicate, then recover), evidence preservation and chain of custody, and notification requirements. Scenario questions often ask: "What is the next step after detecting an incident?" (contain) or "In which phase are playbooks developed?" (preparation).
