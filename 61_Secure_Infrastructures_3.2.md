# Secure Infrastructures
**Professor Messer – CompTIA Security+ SY0-701 – Objective 3.2**

## Overview
Building secure network infrastructure requires intentional design decisions about device placement, traffic flow, and layered defenses. This video covers the key components of secure network architecture — including device placement strategies, the use of screened subnets, and principles for designing defensible networks.

## Key Topics Covered

### Secure Network Design Principles

#### Defense in Depth
- Layered security controls so that compromising one layer doesn't mean full access.
- Multiple controls covering the same threats from different angles.
- Applied to network design: perimeter → zone boundaries → hosts → applications.

#### Least Privilege (Network Level)
- Network access rules allow only the minimum connectivity necessary.
- Default-deny posture: block everything, allow only what is explicitly required.
- Every firewall rule should have a business justification.

#### Network Segmentation
- Divide the network into zones with different trust levels.
- Traffic between zones passes through enforcement points (firewalls, IPS).

### Network Zones and Trust Levels

#### Internet / Untrusted Zone
- The public internet — completely untrusted.
- All inbound traffic from the internet is treated as potentially malicious.

#### Screened Subnet (DMZ)
- A network zone between the internet and the internal network.
- Hosts public-facing services (web servers, mail servers, DNS).
- **Two-firewall DMZ (most secure):**
  - Outer firewall: Between internet and DMZ. Allows inbound HTTP/HTTPS/SMTP to DMZ hosts.
  - Inner firewall: Between DMZ and internal network. Only allows specific traffic that DMZ servers need to send inward.
  - Even if a DMZ server is compromised, the attacker still faces the inner firewall.
- **Single-firewall DMZ (three-legged):**
  - One firewall with three interfaces: internet, DMZ, internal.
  - Less secure than two-firewall but more cost-effective.

#### Intranet / Internal Network (Trusted Zone)
- Internal corporate systems — trusted but still subject to access controls.
- Not unconditionally trusted (Zero Trust challenges this).
- Segmented internally by function: workstations, servers, IoT, management.

#### Extranet
- A portion of the network accessible to external partners, vendors, or customers — but not the general public.
- Typically requires authentication; VPN or dedicated connection.
- Examples: Vendor portals, B2B integrations.

### Device Placement

#### Firewalls
- Placed at every zone boundary.
- **Perimeter firewall:** At the internet edge — first line of defense.
- **Internal firewall:** Between network segments (e.g., between DMZ and internal, between departments).
- **Host-based firewall:** On every endpoint as a last line of defense.

#### Intrusion Detection / Prevention Systems (IDS/IPS)
- **Placement for maximum visibility:**
  - **Before the firewall** (outside facing) — sees all attack traffic including what the firewall blocks.
  - **After the firewall (inside)** — sees what gets through the perimeter; most actionable.
  - **On internal segments** — detects lateral movement.
- **Inline (IPS):** Can block traffic.
- **Out-of-band / tap (IDS):** Can only alert; traffic is not blocked but availability is not affected by device failure.

#### Web Application Firewall (WAF)
- Placed in front of web application servers.
- Filters HTTP/HTTPS traffic.
- Protects against SQL injection, XSS, CSRF, and other application-layer attacks.
- Can be deployed as a reverse proxy, inline, or out-of-band.

#### Load Balancers
- Distribute traffic across multiple backend servers.
- Provide availability and scalability.
- Often terminate TLS (SSL offloading) — inspect traffic before forwarding.
- Placement: In front of server farms; often in the DMZ or at the internal/DMZ boundary.

#### Proxy Servers

##### Forward Proxy
- Sits between internal clients and the internet.
- Clients route internet traffic through the proxy.
- **Functions:** Caching, content filtering, URL filtering, TLS inspection, user authentication.
- Can enforce acceptable use policies.

##### Reverse Proxy
- Sits in front of web servers; clients connect to the proxy, not directly to the server.
- **Functions:** Load balancing, TLS termination, WAF, caching, security (hides server's identity and IP).

#### Honeypots
- Placed on the network to detect attackers who have breached the perimeter.
- Any traffic to a honeypot is suspicious (no legitimate user should access it).
- Provides early warning and intelligence.

#### Jump Servers / Bastion Hosts
- A hardened, secure server used as the sole access point for administrative tasks.
- All administrative access to internal servers goes through the jump server.
- **Purpose:** Single, tightly controlled, heavily monitored point for privileged access.
- Reduces the attack surface for administrative access.
- Logs all administrative activity.
- Also called a **PAM (Privileged Access Management) host** in some implementations.

### Network Tap and SPAN Port

#### Network Tap
- A physical device inserted into a network cable that passes all traffic through while sending a copy to a monitoring port.
- Passive — doesn't affect traffic.
- Used for IDS/IPS monitoring, packet capture, network analysis.

#### SPAN Port (Switched Port Analyzer)
- A port on a managed switch configured to receive copies of traffic from specified ports or VLANs.
- Software equivalent of a network tap.
- Used to connect IDS, packet analyzers, or network monitoring tools without physically inserting a tap.

### Out-of-Band Management
- A separate, dedicated management network for configuring and monitoring network devices.
- Ensures management access is available even if the production network is down or compromised.
- **Console servers / terminal servers:** Allow access to device console ports over a dedicated out-of-band network or cellular connection.
- **Management VLANs:** Separate VLANs for SNMP, SSH, web management traffic.

## Why This Topic Matters
Secure infrastructure design is tested via scenario questions where you must choose correct device placements or identify security design flaws. Key exam concepts: screened subnet (DMZ) placement between outer and inner firewalls, forward vs. reverse proxy, jump server / bastion host for privileged access, SPAN port vs. network tap for monitoring, and why out-of-band management is important. Know where each device type goes in the network architecture.
