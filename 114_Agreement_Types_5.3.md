# Agreement Types
**Professor Messer – CompTIA Security+ SY0-701 – Objective 5.3**

## Overview
Formal agreements define the expectations, obligations, and terms between organizations and their third parties. Security professionals must understand the different types of agreements — service level agreements, memoranda of understanding, data sharing agreements, and others — and when each is appropriate. This video covers the key agreement types used in business and security contexts.

## Key Topics Covered

### Why Agreements Matter
- Agreements formalize expectations and create legal accountability.
- Without documented agreements, disputes about responsibility, quality, and security requirements are resolved by whoever has more leverage.
- Agreements enable enforcement — if a vendor breaches a security requirement, the agreement defines the remedy.
- Many regulations require specific agreements (HIPAA BAA, GDPR DPA).

### Service Level Agreement (SLA)

#### What It Is
- A contract between a service provider and a customer that defines the expected level of service.
- Includes: Measurable performance metrics and consequences for failure to meet them.

#### Key SLA Components
- **Uptime / Availability:** "The service will be available 99.9% of the time" (≈8.7 hours downtime/year).
  - 99.99% = ~52 minutes/year.
  - 99.999% = ~5 minutes/year.
- **Response time:** How quickly the provider responds to support requests.
- **Resolution time:** How long to resolve issues.
- **Performance metrics:** Latency, throughput, error rates.
- **Measurement period:** Monthly, quarterly, annually.
- **Penalties:** Service credits or financial penalties for SLA breaches.
- **Exclusions:** Planned maintenance, customer-caused outages may be excluded from SLA calculations.

#### Security SLA Considerations
- Patch response times: How quickly will the vendor apply critical patches?
- Breach notification SLA: How quickly will the vendor notify you of a breach?
- Audit rights: Right to review vendor's compliance with SLA.
- Data recovery SLA: RTO/RPO commitments.

### Memorandum of Understanding (MOU)

#### What It Is
- A non-binding (or less formal) agreement that documents mutual expectations and intentions between parties.
- Establishes: Goals, responsibilities, and framework for cooperation.
- **Not legally enforceable** in most cases — used where a formal contract isn't appropriate or isn't possible yet.

#### When Used
- Between government agencies or departments cooperating on a project.
- Early-stage business partnerships before a formal contract is executed.
- Non-commercial relationships (university research collaborations, nonprofits).
- Internal agreements between departments within the same organization.

#### MOU vs. Contract
- **MOU:** Intent and framework; typically non-binding.
- **Contract:** Legally binding; enforceable; includes consideration (payment or other exchange of value).

### Memorandum of Agreement (MOA)
- Similar to MOU but somewhat more formal — implies a stronger commitment to the documented terms.
- Often used in government contexts.
- May or may not be legally binding depending on jurisdiction and language.

### Business Partners Agreement (BPA)

#### What It Is
- A formal agreement between business partners that defines the terms of their relationship.
- **Contents:** Roles and responsibilities, profit/revenue sharing, decision-making authority, dispute resolution, intellectual property rights, exit terms.

#### Security Considerations in BPA
- Data sharing terms: What data is shared between partners and under what terms?
- Security obligations: Each partner's security responsibilities.
- Breach notification: What happens if one partner has a breach affecting shared data?
- Access controls: What access does each partner have to the other's systems?

### Non-Disclosure Agreement (NDA)

#### What It Is
- A legal contract that prevents parties from sharing confidential information.
- **One-way (unilateral):** One party promises not to disclose the other's confidential information.
- **Two-way (mutual):** Both parties agree to protect each other's confidential information.

#### When Used
- Before sharing sensitive business information with a potential vendor.
- When hiring employees or contractors who will access trade secrets.
- During merger/acquisition due diligence.
- Before sharing vulnerability details with a vendor (responsible disclosure).

#### NDA Scope
- Defines what information is considered confidential.
- Duration: How long the confidentiality obligation lasts.
- Exceptions: Information that is already public, independently developed, or required to be disclosed by law.

### Data Sharing Agreement (DSA) / Data Use Agreement (DUA)

#### What It Is
- An agreement governing how data shared between two parties will be used, protected, and ultimately disposed of.
- **Different from NDA:** Focuses on data use, not just keeping it secret.

#### Key Components
- What data is being shared.
- Permitted uses of the data.
- Security requirements for protecting the data.
- Prohibition on further sharing.
- Data retention and deletion requirements.
- Breach notification obligations.
- Compliance with applicable regulations (HIPAA, GDPR).

#### HIPAA Data Use Agreement
- Required when covered entities share a limited data set (de-identified PHI) with a research partner.
- The DUA specifies permitted uses and the obligation to protect the data.

### Business Associate Agreement (BAA)

#### What It Is
- A HIPAA-required contract between a covered entity (healthcare provider, insurer) and a business associate (any vendor who handles PHI).
- **Legally required under HIPAA** — no BAA = HIPAA violation for sharing PHI.

#### BAA Requirements
- Business associate agrees to:
  - Use PHI only as specified.
  - Implement appropriate security safeguards.
  - Report breaches to the covered entity.
  - Allow HHS audits.
  - Ensure subcontractors also have BAAs.
  - Return or destroy PHI at contract end.

### Data Processing Agreement (DPA)

#### What It Is
- **Required under GDPR** when a data controller shares personal data with a data processor.
- Governs how the processor may handle the personal data.

#### DPA Requirements (Article 28, GDPR)
- Process data only on documented instructions from the controller.
- Ensure confidentiality of processing.
- Implement appropriate security measures.
- Not engage subprocessors without controller authorization.
- Assist controller with data subject rights.
- Delete or return data at end of service.
- Provide all information necessary to demonstrate compliance.

### Interconnection Security Agreement (ISA)

#### What It Is
- An agreement between organizations connecting their networks, defining the security requirements for the connection.
- Common in government and military contexts.
- **Contents:** Technical requirements, protocols allowed, encryption requirements, monitoring requirements, incident response responsibilities.

### Right to Audit Clause
- Not a separate agreement type, but a critical clause in vendor contracts.
- Gives the customer the contractual right to audit the vendor's security controls.
- May include: Right to review documentation, interview staff, or conduct technical testing.
- Without this clause, organizations cannot verify vendor claims about security.

## Why This Topic Matters
Agreement types are directly tested on Security+. Key exam concepts: SLA (measurable service commitments), MOU (non-binding intent document), NDA (confidentiality), BAA (HIPAA requirement for business associates handling PHI), DPA (GDPR requirement for data processors), BPA (business partner terms), and ISA (network interconnection security requirements). Scenario questions will describe a relationship and ask which agreement type is needed — especially BAA vs. DPA, and SLA vs. MOU.
