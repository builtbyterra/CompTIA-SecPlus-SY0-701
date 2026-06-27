# Scripting and Automation
**Professor Messer – CompTIA Security+ SY0-701 – Objective 4.7**

## Overview
Scripting and automation are increasingly important in security operations — automating repetitive tasks, enabling consistent responses, reducing human error, and allowing security teams to scale their work. This video covers scripting languages used in security, automation use cases, infrastructure as code, and the security considerations that come with automation.

## Key Topics Covered

### Why Automation Matters in Security
- Security teams are overwhelmed — more alerts than analysts can handle manually.
- Automation reduces: Response time (seconds vs. minutes/hours), human error, cost of repetitive tasks.
- Enables: Consistent application of security policies, scaling operations without proportional headcount growth.
- **SOAR (Security Orchestration, Automation, and Response):** The formal discipline of automating security operations workflows.

### Common Scripting Languages in Security

#### Python
- The dominant language for security scripting and tool development.
- **Use cases:** Malware analysis, exploit development, vulnerability scanning, log analysis, API integration, data processing, penetration testing tools.
- Extensive security libraries: Scapy (packet manipulation), Requests (HTTP), Paramiko (SSH), PyCryptodome (cryptography).
- Readable, cross-platform, large ecosystem.

#### PowerShell (Windows)
- Microsoft's command-line shell and scripting language for Windows administration.
- **Security use cases:** Configuration management, log analysis, active directory automation, patch reporting, incident response automation.
- **Attacker use:** PowerShell is heavily used by attackers for living-off-the-land attacks — download and execute payloads, lateral movement, credential theft.
- **Defensive controls:** PowerShell Script Block Logging, PowerShell Transcription, AMSI (Anti-Malware Scan Interface).
- Constrained Language Mode: Restricts dangerous PowerShell capabilities.

#### Bash (Linux/macOS)
- Default shell scripting for Linux/Unix systems.
- **Use cases:** System administration, log parsing, file operations, automated security tasks, cron jobs.
- Commonly used in DevOps pipelines and cloud automation.

#### JavaScript / TypeScript
- Primarily web; increasingly used in security for: Browser automation, web application testing, Node.js security tools.

#### Ruby
- Used in some security tools (Metasploit framework is written in Ruby).

### Security Automation Use Cases

#### Automated Threat Response (SOAR Playbooks)
- Predefined automated workflows triggered by security alerts.
- **Example phishing playbook:**
  1. Alert fires: Phishing email detected.
  2. Automatically: Extract IoCs (sender, URLs, attachment hashes).
  3. Query: Check URLs and hashes against threat intelligence.
  4. Action: Quarantine the email across all mailboxes if malicious.
  5. Action: Block the sender domain at the email gateway.
  6. Action: Block the URL at the web proxy.
  7. Create: Incident ticket with all evidence attached.
  8. Notify: Security analyst for review.
- What used to take an analyst 30-60 minutes happens in seconds.

#### Automated Vulnerability Management
- Trigger scans after system changes.
- Automatically create tickets for newly discovered vulnerabilities.
- Track remediation SLA compliance.
- Generate reports for management automatically.

#### Security Baseline Enforcement
- Continuously check system configurations against security baselines.
- Automatically remediate drift: If a setting is changed from the secure baseline, automatically revert it.
- **Tools:** Ansible, Puppet, Chef, AWS Config, Azure Policy.

#### Log Analysis Automation
- Automatically parse and normalize logs from multiple sources.
- Apply correlation rules to detect patterns.
- Enrich events with threat intelligence automatically.
- Route alerts to appropriate teams based on rules.

#### User Lifecycle Automation
- Automatically create/disable accounts when HR system shows hire/termination.
- Automatically provision role-based access based on job title.
- Trigger access reviews on schedule.

#### Certificate Management Automation
- Monitor certificate expiration; alert or auto-renew before expiry.
- Automate CSR generation, validation, and deployment.
- ACME protocol (Let's Encrypt) enables fully automated certificate lifecycle.

### Infrastructure as Code (IaC)

#### What is IaC?
- Define infrastructure (servers, networks, firewalls, IAM policies) in code/configuration files.
- **Benefits:**
  - Consistent deployments — no manual configuration errors.
  - Version controlled — track changes, roll back if needed.
  - Auditable — infrastructure changes go through code review.
  - Repeatable — recreate environments exactly.
- **Tools:** Terraform, AWS CloudFormation, Azure Resource Manager, Ansible, Puppet.

#### IaC Security Benefits
- Security configurations encoded in templates and applied consistently.
- Security code review of infrastructure changes.
- Automated security scanning of IaC templates before deployment (Checkov, tfsec, KICS).
- Immutable infrastructure: Replace servers rather than modify running systems.

### CI/CD Pipeline Security (DevSecOps)

#### Secure CI/CD Pipeline
- Integrate security testing into the automated build and deployment pipeline.
- **Automated security stages:**
  - **SAST (Static Application Security Testing):** Scan code for vulnerabilities at build time.
  - **SCA (Software Composition Analysis):** Scan dependencies for known vulnerabilities.
  - **DAST (Dynamic Application Security Testing):** Test running application for vulnerabilities.
  - **Container scanning:** Check Docker images before deployment.
  - **IaC scanning:** Check infrastructure code before provisioning.
- **Shift left:** Move security testing earlier in the development lifecycle.

### Automation Security Risks

#### Script/Automation Vulnerabilities
- Scripts that are not properly secured become attack vectors.
- **Risks:**
  - Command injection: Unsanitized user input executed as commands.
  - Hardcoded credentials: Passwords, API keys embedded in scripts.
  - Excessive permissions: Scripts running with more privilege than needed.
  - Insecure file handling: Temp files readable by other processes.

#### Protecting Automation
- Store credentials in secrets managers (HashiCorp Vault, AWS Secrets Manager) — not in scripts.
- Apply least privilege to service accounts used by automation.
- Review and code-audit automation scripts.
- Use input validation to prevent injection.
- Log all automation actions for audit trail.

#### Automation Mistakes Amplified
- A script running a destructive action at scale can cause massive damage quickly.
- Test automation thoroughly in non-production environments before deployment.
- Build in safeguards: Dry-run modes, approval gates for destructive actions, rate limits.

### Orchestration
- **Orchestration:** Coordinating multiple automation tasks and systems to achieve a complex workflow.
- SOAR platforms orchestrate: SIEM alerts → enrichment → response → ticketing → notification.
- Container orchestration (Kubernetes): Automate deployment, scaling, and management of containerized applications.
- Security orchestration: Automatically coordinate firewall, EDR, email security, and directory services during an incident.

## Why This Topic Matters
Scripting and automation are tested on Security+ in the context of security operations efficiency. Key exam concepts: Python and PowerShell as the primary security scripting languages, SOAR playbooks for automated incident response, IaC for consistent and auditable infrastructure deployment, the security risks of automation (hardcoded credentials, excessive permissions, injection vulnerabilities), and the concept of shifting security left in the CI/CD pipeline. Understand why automation reduces mean time to respond (MTTR) and how it scales security operations.
