# Segmentation and Access Control
**Professor Messer – CompTIA Security+ SY0-701 – Objective 2.5**

## Overview
Network segmentation and access control are foundational mitigation strategies that limit the blast radius of a security incident and prevent unauthorized lateral movement. This video explains how dividing networks and enforcing access policies reduces risk.

## Key Topics Covered

### Network Segmentation
Segmentation divides a network into smaller, isolated zones to contain threats and limit access.

#### Why Segment Networks?
- Limits **lateral movement** — even if an attacker compromises one segment, they can't freely move to others.
- Reduces the **blast radius** of a breach or infection.
- Allows different security policies for different zones.
- Improves **performance** by reducing broadcast domains.
- Supports **compliance** (e.g., PCI-DSS requires cardholder data to be isolated from other systems).

#### VLAN (Virtual Local Area Network)
- Logically separates network segments on the same physical infrastructure.
- Devices in different VLANs cannot communicate without routing through a firewall or router.
- **Example VLANs:**
  - VLAN 10: Corporate workstations
  - VLAN 20: Servers
  - VLAN 30: Guest Wi-Fi (completely isolated)
  - VLAN 40: IoT devices (printers, cameras)
  - VLAN 50: Management (network device administration)
- **Inter-VLAN routing:** Traffic between VLANs passes through a Layer 3 device (router/firewall) where security policies are enforced.

#### Physical Segmentation vs. Logical Segmentation
- **Physical:** Completely separate physical networks and hardware. Most secure but most expensive.
- **Logical (VLAN-based):** Same physical infrastructure, logically separated. Cost-effective but requires properly configured switches.

#### DMZ (Demilitarized Zone)
- A network segment placed **between the internet and the internal network**.
- Hosts public-facing services (web servers, email servers, DNS, FTP) that need to be accessible from the internet.
- Compromising a DMZ server doesn't give direct access to the internal network.
- **Typical setup:** Two firewalls (outer and inner) with the DMZ in between.

#### Micro-Segmentation
- Very granular segmentation — each application, workload, or even individual VM gets its own security zone.
- Policies applied at the workload level rather than the network level.
- Implemented in software-defined networking (SDN) and Zero Trust architectures.
- **Tools:** VMware NSX-T, Illumio, Guardicore.

### Screened Subnets
- Modern term for DMZ-like configurations.
- A subnet positioned between two firewall devices or firewall rule sets.
- Provides a buffer zone for public-facing services.

### Air Gap
- Complete physical isolation — a system with no network connection whatsoever.
- Used for the most sensitive systems (nuclear plant controls, classified government systems, industrial control systems).
- The only way to transfer data is physically (USB, optical disk) — which introduces other risks (Stuxnet spread through USB drives to air-gapped Iranian nuclear systems).

### Access Control Lists (ACLs)
- Rules that define what traffic is allowed or denied between network segments.
- **Network ACLs:** On routers, switches, and firewalls; filter traffic based on IP, port, protocol.
- **Host-based ACLs:** On operating systems; control what the local system can connect to.
- **Example:** Allow HTTP/HTTPS from the internet to DMZ web server; deny all other inbound traffic to DMZ; deny all traffic from DMZ to internal network except database queries on port 3306.

### Port-Based Access Control — 802.1X
- IEEE standard for **network access control at the port level**.
- Before a device can access the network, it must **authenticate**.
- **Components:**
  - **Supplicant:** The client device seeking access.
  - **Authenticator:** The network device (switch, WAP) that enforces authentication.
  - **Authentication Server:** RADIUS server that validates credentials.
- **Process:**
  1. Device connects to switch port.
  2. Switch blocks all traffic except EAPOL (authentication protocol).
  3. Device authenticates via RADIUS (using username/password, certificate, or both).
  4. If successful, port is opened for normal network traffic.
  5. If authentication fails, device remains in guest VLAN or is denied access.
- **Benefits:** Unauthorized devices (an attacker plugging in a laptop to a network jack) are denied access.

### Network Access Control (NAC)
- Evaluates the **security posture of a device** before granting network access.
- Goes beyond just authentication — checks if the device meets security requirements.
- **Posture checks:**
  - Is the OS patched?
  - Is antivirus running and up to date?
  - Is disk encryption enabled?
  - Is the firewall enabled?
  - Are unauthorized software packages installed?
- **Remediation:** Non-compliant devices are placed in a quarantine VLAN with limited access (only to remediation resources).
- **Integration:** Works with 802.1X for authentication + posture assessment.
- **Examples:** Cisco Identity Services Engine (ISE), Forescout, Microsoft Intune (for endpoint compliance).

### Defense in Depth with Segmentation
- Layered approach: perimeter firewall → DMZ → internal firewall → internal segmentation → host-based controls.
- Each layer provides additional opportunity to detect and stop an attacker.
- An attacker who breaches one layer still faces additional barriers.

## Why This Topic Matters
Segmentation and access control are core security architecture concepts tested throughout Security+. Key exam concepts: VLANs and DMZ for segmentation, 802.1X for port-based authentication (supplicant/authenticator/authentication server), NAC for posture assessment and remediation, micro-segmentation in Zero Trust, and air gaps for the most sensitive systems. Exam questions often present a scenario and ask which segmentation or access control technique applies.
