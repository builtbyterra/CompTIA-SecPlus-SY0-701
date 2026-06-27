# Data Types and Classifications
**Professor Messer – CompTIA Security+ SY0-701 – Objective 3.3**

## Overview
Data classification is the process of organizing data into categories based on its sensitivity, value, and the impact of its unauthorized disclosure. Proper data classification is fundamental to applying appropriate security controls to the right data. This video covers data classification schemes, data types, and the regulatory frameworks that drive classification requirements.

## Key Topics Covered

### What Is Data Classification?
- The process of assigning a **category (label)** to data based on its:
  - **Sensitivity:** How harmful would disclosure be?
  - **Value:** How important is this data to the organization?
  - **Regulatory requirements:** Is it subject to specific laws or regulations?
- Classification determines what security controls (access restrictions, encryption, retention) apply to the data.

### Government/Military Classification Schemes
- Strictly hierarchical classification with mandatory access control (MAC).
- **Top Secret (TS):** Unauthorized disclosure would cause "exceptionally grave damage" to national security.
- **Secret:** Unauthorized disclosure would cause "serious damage."
- **Confidential:** Unauthorized disclosure would cause "damage."
- **Controlled Unclassified Information (CUI):** Government-created information that must be protected but not classified (replaced "Sensitive But Unclassified").
- **Unclassified:** No restriction on disclosure.
- Access requires: appropriate clearance level, formal access approval, and need-to-know.

### Commercial/Corporate Classification Schemes
- Organizations define their own schemes (no universal standard).
- Typically 3-4 levels:

#### Common 4-Level Corporate Scheme
1. **Public:** No restrictions; can be freely shared. Marketing materials, press releases.
2. **Internal (Internal Use Only):** Not harmful if disclosed but should stay within the organization. Internal memos, process documentation.
3. **Confidential:** Sensitive business information. Unauthorized disclosure would harm the organization. Financial data, business plans, customer lists, proprietary processes.
4. **Restricted (Highly Confidential / Secret):** Most sensitive. Unauthorized disclosure would cause significant harm. Trade secrets, personal data (PII/PHI), merger/acquisition plans, encryption keys.

#### Simpler 3-Level Scheme
- Public → Internal → Confidential
- Or: Unclassified → Sensitive → Classified

### Data Types and Categories

#### PII (Personally Identifiable Information)
- Information that can identify, directly or indirectly, a specific individual.
- **Examples:** Name, Social Security Number, date of birth, address, phone number, email, IP address, biometric data, financial account numbers.
- Protected by: GDPR, CCPA, state privacy laws.
- Requires: Access controls, encryption, breach notification procedures.

#### PHI (Protected Health Information)
- Health information that can be linked to an individual.
- **Examples:** Medical records, diagnoses, prescriptions, insurance information, any health information combined with identity.
- Protected by: HIPAA in the US.
- Requires: Strict access controls, audit logging, encryption, business associate agreements.

#### Financial Data
- Credit card numbers, bank account numbers, financial transaction data.
- Protected by: PCI-DSS (payment cards), GLB Act (financial institutions), SOX (public companies' financial reporting).
- **PCI-DSS data categories:**
  - **CHD (Cardholder Data):** Full PAN (Primary Account Number), cardholder name, expiration date, service code.
  - **SAD (Sensitive Authentication Data):** CVV/CVV2, full magnetic stripe data, PIN data. Must never be stored after authorization.

#### Intellectual Property (IP)
- Trade secrets, patents, copyrights, proprietary algorithms, source code, formulas.
- Immense business value; often more valuable than physical assets.
- Must be protected from insider theft and external espionage.

#### Legal and Regulatory Data
- Contracts, legal communications, compliance documentation.
- May be subject to attorney-client privilege.

#### Public Data
- Data intended for public consumption; no confidentiality requirement.
- Still requires integrity protection — you don't want public data tampered with.

### Regulatory Drivers for Data Classification

| Regulation | Type of Data | Geographic Scope |
|---|---|---|
| GDPR | Personal data of EU residents | EU + anywhere processing EU data |
| HIPAA | Health information (PHI) | US healthcare |
| PCI-DSS | Payment card data | Global (any org accepting cards) |
| SOX | Financial records of public companies | US public companies |
| GLBA | Financial data at financial institutions | US financial institutions |
| CCPA | California residents' personal data | Any org with CA customers |
| FERPA | Student education records | US educational institutions |

### Data Labeling
- Once classified, data should be **labeled** to communicate its classification.
- **Physical labels:** Stamp "CONFIDENTIAL" on printed documents.
- **Digital labels:** Metadata tags, file properties, email headers (e.g., sensitivity labels in Microsoft 365).
- **Automated classification:** Tools that automatically classify documents based on content patterns (DLP, Microsoft Purview, Varonis).

### Data Handling Requirements by Classification
Higher classification = stricter handling requirements:
- **Access control:** Who can access the data.
- **Encryption:** Required in transit and/or at rest.
- **Transmission restrictions:** Can it be emailed? Transmitted over insecure channels?
- **Storage restrictions:** Where can it be stored? (On-premises only? Specific cloud regions?)
- **Retention:** How long must it be kept? How must it be disposed of?
- **Breach notification:** If disclosed, who must be notified and when?

### Data Ownership
- **Data Owner:** Executive/manager responsible for a data asset; determines classification and access policy; not the person who creates the data.
- **Data Custodian:** IT staff responsible for implementing the security controls defined by the data owner; manages storage, backup, encryption.
- **Data Processor:** Any entity that processes data on behalf of the data owner/controller.
- **Data Controller (GDPR):** The entity that determines the purpose and means of processing personal data.
- **Data Subject:** The individual whose personal data is being processed.

## Why This Topic Matters
Data classification is tested on Security+ in the context of data governance, DLP, and compliance. Key exam concepts: the levels of government classification (Top Secret/Secret/Confidential/CUI/Unclassified), typical corporate classification levels (Public/Internal/Confidential/Restricted), what PII and PHI are, which regulations protect each data type, and the data owner vs. custodian distinction. Classification is the foundation for all data protection decisions.
