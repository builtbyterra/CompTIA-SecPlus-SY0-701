# Endpoint Security
**Professor Messer – CompTIA Security+ SY0-701 – Objective 4.5**

## Overview
Endpoints — workstations, laptops, servers, and mobile devices — are primary targets in most cyberattacks. Endpoint security involves deploying controls directly on devices to prevent, detect, and respond to threats. This video covers the full range of endpoint security technologies including antivirus, EDR, host-based firewalls, application control, and disk encryption.

## Key Topics Covered

### Why Endpoint Security Matters
- Perimeter controls (firewalls, gateways) don't protect against: Insider threats, compromised credentials, encrypted malware, attacks on VPN-connected remote workers.
- Endpoints are where attackers ultimately need to execute code and access data.
- Defense-in-depth requires security controls at the endpoint level, not just the network perimeter.

### Antivirus and Anti-Malware

#### Traditional Antivirus (Signature-Based)
- Compares files against a database of known malware signatures.
- **Strengths:** Well-understood; low false positive rate for known malware; low resource usage.
- **Weaknesses:** Cannot detect unknown malware (zero-days); polymorphic malware evades signatures; requires frequent signature updates.
- Still valuable as one layer in a defense-in-depth approach.

#### Next-Generation Antivirus (NGAV)
- Uses machine learning and behavioral analysis instead of (or in addition to) signatures.
- Detects: Unknown malware, polymorphic malware, fileless malware, malicious scripts.
- Analyzes: File characteristics, process behavior, memory usage, network connections.
- Higher detection rate for novel threats; may have more false positives.

### EDR (Endpoint Detection and Response)

#### What EDR Does
- Continuously monitors and records endpoint activity.
- **Captured data:** Process creation (with command-line arguments), file operations, network connections, registry changes, user logon events, script execution.
- **Detection:** Applies behavioral rules and analytics to identify malicious patterns.
- **Response capabilities:** Isolate the endpoint, kill processes, delete files, collect forensic data — often remotely from a central console.

#### EDR vs. Traditional AV
| Feature | Traditional AV | EDR |
|---|---|---|
| Detection approach | Signature-based | Behavioral + signature |
| Visibility | File scanning | Full system activity recording |
| Response | Quarantine file | Isolate host, kill process, remediate |
| Threat hunting | No | Yes (query historical data) |
| Forensics | Limited | Full activity timeline |

#### EDR Use Cases
- **Incident response:** Query all endpoints for IoCs; understand the full scope of a breach.
- **Threat hunting:** Search for suspicious patterns proactively (before an alert fires).
- **Forensic investigation:** Reconstruct attacker activity with full timeline.
- **Remote remediation:** Contain a compromised endpoint without physical access.

#### Examples
- CrowdStrike Falcon, Microsoft Defender for Endpoint, SentinelOne, Carbon Black, Cortex XDR.

### Host-Based Firewall
- Software firewall running on the endpoint itself.
- Filters inbound and outbound connections at the device level.
- **Why needed even with network firewalls:**
  - Endpoint connects to untrusted networks (coffee shops, hotel Wi-Fi) where there is no corporate firewall.
  - Protects against lateral movement from other compromised internal hosts.
  - Provides endpoint-level visibility and control.
- **Windows Defender Firewall:** Built into all Windows versions; managed via GPO in enterprise.
- **iptables / nftables / ufw:** Linux host-based firewall.
- Enterprise management: Centrally manage host firewall rules via endpoint management platform.

### Application Control (Whitelisting)

#### Allow List (Whitelist)
- Only approved applications are permitted to execute.
- Any application not on the list is blocked.
- **Most effective against:** Unknown malware, shadow IT, unauthorized software.
- **Challenge:** High administrative overhead — must approve every legitimate application.
- **Tools:** AppLocker (Windows), Windows Defender Application Control (WDAC), Carbon Black App Control.

#### Deny List (Blacklist)
- Block known malicious applications; everything else is allowed.
- Lower administrative overhead than whitelisting.
- Less effective — only blocks known threats.
- Used by traditional AV/NGAV for malware blocking.

### Disk Encryption
- Encrypts the entire storage device to protect data if the device is lost or stolen.
- **Full Disk Encryption (FDE):** Encrypts the entire disk including OS.
- **BitLocker (Windows):** FDE built into Windows Pro/Enterprise; uses TPM for key storage.
- **FileVault (macOS):** FDE built into macOS.
- **LUKS (Linux Unified Key Setup):** Standard FDE for Linux systems.
- **Without FDE:** An attacker with physical access can remove the drive and read all data.
- **TPM integration:** The TPM stores the encryption key and only releases it during normal boot; prevents offline attacks.

### Data Loss Prevention (DLP) — Endpoint

#### Endpoint DLP
- Agent on the endpoint monitors and controls data movement.
- **Controls:**
  - Block copy of sensitive data to USB drives.
  - Block upload of sensitive files to non-approved cloud storage.
  - Block email of sensitive data outside the organization.
  - Encrypt files automatically when moved to removable media.
- **Examples:** Symantec DLP, Forcepoint DLP, Microsoft Purview DLP.

### Patch Management on Endpoints
- Keep endpoint OS and applications updated.
- **Enterprise patch management tools:** Microsoft WSUS/SCCM (Windows), Jamf (macOS), Ansible (Linux), Ivanti.
- Automated patch deployment; reporting on patch compliance.
- Critical for closing known vulnerability windows.

### Mobile Endpoint Security

#### MDM (Mobile Device Management)
- Centrally manage and secure mobile devices (smartphones, tablets).
- **Capabilities:**
  - Enforce PINs, biometrics, and encryption.
  - Remote wipe if device is lost.
  - Certificate deployment.
  - Application management (allowed/blocked apps).
  - Compliance enforcement (jailbroken device = quarantine or wipe).
- **Examples:** Microsoft Intune, Jamf, VMware Workspace ONE, MobileIron.

#### MAM (Mobile Application Management)
- Manage and secure specific applications without full MDM control of the device.
- Used in BYOD scenarios where employees don't want full MDM on personal devices.
- Corporate app container — encrypts and manages corporate app data separately from personal data.

### Endpoint Hardening Summary
1. Keep OS and applications patched.
2. Deploy NGAV/EDR.
3. Enable host-based firewall.
4. Enable full disk encryption.
5. Apply application whitelisting (where feasible).
6. Remove unnecessary software.
7. Configure local account policies (password, lockout, no guest account).
8. Enable and forward audit logs.
9. Enroll in MDM (mobile devices).
10. Apply CIS Benchmark or STIG hardening settings.

## Why This Topic Matters
Endpoint security is central to Security+ operations topics. Key exam concepts: traditional AV (signature-based) vs. NGAV (behavioral/ML), EDR capabilities (recording, detecting, and responding to endpoint activity), host-based firewall for protection on untrusted networks, application whitelisting (allow list) as the strongest application control, full disk encryption (BitLocker/FileVault/LUKS), MDM for mobile device management, and endpoint DLP for data protection. Know when to recommend each control based on the threat scenario described.
