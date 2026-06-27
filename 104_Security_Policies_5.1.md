# Security Policies
**Professor Messer – CompTIA Security+ SY0-701 – Objective 5.1**

## Overview
Security policies are the formal rules and guidelines that define how an organization manages its security program. They establish expectations, communicate requirements, assign responsibilities, and provide the authority for security controls. This video covers the types of security policies, what they should contain, and how they fit into the larger governance framework.

## Key Topics Covered

### What Is a Security Policy?
- A formal document that states management's intent regarding security.
- Sets rules, requirements, and expectations for the organization.
- **Provides the authority** for security controls — without a policy, security requirements have no formal backing.
- Should be: Clear, comprehensive, enforceable, aligned with business objectives, reviewed regularly.

### Policy Hierarchy

#### Policy → Standard → Procedure → Guideline
- **Policy:** High-level management statement of intent. "All remote access must use MFA."
- **Standard:** Specific, mandatory technical requirements derived from the policy. "Remote access must use FIDO2 hardware keys or TOTP authenticator apps."
- **Procedure:** Step-by-step instructions for implementing a standard. "How to enroll your hardware key in the MFA system."
- **Guideline:** Recommended (non-mandatory) best practices. "It is recommended that you register a backup MFA method."
- Policies are mandatory; guidelines are advisory.

### Organizational Security Policies

#### Acceptable Use Policy (AUP)
- Defines what is and is not acceptable use of organizational IT resources.
- **Covers:** Internet use, email use, personal device use, prohibited activities, monitoring disclosure.
- All employees must acknowledge and sign the AUP.
- Provides legal protection for the organization if an employee misuses systems.
- **Key elements:** Authorized uses, prohibited uses (illegal content, hacking, personal business), monitoring notice, consequences for violations.

#### Information Security Policy
- Overarching policy governing how information assets are protected.
- **Contents:** CIA Triad commitments, access control requirements, encryption requirements, incident reporting requirements, roles and responsibilities.
- Top-level policy that other security policies flow from.

#### Data Classification Policy
- Defines how data is classified based on sensitivity.
- **Corporate classification levels (example):** Public → Internal → Confidential → Restricted.
- Defines: How to handle each classification; who can access it; encryption requirements; disposal requirements.
- Aligns with regulatory requirements (PHI under HIPAA, cardholder data under PCI-DSS).

#### Access Control Policy
- Defines how access to systems and data is granted, managed, and revoked.
- **Contents:** Least privilege principle, separation of duties requirements, access review schedule, account provisioning/deprovisioning procedures.

#### Password Policy
- Defines password requirements.
- **Contents (aligned with NIST SP 800-63B):** Minimum length, complexity requirements (if any), MFA requirements, account lockout settings, prohibited passwords (dictionary words, known-breached passwords).

#### Remote Access Policy
- Defines requirements for connecting to organizational systems from outside the network.
- **Contents:** Approved VPN solutions, MFA requirement, device security requirements (patched, encrypted, MDM enrolled), prohibited access methods.

#### Incident Response Policy
- Defines the organization's approach to handling security incidents.
- **Contents:** Definition of an incident, IR team roles and authority, reporting requirements, escalation procedures, notification obligations.

#### Change Management Policy
- Defines how changes to IT systems are approved and implemented.
- **Contents:** Change request process, Change Advisory Board (CAB), emergency change procedures, testing requirements, backout plan requirements.

#### Physical Security Policy
- Defines how physical security controls are implemented.
- **Contents:** Facility access control, visitor management, clean desk policy, media handling, equipment disposal requirements.

#### BYOD / Mobile Device Policy
- Defines requirements for personal devices used for work.
- **Contents:** MDM enrollment requirements, approved applications, data separation requirements, remote wipe authorization, lost device reporting.

#### Third-Party / Vendor Policy
- Defines security requirements for vendors and third parties with access to organizational systems or data.
- **Contents:** Security assessment requirements, contractual security obligations, DPA (Data Processing Agreement) for GDPR.

#### Social Media Policy
- Defines acceptable use of social media by employees.
- **Security focus:** Prevent disclosure of sensitive information, prevent social engineering targeting.

### Policy Lifecycle

#### Development
- Identify the need (regulatory requirement, security incident, audit finding).
- Draft by security team; review by legal, HR, business units.
- Approval by management/executive leadership.

#### Communication
- Communicate policies to all affected personnel.
- Require employees to read and acknowledge policies (signed acknowledgment).
- Include policies in new employee onboarding.

#### Implementation
- Translate policies into technical controls and procedures.
- Train personnel on requirements and procedures.
- Deploy tools that enforce policy (DLP, firewall, MDM).

#### Monitoring and Enforcement
- Monitor compliance with policies.
- Investigate and address violations.
- Consistent enforcement is critical — policies without enforcement are ineffective.

#### Review and Update
- Review policies regularly (at minimum annually).
- Update when: Regulations change, technology changes, the business changes, incidents reveal gaps.
- Version control policies — track when they were last updated.

### Policy Enforcement Mechanisms
- **Technical controls:** Enforce policies automatically (firewall blocks unauthorized access; DLP prevents data exfiltration).
- **Administrative controls:** Training, audits, disciplinary action for violations.
- **Physical controls:** Lock and key, badge access aligned with physical security policy.

### Compliance and Regulatory Alignment
- Policies must align with applicable regulations.
- **HIPAA:** Requires documented policies covering PHI protection, breach notification, access control, workforce training.
- **PCI-DSS:** Requires documented security policies covering cardholder data protection.
- **GDPR:** Requires documented policies for personal data processing and protection.
- **ISO 27001:** Requires a comprehensive ISMS (Information Security Management System) with documented policies.

## Why This Topic Matters
Security policies are foundational to the Security+ governance domain. Key exam concepts: the policy hierarchy (policy → standard → procedure → guideline), the Acceptable Use Policy (AUP) as the baseline employee security agreement, data classification policy, the lifecycle of a policy (develop → communicate → implement → monitor → review), and how policies align with regulations (HIPAA, PCI-DSS, GDPR). Scenario questions may ask which policy document addresses a specific situation (e.g., "Which policy would address an employee posting company information on social media?" → Acceptable Use Policy or Social Media Policy).
