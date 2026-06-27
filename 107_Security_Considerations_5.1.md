# Security Considerations
**Professor Messer – CompTIA Security+ SY0-701 – Objective 5.1**

## Overview
Security program management requires considering a wide range of organizational and human factors beyond technical controls. This video covers the broader security considerations that shape how security programs are structured, funded, and sustained — including governance, security culture, legal obligations, and the human element of security.

## Key Topics Covered

### Governance

#### What Is Security Governance?
- The framework of policies, processes, roles, and accountability structures that direct and control an organization's security program.
- Governance answers: Who is responsible for security? What authority do they have? How are decisions made? How is performance measured?

#### Governance Structures
- **Board of Directors:** Sets strategic risk appetite; holds management accountable for security.
- **Executive Leadership (CISO, CIO, CEO):** Responsible for security program strategy and budget.
- **Security Committee / Steering Committee:** Cross-functional body that reviews security priorities and initiatives.
- **Security Operations Team:** Implements and operates security controls day-to-day.

#### Governance Documents
- Security charter: Defines the security program's authority, scope, and structure.
- Risk register: Documents identified risks, their status, and ownership.
- Exception management: Process for formally approving exceptions to security policies.

### Risk Appetite and Risk Tolerance
- **Risk appetite:** The amount of risk an organization is willing to accept to achieve its objectives.
- **Risk tolerance:** The acceptable variation in outcomes; the boundary around risk appetite.
- **Example:** A startup may have a higher risk appetite (move fast, accept more risk); a bank has a very low risk appetite for data breaches.
- Security investments are aligned with risk appetite — organizations with low risk tolerance invest more in security.
- Governance defines and communicates the organization's risk appetite.

### Legal and Regulatory Considerations

#### Compliance Obligations
- Organizations must identify all applicable regulations.
- **Industry-specific:** HIPAA (healthcare), PCI-DSS (payments), FERPA (education), GLBA (financial).
- **Geographic:** GDPR (EU), CCPA (California), provincial laws (Canada, Australia).
- **Government:** FISMA (US federal agencies), FedRAMP (cloud for federal), CMMC (defense contractors).

#### Legal Holds
- When litigation is anticipated, organizations must preserve relevant records.
- **Legal hold notice:** Instructs custodians to preserve specified records; overrides normal destruction schedules.
- Failure to preserve can result in spoliation sanctions.
- Security teams must be able to identify and preserve relevant logs, emails, and data quickly.

#### Privacy Considerations
- Personal data collection and use is governed by privacy regulations.
- Security controls must protect personal data while respecting privacy rights.
- **Data minimization:** Collect and retain only what is necessary.
- **Purpose limitation:** Use data only for the stated purpose.
- Privacy impact assessments (PIAs) before new data collection activities.

### Human Factors

#### Security Culture
- The collective attitudes, beliefs, and behaviors related to security within an organization.
- **Strong security culture:** Employees consider security in their daily decisions; report suspicious activity; follow security practices even without oversight.
- **Weak security culture:** Employees view security as IT's problem; click phishing links; share passwords; work around security controls.
- Culture is built through: Leadership example, awareness training, recognition of good security behavior, non-punitive incident reporting.

#### Insider Threats
- Threats from people with authorized access: Employees, contractors, vendors.
- **Malicious insider:** Deliberately causes harm (data theft, sabotage).
- **Negligent insider:** Accidentally causes harm (clicks phishing link, misconfigures system, loses device).
- **Compromised insider:** Account taken over by external attacker.
- **Controls:** Separation of duties, least privilege, monitoring, background checks, employee satisfaction programs.

#### Social Engineering Resistance
- Technical controls stop many attacks; humans remain a critical vulnerability.
- Training builds awareness of: Phishing, pretexting, tailgating, authority-based manipulation.
- Simulated attacks (phishing simulations) test and reinforce awareness.

### Security Awareness

#### Security Awareness Program
- Ongoing education to ensure all personnel understand their security responsibilities.
- **Topics:** Phishing recognition, password best practices, data handling, incident reporting, physical security, social engineering.
- **Delivery methods:** Annual training (compliance requirement), ongoing micro-training, phishing simulations, posters and reminders.
- Tailor content to audience: Technical staff need different training than non-technical users.

#### Security Awareness Metrics
- Phishing simulation click rates.
- Training completion rates.
- Security incidents attributable to human error (trend over time).
- Report rates: Are employees reporting suspicious activity?

### Monitoring and Continuous Improvement

#### Key Performance Indicators (KPIs)
- Metrics that measure security program effectiveness.
- **Examples:**
  - Time to patch critical vulnerabilities (MTTR).
  - Percentage of systems with current patches.
  - Mean Time to Detect (MTTD) security incidents.
  - Phishing click rate from simulations.
  - Number of exceptions to security policies.
  - Percentage of employees who completed security training.

#### Continuous Improvement
- Security is not a project with an end date — it's an ongoing program.
- Regular reviews: Policy review, risk assessment, penetration tests, audits.
- Learn from: Incidents, near-misses, audit findings, industry threat intelligence.
- Update controls as the threat landscape and business change.

### Third-Party Considerations
- Vendors, partners, and contractors extend the organization's attack surface.
- **Third-party risk management:** Assess vendor security before onboarding; require contractual security requirements; monitor ongoing.
- **Supply chain security:** Software supply chain attacks (SolarWinds) demonstrate that third-party software is a major risk.
- **Due diligence:** Before trusting a third party with data or access: security questionnaire, SOC 2 report, penetration test results.

### Security Budget and Investment
- Security programs require funding: Staff, tools, training, audits, insurance.
- **Business case for security:** Frame security investments in terms of risk reduction, not just technical requirements.
- **Cyber insurance:** Transfers some financial risk; requires evidence of security controls.
- Return on security investment (ROSI): Difficult to calculate precisely; focus on risk reduction achieved.

## Why This Topic Matters
Security considerations in the governance sense are tested on Security+ as part of the program management domain. Key exam concepts: governance structures (board/executive/committee/operations), risk appetite vs. risk tolerance, legal obligations and compliance (knowing which regulation applies to which situation), insider threat types, security culture as a program component, and security awareness training as a key control. These concepts frame how technical security decisions are made within a business and legal context.
