# Misconfiguration Vulnerabilities
**Professor Messer – CompTIA Security+ SY0-701 – Objective 2.3**

## Overview
Misconfigurations are one of the most common and preventable causes of security breaches. They occur when systems, applications, or services are deployed with insecure default settings, incomplete hardening, or incorrect access permissions. This video covers the major types of misconfiguration vulnerabilities and strategies to prevent them.

## Key Topics Covered

### What Is a Misconfiguration Vulnerability?
- A security weakness caused by **incorrect, incomplete, or default system settings** rather than a software bug.
- Often easier to exploit than zero-days — the vulnerability is in how something is set up, not in the code itself.
- Listed in **OWASP Top 10** as a perennial security risk.
- Can affect networks, applications, cloud services, databases, operating systems, and security tools.

### Open Permissions and Overly Permissive Access

#### Excessive User Privileges
- Granting users more access than they need violates the **principle of least privilege**.
- Example: A developer account with admin rights to the production database.
- If compromised, the account's excessive privileges maximize the damage.

#### World-Readable/Writable Files and Directories
- Files with `777` permissions (readable and writable by everyone) on Linux servers.
- Public write access to web directories allows attackers to upload malicious files.

#### Open Cloud Storage
- S3 buckets, Azure Blob containers, or GCS buckets set to public access.
- Sensitive data (credentials, PII, backups) exposed to the entire internet.
- Responsible for numerous high-profile data breaches.

#### Improperly Configured ACLs
- Firewall rules too permissive (allow all from anywhere).
- Database servers directly accessible from the internet.
- Internal services exposed without authentication.

### Default Credentials
- Many devices and applications ship with default usernames and passwords:
  - `admin/admin`, `admin/password`, `cisco/cisco`, `root/root`
- Attackers scan the internet (using Shodan, Censys) for devices using default credentials.
- **Affected devices:** Routers, switches, printers, IoT devices, cameras, NAS devices, management interfaces.
- **Defense:** Change default credentials immediately upon deployment; never use defaults in production.

### Open Ports and Unnecessary Services

#### Unnecessary Open Ports
- Every open port is a potential attack surface.
- Services left running but not used (FTP, Telnet, SNMP, SMB) are attack targets.
- **Principle of least functionality:** Disable or remove all services, protocols, and ports not required for the system's purpose.

#### Unprotected Admin/Management Interfaces
- Administrative interfaces (SSH, RDP, web admin panels) left accessible from the internet.
- **Example:** An internet-facing router with SSH open on port 22, allowing brute-force attacks.
- **Defense:** Restrict admin access to trusted IPs, use VPN for remote administration, change default admin ports (security through obscurity as an additional layer).

### Unsecured Protocols

#### Clear-Text Protocols Still in Use
- **Telnet** (instead of SSH), **FTP** (instead of SFTP/FTPS), **HTTP** (instead of HTTPS), **SNMPv1/v2** (instead of SNMPv3), **RDP** without Network Level Authentication.
- Traffic sent in cleartext can be intercepted and read by anyone on the network path.
- **Defense:** Replace with encrypted equivalents.

### Application Misconfiguration

#### Debug Mode Left On
- Web applications running in debug mode in production expose:
  - Stack traces revealing code structure and variable values.
  - Internal configuration details (database connection strings, API keys).
  - Verbose error messages aiding attacker reconnaissance.
- **Defense:** Always disable debug mode in production.

#### Directory Listing Enabled
- Web server configured to list all files in a directory when no index file is present.
- Exposes file structure, config files, backup files, and sensitive data.
- **Defense:** Disable directory listing in web server configuration.

#### Sample/Default Files and Pages Left on Servers
- Web servers (IIS, Apache) often install sample pages and scripts.
- These may contain vulnerabilities or expose server information.
- **Defense:** Remove all sample/default files before deploying to production.

#### Insecure CORS Configuration
- CORS (Cross-Origin Resource Sharing) controls which external domains can make requests to an API.
- `Access-Control-Allow-Origin: *` allows any website to make requests to the API.
- **Defense:** Restrict CORS to only trusted, necessary origins.

### Cloud Misconfiguration (Key Examples)

- **Unrestricted inbound/outbound security groups** – Allow all traffic.
- **Logging disabled** – CloudTrail, Azure Monitor, GCP Audit Logs turned off.
- **MFA not required** for cloud console access.
- **Overly permissive IAM roles** – Full admin access given to services that only need read access.

### Infrastructure Misconfiguration

#### Network Devices
- Routers/switches with default credentials, SNMP community strings set to "public" or "private."
- Unnecessary services enabled on network devices.

#### Wireless Networks
- Open Wi-Fi networks without encryption.
- WEP or weak WPA configured.
- SSID broadcasting internal network names.
- Default Wi-Fi passwords not changed.

### Defenses Against Misconfiguration

1. **Hardening guides** – CIS Benchmarks, STIG (Security Technical Implementation Guides) provide specific hardening configurations for common systems.
2. **Configuration baselines** – Define the desired secure configuration and enforce it.
3. **Automated compliance scanning** – Tools like OpenSCAP, CIS-CAT, Nessus check configurations against baselines continuously.
4. **Infrastructure as Code (IaC)** – Define infrastructure in code (Terraform, Ansible) with security settings built in; reviewed and version-controlled.
5. **Change management** – Formalized process prevents unauthorized configuration changes.
6. **Regular audits** – Periodically review configurations for drift from baselines.
7. **Cloud Security Posture Management (CSPM)** – Continuously monitors cloud configurations for misconfigurations.
8. **Principle of least privilege / least functionality** – Start closed/restricted, open only what's needed.

## Why This Topic Matters
Misconfiguration vulnerabilities are one of the most tested Security+ topics because they are extremely common in real-world environments. The OWASP Top 10 includes Security Misconfiguration as a top category. Exam questions may describe a scenario (e.g., a server with unnecessary services running, default credentials unchanged, debug mode enabled) and ask you to identify the vulnerability type or appropriate defense. Know the CIS Benchmarks and STIG as hardening resources.
