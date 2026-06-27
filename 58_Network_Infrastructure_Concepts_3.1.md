# Network Infrastructure Concepts
**Professor Messer – CompTIA Security+ SY0-701 – Objective 3.1**

## Overview
A solid understanding of network infrastructure is essential for security professionals — you can't protect what you don't understand. This video covers fundamental networking concepts including physical and logical networking, SDN, on-premises vs. cloud, and network connectivity options relevant to the Security+ exam.

## Key Topics Covered

### Physical vs. Logical Network Infrastructure

#### Physical Infrastructure
- The tangible hardware that makes up a network:
  - **Switches** – Connect devices within a LAN; operate at Layer 2.
  - **Routers** – Connect different networks; operate at Layer 3; make routing decisions based on IP addresses.
  - **Firewalls** – Control traffic between network segments based on rules.
  - **Access Points (APs)** – Provide wireless network access.
  - **Cables** – Ethernet (Cat5e, Cat6, Cat6a, Cat8), fiber optic (single-mode, multi-mode).
  - **Servers, workstations, IoT devices** – End systems.

#### Logical Infrastructure
- The software-defined structure overlaid on the physical hardware:
  - **VLANs** – Logical network segments.
  - **IP subnets** – Logical address spaces.
  - **Routing protocols** – OSPF, BGP, EIGRP.
  - **Virtual interfaces** – Software-defined network interfaces.

### On-Premises vs. Cloud Infrastructure

#### On-Premises
- Organization owns and operates all hardware and software.
- Complete control over security configurations.
- High capital cost; requires dedicated IT staff.
- Better for sensitive data that cannot leave the organization.

#### Cloud
- Provider-owned infrastructure; organization rents resources.
- Operational cost model (OpEx vs. CapEx).
- Shared responsibility for security.
- Virtually unlimited scalability.

#### Hybrid
- Mix of on-premises and cloud.
- Secure connectivity between environments via:
  - **VPN (Site-to-Site):** Encrypted tunnel over the public internet.
  - **Direct Connect / ExpressRoute:** Private, dedicated network connection from organization to cloud provider (AWS Direct Connect, Azure ExpressRoute). More reliable and secure than VPN.

### Software-Defined Networking (SDN)

#### What Is SDN?
- Separates the **control plane** (decision-making about where traffic goes) from the **data plane** (actual forwarding of traffic).
- The control plane is moved to a centralized **SDN controller** (software).
- Network devices become simple forwarding devices that follow the controller's instructions.

#### SDN Architecture
- **Control Plane (SDN Controller):** Makes routing/forwarding decisions; programs the data plane; provides a global network view.
- **Data Plane (Forwarding Plane):** Physical or virtual switches that forward packets based on instructions from the controller.
- **Application Plane:** Business applications and security tools that interact with the controller via APIs (northbound APIs).

#### Benefits for Security
- **Centralized visibility:** See the entire network from one place.
- **Programmatic control:** Apply security policies across the entire network via APIs.
- **Dynamic response:** Automatically isolate compromised systems in response to security events.
- **Micro-segmentation:** Enforce granular security policies at the flow level.
- **Consistency:** Apply the same security policy consistently across all devices.

#### SDN in Cloud
- Cloud provider networks are built on SDN.
- Customers configure network security groups, VPCs, and routing tables through software.
- AWS VPC, Azure Virtual Network, GCP VPC are all SDN implementations.

### Infrastructure as Code (IaC)
- Defining and managing infrastructure through machine-readable configuration files (code).
- **Tools:** Terraform, AWS CloudFormation, Azure Resource Manager (ARM), Ansible, Puppet, Chef.
- **Security benefits:**
  - Configurations are reviewed and version-controlled (like code).
  - Security settings are codified and consistently applied.
  - Drift detection — alert when actual state deviates from defined state.
  - Rapid deployment of secure configurations.
- **Security risk:** If IaC templates are misconfigured or contain hardcoded secrets, all deployed infrastructure inherits those flaws.

### Network Connectivity Options

#### VPN (Virtual Private Network)
- Encrypted tunnel over a public network (internet).
- **Site-to-site VPN:** Connects two networks (office to data center; on-premises to cloud).
- **Remote access VPN:** Individual users connect to the corporate network.
- **Split tunneling:** Only VPN-destined traffic goes through the tunnel; other internet traffic goes direct (less secure but better performance).
- **Full tunneling:** All traffic goes through the VPN (more control, more latency).
- **Protocols:** IPsec (common for site-to-site), SSL/TLS (OpenVPN, AnyConnect), WireGuard.

#### MPLS (Multiprotocol Label Switching)
- Private, carrier-managed network connections.
- More reliable and predictable than internet VPN.
- Used for connecting branch offices.
- Expensive compared to internet-based connectivity.

#### SD-WAN (Software-Defined Wide Area Network)
- Uses software to abstract and manage WAN connectivity across multiple transport types (MPLS, broadband internet, LTE).
- Automatically routes traffic across the best available path.
- Reduces reliance on expensive MPLS; improves performance.
- **Security:** SD-WAN includes integrated security features; some solutions integrate with cloud security (SASE — Secure Access Service Edge).

### IPv4 and IPv6

#### IPv4
- 32-bit addresses; approximately 4.3 billion addresses.
- Address exhaustion — public IPv4 addresses are nearly depleted.
- Private ranges (RFC 1918): `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`.
- NAT (Network Address Translation) allows many private addresses to share one public IP.

#### IPv6
- 128-bit addresses; essentially unlimited address space.
- **No NAT needed** — every device can have a globally unique address.
- **Security differences from IPv4:**
  - IPsec was originally mandatory in IPv6 (now optional but supported).
  - No ARP → uses **NDP (Neighbor Discovery Protocol)** — has its own security concerns (NDP spoofing).
  - Many organizations have IPv6 deployed but not monitored — security blind spot.

## Why This Topic Matters
Network infrastructure concepts underpin all of the security controls and architectures covered throughout Security+. Key exam concepts: on-premises vs. cloud infrastructure and security responsibilities, SDN (control plane vs. data plane), IaC and its security benefits/risks, VPN types (site-to-site vs. remote access), and why IPv6 deployed without security monitoring creates blind spots. These are foundational for understanding later topics in the course.
