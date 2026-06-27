# Asset Management
**Professor Messer – CompTIA Security+ SY0-701 – Objective 4.2**

## Overview
Asset management is the systematic process of identifying, documenting, and managing all IT assets throughout their lifecycle — from procurement to disposal. You can't secure what you don't know you have. This video covers asset inventory, classification, lifecycle management, and how asset management enables better security decisions.

## Key Topics Covered

### Why Asset Management Matters for Security
- **"You can't secure what you don't know you have."**
- Unknown assets (shadow IT, forgotten servers, old laptops) are attack surface that's not being monitored or patched.
- Asset inventory is the foundation for: vulnerability management, patch management, configuration management, incident response.
- Compliance requirements (PCI-DSS, HIPAA, ISO 27001) often require comprehensive asset inventories.

### Asset Types

#### Hardware Assets
- Computers, laptops, servers, mobile devices.
- Network infrastructure: routers, switches, firewalls, APs.
- Peripherals: printers, scanners, projectors.
- Storage devices: NAS, SAN, tape libraries.
- IoT devices, cameras, HVAC systems.
- Physical media: USB drives, CDs, hard drives.

#### Software Assets
- Operating systems and licenses.
- Application software and licenses.
- Firmware.
- Cloud subscriptions and SaaS licenses.
- Open-source software components.

#### Data Assets
- Databases and data stores.
- File repositories.
- Cloud storage buckets.
- Backup repositories.

### Asset Inventory

#### Hardware Inventory Methods
- **Manual inventory:** Physical walkthrough and documentation. Time-consuming; prone to error; quickly outdated.
- **Network scanning:** Automated discovery using tools like Nmap, Nessus, or asset management platforms.
  - Active scanning: Send probes to discover hosts.
  - Passive scanning: Monitor network traffic to identify devices.
- **Agents:** Install software on endpoints that reports hardware/software inventory back to a management platform.
- **DHCP server logs:** Track which MAC addresses have received IPs.
- **MDM:** Provides inventory of managed mobile devices.

#### Software Inventory Methods
- **Agent-based:** Software agent on each system reports installed applications.
- **Network-based:** Scan endpoints remotely for installed software.
- **Application management tools:** SCCM (Microsoft), Jamf (Apple), Ivanti, PDQ Inventory.

#### CMDB (Configuration Management Database)
- A central repository tracking all IT assets and their relationships.
- Not just a spreadsheet — tracks: hardware specs, software, configurations, relationships (which server does this application run on?), owners, locations, lifecycle status.
- Feeds into: change management, incident management, patch management.
- **ITIL (IT Infrastructure Library)** defines CMDB as a core IT service management component.

### Asset Classification

#### By Criticality
- **Critical:** A failure or breach would have severe business impact. Examples: payment processing servers, authentication systems, production databases.
- **High:** Significant impact if compromised. Examples: file servers, email servers, financial systems.
- **Medium:** Moderate impact. Examples: internal web apps, departmental tools.
- **Low:** Minimal impact. Examples: test systems, dev environments.

#### By Data Sensitivity
- Assets that store or process sensitive data (PII, PHI, financial data) require higher security controls.
- Data classification (covered in 3.3) applies to the assets that handle that data.

### Asset Lifecycle Management

#### Procurement / Acquisition
- Security requirements defined during vendor selection.
- Verify hardware hasn't been tampered with (supply chain concerns).
- Vendor assessment for security practices.
- Software procurement: Verify software comes from legitimate, official sources.

#### Deployment / Onboarding
- Apply security baseline/golden image before deployment.
- Register in CMDB.
- Tag with asset ID (physical label or asset management tag).
- Assign an owner.

#### Operations / Maintenance
- Patch management: Keep assets updated.
- Configuration management: Monitor and enforce baseline.
- License management: Track software licenses; ensure compliance.
- Regular re-assessment: Verify inventory accuracy.

#### Decommissioning / Disposal
- **Data sanitization before disposal:**
  - Clear (overwrite), Purge (degauss), or Destroy (physical).
  - Follow NIST SP 800-88 guidelines.
- **Hardware disposal:**
  - Asset tracking: Remove from CMDB.
  - Certificates of destruction from disposal vendors.
  - For drives: Shredding or degaussing.
- **Software:** Uninstall licenses for reuse or deactivate subscriptions.
- **Security concerns:** Improper disposal = data breach risk.

### Tracking and Tagging Assets

#### Asset Tags
- Physical labels (barcode, QR code, RFID) on hardware.
- Connected to the CMDB record.
- Enables physical audits — scan the tag to look up the asset record.

#### RFID / GPS Tracking
- RFID tags: Track assets within a facility passively.
- GPS: Track mobile equipment (company vehicles, portable computing).
- Useful for detecting equipment that has been moved or removed without authorization.

#### Software Licensing Management
- Track licenses to ensure compliance (avoid license audits and penalties).
- Identify unused licenses (software asset optimization).
- SAM (Software Asset Management) tools: Flexera, Snow Software.

### Mobile Asset Management
- MDM provides inventory, remote management, and security for mobile devices.
- BYOD complicates asset management — personal devices may access corporate data.
- MAM (Mobile Application Management) manages apps without full device management.

### Shadow IT
- IT assets and services deployed without IT knowledge or approval.
- **Risk:** No security controls; no patching; no visibility; data may be stored outside approved systems.
- **Detection:** Network scanning; cloud access security brokers (CASB) for cloud apps.
- **Response:** Education; official alternatives for common shadow IT needs; enforcement.

## Why This Topic Matters
Asset management is foundational to security operations and is tested on Security+. Key exam concepts: the CMDB (central repository for all assets and their relationships), hardware and software inventory methods, data sanitization before disposal (NIST SP 800-88), asset tagging and tracking, shadow IT risks, and how asset management enables patch management and vulnerability programs. A recurring exam theme: you can't manage what you can't see.
