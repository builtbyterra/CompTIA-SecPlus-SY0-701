# Firewall Types
**Professor Messer – CompTIA Security+ SY0-701 – Objective 3.2**

## Overview
Firewalls are the cornerstone of network security, controlling traffic flow between network segments. This video covers the evolution of firewall technology from simple packet filters to next-generation firewalls, and the different types and deployment options organizations use to enforce security policy.

## Key Topics Covered

### Firewall Evolution

#### 1. Packet Filtering Firewall (Stateless)
- **How it works:** Examines each packet individually based on:
  - Source IP address
  - Destination IP address
  - Source port
  - Destination port
  - Protocol (TCP, UDP, ICMP)
- **Stateless:** No memory of previous packets; each packet is evaluated independently.
- **Rules:** ACLs (Access Control Lists) defining what to allow or deny.
- **Limitations:**
  - Cannot track connection state — treats each packet in isolation.
  - Vulnerable to IP spoofing.
  - Can't understand application-layer context.
  - Must open a wide range of ports for return traffic (or explicitly allow all established connections).
- **Performance:** Very fast; low overhead.
- **Use case:** Basic perimeter filtering, router ACLs.

#### 2. Stateful Inspection Firewall
- **How it works:** Tracks the **state of network connections** (state table).
- For TCP: Tracks the three-way handshake and subsequent connection state.
- Allows return traffic for established connections without explicit inbound rules.
- **Example:** If a user initiates an HTTP connection from inside to outside, the firewall tracks that session and allows the response packets back in (even though there's no explicit inbound allow rule for port 80 from that external IP).
- **Much more secure** than stateless — blocks unsolicited inbound connections that aren't part of an established session.
- **Limitations:** Still operates at Layer 3/4; doesn't understand application content.
- **Standard:** The baseline for enterprise perimeter firewalls.

#### 3. Application Layer (Layer 7) Firewall / Proxy Firewall
- **How it works:** Understands specific application protocols (HTTP, FTP, SMTP, DNS).
- Can inspect and filter based on application-layer content.
- **Example:** An HTTP proxy firewall can block specific URLs, file types, or HTTP methods — not just block all HTTP.
- **Deep Packet Inspection (DPI):** Inspects the payload of packets, not just headers.
- **Use cases:** Web content filtering, email filtering, FTP control.
- **Limitations:** More resource-intensive; can't inspect encrypted traffic without TLS inspection.

#### 4. Next-Generation Firewall (NGFW)
- Combines stateful inspection + deep packet inspection + additional intelligence.
- **Key NGFW features:**
  - **Application identification:** Identify applications by their behavior, not just port number. (e.g., Facebook can run on port 80/443 — NGFW recognizes it as Facebook specifically).
  - **User identity awareness:** Integrate with Active Directory; create rules based on user identity ("Marketing can access Facebook; Engineering cannot").
  - **Integrated IPS:** Inspect traffic for known attack signatures.
  - **SSL/TLS inspection:** Decrypt, inspect, re-encrypt traffic.
  - **Threat intelligence integration:** Block connections to known malicious IPs/domains using live threat feeds.
  - **URL filtering:** Block categories of websites.
  - **Sandboxing:** Send unknown files to a sandbox for analysis.
- **Examples:** Palo Alto Networks, Fortinet FortiGate, Cisco Firepower, Check Point, Sophos.

### Firewall Deployment Types

#### Hardware Firewall (Dedicated Appliance)
- Purpose-built physical device.
- High performance — dedicated hardware for packet inspection.
- Deployed at network perimeters, between network zones.
- **Pros:** High throughput, reliability, management interfaces.
- **Cons:** Capital cost, physical space, fixed capacity.

#### Software Firewall (Host-Based)
- Software running on a general-purpose OS.
- **Host-based firewall:** On each endpoint — Windows Defender Firewall, iptables/nftables, pf (macOS/BSD).
- **Important:** Even with a perimeter firewall, host-based firewalls provide defense-in-depth and protect against lateral movement.
- Controls what connections the host can make and accept.

#### Virtual Firewall
- A firewall implemented as a virtual machine in a virtualized or cloud environment.
- **Cloud security groups:** AWS Security Groups, Azure Network Security Groups — cloud-native virtual firewalls.
- **SDN firewalls:** Implemented in software-defined networking environments.
- Can inspect traffic between VMs on the same physical host (east-west traffic) — traditional hardware firewalls can't see this.

#### Cloud Firewall (FWaaS — Firewall as a Service)
- Firewall delivered as a cloud service.
- Traffic is routed through the cloud firewall before reaching its destination.
- **Example:** Zscaler Internet Access, Cloudflare Gateway, Palo Alto Prisma Access.
- Part of the SASE (Secure Access Service Edge) architecture.

### Firewall Architecture Configurations

#### Single Firewall
- One firewall at the network perimeter.
- Simple but single point of failure.
- Not recommended for enterprise environments.

#### Dual Firewall (Three-Tier Architecture)
- Two firewalls with a DMZ between them.
- **Outer firewall:** Between internet and DMZ.
- **Inner firewall:** Between DMZ and internal network.
- Provides defense-in-depth — a breach of the DMZ doesn't immediately reach internal systems.

#### Firewall Clustering / High Availability
- Two firewalls in active-passive or active-active mode.
- If one fails, traffic seamlessly fails over to the other.
- Eliminates the firewall as a single point of failure.

### Firewall Rule Configuration Best Practices
- **Implicit deny:** The last rule in every firewall policy should be "deny all" (not always visible but implied).
- **Least privilege:** Allow only what is explicitly needed; block everything else.
- **Direction matters:** Inbound vs. outbound rules; both may need separate policies.
- **Log everything:** Log allowed and denied traffic for audit and incident investigation.
- **Regular rule review:** Remove outdated rules; avoid rule bloat.
- **Rule order:** Firewalls process rules in order; place more specific rules before more general ones.

### Unified Threat Management (UTM)
- All-in-one security appliance combining multiple functions:
  - Firewall, IDS/IPS, VPN, web filtering, email filtering, antivirus, DLP.
- **Pros:** Simplified management, single vendor, cost-effective.
- **Cons:** Single point of failure for multiple security functions; may lack performance of dedicated appliances.
- Popular in small-to-medium businesses.

## Why This Topic Matters
Firewall types are extensively tested on Security+. The exam progression is critical to understand: packet filtering (stateless) → stateful inspection → application layer → NGFW, each adding capability. Know what each type can and cannot do: stateless can't track sessions; stateful can't understand application content; NGFW adds application awareness, user identity, and integrated IPS. Know hardware vs. software vs. virtual firewalls and when each is appropriate.
