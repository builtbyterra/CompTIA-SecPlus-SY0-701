# Port Security
**Professor Messer – CompTIA Security+ SY0-701 – Objective 3.2**

## Overview
Port security refers to controls that limit and control access to network ports — both physical switch ports and logical network ports. This video covers switch port security features, 802.1X authentication, and network access control mechanisms that prevent unauthorized devices from connecting to the network.

## Key Topics Covered

### Physical Switch Port Security

#### The Problem
- An attacker with physical access to a network port can connect a device and gain network access.
- Network switches don't inherently verify the identity or authorization of connected devices.
- Any device plugged into an active switch port may receive network access.

#### MAC Address Filtering (Port Security)
- Switch tracks the MAC address(es) of devices connected to each port.
- **Configuration options:**
  - **Maximum MAC addresses:** Limit how many MAC addresses can be learned on a port.
  - **Static:** Manually configure the allowed MAC address(es).
  - **Dynamic (sticky learning):** The switch learns the first MAC address and locks the port to it.
- **Violation actions (when an unauthorized MAC is detected):**
  - **Protect:** Drop frames from unauthorized MAC; no alert.
  - **Restrict:** Drop frames; increment violation counter; send SNMP alert/syslog.
  - **Shutdown:** Disable the port entirely (err-disabled state); most secure.
- **Limitation:** MAC addresses can be spoofed — an attacker can copy the MAC of an authorized device.

#### Disabling Unused Ports
- Administratively shut down switch ports that aren't connected to authorized devices.
- Simple and effective — no traffic can flow through a shut-down port.
- Requires regular review when adding/removing devices.

#### VLAN Assignment
- Configure unused ports into a dedicated, isolated "dead VLAN" (VLAN 999) with no connectivity.
- Any device connecting to an "empty" port lands in a network with no access.

### 802.1X Network Access Control

#### What Is 802.1X?
- IEEE standard for **port-based network access control (PNAC)**.
- Provides authentication before any network access is granted.
- Works on both wired and wireless networks.
- Authentication happens at the port level — the switch/AP acts as an enforcement point.

#### 802.1X Components
1. **Supplicant:** The client device requesting access (has 802.1X supplicant software — built into Windows, macOS, Linux, iOS, Android).
2. **Authenticator:** The network device (switch or WAP) that controls port access. Acts as a relay — passes authentication traffic but doesn't make the authentication decision.
3. **Authentication Server:** The RADIUS server that actually validates credentials and makes the allow/deny decision. Common: Microsoft NPS (Network Policy Server), Cisco ISE, FreeRADIUS.

#### 802.1X Authentication Flow
1. Device connects to a switch port (port is in unauthorized state — only EAP traffic allowed).
2. Switch detects the connection and sends an EAP-Request/Identity to the supplicant.
3. Supplicant sends its credentials via the authenticator to the RADIUS server.
4. RADIUS server validates the credentials.
5. RADIUS sends an Access-Accept or Access-Reject message.
6. If Access-Accept: Authenticator places the port in authorized state — full network access granted.
7. If Access-Reject: Port remains unauthorized; device may be placed in a guest VLAN.

#### EAP (Extensible Authentication Protocol)
- The authentication framework used within 802.1X.
- Multiple EAP methods exist:
  - **EAP-TLS:** Uses certificates for mutual authentication (both client and server authenticate with certificates). Most secure but requires a PKI and client certificates.
  - **PEAP (Protected EAP):** Encapsulates EAP within a TLS tunnel. Server authenticates with a certificate; client uses username/password inside the tunnel.
  - **EAP-TTLS:** Similar to PEAP; more flexible about inner authentication method.
  - **LEAP (Cisco):** Older; deprecated due to vulnerabilities.

### DHCP Snooping
- A Layer 2 switch security feature.
- Prevents **rogue DHCP servers** from assigning IP configuration to clients.
- Switch ports are designated as:
  - **Trusted:** Can send DHCP offer/acknowledgment messages (only uplinks to legitimate DHCP servers).
  - **Untrusted:** Client ports — can only send DHCP discover/request; DHCP offers from these ports are dropped.
- Attacker setting up a rogue DHCP server on an untrusted port gets its offers dropped.
- **Bonus:** DHCP snooping builds a binding table (IP → MAC → port) used by other features (Dynamic ARP Inspection, IP Source Guard).

### Dynamic ARP Inspection (DAI)
- Prevents ARP spoofing/poisoning attacks.
- Uses the DHCP snooping binding table to validate ARP packets.
- ARP packets with IP/MAC combinations not in the binding table are dropped.
- **Requires DHCP snooping** to be enabled first (for the binding table).
- Optionally, static ARP ACL entries can supplement the binding table for static IP assignments.

### IP Source Guard
- Prevents IP spoofing on switch ports.
- Uses the DHCP snooping binding table to allow only traffic from the IP address assigned to a device on a given port.
- Packets with a source IP not matching the binding are dropped.

### Network Access Control (NAC)
- Goes beyond 802.1X authentication to assess the **security posture** of connecting devices.
- **Posture assessment checks:**
  - Is the OS current and patched?
  - Is antivirus installed and up to date?
  - Is disk encryption enabled?
  - Are required agents installed?
  - Is the firewall running?
- **Outcomes based on posture:**
  - **Compliant:** Full network access.
  - **Non-compliant:** Placed in quarantine VLAN with limited access (remediation resources only).
  - **Unknown:** Guest access or remediation VLAN until assessed.
- **NAC solutions:** Cisco ISE, Forescout, HPE Aruba ClearPass.

### Logical Port Security (Service Ports)

#### Close Unnecessary Ports
- Services listening on unused ports should be disabled.
- The fewer open ports, the smaller the attack surface.
- Regularly scan for open ports (Nmap) and verify against expected baselines.

#### Firewall Rules
- Block connections to ports not required for business functions.
- Host-based firewalls control port access at the system level.

## Why This Topic Matters
Port security is tested extensively on Security+. Key exam concepts: 802.1X components (supplicant/authenticator/authentication server/RADIUS), EAP types (EAP-TLS = certificates; PEAP = password within TLS tunnel), DHCP snooping (trusted vs. untrusted ports), Dynamic ARP Inspection (prevents ARP spoofing), and MAC address filtering (limited by MAC spoofing). Know the violation actions for switch port security (protect/restrict/shutdown) and how NAC extends 802.1X with posture assessment.
