# Incident Planning
**Professor Messer – CompTIA Security+ SY0-701 – Objective 4.8**

## Overview
Effective incident response starts long before an incident occurs. Incident planning — developing policies, playbooks, communication plans, and running exercises — is the foundation of a capable IR program. This video covers the planning documents, exercise types, and organizational structures that enable organizations to respond rapidly and effectively when incidents happen.

## Key Topics Covered

### Why Planning Matters
- Incidents are high-stress, time-critical events — not the time to figure out what to do.
- Organizations with documented IR plans and trained teams respond faster and more effectively.
- **NIST SP 800-61:** The IR lifecycle begins with Preparation — planning is the first phase.
- Regulatory requirements (HIPAA, PCI-DSS, SOC 2, GDPR) often require documented IR plans.

### IR Planning Documents

#### Incident Response Policy
- High-level management document defining:
  - What constitutes a security incident.
  - Who has authority and responsibility for IR.
  - Goals and objectives of the IR program.
  - Legal and regulatory compliance requirements.
  - Requirements for documentation and reporting.
- Signed by senior management or executive leadership.

#### Incident Response Plan (IRP)
- Operational document describing how the IR policy will be implemented.
- **Contents:**
  - Mission and scope of the IR program.
  - IR team structure, roles, and responsibilities.
  - Severity classification scheme.
  - Communication requirements and notification procedures.
  - High-level process for each IR phase.
  - Contact lists: Internal team, external partners, law enforcement, legal.
  - Evidence handling requirements.
  - Training and exercise schedule.

#### Incident Response Playbooks
- Detailed step-by-step procedures for responding to specific incident types.
- **Common playbooks:**
  - Ransomware response.
  - Phishing attack response.
  - Data breach response.
  - Insider threat response.
  - DDoS response.
  - Malware infection response.
  - Compromised credentials response.
- Each playbook provides: Detection criteria, initial triage steps, containment actions, eradication steps, recovery steps, communication requirements, escalation path.
- Living documents — updated after each incident and exercise.

#### Communication Plan
- Defines who communicates what to whom during an incident.
- **Internal communications:** Chain of notification; escalation thresholds; out-of-band communication channels if primary systems are compromised.
- **External communications:** Template statements for customers, press, regulators.
- Defines who is authorized to speak publicly about an incident.
- Pre-approved message templates speed up response.

### Incident Response Exercises

#### Tabletop Exercise
- **Description:** Discussion-based; participants talk through their responses to a hypothetical scenario.
- No systems are actually touched; purely verbal and conceptual.
- **Format:** Facilitator presents scenario (e.g., "You've just been notified that ransomware is spreading across your network"); participants discuss what they would do.
- **Strengths:** Low cost; no disruption; good for testing plans and identifying gaps; works for large teams.
- **Weaknesses:** Doesn't test technical execution; participants may overestimate their capabilities.
- **Best for:** Testing IR plans; training new team members; executive-level IR awareness.

#### Walk-Through
- Reviewing procedures step by step — slightly more detailed than tabletop.
- Team walks through the playbook together and identifies gaps or ambiguities.
- More procedure-focused than scenario-focused.

#### Simulation
- Simulate the technical elements without impacting production.
- Use a test environment to practice technical IR steps.
- May involve actual tools: Running a SIEM query, using EDR to isolate a test endpoint, practicing forensic image acquisition.
- **Strengths:** Tests technical skills; finds gaps in tools and procedures; no production risk.

#### Parallel Test
- Run recovery procedures against a separate (non-production) environment simultaneously with normal operations.
- Test whether backup systems can actually be restored and operated.
- Production continues normally; test runs in parallel.
- **Strengths:** Tests recovery capability with minimal risk; validates backup integrity.

#### Full Interruption Test
- Actually activate the disaster recovery or incident response plan for real.
- Production systems are actually taken offline and recovered from backups.
- **Highest confidence:** Proves recovery actually works.
- **Highest risk:** If recovery fails, production is down.
- **Use case:** High-criticality environments that require proven recovery capability; rare (annually or less frequently).

#### Red Team Exercise
- Offensive security team conducts a realistic attack against the organization.
- Blue team (defenders) respond without knowing the exercise is a test.
- Tests detection and response capabilities under realistic conditions.
- May be combined with purple team approach (red and blue collaborate afterward).

### Roles and Responsibilities

#### CISO (Chief Information Security Officer)
- Executive accountability for the IR program.
- Approves IR policies; interfaces with board; manages legal and regulatory relationships.

#### Incident Response Manager / IR Lead
- Day-to-day management of the IR team and program.
- Coordinates response during incidents; escalates to CISO when needed.

#### Security Analysts (SOC / IR Team)
- First responders to alerts and incidents.
- Triage events, perform analysis, contain threats.

#### Forensic Investigators
- Collect and analyze evidence.
- Ensure evidence preservation and chain of custody.

#### Legal / General Counsel
- Advises on legal obligations.
- Manages regulatory notification requirements.
- Determines what can be shared with law enforcement.

#### Human Resources
- Involved in insider threat investigations.
- Handles employee aspects of incidents (disciplinary action, termination).

#### Public Relations / Communications
- Manages external communications and press statements.
- Coordinates with legal on what can be disclosed.

#### Executive Leadership
- Make business decisions during major incidents (take systems offline, pay ransom decision, public disclosure).
- Authorize significant actions and resource expenditure.

### Retaining an External IR Firm
- Pre-arranged contract with an IR firm (retainer) enables rapid engagement during a major incident.
- **Benefits:**
  - Access to specialized expertise on short notice.
  - Augment internal team capacity during a major breach.
  - Familiar with legal and regulatory requirements.
  - Better equipped for advanced threat actor forensics.
- **Examples:** Mandiant, CrowdStrike, Palo Alto Unit 42, IBM X-Force IR.
- Often required by cyber insurance policies.

### Continuous Improvement
- After every incident and exercise: Update the IR plan and playbooks.
- Track IR metrics: Mean time to detect (MTTD), mean time to respond (MTTR), cost per incident.
- Regular training: Ensure all IR team members are current on procedures and tools.
- Threat intelligence integration: Update detection rules and playbooks based on current threat landscape.

## Why This Topic Matters
Incident planning is a tested topic in Security+'s security operations domain. Key exam concepts: the difference between IR policy (management document) and IR plan (operational), the purpose of playbooks (step-by-step procedures for specific incident types), tabletop exercises (discussion-based) vs. simulations (technical practice) vs. full interruption tests (highest confidence, highest risk), and the roles in an IR team. Scenario questions may ask which type of exercise to use given specific goals or constraints.
