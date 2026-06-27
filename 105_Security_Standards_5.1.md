# Security Standards
**Professor Messer – CompTIA Security+ SY0-701 – Objective 5.1**

## Overview
Security standards provide specific, measurable requirements that organizations must meet to implement their security policies. They translate high-level policy intent into actionable technical and administrative requirements. This video covers major security frameworks and standards organizations use to structure and measure their security programs.

## Key Topics Covered

### Standards vs. Policies
- **Policy:** High-level statement of intent — "what" must be done.
- **Standard:** Specific mandatory requirements that implement the policy — "how specifically" it must be done.
- Standards are derived from policies and provide measurable criteria.
- **Example:** Policy says "protect sensitive data"; standard specifies "AES-256 encryption required for data at rest on all endpoints."

### Security Frameworks

#### NIST Cybersecurity Framework (CSF)
- Published by the National Institute of Standards and Technology.
- Voluntary framework widely adopted by US and global organizations.
- **Five core functions:**
  1. **Identify:** Understand assets, risks, and vulnerabilities.
  2. **Protect:** Implement safeguards to limit impact.
  3. **Detect:** Discover cybersecurity events.
  4. **Respond:** Take action on detected events.
  5. **Recover:** Restore capabilities after an incident.
- **CSF 2.0** (2024) adds a sixth function: **Govern** (organizational leadership and accountability).
- Organizations use the CSF to assess their current security posture (Current Profile) and target improvements (Target Profile).

#### NIST SP 800-53
- Comprehensive catalog of security controls for federal information systems.
- Organized into control families (Access Control, Audit and Accountability, Incident Response, etc.).
- Forms the basis for FedRAMP (Federal Risk and Authorization Management Program) used by cloud providers serving the federal government.
- Widely referenced by private sector as a comprehensive control library.

#### ISO/IEC 27001
- International standard for Information Security Management Systems (ISMS).
- **Certifiable:** Organizations can obtain ISO 27001 certification through third-party audit.
- Requires: Documented policies, risk assessment process, management commitment, continuous improvement.
- **ISO 27002:** Companion standard providing implementation guidance for ISO 27001 controls.
- Widely used globally; often required by international business partners.

#### ISO/IEC 27701
- Privacy extension to ISO 27001.
- Provides requirements for a Privacy Information Management System (PIMS).
- Aligns with GDPR and other privacy regulations.

#### CIS Controls (Center for Internet Security)
- Prioritized set of cybersecurity best practices.
- **18 control groups** organized in three implementation groups:
  - **IG1:** Essential cyber hygiene (small organizations or limited resources).
  - **IG2:** Adds controls for organizations with more resources.
  - **IG3:** Highest level — for organizations with mature security programs.
- **CIS Benchmarks:** Companion hardening guides for specific technologies (Windows, Linux, cloud platforms).
- Level 1: Basic security; Level 2: Defense-in-depth.

#### SOC 2 (Service Organization Control 2)
- An auditing standard for service organizations (cloud providers, SaaS companies).
- Evaluates controls related to the **Trust Services Criteria:**
  - **Security** (required): Protection against unauthorized access.
  - **Availability:** System is available as committed.
  - **Processing Integrity:** Processing is complete and accurate.
  - **Confidentiality:** Confidential information is protected.
  - **Privacy:** Personal information is handled per commitments.
- **SOC 2 Type 1:** Point-in-time assessment — controls are designed appropriately.
- **SOC 2 Type 2:** Period of time (typically 6-12 months) — controls operated effectively throughout.
- Commonly required by enterprise customers of SaaS vendors.

### Industry-Specific Standards

#### PCI DSS (Payment Card Industry Data Security Standard)
- Standard for organizations that store, process, or transmit cardholder data.
- Maintained by the PCI Security Standards Council.
- **12 requirements** covering: Network security, data protection, vulnerability management, access control, monitoring, and information security policies.
- Compliance is mandatory for organizations that accept card payments.
- **Assessment levels:** Self-assessment questionnaire (smaller merchants) or QSA (Qualified Security Assessor) audit.
- Non-compliance can result in fines and loss of ability to process card payments.

#### HIPAA (Health Insurance Portability and Accountability Act)
- US law protecting health information (PHI — Protected Health Information).
- **Security Rule:** Technical, administrative, and physical safeguards for electronic PHI (ePHI).
- **Privacy Rule:** Governs use and disclosure of PHI.
- **Breach Notification Rule:** Requirements for notifying affected individuals and HHS of breaches.
- Applies to: Covered entities (healthcare providers, insurers) and business associates (companies handling PHI on their behalf).

#### GDPR (General Data Protection Regulation)
- EU regulation governing processing of personal data of EU residents.
- Applies to organizations worldwide that process EU residents' data.
- **Key requirements:**
  - Lawful basis for processing personal data.
  - Data minimization: Collect only what's necessary.
  - Data subject rights: Right to access, right to erasure ("right to be forgotten"), right to portability.
  - Breach notification: 72 hours to supervisory authority; individuals if high risk.
  - Data Protection Officer (DPO) required for some organizations.
  - Privacy by design and default.
- **Penalties:** Up to 4% of global annual revenue or €20 million, whichever is higher.

#### CMMC (Cybersecurity Maturity Model Certification)
- US DoD framework for defense contractor cybersecurity.
- **Three levels:**
  - Level 1: Basic cyber hygiene (17 practices).
  - Level 2: Advanced (110 practices aligned with NIST SP 800-171).
  - Level 3: Expert (highest level).
- Third-party certification required for DoD contracts at certain levels.

### Technical Standards

#### Cryptographic Standards
- **FIPS 140-2/140-3:** Federal standard for cryptographic module validation.
- **AES:** Advanced Encryption Standard (FIPS-approved symmetric cipher).
- **RSA, ECC, DSA:** Asymmetric algorithms.
- Using FIPS-validated modules is required in federal environments and often in regulated industries.

#### Password Standards
- **NIST SP 800-63B:** Digital Identity Guidelines — defines authentication assurance levels.
- Covers: Password requirements, MFA, federated identity.

### Compliance vs. Security
- Compliance means meeting the minimum requirements of a standard or regulation.
- Compliance is not the same as security — an organization can be compliant but still insecure.
- Security goal: Protect the organization; compliance goal: Meet the standard.
- **Best practice:** Use standards as a floor, not a ceiling — build genuine security, not just checkbox compliance.

## Why This Topic Matters
Security standards are tested throughout Security+ governance and compliance topics. Key exam concepts: NIST CSF five functions (Identify/Protect/Detect/Respond/Recover), NIST SP 800-53 as the federal control catalog, ISO 27001 as the international ISMS standard, CIS Controls as prioritized best practices, SOC 2 Type 1 vs. Type 2 distinction, PCI-DSS for payment card data, HIPAA for health data, and GDPR for EU personal data (including the 72-hour breach notification requirement). Know which standard applies to which type of data and organization.
