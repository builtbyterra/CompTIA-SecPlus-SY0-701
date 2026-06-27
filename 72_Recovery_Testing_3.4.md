# Recovery Testing
**Professor Messer – CompTIA Security+ SY0-701 – Objective 3.4**

## Overview
Having backup and recovery capabilities means nothing if they haven't been tested. Recovery testing validates that backup systems, disaster recovery plans, and business continuity procedures actually work when needed. This video covers the types of recovery tests and why regular testing is essential.

## Key Topics Covered

### Why Test Recovery?
- "An untested backup is not a backup."
- Recovery systems may fail due to: corrupt backup media, misconfigured backup jobs, procedural errors, missing documentation, or simply the unexpected complexity of recovery.
- Regular testing ensures:
  - Backups are actually restorable.
  - RTO and RPO targets can actually be met.
  - Staff know what to do during an actual disaster.
  - Gaps in the plan are discovered in a test (not during a real crisis).

### Types of Recovery Tests

#### Tabletop Exercise
- **What it is:** Discussion-based exercise where team members walk through a disaster scenario verbally.
- No systems are actually activated or tested.
- A facilitator presents a scenario ("Ransomware has encrypted all servers — what do you do?"); team members discuss their response steps.
- **Purpose:**
  - Test understanding of roles and responsibilities.
  - Identify gaps in plans and procedures.
  - Train staff without disrupting operations.
  - Build team communication and coordination.
- **Low cost, low risk** — no production systems involved.
- **Frequency:** Often quarterly or annually.
- **Output:** Identified gaps and action items for plan improvement.

#### Walk-Through (Structured Walk-Through)
- Team members step through the disaster recovery plan document procedure by procedure.
- Verify that each step is documented correctly and still accurate.
- Identify outdated procedures (e.g., references to systems that no longer exist, contact information that has changed).
- More structured than a tabletop — actually following the documented steps, not just discussing them.

#### Simulation
- A more hands-on exercise where a simulated disaster is created in a non-production environment.
- Systems, databases, or communications are actually used (but on test systems, not production).
- Tests whether the technical procedures work — not just whether people know what to do.
- **Example:** Simulate a complete datacenter failure; attempt to recover from backup in the DR environment.
- More costly and disruptive than a tabletop but validates actual technical recovery.

#### Parallel Test (Parallel Processing)
- Activate the DR site alongside the production site simultaneously.
- Both environments run in parallel; production remains active.
- Test whether the DR site can handle production workload.
- **Safe:** Production continues uninterrupted; no cutover risk.
- **Cost:** Running two full environments simultaneously is expensive.
- **Test limitation:** Doesn't test the actual failover process — just whether the DR environment can operate.

#### Full Interruption Test (Cutover Test)
- **Actually fail over** to the DR site, taking the primary site offline.
- The most realistic test of disaster recovery capability.
- **Highest risk:** If the DR site fails, operations are disrupted for real.
- **Highest confidence:** Proves the DR site can actually handle production workload.
- Typically reserved for systems where the risk can be accepted (scheduled maintenance window, non-critical systems, or when confidence in the DR environment is very high).
- **Full interruption = Full validation.**

### Recovery Test Comparison

| Test Type | Production Impact | Confidence Level | Cost |
|---|---|---|---|
| Tabletop | None | Low (discussion only) | Very low |
| Walk-through | None | Low-medium | Low |
| Simulation | None | Medium | Medium |
| Parallel test | None | Medium-high | High |
| Full interruption | High risk | Highest | Very high |

### What Recovery Tests Validate

#### Backup Restoration Verification
- Actually restore a backup to confirm it's readable and complete.
- Verify the restored data integrity (compare hashes).
- Spot-check recovery of specific files/databases.
- **Best practice:** Regularly perform test restores — at least monthly; more frequently for critical data.

#### RTO Validation
- Time the recovery process.
- Does actual recovery time meet the stated RTO target?
- If RTO is 4 hours but recovery takes 8 hours, the target must be revised or the process must be improved.

#### RPO Validation
- After recovery, identify the most recent transaction that was recovered.
- Does the recovered state meet the RPO?
- If RPO is 1 hour but backups are only taken every 4 hours, the RPO is not being met.

#### Documentation Accuracy
- Recovery procedures documented and up to date?
- Are contact lists current?
- Are system inventories accurate?

### Business Continuity vs. Disaster Recovery
- **Disaster Recovery (DR):** Technical procedures for restoring IT systems and data after a disaster.
- **Business Continuity (BC):** The broader plan for maintaining business operations during and after a disruption — including processes, people, and locations, not just technology.
- **BCP (Business Continuity Plan):** The comprehensive plan covering both BC and DR.
- **BIA (Business Impact Analysis):** Identifies critical business functions and quantifies the impact of their disruption; drives RTO/RPO targets.

### Backup Testing Best Practices
1. Test restores regularly (not just at DR tests).
2. Restore to a separate, isolated system — not back to production.
3. Verify application functionality after restore (not just file presence).
4. Test recovery from different failure scenarios (single file loss, full database restore, full site recovery).
5. Document test results and track metrics (recovery time, data completeness).
6. Update the DR plan based on test findings.

## Why This Topic Matters
Recovery testing is explicitly tested on Security+ as part of resiliency and operational security. Key exam concepts: the types of tests in order of invasiveness and confidence (tabletop → walk-through → simulation → parallel → full interruption), why tabletop exercises are valuable despite not testing systems, and why full interruption tests provide the highest confidence but the highest risk. Know what RTO and RPO mean and how testing validates these targets.
