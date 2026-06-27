# Penetration Tests
**Professor Messer – CompTIA Security+ SY0-701 – Objective 5.5**

## Overview
This video revisits penetration testing from the program management perspective — focusing on how penetration testing fits into the security assessment and assurance program, how to scope and contract for pen tests, how to interpret and act on pen test findings, and how different types of pen tests serve different organizational needs. (Technical pen test methodology was covered in Objective 4.3.)

## Key Topics Covered

### Penetration Testing in the Security Program

#### Purpose from a Program Perspective
- Provides independent, evidence-based demonstration of exploitable risk.
- Validates that security controls actually prevent attacks — not just theoretically.
- Satisfies compliance requirements: PCI-DSS requires annual pen testing; ISO 27001 recommends it.
- Identifies security gaps that vulnerability scanners and audits miss.
- Provides executive-level assurance: "We tested our defenses and here's what an attacker could actually do."

#### Pen Test vs. Vulnerability Assessment
| Feature | Vulnerability Assessment | Penetration Test |
|---|---|---|
| Exploitation | No | Yes |
| Evidence of risk | Theoretical | Demonstrated |
| Depth | Broad surface coverage | Deep exploitation chains |
| Cost | Low | High |
| Frequency | Weekly/Monthly | Annually or after major changes |
| Who performs | Internal or external | Typically external specialists |

### Scoping the Penetration Test

#### Defining Scope
- **In-scope systems:** Explicitly listed systems, networks, applications the tester may test.
- **Out-of-scope systems:** Explicitly excluded (often: production databases, third-party systems, systems the client doesn't own).
- **Geographic scope:** Physical locations that may be included (relevant for physical and social engineering tests).
- **Time constraints:** Testing hours (business hours, after hours, specific maintenance windows).
- **Attack techniques permitted:** May allow/exclude: DDoS, phishing employees, physical access attempts.

#### Critical Scope Decisions
- **Cloud environments:** Require cloud provider approval (AWS, Azure, GCP have pen testing notification requirements).
- **Third-party systems:** Cannot test without explicit authorization from the third party.
- **Production vs. non-production:** Weighing test realism against production risk.

#### Rules of Engagement (ROE)
- The formal document defining the scope, constraints, and authorization.
- **Must include:**
  - Authorized scope (systems, networks, locations).
  - Unauthorized/out-of-scope items.
  - Authorized attack techniques.
  - Escalation procedures if critical system is disrupted.
  - Emergency contact information (to stop the test if needed).
  - Timeline and schedule.
  - Handling of discovered sensitive data.
  - Reporting requirements and formats.

#### Written Authorization
- **The most important pre-requirement for any pen test.**
- Without written authorization, pen testing is illegal (Computer Fraud and Abuse Act in the US).
- Authorization should come from a senior executive with authority to authorize the test (not just IT).
- **Get-out-of-jail letter:** Some testers carry an authorization letter when testing physical security, in case they're confronted by security guards or law enforcement.

### Types of Penetration Tests

#### External Penetration Test
- Simulates an external attacker with no initial access to the internal network.
- Tests: Internet-facing systems, perimeter security, public-facing web applications.
- Starting point: Public IP ranges, publicly available information about the organization.

#### Internal Penetration Test
- Simulates an insider threat or attacker who has already gained internal access.
- Tests: Internal network security, lateral movement paths, privilege escalation, internal application security.
- Starting point: Connected to the internal network (may be given initial credentials or not).

#### Web Application Penetration Test
- Focused specifically on web applications.
- Tests: OWASP Top 10 vulnerabilities (SQL injection, XSS, CSRF, etc.), authentication flaws, authorization bypass, API security.
- Often performed separately from a network pen test due to specialized skills required.

#### Mobile Application Penetration Test
- Tests mobile apps (iOS, Android) for: Insecure data storage, weak authentication, insecure API communication, code vulnerabilities.

#### Social Engineering Test
- Tests human vulnerabilities.
- **Phishing simulation:** Send simulated phishing emails; measure click and credential entry rates.
- **Vishing:** Phone-based social engineering.
- **Physical social engineering:** Attempt to tailgate into facilities; impersonate vendors.
- Must be explicitly authorized; sensitive to employee morale if not handled carefully.

#### Red Team Exercise
- Comprehensive, full-scope adversarial simulation.
- Goal: Simulate a real threat actor attack campaign; test the entire security program (not just technical controls).
- May last weeks or months.
- Blue team typically does not know the exercise is happening (tests detection capability).
- Much broader than a standard pen test — includes physical, social engineering, network, application.
- Debrief with purple team collaboration to maximize learning.

### Selecting a Pen Testing Firm

#### Qualifications to Look For
- **Certifications:**
  - OSCP (Offensive Security Certified Professional) — hands-on exploitation certification.
  - CEH (Certified Ethical Hacker) — broad knowledge certification.
  - GPEN (GIAC Penetration Tester), GWAPT (GIAC Web Application Penetration Tester).
  - CREST certification (UK-based; recognized internationally).
- **Experience:** References from similar organizations; experience in your industry.
- **Methodology:** Does the firm follow recognized frameworks (PTES, OWASP Testing Guide, OSSTMM)?
- **Insurance:** Errors and omissions insurance; what happens if they damage a system?
- **Background checks:** Personnel should have cleared background checks.

#### NDA Before Engagement
- Sign an NDA before sharing sensitive information about your environment with the testing firm.
- The testing firm will learn a great deal about your vulnerabilities — this information must be protected.

### Interpreting Pen Test Results

#### Understanding the Report
- **Executive summary:** High-level findings; risk posture; most critical issues in business terms.
- **Technical findings:** Each finding with:
  - Description of the vulnerability.
  - Evidence (screenshots, command output, captured data).
  - Severity (Critical/High/Medium/Low) — often using CVSS.
  - Impact: What an attacker could achieve.
  - Proof of exploitation: Demonstrated, not theoretical.
  - Remediation recommendation: How to fix it.
- **Appendices:** Detailed technical data; methodology; tool list.

#### Prioritizing Remediation
- Address Critical and High findings first.
- Findings that demonstrate actual exploitation of sensitive data = highest priority.
- Focus on root causes: One root cause fix may close multiple findings.
- Track remediation progress; re-test after fixes are applied.

#### Re-Testing
- After remediation, the pen testing firm should re-test to verify findings are resolved.
- Attestation letter: Some compliance regimes require the tester to confirm findings were remediated.

### Compliance-Driven Pen Testing

#### PCI-DSS
- Requires: External pen test + internal pen test annually.
- Also requires: Pen test after significant changes to network or application.
- QSA may require review of pen test results.

#### ISO 27001
- Recommends penetration testing as part of the security assessment program.
- Frequency defined by risk assessment and organizational policy.

#### HIPAA
- Not explicitly required, but security risk analysis (required) should include penetration testing as a component.

## Why This Topic Matters
Penetration testing appears in both the assessment/testing domain (4.3) and the security program management domain (5.5). From the program perspective, key exam concepts: the difference between pen tests and vulnerability assessments (pen tests exploit; VA does not), the requirement for written authorization, rules of engagement scope, types of pen tests (external, internal, web app, red team), report components (executive summary, technical findings, evidence, remediation), and PCI-DSS requirements for annual pen testing. Know that without written authorization, any pen test is illegal regardless of intent.
