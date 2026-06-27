# Secure Baselines
**Professor Messer – CompTIA Security+ SY0-701 – Objective 4.1**

## Overview
A secure baseline is a minimum set of security configurations that all systems of a given type must meet before being deployed into a production environment. This video covers what secure baselines are, how they're established, maintained, and verified, and why they're fundamental to consistent security across an organization.

## Key Topics Covered

### What Is a Secure Baseline?
- A **documented set of security configurations** that represents the minimum acceptable security posture for a given system type.
- A starting point that ensures all deployed systems meet a consistent, known-good security standard.
- **Examples:**
  - "All Windows workstations must have: disk encryption enabled, AV installed, firewall enabled, automatic updates on, no guest accounts."
  - "All Linux web servers must have: only required services running, SSH key-based auth only, fail2ban installed, AIDE for file integrity monitoring."
- Baselines prevent inconsistency — without them, different admins configure systems differently, creating unpredictable security postures.

### Sources for Secure Baselines

#### CIS Benchmarks (Center for Internet Security)
- Free, community-developed hardening guidelines for hundreds of systems and applications.
- **Two levels:**
  - **Level 1:** Basic security recommendations that don't significantly affect functionality. Suitable for most environments.
  - **Level 2:** More restrictive; may impact usability; for high-security environments.
- Available for: Windows, Linux, macOS, Docker, Kubernetes, cloud platforms (AWS, Azure, GCP), network devices, browsers, etc.
- CIS Benchmarks are the most commonly cited baseline reference on the Security+ exam.

#### DISA STIGs (Security Technical Implementation Guides)
- US Department of Defense hardening standards.
- More restrictive than CIS Level 2.
- Required for US government and DoD systems.
- Free and publicly available from the DoD Cyber Exchange.

#### NIST SP 800-53
- Security and privacy controls for federal information systems.
- Very comprehensive; used as a risk management framework.

#### Vendor Security Guides
- Microsoft Security Compliance Toolkit.
- Apple macOS Security Configuration Guide.
- Vendor-provided baseline configurations.

### Establishing a Secure Baseline

#### Step 1: Define the Scope
- Which system types need baselines? (Workstations, servers, network devices, cloud configurations, mobile devices.)
- What is the appropriate baseline for each type? (Based on function and data sensitivity.)

#### Step 2: Select the Reference Standard
- Choose an appropriate baseline (CIS Benchmark, STIG, internal policy).
- Select the appropriate level (CIS Level 1 vs. Level 2).

#### Step 3: Customize for the Organization
- The baseline may need adaptation for specific business needs.
- Document any deviations and the business justification.
- Deviations should be reviewed and approved through a formal process.

#### Step 4: Create Golden Images / Templates
- Apply the baseline settings to a system image.
- **Golden image:** A clean, configured, patched OS image used as the starting point for all new deployments.
- Ensures every new system starts from the same secure baseline.

#### Step 5: Deploy and Enforce
- Deploy systems from the golden image.
- Use configuration management tools to enforce baseline settings continuously.
- **Tools:** Group Policy (Windows), Ansible, Puppet, Chef, SaltStack.

### Maintaining Baselines

#### Configuration Drift
- Over time, systems deviate from the established baseline due to:
  - Admin changes.
  - Software installations.
  - Troubleshooting modifications that were never reversed.
  - Application of non-standard patches.
- **Configuration drift = security risk** — systems are no longer in the known-good state.
- Must be detected and corrected.

#### Continuous Compliance Monitoring
- Regularly compare actual system configurations to the baseline.
- **Tools:**
  - **OpenSCAP:** Open-source compliance scanner; supports SCAP (Security Content Automation Protocol) content.
  - **CIS-CAT Pro/Lite:** CIS's own assessment tool.
  - **Nessus:** Vulnerability/configuration scanner with policy compliance checks.
  - **Qualys:** Cloud-based vulnerability and compliance management.
  - **Configuration management tools (Puppet/Ansible):** Can report and enforce configuration drift.
- Produce reports showing compliant vs. non-compliant systems.
- Alert on drift in real time.

#### Automated Remediation
- Automatically return drifted systems to baseline when deviations are detected.
- Configuration management tools (Puppet, Ansible) can continuously enforce the desired state.

### Baseline in the Context of Hardening

#### Baseline vs. Hardening
- **Baseline:** A minimum acceptable security level — the floor.
- **Hardening:** The process of reaching and exceeding the baseline through systematic security configuration.
- Hardening produces baselines; baselines define what hardening must achieve.

### Baseline for Different System Types

#### Workstation Baseline (Example Requirements)
- OS fully patched.
- Disk encryption (BitLocker).
- AV/EDR installed and running.
- Host-based firewall enabled.
- Screen lock active (5-15 minute timeout).
- No local admin accounts (except for IT administration).
- USB access restricted.
- Automatic updates enabled.

#### Server Baseline (Example Requirements)
- Minimal OS installation (no unnecessary roles/features).
- All services running are documented and justified.
- All patches current.
- SSH key-based auth only (no password SSH).
- Firewall limiting inbound connections to required ports only.
- Logging enabled and forwarding to SIEM.
- File integrity monitoring.

#### Network Device Baseline
- No default credentials.
- SSH only (no Telnet).
- SNMPv3 only.
- Unused ports/interfaces disabled.
- Out-of-band management configured.
- Syslog forwarding to SIEM.
- Firmware current.

## Why This Topic Matters
Secure baselines are a core element of security operations and are tested on Security+. Key exam concepts: what a baseline is (minimum security configuration), CIS Benchmarks as the primary reference (Level 1 vs. Level 2), DISA STIGs for government/DoD, configuration drift (systems deviating from baseline over time), and the tools used to assess and enforce baseline compliance (OpenSCAP, CIS-CAT, Ansible/Puppet). The exam may present a scenario about inconsistent configurations and ask which process or tool addresses it.
