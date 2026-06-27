# Risk Management Strategies
**Professor Messer – CompTIA Security+ SY0-701 – Objective 5.2**

## Overview
Once risks are identified and analyzed, organizations must choose how to respond. Risk management strategies define the options available and when each is appropriate. This video covers the four core risk response strategies, risk exceptions, cyber insurance as a risk transfer tool, and how to document and track risk management decisions.

## Key Topics Covered

### The Four Risk Response Strategies

#### 1. Risk Mitigation (Reduce)
- Implement controls to reduce the likelihood and/or impact of the risk.
- The most common risk response.
- **Reduces likelihood:** Patch software → fewer exploitable vulnerabilities; MFA → harder for attackers to compromise accounts.
- **Reduces impact:** Backup systems → faster recovery after ransomware; encryption → breach exposes ciphertext, not plaintext.
- **Limitations:** Controls have cost; not all risks can be fully mitigated; residual risk always remains.
- **Goal:** Reduce risk to an acceptable level (below the organization's risk appetite).

#### 2. Risk Avoidance
- Eliminate the activity, asset, or process that creates the risk.
- The risk no longer exists because the source of the risk is removed.
- **Examples:**
  - Stop collecting certain personal data → eliminate breach risk for that data.
  - Don't connect a system to the internet → eliminate external network attack vector.
  - Shut down a legacy system with critical vulnerabilities → eliminate that risk.
  - Don't enter a market with high regulatory compliance risk.
- **When to use:** When the cost of mitigation exceeds the value of the activity, or when the risk is too high regardless of controls.
- **Limitation:** May prevent beneficial activities; avoidance may not be practical for core business functions.

#### 3. Risk Transfer
- Move the financial consequences of a risk to a third party.
- **The risk itself is not reduced** — the organization is not safer — but the financial consequences are shared or transferred.
- **Cyber insurance:** The primary risk transfer mechanism in cybersecurity.
  - Covers: Breach response costs, legal fees, notification costs, regulatory fines (where insurable), business interruption, ransomware payment.
  - Requires: Evidence of security controls; insurers assess security posture before issuing policies.
  - Does not cover: All possible costs; reputational damage; repeat incidents may not be covered.
- **Contracts:** Transfer risk to vendors via contractual liability clauses.
  - "Vendor is responsible for breach costs if the breach originates from their system."
- **Outsourcing:** Transfer operational risk to a managed service provider.
- **Limitation:** Insurance companies and vendors won't accept unlimited risk; premiums reflect the risk.

#### 4. Risk Acceptance
- Acknowledge the risk exists and consciously decide to do nothing further about it.
- The organization accepts the potential consequences if the risk materializes.
- **When to use:**
  - The cost of mitigation exceeds the potential loss.
  - The risk is very low likelihood or very low impact.
  - Business benefits of the risk-creating activity outweigh the risk.
  - Controls have already been implemented to an acceptable level; residual risk is accepted.
- **Risk acceptance is not ignoring risk** — it is a deliberate, documented decision.
- **Requirements for proper risk acceptance:**
  - Formal documentation in the risk register.
  - Justification: Why is the risk being accepted?
  - Risk owner sign-off: A business leader accountable for the decision.
  - Review date: When will the acceptance be reconsidered?
  - Compensating controls where possible.

### Risk Acceptance vs. Risk Tolerance
- **Risk tolerance:** The amount of risk variation an organization is willing to accept around its risk appetite.
- Accepting a risk within tolerance = appropriate risk acceptance.
- Accepting a risk that exceeds tolerance = requires escalation and executive approval.

### Residual Risk
- The risk that remains after controls are applied.
- **Formula:** Inherent Risk − Risk Reduction from Controls = Residual Risk.
- All organizations have residual risk — the goal is to get residual risk below the risk appetite threshold.
- Residual risk above the risk appetite requires further mitigation or formal acceptance.

### Risk Exception Process
- When an exception to a security policy is needed (a system can't meet the standard).
- **Steps:**
  1. Document the exception: What policy is being violated and why.
  2. Document the risk: What is the additional risk from the exception?
  3. Document compensating controls: What reduces the risk in lieu of compliance?
  4. Get approval: Risk owner and/or security committee approval.
  5. Set expiration: Exceptions should be time-limited with a target remediation date.
  6. Track: In the risk register with regular review.
- Common reasons for exceptions: Legacy systems, business-critical systems requiring specific software, regulatory conflicts.

### Cyber Insurance Deep Dive

#### Types of Coverage
- **First-party coverage:** Costs incurred by the insured organization.
  - Forensic investigation costs.
  - Incident response costs.
  - Business interruption losses.
  - Data recovery costs.
  - Ransomware payment (varies by policy).
  - Notification costs to affected individuals.
  - Credit monitoring for affected individuals.
- **Third-party coverage:** Liability to others.
  - Legal defense costs.
  - Settlements and judgments from lawsuits by customers, partners.
  - Regulatory fines (where insurable by law).

#### What Insurers Assess
- Before issuing a policy, insurers evaluate the organization's security posture:
  - MFA implementation (especially for privileged accounts and remote access).
  - Patch management program effectiveness.
  - Backup strategy (are backups offline/air-gapped?).
  - EDR deployment.
  - Security awareness training.
  - Incident response plan.
- Poor security controls → higher premiums or coverage denial.
- **Cyber insurance is not a substitute for security** — it's a complement.

#### Limitations of Cyber Insurance
- **Sub-limits:** Specific coverage categories may have lower limits.
- **Exclusions:** Acts of war, nation-state attacks (increasingly contentious), insider fraud, prior incidents.
- **Requirements:** Must have implemented certain controls to maintain coverage; failure to disclose known vulnerabilities can void coverage.
- **Coverage doesn't prevent the breach** — only partially transfers the financial consequence.

### Documenting Risk Management Decisions
- All risk responses must be documented for: Audit, accountability, continuity.
- **Risk register:** Central document for all risk management decisions.
- **Risk acceptance forms:** Formal documents signed by risk owners.
- **Audit trail:** Documents who made which decisions and when.

## Why This Topic Matters
Risk management strategies are tested extensively on Security+. Key exam concepts: the four strategies (Mitigate/Avoid/Transfer/Accept — sometimes written as TARA), the difference between risk avoidance (eliminate the activity) and risk mitigation (add controls), risk acceptance requiring formal documentation (not just ignoring the risk), cyber insurance as the primary risk transfer mechanism, and residual risk as what remains after controls. Common exam scenario: "The cost to fix this vulnerability exceeds the cost of the risk — what should the organization do?" → Accept (with documentation).
