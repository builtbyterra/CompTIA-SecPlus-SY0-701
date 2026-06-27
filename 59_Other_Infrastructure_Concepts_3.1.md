# Other Infrastructure Concepts
**Professor Messer – CompTIA Security+ SY0-701 – Objective 3.1**

## Overview
This video covers additional critical infrastructure concepts including IoT security, SCADA/ICS systems, embedded systems, RTOS, and specialized IT environments. These represent increasingly important attack surfaces that security professionals must understand.

## Key Topics Covered

### IoT (Internet of Things)

#### What Is IoT?
- Internet-connected devices beyond traditional computers and phones.
- Includes: smart home devices, industrial sensors, cameras, medical devices, vehicles, building management systems, wearables.
- **Scale:** Billions of IoT devices deployed globally; growing rapidly.

#### IoT Security Challenges
- **Limited resources:** Many IoT devices have minimal CPU, memory, and storage — can't run traditional security software.
- **Default credentials:** Often shipped with unchanged default passwords.
- **No patching mechanism:** Many IoT devices receive no security updates; some manufacturers go out of business.
- **Long lifecycle:** IoT devices (especially industrial and medical) may be deployed for 10-20+ years.
- **Weak encryption:** Limited resources may mean no or weak encryption of communications.
- **Physical access:** Deployed in physically accessible locations.
- **Large attack surface:** Billions of devices, many internet-accessible.

#### IoT Architectures
- **Edge computing:** Processing done on or near the IoT device rather than in a central cloud. Reduces latency; data doesn't travel as far.
- **Fog computing:** Intermediate layer between IoT devices and cloud; processing at network edge nodes.
- **IoT gateways:** Aggregate data from multiple IoT devices; handle communication to the cloud; may provide security controls.

#### Securing IoT
- Change default credentials immediately.
- Network segmentation — put IoT devices on their own VLAN, isolated from corporate systems.
- Disable unnecessary services on IoT devices.
- Apply firmware updates when available.
- Monitor IoT traffic for anomalies.
- Use IoT-specific security platforms.
- Procurement: Include security requirements in vendor selection.

### SCADA and Industrial Control Systems (ICS)

#### What Are ICS/SCADA Systems?
- **ICS (Industrial Control Systems):** Control and monitor physical industrial processes.
- **SCADA (Supervisory Control and Data Acquisition):** A type of ICS that monitors and controls geographically distributed processes (power grids, water treatment, pipelines, manufacturing).
- **PLC (Programmable Logic Controller):** Ruggedized industrial computers that directly control physical processes (motors, valves, sensors).
- **DCS (Distributed Control System):** Similar to SCADA but focused on continuous processes in a localized area.

#### ICS/SCADA Security Challenges
- **Safety-critical:** Systems control physical infrastructure — cyberattacks can cause physical harm (power outages, chemical releases, industrial accidents).
- **Legacy systems:** Many ICS systems are 20-30+ years old; never designed with security in mind.
- **Availability priority:** In ICS environments, availability > security. Patching or restarting systems may be unacceptable during operations.
- **Convergence of IT and OT:** Historically air-gapped; increasingly connected to corporate IT and internet for remote monitoring. Creates new attack paths.
- **Long lifespan:** ICS equipment lasts decades; security wasn't considered at design time.
- **Real-world impact:** Stuxnet (2010) destroyed Iranian centrifuges; Colonial Pipeline ransomware (2021) disrupted US fuel supply.

#### Securing ICS/SCADA
- Network segmentation — isolate OT networks from IT networks and internet (Purdue Model).
- Air gap critical systems where feasible.
- Unidirectional security gateways (data diodes) — allow data to flow only one direction.
- Vendor-specific patching — coordinate with equipment vendors for validated patches.
- Regular risk assessments.
- Incident response planning specific to OT environments.
- Monitor for anomalous commands or process values.

### Embedded Systems

#### What Are Embedded Systems?
- Computing components built into larger devices for a specific function.
- Examples: Medical devices (infusion pumps, pacemakers), automotive control units, printers, smart TVs, HVAC systems.
- Often run specialized, resource-constrained operating systems.

#### Security Concerns
- Similar to IoT: limited resources, no security updates, long lifespans.
- Medical device vulnerabilities can directly endanger patient safety.
- **SBOM (Software Bill of Materials)** — knowing what components are embedded is essential for vulnerability management.

### RTOS (Real-Time Operating System)
- An OS designed to process data with very precise timing guarantees.
- Used in: industrial machinery, aircraft avionics, medical devices, automotive systems.
- "Real-time" means deterministic — guaranteed response within a specific time window.
- **Security challenges:** RTOSes are typically resource-constrained; security features may be limited or absent; patching is difficult.
- **Examples:** VxWorks, QNX, FreeRTOS, Zephyr.

### Specialized IT Environments

#### High Availability (HA) Environments
- Systems designed to maximize uptime.
- **Fault tolerance:** System continues operating despite component failure.
- Redundant components: power supplies, NICs, RAID storage, clustered servers.
- **Load balancing:** Distribute traffic across multiple servers.
- **Failover clustering:** Automatic promotion of a standby system if primary fails.

#### High-Performance Computing (HPC)
- Supercomputers, clusters, and grid computing for scientific computing, AI/ML, weather modeling.
- Large datasets; massive processing.
- Security focus: Protecting research data and computational resources.
- Cryptocurrency mining attacks target HPC resources.

#### Serverless Computing
- Functions as a Service (FaaS) — run code without managing servers.
- Code execution triggered by events.
- Provider manages infrastructure; customer manages code and permissions.

#### Containerization
- Applications packaged in containers with their dependencies.
- **Docker:** Most common container runtime.
- **Kubernetes (K8s):** Orchestrates containerized applications at scale.
- **Security concerns:** Container escape (break out of container isolation), misconfigured Kubernetes dashboards/APIs, vulnerable base images, secrets in container images.
- **Security tools:** Container scanning (Trivy, Snyk), Kubernetes security policies, container-aware firewalls.

### Virtualization vs. Containerization
| Feature | Virtual Machine | Container |
|---|---|---|
| Isolation level | Full OS isolation | Process-level isolation |
| Size | GBs | MBs |
| Startup time | Minutes | Seconds |
| OS | Each VM has its own OS | Shares host OS kernel |
| Security | Stronger isolation | Weaker isolation (shared kernel) |

## Why This Topic Matters
IoT, SCADA/ICS, embedded systems, and RTOS security are growing areas of the Security+ exam reflecting the convergence of IT and operational technology (OT). Key exam concepts: IoT security challenges (default credentials, no patching, long lifespans), why SCADA/ICS attacks are particularly dangerous (physical-world consequences), RTOS characteristics, and container security basics. Know how to segment and protect these specialized environments.
