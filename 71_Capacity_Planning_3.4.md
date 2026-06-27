# Capacity Planning
**Professor Messer – CompTIA Security+ SY0-701 – Objective 3.4**

## Overview
Capacity planning ensures that an organization has sufficient resources — people, technology, and infrastructure — to meet current and future demands while maintaining security and availability. This video covers the key aspects of capacity planning from a security perspective.

## Key Topics Covered

### What Is Capacity Planning?
- The process of determining the **resources required** to meet current and anticipated future demand.
- Applied to: Computing resources, storage, network bandwidth, physical infrastructure, and human resources (staffing).
- From a security perspective: Ensuring resources are sufficient to maintain security controls under load, and planning for growth without creating security gaps.

### Technology Capacity Planning

#### Computing Resources
- **CPU and memory:** Are servers able to handle peak loads without degrading performance?
- **Scalability planning:** How will the infrastructure scale as user count and data volumes grow?
- **Virtualization and cloud elasticity:** Cloud auto-scaling can automatically provision resources during peak demand and release them when demand drops.
- **Security consideration:** Security controls (encryption, TLS inspection, logging) consume additional CPU and memory. Capacity must account for security overhead.

#### Storage Capacity
- **Data growth projections:** How fast is data volume growing? Plan storage accordingly.
- **Backup storage:** Enough capacity to retain backups for the required retention period.
- **Log storage:** Security logs can be voluminous; ensure sufficient storage for SIEM and log retention requirements.
- **Cloud storage:** Unlimited capacity but cost grows with usage — budget planning required.

#### Network Bandwidth
- **Peak traffic analysis:** What is the maximum bandwidth demand? Is the network link sized appropriately?
- **Security overhead:** VPN encryption, TLS inspection, IDS/IPS — all consume bandwidth and add latency.
- **DDoS mitigation:** Bandwidth must be sufficient to absorb attack traffic while maintaining service for legitimate users (or offload to DDoS scrubbing service).
- **Future growth:** Plan for increasing cloud connectivity, video conferencing, and remote work bandwidth demands.

### People Capacity Planning

#### Security Staff
- Security operations require sufficient personnel to:
  - Monitor alerts and SIEM dashboards 24/7 (SOC staffing).
  - Respond to incidents without delay.
  - Manage and maintain security tools.
  - Conduct vulnerability assessments and penetration tests.
- **Understaffing risks:**
  - Alert fatigue — analysts miss real alerts due to overwhelming volume.
  - Slow incident response — attackers have more time to cause damage.
  - Delayed patching and vulnerability management.

#### Managed Security Service Providers (MSSPs)
- Outsource security operations to a third-party MSSP.
- Provides 24/7 monitoring, incident response, and security expertise.
- Supplements or replaces internal SOC capabilities.
- **Capacity planning aspect:** Is the MSSP contract scoped for current and future event volumes?

#### Training and Skills
- Capacity planning includes ensuring staff have the skills needed.
- Growing threats require continuous training.
- Certifications (Security+, CISSP, CEH) indicate baseline competency.

### Infrastructure Capacity Planning

#### Power
- **UPS (Uninterruptible Power Supply):** Sized to handle all connected equipment at full load.
- **Generators:** Sufficient fuel storage for extended outages; load testing.
- **PDU (Power Distribution Unit) capacity:** Don't overload electrical circuits.
- **Redundant power paths (A/B feeds):** Both feeds must be sized to handle the full load (so either can support everything if the other fails).

#### Cooling
- Data centers require precise temperature and humidity control.
- **Cooling capacity** must match computing density.
- Insufficient cooling causes hardware failures and throttling.
- **PUE (Power Usage Effectiveness):** Metric for data center efficiency. 1.0 = perfect; typical modern data centers = 1.1-1.5.

#### Physical Space
- Rack space for equipment growth.
- Cable management.
- Access considerations for maintenance.

### Cloud Capacity Planning
- Cloud eliminates physical capacity constraints (essentially infinite capacity available).
- **Planning focus shifts to:**
  - **Cost management:** Unexpected resource consumption (cryptominer attack, runaway auto-scaling) can generate enormous unexpected bills.
  - **Budget alerts:** Set billing alerts to detect unexpected cost spikes.
  - **Resource quotas:** Set limits on how much cloud resource can be provisioned (prevents runaway costs; also limits damage from compromised cloud accounts).
  - **Reserved capacity:** Reserve instances for predictable baseline workloads to reduce cost.
  - **Right-sizing:** Periodically review and adjust instance sizes to match actual usage.

### Scalability vs. Capacity

#### Horizontal Scaling (Scale Out)
- Add more instances/nodes to distribute load.
- More resilient — workload distributed across many systems.
- Common in cloud (auto-scaling groups, Kubernetes).

#### Vertical Scaling (Scale Up)
- Replace a system with a larger, more powerful one.
- Simpler but has a ceiling — you can only make a single system so large.
- Typically causes a brief outage during the upgrade.

### Capacity Planning and Security Incidents
- Security incidents (DDoS attacks, ransomware outbreaks) can exhaust capacity.
- **DDoS:** Plan for attack mitigation bandwidth (CDN, scrubbing service).
- **Ransomware:** Backup infrastructure must have capacity to restore all data in the required RTO.
- **Incident response:** Sufficient spare equipment for forensic isolation of compromised systems.
- **Logging surge:** During an incident, log volumes spike dramatically — ensure SIEM can handle incident-time log rates.

## Why This Topic Matters
Capacity planning is a shorter topic on the Security+ exam but relates to resiliency and availability (CIA Triad). Key exam concepts: ensuring sufficient people, technology, and infrastructure resources to maintain security under normal and adverse conditions; cloud capacity management (quotas and billing alerts); and how under-staffed security operations lead to missed alerts and delayed response. The connection to availability (insufficient capacity = denial of service) and to incident response (capacity needed for recovery) is most important for the exam.
