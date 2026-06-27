# Third-Party Risk Assessment
**Professor Messer – CompTIA Security+ SY0-701 – Objective 5.3**

## Overview
Organizations increasingly rely on vendors, cloud providers, and partners — each of which extends the organization's attack surface. Third-party risk assessment is the process of evaluating the security posture of these external parties to ensure they don't introduce unacceptable risk. This video covers the vendor assessment process, due diligence methods, and ongoing monitoring of third-party risk.

## Key Topics Covered

### Why Third-Party Risk Matters
- Modern organizations depend on dozens or hundreds of third parties: SaaS vendors, cloud providers, contractors, supply chain partners, managed service providers.
- **Each third party is a potential attack vector:**
  - SolarWinds breach: Attackers compromised a vendor update to reach thousands of customers.
  - Kaseya VSA: MSP software compromised; ransomware deployed to MSP customers.
  - Target breach (2013): Attackers entered Target's network through an HVAC contractor.
- **Your security is only as strong as your weakest vendor link.**
- Regulations require third-party risk management: HIPAA (business associates), GDPR (processors), PCI-DSS (service providers), SOC 2.

### Categories of Third-Party Risk

#### Data Risk
- Vendor has access to or stores your sensitive data.
- A breach at the vendor = a breach of your data.
- **High risk:** Payroll processors, healthcare clearinghouses, cloud storage providers.

#### Access Risk
- Vendor has direct access to your systems.
- A compromised vendor account can be used to attack your network.
- **High risk:** Managed service providers, IT vendors with remote access, facilities management.

#### Operational Risk
- Organization depends on the vendor for critical operations.
- Vendor outage → your operations are disrupted.
- **High risk:** Cloud providers hosting critical applications, payment processors.

#### Legal and Regulatory Risk
- Vendor's poor security practices create compliance violations for your organization.
- Under HIPAA, you are responsible for Business Associates (BAs) who handle PHI.
- Under GDPR, you are responsible for Data Processors you engage.

### Vendor Assessment Process

#### Step 1: Vendor Identification and Tiering
- Inventory all third parties (often more than organizations expect).
- **Tier by risk level:**
  - **Tier 1 (Critical):** Access to sensitive data or critical systems; full assessment required.
  - **Tier 2 (High):** Significant access or data handling; detailed assessment.
  - **Tier 3 (Medium):** Limited access; standard questionnaire.
  - **Tier 4 (Low):** Minimal risk (public-only data, no access); minimal assessment.
- Focus detailed due diligence on highest-risk vendors.

#### Step 2: Security Questionnaires
- Standardized questionnaires to assess vendor security practices.
- Ask about: Security policies, access controls, encryption, patch management, incident response, employee training, subprocessors.
- **Industry standard questionnaires:**
  - **SIG (Standardized Information Gathering):** Shared Assessments SIG — comprehensive; widely used.
  - **CAIQ (Consensus Assessments Initiative Questionnaire):** Cloud Security Alliance — for cloud providers.
  - **VSAQ (Vendor Security Assessment Questionnaire):** Various organizations' internal questionnaires.
- Limitation: Self-reported; vendors may misrepresent their controls.

#### Step 3: Document Review
- Request and review vendor security documentation:
  - **SOC 2 Type 2 report:** Independent audit of security controls over time — highest confidence.
  - **ISO 27001 certification:** Third-party certified ISMS.
  - **Penetration test results:** Evidence of regular security testing (last 12 months).
  - **Security policy documents.**
  - **Business continuity / disaster recovery plans.**
- SOC 2 Type 2 is the gold standard — it covers a period of operation (6-12 months), not just a point in time.

#### Step 4: On-Site Assessment / Audit
- For highest-risk vendors: Conduct an on-site security assessment.
- Review physical security, observe practices, interview staff.
- May include: Technical testing of vendor systems (with authorization).
- Resource-intensive; typically reserved for Tier 1 critical vendors.

#### Step 5: Contractual Requirements
- Security requirements must be formalized in contracts.
- **Key contract clauses:**
  - Security standards the vendor must maintain.
  - Right to audit: Organization's right to audit vendor security.
  - Data handling and breach notification obligations.
  - Subprocessor restrictions (vendor cannot subcontract data processing without approval).
  - Incident notification timelines.
  - Data return or deletion upon contract termination.
- **BAA (Business Associate Agreement):** Required under HIPAA for vendors handling PHI.
- **DPA (Data Processing Agreement):** Required under GDPR for data processors.
- **NDA (Non-Disclosure Agreement):** Protects confidential information shared with vendor.

### Ongoing Third-Party Monitoring

#### Continuous Monitoring
- Third-party risk doesn't end at contract signing — it requires continuous monitoring.
- **Monitoring activities:**
  - Annual re-assessment via questionnaire.
  - Reviewing vendor security advisories and breach notifications.
  - Monitoring vendor's security rating (BitSight, SecurityScorecard) — external scoring of vendor security posture based on observed behavior.
  - Reviewing SOC 2 reports annually.
  - Monitoring for news of vendor incidents.

#### Security Ratings Services
- External services that continuously assess vendor security posture based on observable signals.
- **Signals:** Open ports, TLS configuration, dark web data leaks, email security (SPF/DKIM/DMARC), historical incidents.
- **Examples:** BitSight, SecurityScorecard, RiskRecon.
- Provides ongoing visibility without vendor cooperation.
- Lower score = higher risk signal.

#### Vendor Incident Response
- What happens if a vendor has a breach that affects your data?
- Contract should require: Immediate notification, cooperation with your investigation, evidence preservation.
- Prepare a vendor incident response playbook.
- Know who to call at the vendor in an emergency.

### Supply Chain Risk

#### Software Supply Chain
- Third-party software libraries and components are integrated into your applications.
- A compromised component affects all applications that use it.
- **Log4Shell:** Vulnerability in Log4j library used in thousands of applications worldwide.
- **SolarWinds:** Malicious code injected into software build pipeline.
- **Controls:**
  - **SBOM (Software Bill of Materials):** Inventory of all software components and their versions.
  - **SCA (Software Composition Analysis):** Automated scanning for vulnerable dependencies.
  - Verify software signatures; only use software from trusted sources.

#### Hardware Supply Chain
- Hardware components (chips, network equipment) could be tampered with during manufacturing or shipping.
- **Controls:** Purchase from trusted suppliers; verify hardware integrity; use Trusted Platform Module (TPM) for attestation.

### Fourth-Party Risk
- Risk from your vendors' vendors.
- If Vendor A uses Vendor B to store your data, Vendor B's breach affects you.
- Contracts should require disclosure of subprocessors and flow-down security requirements.

## Why This Topic Matters
Third-party risk is tested on Security+ in the supply chain and vendor risk context. Key exam concepts: the SolarWinds supply chain attack as the defining example, due diligence methods (questionnaires, SOC 2 reports, penetration tests), contractual requirements (BAA for HIPAA, DPA for GDPR, right to audit), ongoing monitoring (security ratings services), SBOM for software supply chain visibility, and the concept of fourth-party risk. Scenario questions may describe a vendor relationship and ask what due diligence is required or which contract document is needed.
