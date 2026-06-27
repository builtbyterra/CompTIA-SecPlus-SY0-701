# Compliance
**Professor Messer – CompTIA Security+ SY0-701 – Objective 5.4**

## Overview
Compliance means meeting the requirements established by laws, regulations, standards, and contracts. For security professionals, compliance drives many security investments and shapes the minimum baseline of controls an organization must implement. This video covers the compliance landscape, key regulations, compliance frameworks, and the organizational structures needed to maintain compliance.

## Key Topics Covered

### What Is Compliance?
- Meeting the requirements of applicable laws, regulations, standards, and contracts.
- **Compliance is not the same as security:**
  - Compliance: Meeting the minimum required standard.
  - Security: Actually protecting the organization.
  - An organization can be compliant but still insecure — and insecure but still compliant.
  - Best practice: Use compliance as a floor, not a ceiling.
- Non-compliance consequences: Fines, penalties, loss of operating licenses, inability to process payments, lawsuits, reputational damage.

### Compliance Drivers

#### Laws and Regulations (Mandatory)
- Legal requirements that organizations must meet.
- Enforced by government agencies; non-compliance can result in criminal penalties.
- **Examples:** HIPAA, GDPR, SOX, GLBA, FERPA, COPPA.

#### Industry Standards (Mandatory for Participants)
- Requirements set by industry bodies; technically voluntary but required to participate in the ecosystem.
- **Example:** PCI-DSS — not a law, but card brands require compliance to accept card payments. Non-compliance = losing ability to process credit cards.

#### Contractual Requirements
- Security requirements embedded in contracts with customers or partners.
- **Example:** A large enterprise customer requires SOC 2 Type 2 certification as a vendor requirement.

### Key Compliance Frameworks and Regulations

#### HIPAA (Health Insurance Portability and Accountability Act)
- **Who must comply:** Covered entities (healthcare providers, insurers, clearinghouses) and their business associates.
- **Protected data:** PHI — Protected Health Information.
- **Key requirements:**
  - Administrative safeguards: Policies, training, risk analysis, workforce management.
  - Physical safeguards: Facility access, workstation controls, device controls.
  - Technical safeguards: Access controls, audit controls, encryption (addressable).
  - Breach notification: Notify HHS within 60 days; notify affected individuals.
- **Enforcement:** OCR (Office for Civil Rights) at HHS.
- **Penalties:** $100 to $50,000 per violation; up to $1.9M per violation category per year; criminal penalties for willful violations.

#### GDPR (General Data Protection Regulation)
- **Who must comply:** Any organization processing personal data of EU residents, regardless of the organization's location.
- **Key principles:**
  - Lawful basis for processing (consent, contract, legal obligation, legitimate interests, etc.).
  - Purpose limitation: Use data only for stated purposes.
  - Data minimization: Collect only what's necessary.
  - Storage limitation: Don't keep data longer than necessary.
  - Accuracy: Keep data accurate.
  - Integrity and confidentiality: Protect data appropriately.
  - Accountability: Document and demonstrate compliance.
- **Data subject rights:** Access, erasure, correction, portability, objection, restriction.
- **Breach notification:** 72 hours to supervisory authority; notify individuals if high risk.
- **Penalties:** Up to 4% of global annual revenue or €20M, whichever is higher.
- **Data Protection Officer (DPO):** Required for certain organizations.

#### PCI-DSS (Payment Card Industry Data Security Standard)
- **Who must comply:** Organizations that store, process, or transmit cardholder data.
- **12 requirements:**
  1. Install and maintain firewalls.
  2. Don't use vendor-supplied default passwords.
  3. Protect stored cardholder data.
  4. Encrypt transmission of cardholder data.
  5. Use and maintain antivirus.
  6. Develop and maintain secure systems.
  7. Restrict access to cardholder data by need-to-know.
  8. Identify and authenticate access.
  9. Restrict physical access.
  10. Track and monitor access.
  11. Regularly test security systems.
  12. Maintain information security policy.
- **Assessment:**
  - Small merchants: Self-Assessment Questionnaire (SAQ).
  - Large merchants/service providers: QSA (Qualified Security Assessor) on-site audit.
- **Penalties:** Card brand fines; increased transaction fees; loss of ability to process cards.

#### SOX (Sarbanes-Oxley Act)
- **Who must comply:** US publicly traded companies.
- **Focus:** Financial reporting integrity; preventing financial fraud.
- **Relevant to security:** Section 404 requires management to assess and attest to the effectiveness of internal controls over financial reporting.
- **Security implications:** Audit logging, access controls, separation of duties for financial systems.
- **Enforced by:** SEC.

#### GLBA (Gramm-Leach-Bliley Act)
- **Who must comply:** Financial institutions (banks, insurance, investment firms).
- **Focus:** Protection of nonpublic personal information (NPI) of customers.
- **Safeguards Rule:** Requires a written security plan to protect customer financial information.

#### FERPA (Family Educational Rights and Privacy Act)
- **Who must comply:** Educational institutions receiving federal funding.
- **Focus:** Protects education records; gives students/parents rights to access and control records.

#### COPPA (Children's Online Privacy Protection Act)
- **Who must comply:** Websites and online services that collect personal information from children under 13.
- **Requirements:** Parental consent before collection; privacy notice; data deletion rights.

#### CCPA (California Consumer Privacy Act)
- **Who must comply:** Large businesses that collect California residents' personal information.
- **Rights:** Right to know, right to delete, right to opt out of sale of personal data.
- **CPRA (2023):** Enhanced version of CCPA with additional rights.

### Compliance Program Components

#### Compliance Officer / Chief Compliance Officer (CCO)
- Responsible for managing the compliance program.
- Ensures policies align with regulations.
- Monitors compliance status.
- Reports to executive leadership and board on compliance posture.

#### Compliance Monitoring
- Continuous monitoring to ensure controls remain effective and compliant.
- Regular assessments: Internal audits, compliance scans, control testing.
- Track: Which regulations apply, which requirements are met, which have gaps.

#### Compliance Training
- All employees must understand their compliance obligations.
- Role-specific training: Employees who handle PHI get HIPAA training; finance staff get SOX training.
- Document training completion for audit evidence.

#### Documentation and Evidence
- Compliance requires proof that controls are implemented.
- **Evidence types:** Policies, procedures, training records, audit logs, test results, risk assessments, vendor contracts.
- Maintain evidence for the retention period required by the regulation.

#### Compliance Reporting
- Regular reports to management on compliance status.
- Gap analysis: Where are the gaps between current controls and requirements?
- Remediation tracking: What is being done to close gaps?

### Penalties for Non-Compliance

| Regulation | Maximum Penalty |
|---|---|
| GDPR | 4% of global revenue or €20M |
| HIPAA | $1.9M per violation category/year; criminal sanctions |
| PCI-DSS | Card brand fines + loss of processing ability |
| SOX | Fines up to $5M; prison up to 20 years for executives |

## Why This Topic Matters
Compliance is tested throughout Security+ as a driver for security controls. Key exam concepts: HIPAA (PHI, covered entities, BAAs, 60-day notification), GDPR (EU personal data, 72-hour notification, DPO, right to erasure), PCI-DSS (12 requirements, cardholder data), SOX (financial reporting integrity), CCPA (California privacy), and the distinction between compliance (meeting minimums) and security (actually protecting the organization). Scenario questions often identify a type of data and ask which regulation applies.
