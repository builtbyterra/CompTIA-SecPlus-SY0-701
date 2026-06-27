# Operating System Vulnerabilities
**Professor Messer – CompTIA Security+ SY0-701 – Objective 2.3**

## Overview
Operating systems are massive, complex software systems with millions of lines of code. This complexity inevitably introduces vulnerabilities that attackers exploit. This video covers the major categories of OS vulnerabilities and the strategies organizations use to manage and mitigate them.

## Key Topics Covered

### Why OS Vulnerabilities Are Critical
- The OS is the foundation that all applications run on.
- A vulnerability in the OS can affect every application and user on the system.
- OS processes often run with high privileges — a successful exploit can result in full system compromise.
- OS vulnerabilities are highly sought-after by attackers and nation-states.

### Categories of OS Vulnerabilities

#### Unpatched Vulnerabilities
- Software vendors discover and fix bugs regularly, releasing patches.
- Systems that haven't applied available patches remain vulnerable to known exploits.
- **CVE (Common Vulnerabilities and Exposures)** system assigns identifiers to known vulnerabilities.
- **CVSS (Common Vulnerability Scoring System)** rates severity (0-10 scale).
- Critical CVEs (CVSS 9.0+) should be patched within 24-72 hours in high-security environments.

#### End-of-Life (EOL) / Unsupported OS
- When an OS reaches end-of-life, the vendor stops releasing security patches.
- Any new vulnerabilities discovered are permanent — they will never be fixed.
- Running EOL systems is one of the highest-risk situations in IT security.
- **Examples:** Windows XP (EOL 2014), Windows 7 (EOL 2020), Windows Server 2008 (EOL 2020).
- **Common in:** Industrial control systems, healthcare, embedded devices — systems that can't be easily updated.
- **Mitigations when replacement isn't possible:** Network isolation, strict firewall rules, enhanced monitoring, compensating controls.

#### Zero-Day Vulnerabilities
- Vulnerabilities that are unknown to the vendor — no patch exists yet.
- "Zero days" = zero days of warning for defenders.
- Extremely dangerous; no patch available.
- Heavily traded on black markets; nation-states stock zero-days as cyberweapons.
- Defenses: Defense-in-depth, behavioral detection, network segmentation (limit blast radius).

#### Privilege Escalation Vulnerabilities
- Bugs that allow a user to gain higher privileges than intended.
- **Local privilege escalation (LPE):** Escalate from standard user to admin/root.
- **Vertical escalation:** Low-privilege → high-privilege.
- **Horizontal escalation:** Standard user accesses another user's resources.
- **Examples:** Kernel exploits, SUID bit misconfigurations, weak service permissions in Windows.

#### Kernel Vulnerabilities
- The kernel is the core of the OS; runs with highest privilege (ring 0).
- Kernel exploits provide complete control over the system.
- **rootkits** often exploit kernel vulnerabilities to hide malware from the OS.

#### Driver Vulnerabilities
- Hardware drivers run in kernel mode — driver bugs can lead to system-level exploitation.
- **Bring Your Own Vulnerable Driver (BYOVD):** Attackers load a legitimate but vulnerable driver to exploit it and gain kernel access.

### OS-Specific Attack Surfaces

#### Windows
- **Registry:** Malware modifies registry for persistence, configuration tampering.
- **Active Directory:** Domain-joined systems — AD vulnerabilities can compromise the entire domain.
- **SMB (Server Message Block):** File sharing protocol; EternalBlue exploit (used in WannaCry) exploited SMB.
- **NTLM / Kerberos:** Authentication protocols targeted for pass-the-hash, pass-the-ticket attacks.
- **WMI and PowerShell:** Living-off-the-land attack tools abused for malware execution.

#### Linux/Unix
- **SUID/SGID misconfigurations:** Binaries with SUID bit run as root; if exploitable, lead to privilege escalation.
- **Sudo misconfigurations:** Overly permissive sudo rules allow privilege escalation.
- **Cron jobs:** Insecure cron job scripts can be modified for persistence.
- **Kernel exploits:** Dirty COW, Dirty Pipe — Linux kernel race condition vulnerabilities.

### Patch Management
The primary defense against known OS vulnerabilities:
1. **Inventory** – Know what OS versions are deployed (CMDB/asset management).
2. **Monitor** – Subscribe to vendor security advisories (Microsoft Patch Tuesday, Red Hat errata).
3. **Test** – Test patches in a non-production environment before broad deployment.
4. **Deploy** – Roll out patches using WSUS (Windows), SCCM, Ansible, Jamf, or similar tools.
5. **Verify** – Confirm patches were applied successfully.
6. **Document** – Record patch status for compliance and audit purposes.

### Compensating Controls When Patching Isn't Possible
- **Network segmentation / isolation** – Isolate vulnerable systems on a separate VLAN.
- **Virtual patching / IPS signatures** – IDS/IPS can detect and block exploit attempts even without a patch.
- **Enhanced monitoring** – More aggressive logging and alerting for vulnerable systems.
- **Application whitelisting** – Only allow known-good processes to run.
- **Firewall rules** – Block network paths that the vulnerability relies on.

## Why This Topic Matters
OS vulnerabilities are tested across multiple Security+ objectives. Key concepts: EOL systems (no more patches = permanent risk), zero-day (no patch exists yet), privilege escalation (vertical vs. horizontal), and the patch management lifecycle. The exam may present scenarios asking why running an unsupported OS is risky or which control compensates when patching isn't feasible.
