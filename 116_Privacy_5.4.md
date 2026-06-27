# Privacy
**Professor Messer – CompTIA Security+ SY0-701 – Objective 5.4**

## Overview
Privacy is the right of individuals to control how their personal information is collected, used, and shared. While security protects data from unauthorized access, privacy ensures that even authorized data collection and use respects individuals' rights and expectations. This video covers privacy concepts, regulations, organizational roles, and how privacy and security work together to protect personal data.

## Key Topics Covered

### Privacy vs. Security
- **Security:** Protecting data from unauthorized access, modification, or disclosure.
- **Privacy:** Ensuring that data collection, use, and sharing respects individuals' rights and expectations.
- **Overlap:** Security is necessary for privacy (you can't have privacy without security), but security alone isn't sufficient for privacy.
- **Example:** An organization can be perfectly secure but still violate privacy by using customer data in ways customers didn't expect or consent to.

### Personal Information Categories

#### Personally Identifiable Information (PII)
- Information that can be used to identify a specific individual.
- **Direct identifiers (alone sufficient):** Full name, SSN, passport number, driver's license number, biometrics.
- **Indirect identifiers (combinations can identify):** Zip code + birthdate + gender can uniquely identify many individuals.
- Must be protected from unauthorized disclosure; subject to numerous regulations.

#### Sensitive PII (High Risk)
- Subset of PII requiring heightened protection.
- **Includes:** SSN, financial account numbers, medical information, biometrics, precise geolocation, racial/ethnic origin, political opinions, religious beliefs, sexual orientation.
- Breaches involving sensitive PII typically trigger notification requirements.

#### Protected Health Information (PHI)
- Health-related PII protected under HIPAA.
- Any individually identifiable health information.
- 18 HIPAA identifiers: Name, address, dates (DOB, admission), phone, fax, email, SSN, medical record number, account number, certificate number, VIN, URL, IP address, biometrics, full-face photos, unique identifiers.
- All 18 identifiers must be removed to create de-identified health data.

#### Financial Information
- Bank account numbers, credit/debit card numbers, tax information, income details.
- Protected under: GLBA, PCI-DSS, various state laws.

#### Biometric Data
- Fingerprints, facial recognition templates, iris scans, voiceprints, DNA.
- **Highly sensitive:** Cannot be changed if compromised.
- Regulated under: Illinois BIPA, other state biometric laws, GDPR (special category).

### Privacy Principles

#### Data Minimization
- Collect only the personal data that is necessary for the specified purpose.
- Don't collect "just in case" — only collect what is actually needed.
- Required by GDPR; good practice universally.

#### Purpose Limitation
- Use data only for the purpose it was collected for.
- Don't repurpose data without additional consent or legal basis.
- **Example:** Email addresses collected for order confirmations should not be used for marketing without additional consent.

#### Storage Limitation
- Retain personal data only as long as necessary for its purpose.
- Define retention periods; delete data when the retention period expires.
- "Permanent" retention is not acceptable for most personal data.

#### Notice and Transparency
- Individuals should know what data is being collected, why, and how it will be used.
- **Privacy notice / Privacy policy:** Document explaining data practices; must be clear and accessible.
- GDPR requires "privacy by design and default."

#### Consent
- For many processing activities, individuals must consent.
- Consent must be: Freely given, specific, informed, and unambiguous.
- Pre-ticked boxes are not valid consent under GDPR.
- Individuals can withdraw consent at any time.

#### Data Subject Rights (GDPR)
- **Right of access:** Individuals can request a copy of their personal data.
- **Right to rectification:** Correct inaccurate data.
- **Right to erasure ("right to be forgotten"):** Request deletion of personal data.
- **Right to restriction:** Limit how data is processed while a dispute is resolved.
- **Right to data portability:** Receive data in a machine-readable format to transfer to another provider.
- **Right to object:** Object to processing based on legitimate interests.
- Organizations must respond to data subject requests within 30 days (GDPR).

### Privacy Program Components

#### Privacy Policy
- Public document explaining how the organization collects, uses, shares, and protects personal data.
- Must be: Accessible, clear (avoiding legalese), accurate, current.
- Required by: GDPR, CCPA, many state laws, FTC guidelines.
- Should cover: Data collected, purposes, sharing, retention, subject rights, contact information.

#### Privacy Notice
- A more specific notice provided at the point of data collection.
- Shorter than a privacy policy; specific to the collection context.
- **Example:** A form collecting health information for insurance includes a HIPAA notice of privacy practices.

#### Privacy Impact Assessment (PIA) / Data Protection Impact Assessment (DPIA)
- Structured assessment of privacy risks before launching a new data collection activity.
- **GDPR requires DPIA** for high-risk processing (surveillance, profiling, sensitive categories at scale).
- **Process:**
  1. Describe the processing.
  2. Assess necessity and proportionality.
  3. Identify and assess risks to data subjects.
  4. Identify measures to mitigate risks.
  5. Determine if residual risk is acceptable.
- Result: Decision to proceed, modify, or abandon the processing activity.

#### Data Retention and Deletion
- Define retention periods for all personal data.
- Automate deletion when retention periods expire.
- Right to erasure requests must be honored within regulatory timeframes.
- Retention policy must balance business need, legal obligation, and privacy rights.

### Organizational Privacy Roles

#### Chief Privacy Officer (CPO) / Privacy Officer
- Executive responsible for the organization's privacy program.
- Oversees: Privacy policy, compliance, training, DPIA process, data subject rights.

#### Data Protection Officer (DPO)
- Required under GDPR for certain organizations.
- **Must be assigned when:**
  - Organization is a public body.
  - Organization processes sensitive categories of data at large scale.
  - Organization systematically monitors individuals at large scale (e.g., behavioral tracking).
- **Independence:** Must be independent; cannot be dismissed for performing DPO duties.
- **Tasks:** Monitor GDPR compliance, advise on DPIAs, cooperate with supervisory authorities, serve as contact point for data subjects.

### Privacy by Design and Default

#### Privacy by Design (PbD)
- Seven principles developed by Ann Cavoukian:
  1. Proactive, not reactive — prevent privacy risks, don't remediate them.
  2. Privacy as the default setting.
  3. Privacy embedded into design.
  4. Full functionality — privacy and security as mutual, not competing.
  5. End-to-end security throughout the data lifecycle.
  6. Visibility and transparency.
  7. Respect for user privacy.
- Required by GDPR: Article 25 mandates Data Protection by Design and by Default.

#### Privacy by Default
- Default settings must be privacy-protective.
- No additional action by the individual should be required to activate privacy protection.
- **Example:** Social media profiles should default to private, not public.

### Data De-identification and Anonymization

#### De-identification
- Removing identifying information from data so it can no longer be linked to a specific individual.
- HIPAA defines two methods:
  - **Expert determination:** Statistical expert certifies the data is de-identified.
  - **Safe harbor:** Remove all 18 HIPAA identifiers.
- De-identified data is no longer PHI under HIPAA.

#### Anonymization
- Similar to de-identification; often used in GDPR context.
- Anonymized data is outside GDPR scope — it can no longer be re-linked to an individual.
- **Challenge:** True anonymization is difficult; re-identification attacks are possible.

#### Pseudonymization
- Replace identifying fields with pseudonyms (randomly generated tokens).
- The original data and pseudonym mapping are kept separately.
- Still considered personal data (GDPR) — just with reduced risk.
- Reduces breach impact — pseudonymized data is less useful to attackers.

## Why This Topic Matters
Privacy is tested on Security+ as part of the governance and compliance domain. Key exam concepts: PII categories and definitions, PHI under HIPAA, GDPR data subject rights (especially right to erasure and portability), privacy by design and default, data minimization, purpose limitation, DPO role and when required, PIAs/DPIAs, and the difference between de-identification (removes identifiers), anonymization (cannot be re-linked), and pseudonymization (still personal data, lower risk). Know the difference between privacy (individuals' rights over their data) and security (protecting data from unauthorized access).
