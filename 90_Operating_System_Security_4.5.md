# Operating System Security
**Professor Messer – CompTIA Security+ SY0-701 – Objective 4.5**

## Overview
Operating system security involves configuring, hardening, and maintaining OS environments to resist attack. This video covers OS hardening principles, security features built into modern operating systems, patch management, and how to reduce the attack surface of Windows and Linux systems.

## Key Topics Covered

### OS Security Fundamentals
- The OS is the foundation of every system — compromise the OS and everything running on it is compromised.
- Default OS configurations are often not secure — designed for ease of use, not security.
- **Security hardening:** The process of configuring an OS to minimize its attack surface.
- Goal: Reduce the number of ways an attacker can exploit the system.

### Patch Management
- The single most impactful OS security control — keeps known vulnerabilities from being exploitable.
- **Patch types:**
  - Security patches: Fix specific vulnerabilities.
  - Cumulative updates: Bundle multiple patches together.
  - Service packs: Large bundled updates (more common historically).
  - Hotfixes: Emergency patches for critical vulnerabilities.
- **Patch cycle:** Microsoft releases patches on Patch Tuesday (second Tuesday of each month).
- Apply patches promptly — most exploits in the wild target known, patched vulnerabilities.
- **Testing:** Test patches before broad deployment to prevent breaking applications.

### Reducing Attack Surface

#### Remove Unnecessary Software and Services
- Every installed application and running service is a potential attack vector.
- Uninstall: Applications not needed for the system's function.
- Disable: Services not required (e.g., Telnet, FTP server, print spooler on non-print servers).
- **Windows:** Use Server Manager roles/features; disable services via services.msc.
- **Linux:** Use systemctl disable; remove packages with apt/yum.

#### Close Unnecessary Ports
- Open ports advertise available services to attackers.
- Verify with netstat or nmap which ports are listening.
- Configure host-based firewall (Windows Firewall, iptables/nfw) to block unused ports.
- Principle: If it doesn't need to be open, close it.

#### Remove Default Accounts
- Default accounts (especially with known default passwords) are prime targets.
- **Windows:** Rename or disable the built-in Administrator account.
- **Linux:** Disable direct root login via SSH (PermitRootLogin no in sshd_config).
- Change or disable default service accounts.
- Remove guest accounts.

### Windows-Specific Security Features

#### Windows Defender (Microsoft Defender Antivirus)
- Built-in antivirus and anti-malware protection.
- Real-time protection, cloud-delivered signatures.
- Microsoft Defender for Endpoint extends this with EDR capabilities.

#### Windows Firewall (Windows Defender Firewall)
- Host-based firewall built into all Windows versions.
- Configurable per network profile: Domain, Private, Public.
- Managed via Group Policy in enterprise environments.

#### BitLocker
- Full disk encryption built into Windows Pro/Enterprise.
- Protects data if the physical drive is removed or the device is stolen.
- Uses TPM for key storage; can require PIN for additional protection.

#### User Account Control (UAC)
- Prompts for elevation when administrator privileges are needed.
- Prevents malware from silently gaining admin rights.
- Standard users run with limited privileges; must explicitly approve elevation.

#### Windows Defender Credential Guard
- Uses virtualization-based security to protect credential hashes in memory.
- Protects against Mimikatz and pass-the-hash attacks.
- Requires UEFI Secure Boot and virtualization.

#### AppLocker / Windows Defender Application Control (WDAC)
- Application whitelisting — only allow approved applications to run.
- Prevents execution of unauthorized software and malware.
- Policy-based; configured via Group Policy.

#### Secure Boot (UEFI)
- Verifies that bootloader and OS are signed and untampered before loading.
- Prevents boot-level rootkits and bootkits.
- Requires UEFI firmware (not legacy BIOS).

#### Group Policy (GPO)
- Centrally manage security settings across all Windows systems in a domain.
- Configure: Password policies, account lockout, software restrictions, firewall rules, audit settings, encryption requirements.
- **Security baselines:** Microsoft provides security baseline GPO templates (CIS Benchmarks for Windows).

### Linux-Specific Security Features

#### File Permissions (DAC)
- Linux uses Discretionary Access Control: owner/group/other with read/write/execute permissions.
- **setuid/setgid bits:** Allow programs to run with elevated privileges — review carefully.
- Use chmod/chown to enforce least privilege on files and directories.

#### sudo
- Allows specific users to run specific commands as root without knowing the root password.
- Configured in /etc/sudoers.
- Logs all sudo usage — important for audit trail.
- Prefer sudo over direct root login.

#### SELinux (Security-Enhanced Linux)
- Mandatory Access Control (MAC) framework developed by NSA.
- Enforces fine-grained security policies on processes and files.
- **Modes:** Enforcing (blocks and logs violations), Permissive (logs only), Disabled.
- Limits damage from compromised processes — a compromised web server process can't access files outside its policy.
- Default on Red Hat-based systems (RHEL, CentOS, Fedora).

#### AppArmor
- MAC framework similar to SELinux; simpler to configure.
- Profile-based: Each application has a profile defining what it can access.
- Default on Debian/Ubuntu-based systems.

#### SSH Hardening
- Disable password authentication; use key-based authentication only.
- Disable root login: PermitRootLogin no.
- Change default port (security through obscurity, not real security).
- Use AllowUsers to restrict which accounts can SSH.
- Use fail2ban to block IPs with repeated failed login attempts.

#### auditd (Linux Audit System)
- Kernel-level audit logging for security events.
- Records: File access, system calls, authentication events, privilege escalation.
- Essential for compliance and incident investigation on Linux systems.

### Configuration Hardening Standards

#### CIS Benchmarks
- Center for Internet Security provides detailed hardening guides for Windows, Linux, cloud platforms.
- Level 1: Minimum security baseline; should not affect functionality.
- Level 2: Defense-in-depth; may impact usability.
- Free to download; widely used in industry.

#### DISA STIGs (Security Technical Implementation Guides)
- DoD hardening standards; very detailed and strict.
- Required for government and defense contractor systems.
- Available via the DISA STIG Viewer tool.

#### Security Baselines Automation
- **OpenSCAP:** Open-source tool to assess system compliance with SCAP benchmarks.
- **Ansible/Puppet/Chef:** Configuration management tools to automatically apply and enforce security baselines.
- **GPO (Windows):** Enforce baseline settings across the domain.

### OS Monitoring
- Enable and review audit logs: Authentication events, privilege use, object access.
- Monitor for: New user accounts, privilege escalation, unusual scheduled tasks/cron jobs, new services.
- Host-based IDS (HIDS): Monitors file integrity and system activity on the endpoint.

## Why This Topic Matters
OS security is fundamental to Security+ and appears in many scenario questions. Key exam concepts: patch management as the top control, removing unnecessary services and software, Windows security features (BitLocker, UAC, Credential Guard, Secure Boot, AppLocker), Linux security features (SELinux, AppArmor, sudo, file permissions), CIS Benchmarks and STIGs as hardening standards, and Group Policy for centralized Windows management. Know the difference between DAC (traditional Linux permissions) and MAC (SELinux/AppArmor).
