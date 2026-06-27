# Resiliency
**Professor Messer – CompTIA Security+ SY0-701 – Objective 3.4**

## Overview
Resiliency is the ability of an organization to continue operating and recover quickly from adverse events — whether from cyberattacks, hardware failures, natural disasters, or human error. This video covers redundancy, replication, backup strategies, high availability architectures, and recovery planning.

## Key Topics Covered

### What Is Resiliency?
- **Resiliency** = the ability to withstand or recover from disruption.
- Encompasses both **preventing disruption** (high availability) and **recovering from it** (disaster recovery).
- Target: Minimize **downtime** and **data loss**.
- Key metrics:
  - **RTO (Recovery Time Objective):** Maximum acceptable time to restore a service after a disruption. "How quickly must we recover?"
  - **RPO (Recovery Point Objective):** Maximum acceptable amount of data loss measured in time. "How much data can we afford to lose?" (e.g., RPO of 4 hours means backups are taken every 4 hours; at most 4 hours of data could be lost).

### Redundancy Types

#### Hardware Redundancy
- Duplicate critical hardware components so a single component failure doesn't cause an outage.
- **RAID (Redundant Array of Independent Disks):**
  - **RAID 1 (Mirroring):** Identical data on two disks. If one fails, the other takes over. 50% storage efficiency.
  - **RAID 5 (Striping with parity):** Data and parity spread across 3+ disks. One disk can fail and data is reconstructed from parity. Good balance of performance, capacity, and fault tolerance.
  - **RAID 6:** Like RAID 5 but with double parity — can tolerate two simultaneous disk failures. Better for large disk arrays.
  - **RAID 10 (1+0):** Combines mirroring and striping. High performance + fault tolerance. Requires 4+ disks.
  - **Note:** RAID is NOT a backup — it protects against disk failure but not against accidental deletion, ransomware, or other data loss scenarios.
- **Redundant power supplies:** Dual power supplies in servers; if one fails, the other takes over.
- **Redundant NICs (NIC teaming):** Multiple network adapters bonded together for redundancy and/or load balancing.
- **Redundant UPS:** Multiple UPS units protecting power to critical systems.

#### Network Redundancy
- **Dual ISP connections:** Two separate internet providers.
- **Redundant switches and routers:** No single network device is a single point of failure.
- **Spanning Tree Protocol (STP):** Prevents loops in redundant LAN configurations; activates backup paths if primary fails.
- **Link aggregation (LACP):** Multiple physical links between switches act as one logical high-bandwidth link.

### Geographic Redundancy and Site Types

#### Hot Site
- A fully operational duplicate data center with current data.
- Can take over immediately (within minutes/hours) if the primary site fails.
- **Most expensive** — duplicate hardware, software licenses, staff.
- **RTO:** Very short (minutes to hours).
- **RPO:** Very short — data is continuously or very frequently replicated.

#### Warm Site
- A facility with hardware installed but not fully current data.
- Requires some time to bring online (hours to days) — restore latest backup, configure systems.
- **Moderate cost** — hardware is there but not actively running.
- **RTO:** Hours to days.
- **RPO:** Hours to days (depends on backup frequency).

#### Cold Site
- A facility with power, HVAC, and physical space but no hardware.
- Organization must procure and install hardware before recovering.
- **Least expensive.** Used for non-critical systems or where long recovery time is acceptable.
- **RTO:** Days to weeks.
- **RPO:** Hours to days.

#### Cloud-Based Recovery Sites
- Use public cloud infrastructure as a recovery site.
- **Advantages:** Pay-per-use (no cost unless activated), rapidly scalable, geographically distributed.
- **Managed DR services:** AWS DRS, Azure Site Recovery, Zerto.

### Replication

#### Synchronous Replication
- Data is written simultaneously to primary and secondary storage.
- Primary doesn't acknowledge the write until both copies are confirmed.
- **RPO = 0** — no data loss (both copies are always identical).
- **Cost:** Higher latency; works best over short distances (same or nearby data centers).

#### Asynchronous Replication
- Data is written to primary first; replication to secondary happens in the background.
- Small replication lag — some data loss possible if primary fails before lag is caught up.
- **Lower latency** — primary doesn't wait for remote acknowledgment.
- Works over longer distances (cross-region replication).

### Clustering

#### Failover Clustering
- Multiple servers configured as a cluster; share storage and workload.
- If the active node fails, a passive node automatically takes over (failover).
- **Active-passive:** One node is active; others wait. Failover takes seconds.
- **Active-active:** All nodes are active and sharing the load. If one fails, others absorb the workload (no failover delay).
- **Use cases:** Database clusters (SQL Server Always On), file server clusters, application server clusters.

#### Load Balancing Clusters
- Distribute workload across multiple servers.
- If one server fails, the load balancer removes it and redistributes traffic to remaining servers.
- Provides both high availability and performance scaling.

### Non-Persistence and Imaging

#### Immutable Infrastructure
- Systems are never modified after deployment; instead, they are replaced with new versions.
- If a server needs to be updated, a new image is deployed and the old one is destroyed.
- **Benefits:**
  - No configuration drift (systems don't deviate from the golden image over time).
  - Known good state after every deployment.
  - Malware can't persist (system is replaced regularly).
- **Implementation:** Container deployments (Kubernetes restarts containers from images), auto-scaling groups in cloud (replace instances from AMIs).

#### System Imaging and Templates
- Create a **golden image** — a fully configured, hardened system image.
- Deploy new systems from the golden image.
- Any compromised or drifted system can be rebuilt from the image quickly.
- **Virtual machine snapshots:** Capture the state of a VM at a point in time; revert to snapshot if something goes wrong.
- **Important:** Snapshots are not backups — they're stored with the VM; not useful if the entire storage system fails.

### Diversity for Resilience

#### Technology Diversity
- Use multiple vendors and technologies for critical functions.
- If one vendor's product has a critical vulnerability, not all systems are immediately at risk.
- **Example:** Use two different firewall vendors in a defense-in-depth stack.

#### Vendor Diversity
- Avoid single-vendor dependency for critical services.
- If a vendor goes out of business, has a service outage, or is compromised, the organization isn't completely impacted.

#### Cryptographic Diversity
- Use multiple cryptographic algorithms.
- If one algorithm is broken, not all data is immediately exposed.

## Why This Topic Matters
Resiliency is a major topic on Security+. Key exam concepts: RTO vs. RPO (RTO = time to recover; RPO = data loss tolerance), RAID levels (1 = mirror, 5 = parity, 10 = mirror + stripe), hot vs. warm vs. cold site (cost vs. recovery speed tradeoff), synchronous vs. asynchronous replication, and failover clustering. The exam frequently presents scenarios with specific RTO/RPO requirements and asks which solution meets them.
