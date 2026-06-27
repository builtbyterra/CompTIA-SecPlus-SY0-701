# Hardening Targets
**Professor Messer – CompTIA Security+ SY0-701 – Objective 4.1**

## Overview
Different types of systems require different hardening approaches based on their function, operating environment, and capabilities. This video covers specific hardening techniques for mobile devices, workstations, switches, routers, cloud infrastructure, servers, and IoT/embedded systems.

## Key Topics Covered

### Mobile Device Hardening
- **MDM (Mobile Device Management):** Deploy, manage, and secure mobile devices at scale. Enforce security policies remotely.
- **Screen lock:** Require PIN/biometric; short inactivity timeout.
- **Full device encryption:** Enabled by default on modern iOS/Android; verify it's not disabled.
- **Biometric authentication:** Fingerprint, Face ID — more convenient than PIN; increases compliance.
- **Remote wipe capability:** Ensure devices can be wiped remotely if lost/stolen.
- **Application management (MAM):** Control which apps can be installed; prevent sideloading.
- **Containerization:** Separate corporate apps and data from personal data (Samsung Knox, Microsoft Intune App Protection).
- **OS version enforcement:** Require minimum OS version; deny access to outdated systems.
- **Jailbreak/root detection:** Detect compromised devices; deny corporate resource access.
- **Network connection policies:** Require VPN when off-premises; restrict which networks can be used.

### Workstation Hardening
- **Remove unnecessary software:** Uninstall applications not needed for the user's role.
- **Disable unnecessary services:** Reduce attack surface.
- **Apply OS patches:** Keep fully updated; automate where possible.
- **Endpoint protection:** AV/EDR installed and running.
- **Host-based firewall:** Enabled; restrict unnecessary inbound connections.
- **Full disk encryption:** BitLocker on Windows; FileVault on macOS.
- **Screen lock:** Auto-lock after 5-15 minutes; require password to unlock.
- **Local admin restrictions:** Standard users should not be local admins. Privilege elevation via UAC or `sudo`.
- **USB/removable media controls:** Disable or restrict USB access; prevent data exfiltration via removable media.
- **Application whitelisting:** Only allow approved applications to execute.
- **BIOS/UEFI password:** Prevent boot configuration changes; enable Secure Boot.

### Switch Hardening
- **Change default credentials:** Immediately upon deployment.
- **Disable unused ports:** Administratively shut down ports with no devices connected.
- **Port security:** Limit MAC addresses per port; detect unauthorized devices.
- **VLAN configuration:** Proper VLAN segmentation; disable unused VLANs.
- **Disable VTP (VLAN Trunking Protocol) or use VTP version 3:** Prevent VLAN configuration from being overwritten by rogue switches.
- **Enable STP security features:**
  - **PortFast** (access ports only — skip STP states): Enable only on access ports.
  - **BPDU Guard:** Disable a port if it receives STP BPDUs (access ports shouldn't receive BPDUs — indicates a rogue switch).
  - **Root Guard:** Prevent unauthorized switches from becoming root bridge.
- **DHCP Snooping:** Trusted vs. untrusted ports to prevent rogue DHCP servers.
- **Dynamic ARP Inspection:** Prevent ARP spoofing.
- **Enable SSH (disable Telnet):** Encrypt management traffic.
- **SNMPv3:** Use authenticated, encrypted SNMP.
- **Syslog:** Forward logs to central log server.
- **Out-of-band management:** Dedicated management VLAN or separate management port.

### Router Hardening
- **Change default credentials.**
- **Disable unused interfaces:** No active interface = no attack vector on that interface.
- **Disable unused services:** HTTP management (use HTTPS only), finger, CDP (be selective), BOOTP.
- **SSH only:** Disable Telnet access.
- **Control plane protection (CoPP):** Rate-limit traffic destined for the router's CPU; prevent DoS against the router itself.
- **Route filtering:** Only accept routing updates from known, trusted neighbors (authentication on OSPF/BGP/EIGRP).
- **ACLs:** Filter traffic at the router level.
- **Log and monitor:** Syslog forwarding; SNMP monitoring.

### Cloud Infrastructure Hardening
- **Principle of least privilege for IAM:** Minimum permissions for users, services, and roles.
- **MFA for all accounts:** Especially cloud console/root accounts.
- **Enable logging:** CloudTrail (AWS), Azure Monitor, GCP Cloud Audit Logs.
- **Private by default storage:** No public S3 buckets unless explicitly required; SCPs (Service Control Policies) to prevent public access.
- **Network security groups:** Restrict traffic to only necessary ports and sources.
- **Disable root account:** Use IAM roles/users; lock root account credentials and MFA.
- **Infrastructure as Code with security gates:** IaC templates reviewed for misconfigurations before deployment (tools: Checkov, Terraform Sentinel).
- **CSPM (Cloud Security Posture Management):** Continuous scanning for misconfigurations.
- **Resource quotas:** Limit what can be created; prevent runaway costs from compromise.

### Server Hardening
- **Minimal OS:** Install only required roles and features.
- **Patch management:** Apply all patches promptly.
- **Service accounts:** Use dedicated, least-privilege accounts for services; not local or domain admin.
- **Disable default accounts:** Local administrator account (rename or disable).
- **Strong password policies and MFA** for privileged accounts.
- **Auditing and logging:** Enable all relevant audit logs; forward to SIEM.
- **File integrity monitoring (FIM):** Monitor critical system files for unauthorized changes.
- **Web server hardening:** Remove default pages, disable directory listing, hide version info, enforce HTTPS.
- **Database server hardening:** Remove sample databases, disable xp_cmdshell (SQL Server), least privilege on DB accounts.

### IoT / Embedded System Hardening
- **Change default credentials** immediately.
- **Network segmentation:** IoT devices on isolated VLAN with restricted internet access.
- **Apply firmware updates** when available.
- **Disable unused features:** Disable Telnet, UPnP, and other unused services.
- **Monitor traffic:** Baseline normal IoT traffic; alert on anomalies.
- **Physical security:** Prevent physical access and tampering.
- **End-of-life management:** Decommission devices that no longer receive security updates.
- **Procurement policy:** Only purchase IoT devices with security update commitments.

### RTOS / Industrial System Hardening
- **Network isolation:** Air gap or strict firewall separation from IT networks.
- **Minimal connectivity:** Only the network connections absolutely required for operation.
- **Patch carefully:** Test patches extensively before applying (patching an ICS can affect production).
- **Virtual patching via IPS:** Block known exploits at the network level without patching the system.
- **Compensating controls:** When patching is impossible, compensate with network controls, monitoring, and physical security.

## Why This Topic Matters
Hardening targets is a broad category on Security+ requiring knowledge of specific controls for each system type. Key exam concepts: MDM controls for mobile (remote wipe, jailbreak detection, containerization), workstation hardening (disk encryption, AV, least admin), switch hardening (BPDU Guard, DHCP snooping, DAI), cloud hardening (MFA, logging, private storage), and IoT hardening (change defaults, network segmentation, firmware updates). Scenario questions will describe a system type and ask what hardening step is most appropriate.
