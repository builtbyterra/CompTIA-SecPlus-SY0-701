# Cloud Infrastructures
**Professor Messer – CompTIA Security+ SY0-701 – Objective 3.1**

## Overview
Cloud computing has transformed how organizations deploy and consume IT resources. This video covers cloud service models (IaaS, PaaS, SaaS), deployment models (public, private, hybrid, community), and the security implications of each — fundamental knowledge for the Security+ exam.

## Key Topics Covered

### Cloud Service Models

#### IaaS (Infrastructure as a Service)
- Provider delivers virtualized computing, storage, and networking.
- Customer manages: OS, applications, middleware, data, runtime.
- Provider manages: physical hardware, hypervisor, networking infrastructure.
- **Examples:** AWS EC2, Microsoft Azure Virtual Machines, Google Compute Engine.
- **Security responsibility:** Customer is responsible for OS patching, firewall configuration, identity management, data encryption.
- **Use case:** Custom application hosting, development environments, high-performance computing.

#### PaaS (Platform as a Service)
- Provider delivers a platform for application development and deployment.
- Customer manages: Applications and data.
- Provider manages: OS, runtime, middleware, hardware.
- **Examples:** AWS Elastic Beanstalk, Azure App Service, Google App Engine, Heroku.
- **Security responsibility:** Customer secures their application code and data; provider secures the underlying platform.
- **Use case:** Developers focus on application code without managing servers.

#### SaaS (Software as a Service)
- Provider delivers fully functional applications accessible via a browser.
- Customer manages: Data (and who can access it).
- Provider manages: Everything else.
- **Examples:** Microsoft 365, Google Workspace, Salesforce, Dropbox, Zoom.
- **Security responsibility:** Provider handles application security; customer manages user accounts, permissions, and data handling policies.
- **Use case:** End-user productivity tools, email, CRM, collaboration.

#### XaaS (Everything as a Service)
- Umbrella term for any service delivered over the cloud.
- Includes DBaaS, NaaS, SECaaS (Security as a Service), FaaS (Function as a Service / Serverless).

### Cloud Deployment Models

#### Public Cloud
- Infrastructure shared among multiple customers (multi-tenant).
- Owned and operated by a cloud provider (AWS, Azure, GCP).
- **Pros:** Low cost, infinite scalability, no capital expenditure, global reach.
- **Cons:** Less control, multi-tenancy concerns (data isolation), regulatory concerns.
- **Security:** Shared responsibility model; provider's physical security is strong; customer must secure their configurations.

#### Private Cloud
- Cloud infrastructure dedicated to a single organization.
- May be on-premises (organization's own data center) or hosted by a provider for the exclusive use of that organization.
- **Pros:** Complete control, customization, meets strict compliance requirements.
- **Cons:** Expensive, requires internal expertise, scalability is limited by owned hardware.
- **Examples:** VMware vSphere + vCloud, OpenStack, Microsoft Azure Stack.
- **Use case:** Organizations with strict data sovereignty or regulatory requirements.

#### Hybrid Cloud
- Combination of public and private cloud (and/or on-premises infrastructure).
- Workloads move between environments based on need.
- **Common use cases:**
  - Keep sensitive data on-premises; use public cloud for burst capacity.
  - Development in public cloud; production on private cloud.
  - Disaster recovery in public cloud; primary workloads on-premises.
- **Security challenge:** Consistent security policies across both environments; secure connectivity between environments (VPN, Direct Connect).

#### Community Cloud
- Shared cloud infrastructure for organizations with common interests (same industry, regulatory requirements, or mission).
- **Examples:** Government community clouds (FedRAMP-authorized environments), healthcare community clouds.
- Shared cost; common security standards.

#### Multi-Cloud
- Using services from multiple cloud providers simultaneously.
- **Pros:** Avoids vendor lock-in, best-of-breed services, redundancy.
- **Cons:** Increased complexity, different security models and tools per provider.

### Cloud Security Concepts

#### Shared Responsibility Model (Revisited)
- The line between provider and customer responsibility shifts based on the service model.
- **IaaS:** Customer most responsible.
- **PaaS:** Shared more evenly.
- **SaaS:** Provider most responsible.
- **Always customer:** User identity and access management, data classification, compliance decisions.
- Confusion about where responsibility lies is the #1 cause of cloud breaches.

#### Cloud Access Security Broker (CASB)
- Software that sits between the organization's network and cloud services.
- **Functions:** Visibility (what SaaS apps are used), compliance enforcement, data security (DLP), threat protection.
- Enforces security policies for cloud service usage, even for shadow IT.
- Can operate in **proxy mode** (inline) or **API mode** (integrates directly with cloud service APIs).
- **Examples:** Microsoft Defender for Cloud Apps, Netskope, McAfee MVISION Cloud.

#### Cloud Security Posture Management (CSPM)
- Continuously assesses cloud environment configurations for misconfigurations and compliance violations.
- Detects: Open storage buckets, excessive IAM permissions, unencrypted data, disabled logging.
- **Examples:** Prisma Cloud, AWS Security Hub, Microsoft Defender for Cloud.

#### Serverless / FaaS (Function as a Service)
- Code runs in stateless functions triggered by events.
- Provider manages the entire infrastructure; developer only writes function code.
- **Examples:** AWS Lambda, Azure Functions, Google Cloud Functions.
- **Security:** No servers to manage/patch; but the function code itself must be secured; IAM permissions for functions must follow least privilege.

#### Cloud Storage Security
- Object storage (S3, Azure Blob) should default to private.
- Enable server-side encryption.
- Use signed URLs for time-limited access to private objects.
- Audit bucket/container access logs.

### Virtualization and Cloud Computing
- Cloud is built on virtualization.
- Type 1 hypervisors (VMware ESXi, KVM, Hyper-V) underpin cloud VM services.
- **Containers** (Docker, Kubernetes) are increasingly used alongside VMs in cloud environments.
- Security of the underlying virtualization layer is the cloud provider's responsibility.

## Why This Topic Matters
Cloud infrastructure is heavily tested on the SY0-701 exam. Key concepts: the three service models (IaaS/PaaS/SaaS) and who is responsible for what in each, the four deployment models (public/private/hybrid/community), CASB (visibility and control for cloud apps), CSPM (misconfiguration detection), and the shared responsibility model. Expect scenario questions about which deployment model fits a given requirement or what a CASB/CSPM does.
