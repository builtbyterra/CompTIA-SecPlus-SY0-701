# Firewalls
**Professor Messer – CompTIA Security+ SY0-701 – Objective 4.5**

## Overview
Firewalls are foundational network security controls that filter traffic between network segments based on defined rules. This video covers firewall types, rule construction, deployment architectures, and how modern next-generation firewalls extend traditional filtering capabilities to application-layer inspection and beyond.

## Key Topics Covered

### Firewall Fundamentals
- A firewall controls traffic flow between networks based on rules.
- Sits at network boundaries: between internet and internal network, between network segments, on individual endpoints.
- **Core decision:** Allow or deny traffic based on defined criteria.
- All firewalls maintain a rule set (ACL — Access Control List) evaluated in order.

### Firewall Rule Components
Each rule typically defines:
- **Source IP / network:** Where the traffic comes from.
- **Destination IP / network:** Where the traffic is going.
- **Protocol:** TCP, UDP, ICMP, etc.
- **Port:** Source port and/or destination port.
- **Action:** Allow or Deny.
- **Direction:** Inbound or outbound.

#### Rule Processing
- Rules are evaluated top-to-bottom; the first matching rule wins.
- Most firewalls end with an **implicit deny all** — traffic not explicitly permitted is blocked.
- Order matters: more specific rules go above more general rules.

### Firewall Types

#### Packet Filtering (Stateless)
- Examines each packet independently based on IP header and port.
- **Does not track connection state** — each packet is evaluated in isolation.
- Fast and simple; limited security.
- Vulnerable to IP spoofing and fragmented packet attacks.
- **Use case:** Simple ACLs on routers; high-speed environments where performance is critical.

#### Stateful Inspection
- Tracks the **state of network connections** in a connection table.
- Knows whether a packet is part of an established connection or a new connection attempt.
- Blocks packets that claim to be part of a connection that was never established.
- Significant improvement over stateless filtering.
- **The standard for most modern enterprise firewalls.**

#### Application Layer / Proxy Firewall
- Inspects traffic at Layer 7 (application layer).
- Understands specific protocols (HTTP, DNS, SMTP).
- Can detect protocol violations and application-specific attacks.
- **Proxy mode:** Terminates the client connection and re-initiates a new connection to the server (full break-and-inspect).
- More CPU intensive than stateful inspection.

#### Next-Generation Firewall (NGFW)
- Combines stateful inspection with deep packet inspection, application awareness, and integrated security features.
- **NGFW features beyond traditional firewalls:**
  - **Application identification:** Identify applications regardless of port (e.g., identify BitTorrent even on port 80).
  - **User identification:** Tie firewall rules to users/groups (via Active Directory integration).
  - **SSL/TLS inspection:** Decrypt and inspect encrypted traffic.
  - **Integrated IPS:** Built-in intrusion prevention.
  - **Threat intelligence integration:** Block traffic to/from known malicious IPs.
  - **URL filtering:** Control web access by category.
  - **Sandboxing:** Submit suspicious files for detonation analysis.
- **Examples:** Palo Alto Networks, Fortinet FortiGate, Check Point, Cisco Firepower.

#### Web Application Firewall (WAF)
- Specifically designed to protect web applications.
- Understands HTTP/HTTPS deeply — inspects URLs, headers, cookies, request body.
- Protects against: SQL injection, XSS, CSRF, command injection, directory traversal.
- Deployed in front of web servers.
- Can operate in: monitoring mode (alert only) or blocking mode (prevent attacks).
- **Examples:** AWS WAF, Cloudflare WAF, Imperva, F5 BIG-IP ASM.

### Firewall Deployment Models

#### Hardware Firewall (Network Firewall)
- Dedicated physical appliance positioned at network boundary.
- High performance; handles large traffic volumes.
- Protects all devices behind it.

#### Software Firewall (Host-Based Firewall)
- Runs on individual endpoints (Windows Defender Firewall, iptables on Linux).
- Protects the individual host regardless of network position.
- Important for: laptops that connect to untrusted networks, defense-in-depth.
- Can be managed centrally via GPO (Group Policy) or endpoint management tools.

#### Virtual / Cloud Firewall
- Software-defined firewalls deployed in virtual environments or cloud.
- **Examples:** AWS Security Groups, Azure Network Security Groups, Palo Alto VM-Series.
- Can be deployed and configured through IaC (Terraform, CloudFormation).
- Security Groups in AWS: Act as stateful firewalls at the instance level.

### Common Firewall Architectures

#### Screened Subnet / DMZ (Dual-Firewall)
- Two firewalls with a DMZ network between them.
- **Outer firewall:** Between internet and DMZ — allows only specific traffic to DMZ services.
- **Inner firewall:** Between DMZ and internal network — more restrictive.
- Servers in DMZ: Web servers, mail servers, DNS servers — must be accessible from internet.
- Even if the DMZ is compromised, the inner firewall protects the internal network.

#### Single Firewall with DMZ Interface
- One firewall with three interfaces: internet, DMZ, internal.
- Less expensive than dual-firewall; single point of failure.
- Still provides logical separation.

### Firewall Rule Best Practices
- **Least privilege:** Only allow what is specifically required.
- **Implicit deny:** Block everything not explicitly permitted.
- **Regular audits:** Review firewall rules regularly; remove outdated rules.
- **Document rules:** Record the business justification for each rule.
- **Logging:** Log denied traffic and suspicious allowed traffic.
- **Egress filtering:** Don't just filter inbound — filter outbound to detect C2 and data exfiltration.

### TLS/SSL Inspection
- Modern NGFW can decrypt TLS traffic, inspect it, then re-encrypt and forward.
- **Why:** Attackers use HTTPS to hide C2 traffic and malware downloads.
- **How:** Firewall acts as a "man in the middle" with a trusted internal CA certificate.
- **Privacy considerations:** Employees must be informed; sensitive categories (banking, healthcare) may be excluded.

## Why This Topic Matters
Firewalls are one of the most heavily tested topics in Security+. Key exam concepts: packet filtering vs. stateful inspection vs. NGFW (know the differences and capabilities), WAF for web application protection, implicit deny all as the default, rule order processing (first match wins), DMZ architecture with dual firewalls, and the purpose of egress filtering. Know when to recommend each firewall type for a given scenario.
