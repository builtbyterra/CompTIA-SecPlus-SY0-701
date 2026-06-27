# Risk Management
**Professor Messer – CompTIA Security+ SY0-701 – Objective 5.2**

## Overview
Risk management is the foundational discipline of identifying, assessing, and responding to risks that could affect an organization's objectives. Security risk management applies this discipline to information security threats. This video covers risk concepts, the risk management process, risk assessment methodologies, and how organizations make decisions about which risks to address and how.

## Key Topics Covered

### Foundational Risk Concepts

#### Risk
- **Risk = Threat × Vulnerability × Impact**
- The possibility that a threat will exploit a vulnerability and cause harm.
- Risk is not binary (no such thing as "zero risk") — it's a spectrum managed through controls.

#### Threat
- A potential cause of harm to the organization.
- **Examples:** Malware, hackers, natural disasters, employee error, hardware failure.
- Threats are external to the organization — you can't control the threat, only the vulnerability and impact.

#### Vulnerability
- A weakness that a threat can exploit.
- **Examples:** Unpatched software, misconfigured firewall, weak password, unlocked server room.
- Vulnerabilities are within the organization's control — they can be mitigated.

#### Impact
- The consequence or damage if a threat exploits a vulnerability.
- **Financial:** Cost of breach, regulatory fines, legal costs.
- **Operational:** Downtime, lost productivity.
- **Reputational:** Customer trust, brand damage.
- **Legal/Regulatory:** Penalties, lawsuits.

#### Likelihood / Probability
- The probability that a threat will exploit a vulnerability in a given timeframe.
- Combined with impact to determine risk level.

### Risk Management Process

#### Step 1: Risk Identification
- Identify potential risks facing the organization.
- **Sources:** Asset inventory, threat intelligence, vulnerability scans, past incidents, interviews, risk assessment frameworks.
- Produce a list of identified risks for assessment.

#### Step 2: Risk Assessment
- Evaluate the likelihood and impact of each identified risk.
- **Qualitative assessment:** Use descriptive scales (Low/Medium/High/Critical).
  - Simple; subjective; useful when quantitative data is unavailable.
  - Risk matrix: Likelihood vs. Impact grid.
- **Quantitative assessment:** Assign numeric values to likelihood and impact.
  - More objective; requires historical data.
  - Key metrics: AV, EF, SLE, ARO, ALE (see Risk Analysis video).

#### Step 3: Risk Response
Four options (TARA framework):
- **Transfer:** Move the risk to a third party.
  - Cyber insurance transfers financial risk of a breach.
  - Outsourcing to a vendor who accepts liability.
- **Accept:** Acknowledge the risk exists and decide to live with it.
  - Appropriate when: The cost of control exceeds the risk; risk is low.
  - **Formal acceptance:** Document the risk, business justification, risk owner, review date.
  - **Risk register entry.**
- **Avoid:** Eliminate the activity that creates the risk.
  - Don't collect data you don't need (eliminates data breach risk for that data).
  - Don't connect a system to the internet (eliminates external attack vector).
- **Mitigate (Reduce):** Implement controls to reduce likelihood and/or impact.
  - The most common response — apply technical and administrative controls.
  - Goal: Reduce risk to an acceptable level.

#### Step 4: Risk Implementation
- Implement chosen risk responses (deploy controls, purchase insurance, formalize acceptance).

#### Step 5: Risk Monitoring
- Continuously monitor: New threats, changes in vulnerability, control effectiveness.
- Update risk register as risk posture changes.
- Periodic risk assessments (annual or after significant changes).

### Risk Register
- A central document tracking all identified risks and their management status.
- **Contents for each risk:**
  - Risk ID and description.
  - Threat and vulnerability involved.
  - Likelihood and impact rating.
  - Risk score (likelihood × impact).
  - Risk owner (who is accountable).
  - Risk response chosen.
  - Controls implemented.
  - Residual risk (after controls).
  - Review date.
- Living document — updated as risks change.

### Risk Owner
- The individual who is accountable for managing a specific risk.
- Typically the business manager responsible for the assets or processes at risk.
- **Not the security team** — security advises; the business owns the risk.

### Inherent Risk vs. Residual Risk
- **Inherent risk:** The risk level before any controls are applied.
- **Residual risk:** The risk level after controls are implemented.
- **Risk appetite:** The level of residual risk the organization is willing to accept.
- Controls reduce risk from inherent to (hopefully) below the risk appetite threshold.

### Risk Communication

#### Risk Matrix (Heat Map)
- Visual representation of risks plotted by likelihood vs. impact.
- **Zones:**
  - High likelihood + High impact = Critical (red) — must address.
  - Low likelihood + Low impact = Low (green) — accept or minimal controls.
  - Mixed = Medium (yellow/orange) — manage based on cost vs. risk.
- Communicates risk priorities clearly to management.

#### Reporting to Leadership
- Translate technical risks into business terms.
- Focus on: Financial impact, operational impact, regulatory exposure.
- Provide: Risk score, recommended response, cost of control vs. cost of risk.
- Executive-level: Summary risk register, trends, key risks.

### Enterprise Risk Management (ERM)
- Risk management applied across all enterprise risks — not just IT/security.
- **IT/Security risk is one component** of ERM alongside: Financial risk, operational risk, strategic risk, compliance risk, reputational risk.
- Security risk must be communicated in terms the enterprise risk program understands.
- **COSO ERM Framework:** Integrated framework for enterprise-level risk management.

### Third-Party Risk
- Organizations inherit risk from their vendors and partners.
- **Supply chain risk:** Vendor compromise can compromise the customer.
- **Third-party risk management:** Assess vendor security before engaging; require contractual security obligations; monitor ongoing compliance.
- **Vendor risk questionnaires, SOC 2 reports, penetration test results.**

## Why This Topic Matters
Risk management is a core Security+ domain. Key exam concepts: risk = threat × vulnerability × impact, the four risk responses (TARA: Transfer/Accept/Avoid/Mitigate), inherent vs. residual risk, the risk register, risk matrix/heat map for visualization, and risk owner accountability. Scenario questions frequently describe a situation and ask which risk response is most appropriate, or ask the definition of terms like "risk appetite," "residual risk," or "risk transfer."
