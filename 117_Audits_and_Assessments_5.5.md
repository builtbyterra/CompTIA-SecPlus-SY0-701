# Audits and Assessments
**Professor Messer – CompTIA Security+ SY0-701 – Objective 5.5**

## Overview
Audits and assessments are systematic evaluations of an organization's security controls, processes, and compliance posture. They provide independent verification that security controls are implemented correctly and effectively. This video covers the types of security audits and assessments, who performs them, and how they differ from one another.

## Key Topics Covered

### Why Audits and Assessments Matter
- Self-assessment is prone to bias — people tend to rate their own work favorably.
- Independent evaluation provides objective evidence that controls work.
- Required by regulations: PCI-DSS requires annual assessments; HIPAA requires periodic risk analysis; SOX requires attestation of financial controls.
- Identifies gaps before attackers or regulators find them.
- Demonstrates due diligence to customers, partners, and regulators.

### Audit vs. Assessment

#### Security Audit
- Formal, systematic examination against a defined standard or benchmark.
- Produces a compliance determination: Compliant or non-compliant.
- Often performed by an independent third party.
- **Output:** Audit report with findings, observations, and recommendations.
- **Examples:** PCI-DSS QSA audit, SOC 2 audit, ISO 27001 certification audit.

#### Security Assessment
- A broader evaluation of security posture — may include audits, vulnerability scans, risk analysis, interviews.
- Not necessarily measured against a specific standard.
- May be more subjective and advisory than a formal audit.
- **Examples:** Security risk assessment, gap analysis, internal security review.

### Types of Audits

#### Internal Audit
- Performed by the organization's own internal audit team (separate from the security operations team).
- **Objective:** Evaluate the effectiveness of controls; identify gaps; provide management assurance.
- Less independent than external audit — internal auditors are employees.
- More frequent; lower cost; less formal than external audit.
- Findings reported to management and audit committee.

#### External Audit
- Performed by an independent third-party organization.
- **Greater independence and objectivity** than internal audit.
- Required for: PCI-DSS Level 1 merchants, SOC 2 certification, ISO 27001 certification.
- More expensive; less frequent (often annual).
- Results carry more weight with customers, regulators, and partners.

#### Regulatory / Compliance Audit
- Performed to assess compliance with specific regulations.
- May be initiated by the regulator or by the organization seeking to demonstrate compliance.
- **Examples:**
  - HIPAA audit by OCR (Office for Civil Rights).
  - FDIC examination of a bank.
  - State insurance department examination.

#### SOC Audits (System and Organization Controls)
- **SOC 1:** Controls relevant to financial reporting (relevant to SOX).
- **SOC 2:** Controls relevant to the Trust Services Criteria (security, availability, processing integrity, confidentiality, privacy).
  - **Type 1:** Point-in-time — controls are suitably designed.
  - **Type 2:** Period of time (typically 6-12 months) — controls operated effectively.
  - SOC 2 Type 2 is the gold standard for SaaS providers.
- **SOC 3:** SOC 2 summary report for general audiences — can be publicly shared.

### Types of Assessments

#### Vulnerability Assessment
- Identifies security weaknesses in systems, networks, and applications.
- Uses automated scanning tools (Nessus, Qualys, OpenVAS).
- Does not attempt exploitation — identifies potential vulnerabilities.
- Produces a prioritized list of vulnerabilities for remediation.

#### Penetration Test
- Goes beyond vulnerability assessment — actively attempts to exploit vulnerabilities.
- Demonstrates real exploitability and business impact.
- Covered in detail in Objective 4.3 (Penetration Testing and Analyzing Vulnerabilities).

#### Risk Assessment
- Identifies and evaluates risks to the organization.
- Combines: Asset inventory, threat identification, vulnerability assessment, impact analysis.
- Output: Risk register with prioritized risks and recommended responses.
- Required by HIPAA (periodic), ISO 27001, NIST CSF.

#### Gap Analysis
- Compares current security posture against a target framework or standard.
- Identifies: What controls exist, what's missing, what's partially implemented.
- Output: Gap report with remediation roadmap.
- Used to: Assess readiness for ISO 27001 certification, PCI-DSS compliance, SOC 2 audit.

#### Configuration Review / Baseline Assessment
- Compare actual system configurations against the security baseline (CIS Benchmark, STIG).
- Identifies: Configuration drift, missing hardening settings, unnecessary services.
- Can be automated: OpenSCAP, CIS-CAT Pro.

#### Security Architecture Review
- Evaluate the design of network, system, and application security architecture.
- Identify: Design flaws, single points of failure, missing controls, architectural weaknesses.
- Typically performed by experienced security architects.

#### Code Review
- Review application source code for security vulnerabilities.
- **SAST (Static Analysis):** Automated tool review of code.
- **Manual code review:** Human reviewer examines code for logic errors and security issues.
- Can find vulnerabilities that automated scanners miss.

### Audit Process

#### Planning
- Define scope: What systems, processes, and standards will be audited?
- Define objectives: What are we trying to determine?
- Identify evidence to be collected.
- Schedule and resource the audit.

#### Evidence Collection
- Review documentation: Policies, procedures, configurations.
- Observe processes: Watch how procedures are actually followed.
- Conduct interviews: Ask personnel about their practices.
- Technical testing: Run scans, review logs, test controls.

#### Analysis
- Compare collected evidence against the audit criteria.
- Identify: Findings (gaps/non-compliance), observations (areas for improvement), compliant items.

#### Reporting
- **Audit report contents:**
  - Scope and objectives.
  - Methodology.
  - Findings (with evidence, risk rating).
  - Recommendations for remediation.
  - Management response (management's planned remediation).
  - Conclusion.

#### Follow-up
- Track remediation of audit findings.
- Re-test to verify findings are resolved.
- Report status to management.

### Auditor Independence and Objectivity
- **Internal auditors:** Part of the organization; report to audit committee or board (separate from management).
- **External auditors:** Independent third party; no financial interest in the outcome.
- Independence is critical to audit credibility.
- Conflict of interest: An auditor should not audit controls they themselves designed.

### Attestation
- A formal declaration that something is true.
- **Management attestation (SOX):** Executives certify the accuracy of financial reports and the effectiveness of internal controls.
- **Third-party attestation:** An auditor certifies that the organization meets a standard.
- **Self-attestation:** Organization declares its own compliance (used in lower-risk contexts like PCI-DSS SAQ for small merchants).

## Why This Topic Matters
Audits and assessments are tested on Security+ as part of the security program management domain. Key exam concepts: internal vs. external audit (independence vs. frequency), SOC 2 Type 1 (design) vs. Type 2 (operational effectiveness over time), the difference between audit (formal compliance determination) and assessment (broader evaluation), gap analysis (current vs. target state), vulnerability assessment (identify) vs. penetration test (exploit), and the audit process (planning → evidence collection → analysis → reporting → follow-up). Scenario questions may ask which audit type demonstrates security to a business customer or which is required for PCI-DSS.
