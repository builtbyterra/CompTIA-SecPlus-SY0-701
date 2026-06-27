# Data Roles and Responsibilities
**Professor Messer – CompTIA Security+ SY0-701 – Objective 5.1**

## Overview
Effective data security requires clear assignment of roles and responsibilities for how data is owned, handled, and protected. Without defined ownership, data security becomes everyone's responsibility — which usually means no one's. This video covers the key data roles, their responsibilities, and how they work together to protect organizational data.

## Key Topics Covered

### Why Data Roles Matter
- Data is an organizational asset — it has value and requires protection.
- Different people interact with data in different ways and need different levels of access.
- Without clear ownership, security responsibilities fall through the cracks.
- Regulations (GDPR, HIPAA) require organizations to define roles for personal data processing.

### Key Data Roles

#### Data Owner
- **Who:** A senior business leader responsible for a specific data set or data domain.
- **Responsibilities:**
  - Determines the classification level of the data.
  - Decides who should have access and what level of access.
  - Approves access requests.
  - Accountable for the security of the data.
  - Signs off on data handling policies for their domain.
- **Not a technical role** — the data owner is the business person accountable for the data, not the person who manages the database.
- **Example:** The CFO is the data owner for financial records; the CHRO is the data owner for HR data.

#### Data Custodian / Steward
- **Who:** An IT or technical person responsible for the day-to-day management and protection of the data.
- **Responsibilities:**
  - Implement the security controls specified by the data owner.
  - Manage storage, backups, access controls, and encryption.
  - Ensure data integrity and availability.
  - Monitor and enforce access permissions.
  - Perform data quality checks.
- **Example:** The database administrator (DBA) who manages the HR database on behalf of the CHRO.
- The custodian takes direction from the data owner regarding classification and access requirements.

#### Data Processor
- **Who (GDPR context):** Any organization or person that processes personal data on behalf of a data controller.
- **Responsibilities:**
  - Process data only as instructed by the data controller.
  - Implement appropriate security measures.
  - Report breaches to the controller.
  - Cannot use the data for its own purposes.
- **Examples:** A payroll processing company, a cloud storage provider, a marketing email service.
- Must sign a Data Processing Agreement (DPA) with the controller.

#### Data Controller
- **Who (GDPR context):** The organization that determines the purposes and means of processing personal data.
- **Responsibilities:**
  - Determines why and how personal data is processed.
  - Accountable for compliance with GDPR.
  - Must ensure processors provide sufficient guarantees about data security.
  - Responsible for lawful basis for processing, privacy notices, and data subject rights.
- **Example:** A hospital that collects patient health information and decides how it is used.

#### Data Subject
- The individual whose personal data is being processed.
- Has rights under GDPR and other privacy regulations: Right to access, right to erasure, right to correction, right to portability, right to object.

#### Data Steward
- May overlap with custodian; sometimes used to mean the person responsible for data governance within a business unit.
- Ensures data quality, consistency, and compliance with data governance policies.

### Data Privacy Roles

#### Data Protection Officer (DPO)
- Required under GDPR for certain organizations (public bodies; organizations that process personal data at large scale or process sensitive categories).
- **Responsibilities:**
  - Advise the organization on GDPR compliance.
  - Monitor data protection practices.
  - Point of contact for data subjects and supervisory authorities.
  - Conduct Data Protection Impact Assessments (DPIAs).
- Must be independent — cannot be pressured to advise in ways that conflict with GDPR.
- Can be an employee or external contractor.

#### Privacy Officer / Chief Privacy Officer (CPO)
- Organizational leader responsible for privacy strategy and compliance.
- May fulfill the DPO role or oversee the DPO.
- Works with legal, security, and business units on privacy program.

### Data Classification and Handling

#### Classification Levels Drive Handling Requirements
- The data owner assigns a classification level; the classification drives how the custodian must handle the data.
- **Example:**
  - Classified as "Restricted" → Encrypted at rest and in transit; strict access controls; no cloud storage without approval; specific disposal procedures.
  - Classified as "Public" → No special handling required.

#### Handling Requirements by Classification (Corporate Example)
| Classification | Encryption | Access | Sharing | Disposal |
|---|---|---|---|---|
| Restricted | Required | Need-to-know only | Prohibited without authorization | Shred/destroy |
| Confidential | Required | Role-based | Internal only | Shred |
| Internal | Recommended | All employees | Within org | Standard |
| Public | Not required | Anyone | Freely | Standard |

### Data Processing Agreements (DPAs)
- Legal contracts between a data controller and data processor.
- Required under GDPR whenever personal data is shared with a third-party processor.
- **Must specify:**
  - Subject matter and duration of processing.
  - Nature and purpose of processing.
  - Type of personal data and categories of data subjects.
  - Obligations and rights of the controller.
  - Security requirements.
  - Sub-processor restrictions.

### Privacy Impact Assessments (PIAs) / Data Protection Impact Assessments (DPIAs)
- A structured assessment of the privacy risks of a new system, process, or data collection.
- **GDPR requires DPIAs** for processing that is likely to result in high risk to individuals.
- **What a PIA/DPIA covers:**
  - What data is being collected and why.
  - How the data will be used, stored, and shared.
  - Risks to individuals.
  - Mitigations to reduce risk.
  - Whether the residual risk is acceptable.
- **When to conduct:** Before implementing a new data collection system, surveillance system, or profiling operation.

### Accountability and Chain of Responsibility
- Data owner → Data custodian → Data users form a chain of accountability.
- Regulations hold data controllers accountable — even if a processor causes a breach.
- **Due diligence:** Controllers must verify processors meet security requirements (audits, certifications, DPAs).

## Why This Topic Matters
Data roles are tested on Security+ in the context of governance and compliance. Key exam concepts: data owner (business decision-maker, accountable), data custodian (technical implementer, manages controls), data processor (GDPR — processes on behalf of controller), data controller (GDPR — determines purposes of processing), DPO role and when required, and the relationship between classification and handling requirements. Scenario questions often ask: "Who is responsible for determining the classification of customer financial data?" → Data owner (the business leader, e.g., CFO).
