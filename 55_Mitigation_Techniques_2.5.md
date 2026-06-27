# Mitigation Techniques
**Professor Messer – CompTIA Security+ SY0-701 – Objective 2.5**

## Overview
Mitigation techniques are the practical controls and countermeasures organizations deploy to reduce the risk from known threats and vulnerabilities. This video covers a range of mitigation strategies — from patching and encryption to least privilege and monitoring — that form the foundation of a defensive security program.

## Key Topics Covered

### Patching and Updates

#### Patch Management
- The systematic process of identifying, testing, and deploying security updates.
- **Why critical:** Most breaches exploit known vulnerabilities for which patches exist.
- **Process:** Discover → Prioritize → Test → Deploy → Verify.
- **Patch Tuesday:** Microsoft releases patches on the second Tuesday of each month.
- Emergency patches (out-of-band) released for critical vulnerabilities.
- **Metrics:** Mean Time to Patch (MTTP) — organizations should aim to patch critical vulnerabilities within 24-72 hours.

#### Patch Prioritization
- Not all patches can be deployed simultaneously.
- **Prioritize based on:**
  - CVSS score (9.0+ = Critical)
  - Whether the vulnerability is being actively exploited (check CISA KEV catalog)
  - Exposure level (internet-facing systems vs. internal)
  - Business impact of the patch

### Encryption
- Encrypt data at rest, in transit, and where possible in use.
- **At rest:** Full disk encryption (BitLocker, FileVault), database encryption, file encryption.
- **In transit:** TLS for all web, email, and API communications; VPN for remote access.
- Even if data is stolen, encryption renders it useless without the key.
- Encryption protects confidentiality but not integrity or availability.

### Application Allow Lists (Whitelisting)
- Only permit approved/known-good applications to execute.
- Everything not on the list is blocked by default.
- **Highest security posture** for endpoint control.
- Prevents unknown malware from executing (since it's not on the approved list).
- **Implementation:** Windows Applocker, Windows Defender Application Control (WDAC), Carbon Black, CrowdStrike.
- **Challenge:** High administrative overhead; new legitimate software must be manually approved.

### Isolating Systems (Isolation and Containment)
- **Network isolation:** Remove a compromised or suspected system from the network.
- **Application sandboxing:** Run potentially dangerous applications in an isolated environment.
- **Quarantine:** Move a detected threat to an isolated location where it can't spread or cause further harm.
- Used both proactively (sandboxing unknown files) and reactively (isolating compromised hosts during incident response).

### Monitoring
- Continuous visibility into system and network activity.
- **SIEM (Security Information and Event Management):** Aggregate and correlate logs from across the environment; generate alerts; provide forensic data.
- **EDR (Endpoint Detection and Response):** Real-time endpoint monitoring and response.
- **NDR (Network Detection and Response):** Monitor network traffic for anomalies.
- **UEBA (User and Entity Behavior Analytics):** Baseline normal behavior; alert on deviations.
- Monitoring enables detection of threats that bypass preventive controls.

### Least Privilege
- Grant users and systems only the minimum access necessary to perform their function.
- **Why:** Limits the damage from a compromised account or insider threat.
- **Implementation:**
  - Role-based access control (RBAC).
  - Just-in-time (JIT) access — elevate privileges only when needed; revoke afterward.
  - Privileged Access Management (PAM) systems for admin accounts.
  - Regular access reviews — remove unnecessary permissions.
  - Separate admin accounts from daily-use accounts.

### Decommissioning / End-of-Life Management
- Remove systems, software, and services that are no longer needed.
- EOL systems that cannot be updated should be removed from the network when possible.
- Decommission old user accounts (ex-employees, unused service accounts).
- Reducing the attack surface by removing unnecessary components.

### Password Security
- Enforce strong password policies.
- Use key stretching algorithms for stored passwords (bcrypt, Argon2).
- Require MFA.
- Implement account lockout.
- Monitor for credential stuffing and password spraying.

### Multifactor Authentication (MFA)
- Probably the single most impactful technical control for preventing account compromise.
- Even when passwords are stolen, MFA prevents attacker access.
- Should be required for:
  - All remote access (VPN, RDP, cloud console).
  - All privileged accounts.
  - All email accounts.
  - All cloud services.
- **Implementation:** Authenticator apps (Microsoft Authenticator, Google Authenticator), hardware tokens (YubiKey), push notifications, SMS (weakest MFA method).

### Data Loss Prevention (DLP)
- Monitor and control what data can leave the organization.
- **Types:**
  - Endpoint DLP: Monitor file operations on endpoints; prevent uploading/emailing sensitive data.
  - Network DLP: Inspect outbound network traffic for sensitive data patterns.
  - Cloud DLP: Monitor cloud storage and SaaS applications for sensitive data.
- DLP systems identify sensitive data (using data classification, patterns, fingerprinting) and enforce policies.

### Defense-in-Depth (Layered Security)
- No single control is perfect; multiple layers provide overlapping protection.
- The failure of one layer doesn't result in a complete breach.
- Defense-in-depth means:
  - Perimeter controls (firewalls, IDS/IPS)
  - Network controls (segmentation, NAC)
  - Endpoint controls (AV, EDR, disk encryption)
  - Application controls (WAF, input validation)
  - Identity controls (MFA, PAM)
  - Data controls (DLP, encryption)
  - Physical controls (locks, cameras)
  - Administrative controls (policies, training)

### Threat Hunting
- **Proactive** approach to security — actively looking for threats that automated tools haven't detected.
- Analysts hypothesize about potential attack paths and hunt for evidence.
- Involves examining logs, network traffic, and endpoint data.
- Particularly effective at finding advanced, stealthy attackers (APTs).

## Why This Topic Matters
Mitigation techniques span the entire Security+ exam and appear in scenario questions throughout. Key concepts: patch management priority (CVSS + active exploitation), MFA as the top account protection control, application whitelisting vs. blacklisting, least privilege, encryption for data states, and the defense-in-depth philosophy. The exam frequently asks which mitigation technique would be most effective in a given scenario.
