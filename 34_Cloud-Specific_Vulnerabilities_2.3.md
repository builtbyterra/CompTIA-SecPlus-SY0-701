# Cloud-Specific Vulnerabilities
**Professor Messer – CompTIA Security+ SY0-701 – Objective 2.3**

## Overview
Cloud computing introduces unique security challenges that differ from traditional on-premises environments. This video covers vulnerabilities specific to cloud architectures — misconfigurations, insecure APIs, the shared responsibility model, and other cloud-specific risks.

## Key Topics Covered

### The Shared Responsibility Model
- In cloud environments, security responsibilities are **divided between the cloud provider and the customer**.
- The split varies by service model:
  - **IaaS (Infrastructure as a Service):** Provider secures physical hardware, networking, and hypervisor. Customer is responsible for OS, applications, data, identity.
  - **PaaS (Platform as a Service):** Provider secures the platform (OS, runtime). Customer is responsible for applications and data.
  - **SaaS (Software as a Service):** Provider secures almost everything. Customer is responsible for user access management and data.
- **Confusion about responsibilities is a leading cause of cloud breaches.**
- Customers often assume the cloud provider handles more security than they actually do.

### Cloud Misconfiguration (Most Common Cloud Vulnerability)
- The #1 cause of cloud security incidents.
- Examples:
  - **Publicly accessible S3 buckets (AWS):** Sensitive data (credentials, backups, personal data) stored in storage buckets with public read access. Numerous major breaches have resulted from this.
  - **Permissive firewall rules:** Security groups or network ACLs allowing all inbound traffic (0.0.0.0/0 on all ports).
  - **Unrestricted outbound access:** Allows data exfiltration or C2 communication.
  - **Disabled logging:** Cloud audit logging (CloudTrail, Azure Monitor) disabled, removing visibility.
  - **Overly permissive IAM roles:** Giving cloud services or users more permissions than needed.
- **Defenses:** Cloud Security Posture Management (CSPM) tools, automated compliance checks, Infrastructure-as-Code (IaC) with security policies baked in.

### Insecure APIs
- Cloud services are managed and accessed primarily through APIs.
- API security failures can expose cloud resources.
- **Risks:**
  - Authentication bypasses in cloud management APIs.
  - Overly permissive API keys.
  - API keys hardcoded in code repositories (a very common issue — developers accidentally commit API keys to GitHub).
  - Insufficient rate limiting → enables brute-force or enumeration attacks.
- **Defense:** Rotate API keys regularly, use least-privilege permissions, scan code repositories for exposed secrets (GitHub secret scanning, GitGuardian), implement API gateways with authentication and rate limiting.

### Insecure Cloud Storage
- Cloud object storage (S3, Azure Blob, GCS) is designed for easy access — can be misconfigured to be public.
- Even private storage can be accessed by overly permissive IAM roles.
- Unencrypted storage exposes data if the storage is accessed.
- **Defense:** Enable server-side encryption, private access by default, bucket policies, access logging.

### Insufficient Identity and Access Management (IAM)
- **Privilege escalation via IAM:** Overly permissive IAM roles can allow a compromised service to escalate privileges.
- **Cross-account access issues:** Misconfigured trust relationships between AWS/Azure/GCP accounts.
- **Lack of MFA:** Cloud console accounts without MFA are highly vulnerable.
- **Stale credentials:** Old access keys and accounts that should have been decommissioned.
- **Defense:** MFA on all accounts, regular IAM audits, principle of least privilege, just-in-time access.

### Cloud-Native Threats

#### Cryptojacking / Resource Abuse
- Attackers compromise cloud accounts and spin up large numbers of compute instances to mine cryptocurrency.
- The victim pays the enormous cloud bill.
- **Defense:** Billing alerts, resource quotas, cloud anomaly detection.

#### Cloud Account Hijacking
- Stealing cloud management console credentials or API keys.
- Complete access to all cloud resources under that account.
- **Attack path:** Phishing → steal cloud console credentials → log in → deploy malware, exfiltrate data, pivot.

#### Metadata Service Attacks (SSRF)
- Cloud VMs have a metadata service (e.g., `http://169.254.169.254/` on AWS).
- The metadata service provides instance details and temporary credentials.
- **SSRF (Server-Side Request Forgery):** If a web application can be tricked into making requests to internal services, an attacker can query the metadata service and steal temporary credentials.
- Led to the 2019 Capital One breach (AWS metadata service abused via SSRF).
- **Defense:** IMDSv2 (requires session token — prevents unauthenticated SSRF access to metadata), WAF rules to block SSRF attempts.

### Multi-Tenancy Risks
- Multiple customers share the same physical hardware in public clouds.
- **Data isolation** between tenants is critical.
- A vulnerability could theoretically allow one tenant to access another's data (though well-isolated hypervisors make this extremely rare in major cloud providers).
- **Side-channel attacks** like Spectre/Meltdown highlighted multi-tenant risks.

### Vendor Lock-In and Dependency
- Relying on a single cloud provider creates concentration risk.
- If the provider has an outage, all services go down.
- **Defense:** Multi-cloud strategy, cloud-agnostic architectures.

### Compliance and Data Sovereignty
- Data stored in cloud datacenters may be subject to the laws of the country where the datacenter resides.
- GDPR, HIPAA, PCI-DSS have specific requirements for data location and handling.
- Cloud providers offer region-specific storage to address this.

## Why This Topic Matters
Cloud security is a major focus of the SY0-701 exam, reflecting the industry shift to cloud. Key exam concepts: shared responsibility model (who is responsible for what), misconfiguration as the top cloud risk, insecure APIs, and SSRF targeting metadata services. Know specific examples (S3 bucket misconfiguration, exposed API keys) and the corresponding defenses (CSPM, least-privilege IAM, MFA, IMDSv2).
