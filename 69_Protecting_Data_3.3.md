# Protecting Data
**Professor Messer – CompTIA Security+ SY0-701 – Objective 3.3**

## Overview
Data protection encompasses a broad set of technical and administrative controls designed to preserve data confidentiality, integrity, and availability throughout its lifecycle. This video covers DLP, access controls, data masking, geographic restrictions, and the full spectrum of data protection strategies.

## Key Topics Covered

### Data Loss Prevention (DLP)

#### What Is DLP?
- A set of technologies and policies that **detect and prevent unauthorized transmission of sensitive data**.
- Goal: Ensure sensitive information (PII, PHI, financial data, intellectual property) doesn't leave the organization without authorization.

#### DLP Deployment Points

##### Endpoint DLP
- Software on workstations and laptops.
- Controls: What can be copied to USB drives, printed, emailed, uploaded to web services.
- Can block or alert on attempts to copy sensitive files to removable media.
- **Examples:** Symantec DLP Endpoint, Microsoft Purview Endpoint DLP, Forcepoint.

##### Network DLP
- Inspects network traffic (email, web, FTP, IM) for sensitive data patterns.
- Placed at egress points (internet edge, email gateway).
- Can block or quarantine sensitive data in outbound traffic.
- **Challenge:** Cannot inspect encrypted traffic without TLS inspection.

##### Storage/Discovery DLP
- Scans data repositories (file servers, SharePoint, cloud storage, databases) to find sensitive data that shouldn't be stored there or that's improperly protected.
- Identifies misplaced data (e.g., SSNs stored in an unprotected spreadsheet on a file share).

#### DLP Data Identification Methods
- **Pattern matching / Regex:** Match patterns like SSN format (XXX-XX-XXXX), credit card number patterns.
- **Keyword matching:** Detect files containing "confidential," "trade secret," etc.
- **Data fingerprinting:** Create fingerprints of specific sensitive documents; detect when any portion of fingerprinted content is transmitted.
- **Machine learning:** Train models to classify data by content context.

### Access Controls for Data Protection

#### Role-Based Access Control (RBAC)
- Grant data access based on the user's role in the organization.
- Users only access data their role requires.
- **Example:** HR can access all employee records; Finance can access financial records; developers can access code repositories.

#### Attribute-Based Access Control (ABAC)
- Access decisions based on multiple attributes: user attributes, resource attributes, environment.
- More granular than RBAC.
- **Example:** A healthcare worker can access patient records if: (user.role = "nurse") AND (patient.unit = user.unit) AND (time.current = "working hours").

#### Need-to-Know Principle
- Even within the same access level/clearance, users should only access data they have a specific need to know for their current task.
- Applied in government/military classification environments but relevant to all organizations.

#### Data Access Governance (DAG)
- Systematically manage who has access to what data.
- Regular access reviews — remove permissions when no longer needed.
- **Entitlement management:** Track and manage all user data access rights.

### Geographic Restrictions / Data Residency

#### Data Localization Laws
- Some jurisdictions require that data about their citizens be stored within their borders.
- **Russia:** Personal data of Russian citizens must be stored on servers in Russia.
- **China (PIPL):** Strict requirements for processing Chinese residents' data.
- **Germany:** Many German companies and regulators prefer data stored in Germany.

#### GDPR Data Transfer Restrictions
- Personal data of EU residents may not be transferred outside the EU/EEA without adequate protections.
- **Mechanisms for lawful transfer:**
  - Adequacy decisions (countries the EU considers to have adequate protection).
  - Standard Contractual Clauses (SCCs).
  - Binding Corporate Rules (BCRs) — for intra-group transfers.

#### Cloud Data Residency Controls
- Cloud providers offer region-specific storage.
- Organizations must configure data to remain in approved regions.
- **Geo-restrictions:** Block access to data from unauthorized geographic regions.

### Encryption for Data Protection

#### Encryption Key Management
- The security of encrypted data depends entirely on the security of the encryption keys.
- Keys must be:
  - Generated securely (using a CSPRNG).
  - Stored securely (HSM, KMS).
  - Rotated periodically.
  - Revoked when compromised.
  - Backed up appropriately (if keys are lost, data is permanently lost).

#### Bring Your Own Key (BYOK)
- Organization generates and manages their own encryption keys.
- Cloud provider stores the key material but the organization controls it.
- More control than provider-managed keys.

#### Hold Your Own Key (HYOK)
- Most secure cloud option: Organization keeps the key entirely outside the cloud.
- Cloud provider cannot access the plaintext data even if compelled.
- Useful for highly regulated industries.

### Data Minimization
- Collect and store only the data that is actually needed for a specific purpose.
- **GDPR principle:** Data minimization is a core requirement.
- Less data stored = less data that can be breached = smaller compliance scope.
- Delete data that is no longer needed (data retention and disposal policies).

### Data Retention and Disposal

#### Data Retention Policies
- Define how long different types of data must be retained.
- Driven by: Legal requirements, regulatory requirements, business needs.
- **Examples:**
  - Email: 7 years (SEC rule for public companies).
  - Medical records: 7-10 years (HIPAA).
  - Payment card transaction logs: 1 year (PCI-DSS).

#### Legal Holds
- When litigation is anticipated or in progress, relevant data must be preserved — even if it would normally be deleted per retention policy.
- Failure to preserve can result in sanctions (spoliation of evidence).

#### Data Disposal / Sanitization
- When data is no longer needed, it must be properly disposed of.
- **Methods (NIST SP 800-88):**
  - **Clear:** Overwrite data (logical techniques — only effective for reusable devices).
  - **Purge:** Degaussing or cryptographic erasure (stronger; makes data recovery infeasible).
  - **Destroy:** Physical destruction (shredding, incineration). Highest assurance.

### Privacy Considerations

#### Privacy by Design
- Privacy and data protection are built into systems and processes from the beginning.
- Not a bolt-on afterthought.
- Core GDPR principle.

#### Anonymization vs. Pseudonymization
- **Anonymization:** Data cannot be linked back to an individual. Irreversible. GDPR doesn't apply to truly anonymized data.
- **Pseudonymization:** Replace identifying info with pseudonyms. Reversible (with the mapping table). Reduces risk but GDPR still applies.

#### Data Subject Rights (GDPR)
- Right to access, right to erasure ("right to be forgotten"), right to portability, right to object, right to rectification.
- Organizations must have processes to respond to data subject requests.

## Why This Topic Matters
Data protection is a broad topic spanning multiple Security+ objectives. Key exam concepts: DLP (endpoint, network, storage), the three methods of data identification (pattern matching, fingerprinting, machine learning), data retention and disposal methods (NIST SP 800-88 clear/purge/destroy), data residency and GDPR transfer restrictions, BYOK vs. HYOK for cloud key management, and privacy by design. These appear in scenario questions about how to protect specific types of data in specific situations.
