# Business Impact Analysis
**Professor Messer – CompTIA Security+ SY0-701 – Objective 5.2**

## Overview
A Business Impact Analysis (BIA) identifies which business functions are critical and quantifies the impact of disruptions to those functions. The BIA drives decisions about disaster recovery, business continuity, and the level of investment in resilience. This video covers the BIA process, key metrics, and how BIA results inform recovery planning.

## Key Topics Covered

### What Is a Business Impact Analysis?
- A systematic process to identify: Critical business functions, the impact of their disruption, and recovery priorities.
- **Output:** Prioritized list of business functions with quantified impact of downtime and recovery objectives.
- **Drives:** Disaster recovery planning (DRP), business continuity planning (BCP), and resilience investment decisions.
- **Not just IT** — the BIA is a business process exercise that identifies which IT systems support critical business functions.

### Why BIA Matters
- Not all systems are equally critical — a payroll system outage before payday is more critical than a lab test server.
- Without BIA: IT may invest in recovering non-critical systems while the business bleeds revenue.
- With BIA: Recovery resources are prioritized for the systems that matter most to the business.
- Regulators (HIPAA, PCI-DSS, ISO 27001) often require documented BIA.

### Key BIA Metrics

#### Maximum Tolerable Downtime (MTD)
- The maximum time a business function can be unavailable before the consequences are catastrophic.
- **Examples:**
  - Online retailer: MTD for e-commerce platform = 4 hours (beyond that, revenue loss and customer trust damage is unacceptable).
  - Hospital: MTD for patient records system = 2 hours (patient safety risk beyond that point).
- MTD sets the outer boundary — the organization cannot accept downtime longer than MTD.
- Also called Maximum Tolerable Period of Disruption (MTPD).

#### Recovery Time Objective (RTO)
- The target time to restore a system or function after a disruption.
- **Must be less than MTD** — you must recover before the tolerable limit is reached.
- Drives: How quickly backup systems must be activated, how many recovery resources must be pre-positioned.
- **Example:** If MTD = 4 hours, RTO might be set at 2 hours to provide a buffer.
- Higher RTO requirement → higher investment in recovery infrastructure.

#### Recovery Point Objective (RPO)
- The maximum acceptable amount of data loss expressed in time.
- How old can the most recent backup be and still be acceptable?
- **Example:** RPO = 4 hours means the most recent backup can be no more than 4 hours old — data created in the last 4 hours before the incident may be lost.
- Drives backup frequency: RPO = 4 hours → backups must run at least every 4 hours.
- **Shorter RPO = Less data loss = More expensive (continuous replication, frequent backups).**

#### Recovery Service Level (RSL)
- The percentage of system capacity that must be available during the recovery period.
- **Example:** RSL = 50% means the recovery site must support at least 50% of normal processing capacity.
- Recognizes that full capacity recovery may not be immediately achievable.

### RTO vs. RPO Visual
```
Incident → ←-- RPO --→ ←--- RTO ---→ → Recovery
           (data loss    (time to
           tolerated)    restore)
```
- RPO looks backward (how much data loss is acceptable).
- RTO looks forward (how long to restore service).

### Business Impact Categories

#### Financial Impact
- Lost revenue from downtime: Online sales, transaction processing.
- Contractual penalties: SLA violations, late delivery fees.
- Recovery costs: Incident response, data recovery, hardware replacement.
- Regulatory fines: If breach or outage violates compliance requirements.

#### Operational Impact
- Inability to perform business functions: Process orders, treat patients, handle calls.
- Employee productivity loss.
- Supply chain disruption: Inability to receive or fulfill orders.

#### Reputational Impact
- Customer loss from trust damage.
- Brand damage that takes years to repair.
- Negative press coverage.
- Impact on stock price (for public companies).

#### Legal and Regulatory Impact
- Breach of SLAs with customers.
- Regulatory reporting requirements (breach notification timelines).
- Lawsuits from affected customers or partners.

### BIA Process

#### Step 1: Identify Critical Business Functions
- Interview department managers and executives.
- Document each business function: What it does, who performs it, what systems it depends on.
- Identify dependencies between functions.

#### Step 2: Identify Supporting IT Systems
- Map each business function to the IT systems, applications, and infrastructure it depends on.
- **Dependency mapping:** System A depends on Database B, which depends on Server C.
- A system is critical if it supports a critical business function.

#### Step 3: Assess Impact of Disruption
- For each function: What is the impact of 1 hour, 4 hours, 24 hours, 1 week of outage?
- Quantify where possible: Revenue lost per hour, transactions not processed, patients who cannot be treated.
- Determine MTD for each function.

#### Step 4: Determine Recovery Priorities
- Rank business functions by criticality.
- Assign RTO and RPO targets for each function.
- **Recovery priority:** The most critical functions get the lowest RTO/RPO targets and receive resources first.

#### Step 5: Document and Communicate
- Produce BIA report.
- Present to executive leadership for validation.
- Use to drive DRP and BCP planning.

### BIA → Business Continuity Plan (BCP)
- The BIA identifies what must be recovered and how quickly.
- The BCP defines how the organization will maintain business operations during a disruption.
- **BCP may include:** Manual workarounds for IT outages, alternate facilities, supplier diversification, communication plans.

### BIA → Disaster Recovery Plan (DRP)
- The DRP defines how IT systems will be restored after a disaster.
- Organized by recovery priority established in the BIA.
- Recovery strategies aligned with RTO/RPO targets from the BIA.

### Special BIA Considerations

#### Single Points of Failure (SPOF)
- A component whose failure would stop a critical business function.
- BIA should identify SPOFs in systems supporting critical functions.
- **Remediation:** Redundancy to eliminate SPOFs.

#### Dependencies on Third Parties
- If a critical function depends on a vendor or cloud service, the vendor's outage affects the organization.
- Assess vendor SLAs against the organization's RTO requirements.
- Require vendors to have their own BCP/DRP.

#### Geographic Risks
- Natural disasters, regional power failures.
- Organizations with single-location operations have higher geographic risk.
- Consider: Geographically dispersed recovery sites.

## Why This Topic Matters
Business Impact Analysis is heavily tested on Security+. Key exam concepts — **memorize these definitions**:
- **MTD (Maximum Tolerable Downtime):** Maximum time a function can be down before catastrophic consequences.
- **RTO (Recovery Time Objective):** Target time to restore — must be less than MTD.
- **RPO (Recovery Point Objective):** Maximum acceptable data loss expressed in time — drives backup frequency.
- Know the relationship: RPO drives backup strategy; RTO drives recovery infrastructure investment; MTD is the absolute outer limit.
- Common exam question: "Which metric defines how long a business can survive without a system?" → MTD. "Which defines how quickly IT must restore?" → RTO.
