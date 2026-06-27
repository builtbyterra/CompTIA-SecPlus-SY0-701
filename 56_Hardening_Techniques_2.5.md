# Hardening Techniques
**Professor Messer – CompTIA Security+ SY0-701 – Objective 2.5**

## Overview
Hardening is the process of reducing the attack surface of a system by removing unnecessary functionality, applying secure configurations, and implementing protective controls. This video covers a comprehensive set of system hardening techniques that security professionals apply to endpoints, servers, and network devices.

## Key Topics Covered

### What Is System Hardening?
- Configuring a system to **minimize its attack surface**.
- Remove or disable everything that isn't needed; secure everything that remains.
- Based on the principle of **least functionality** — a system should only do what it's designed to do.
- Hardening guides: **CIS Benchmarks**, **DISA STIGs (Security Technical Implementation Guides)**.

### Operating System Hardening

#### Remove Unnecessary Software and Services
- Uninstall applications not required for the system's function.
- Disable services and daemons that aren't needed (e.g., Telnet, FTP, SNMP, finger, rsh).
- Every running service is a potential vulnerability — reduce the count.
- **Minimal OS installations** – Use minimal/core OS installations that include only what's needed.

#### Apply All Security Patches
- Keep the OS fully patched.
- Automate patching where appropriate; verify patch deployment.

#### Configure Secure User Accounts
- Disable or rename the default administrator account (Windows).
- Disable the root account for direct login (Linux); use `sudo`.
- Remove guest accounts.
- Enforce strong password policies.
- Implement account lockout.

#### File System Permissions
- Apply least-privilege permissions to files and directories.
- Ensure sensitive files (config files, keys) are not world-readable.
- Use separate OS accounts for different services.

#### Enable and Configure Firewalls
- Enable host-based firewall on all systems.
- Block all unnecessary inbound and outbound connections.
- Log firewall activity.

#### Disable Unnecessary Protocols
- Remove IPv6 if not used.
- Disable protocols like NetBIOS, LLMNR (Link-Local Multicast Name Resolution) that can be exploited for MITM attacks.
- Disable SMBv1 (used in EternalBlue/WannaCry).

### Endpoint Hardening

#### Endpoint Protection Platforms (EPP)
- Antivirus, anti-malware, and endpoint protection.
- Signature-based + heuristic + behavioral detection.
- Keep definitions and software updated.

#### EDR (Endpoint Detection and Response)
- Real-time monitoring, detection, and response.
- Provides visibility and control beyond traditional AV.

#### Application Control / Whitelisting
- Allow only approved applications to run.
- Windows Defender Application Control (WDAC) or AppLocker.

#### Full Disk Encryption
- Encrypt the full disk (BitLocker, FileVault, LUKS).
- Protects data if a device is lost or stolen.

#### Secure Boot
- Verify the bootloader's digital signature before loading.
- Prevents bootkits and rootkits from persisting in the boot process.
- Requires UEFI.

#### Disable Autorun/Autoplay
- Prevent automatic execution of code from USB drives and optical media.
- Reduces the risk of removable media attacks.

#### Screen Lock / Automatic Timeout
- Require password/PIN to unlock after inactivity.
- Short timeout periods limit the window of opportunity for physical access attacks.

### Network Device Hardening

#### Change Default Credentials
- Immediately change default usernames and passwords on all network devices.
- Use unique, strong passwords or certificate-based authentication.

#### Disable Unused Ports and Interfaces
- Disable switch ports that aren't connected to devices.
- Disable unused management interfaces (HTTP management on routers — use HTTPS only).

#### Use Secure Protocols
- Replace Telnet with SSH.
- Replace HTTP management with HTTPS.
- Use SNMPv3 (authenticated and encrypted) instead of SNMPv1/v2 (clear-text community strings).
- Replace FTP with SFTP or FTPS.

#### Out-of-Band Management
- Use a separate, dedicated management network for administering network devices.
- Management traffic doesn't share the production network.
- If the production network is compromised, the management plane remains protected.

#### Network Device Firmware Updates
- Keep router, switch, and firewall firmware current.

#### Port Security (Switch Port Security)
- Limit the number of MAC addresses allowed on a switch port.
- If an unauthorized device connects, the port shuts down.
- Prevents rogue device connection and some MAC flooding attacks.

### Server Hardening

#### Reduce Installed Roles and Features
- Install only the server roles needed for the server's purpose.
- A web server doesn't need a database engine; a file server doesn't need IIS.

#### Web Server Hardening
- Remove default/sample pages and scripts.
- Disable directory listing.
- Remove version information from HTTP headers (don't reveal server software version).
- Implement HTTPS only; redirect HTTP to HTTPS.
- Configure HSTS.

#### Database Server Hardening
- Remove default accounts and sample databases.
- Apply least privilege to database accounts.
- Disable xp_cmdshell on SQL Server (allows OS command execution from SQL).
- Enable auditing/logging.

### Application Hardening

#### Input Validation
- Validate and sanitize all user input (SQL injection, XSS prevention).

#### Error Handling
- Never display detailed error messages to users; log them server-side.

#### Disable Debug Mode in Production
- Debug mode exposes sensitive information.

#### HTTP Security Headers
- `X-Frame-Options`: Prevent clickjacking.
- `Content-Security-Policy (CSP)`: Prevent XSS.
- `Strict-Transport-Security (HSTS)`: Enforce HTTPS.
- `X-Content-Type-Options`: Prevent MIME sniffing.

### Configuration Baselines and CIS Benchmarks
- **CIS (Center for Internet Security) Benchmarks** – Free, detailed hardening guides for virtually every OS, application, and device type.
  - Levels 1 and 2: Level 1 is low-impact minimum; Level 2 is more restrictive.
- **DISA STIGs** – US Department of Defense hardening guides, often more restrictive than CIS.
- Automated tools (CIS-CAT, OpenSCAP) audit systems against these benchmarks and report compliance.

### Regular Hardening Reviews
- Configurations drift over time — users make changes, software is installed.
- Regularly re-audit systems against baselines.
- Continuous compliance monitoring.

## Why This Topic Matters
Hardening is tested throughout Security+ in both direct questions ("Which hardening technique would prevent X?") and scenario questions. Key concepts: removing unnecessary software/services, secure protocols vs. insecure ones (SSH vs. Telnet, SNMPv3 vs. v1/v2, HTTPS vs. HTTP), CIS Benchmarks as the hardening standard reference, full disk encryption, Secure Boot, application whitelisting, and host-based firewalls. The CIS Benchmarks and DISA STIGs are the industry-standard hardening references — know what they are.
