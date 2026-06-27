# Change Management
**Professor Messer – CompTIA Security+ SY0-701 – Objective 1.3**

## Overview
Change management is the formal process organizations use to plan, review, approve, implement, and document changes to IT systems and infrastructure. From a security perspective, uncontrolled changes are a major source of vulnerabilities and outages. This video covers the business and security rationale for change management and its key components.

## Key Topics Covered

### Why Change Management Matters for Security
- Unauthorized or poorly planned changes are a leading cause of security incidents and system outages.
- Change management ensures changes are tested, approved, and reversible.
- It creates an audit trail for compliance and forensic purposes.
- Without it, organizations can't reliably know the current state of their systems.

### Key Change Management Concepts

#### Change Advisory Board (CAB)
- A group of stakeholders (IT, security, business units) who review and approve proposed changes.
- Provides oversight to ensure changes are necessary, tested, and won't negatively impact other systems.
- Emergency changes may bypass the full CAB process with expedited review.

#### Types of Changes
- **Standard change** – Pre-approved, low-risk, routine (e.g., installing a standard software update). Follows a predefined process.
- **Normal change** – Must go through the full CAB review process.
- **Emergency change** – High urgency (e.g., patching a critical zero-day). Expedited approval with post-implementation review.

#### Change Request Process
1. **Request** – Document the proposed change: what, why, who, when, how.
2. **Review** – CAB evaluates impact, risk, and necessity.
3. **Approval** – CAB approves, rejects, or requests more information.
4. **Testing** – Change is tested in a non-production environment first.
5. **Implementation** – Change is applied during a scheduled maintenance window.
6. **Documentation** – All changes are recorded in a change log / CMDB.
7. **Review** – Post-implementation review ensures the change worked and didn't break anything.

### Key Change Management Terms

#### Maintenance Windows
- Scheduled periods (often nights/weekends) when changes are applied to minimize business disruption.
- Changes outside maintenance windows require special approval.

#### Backout Plan (Rollback Plan)
- A documented procedure to **undo** a change if it causes problems.
- Every change should have a tested backout plan.
- Critical for minimizing downtime if a change introduces a fault.

#### Change Freeze
- A period during which no changes are allowed (e.g., before a major product launch, during tax season for financial institutions).
- Reduces risk during high-stakes periods.

#### Impact Analysis
- Assessing what systems, users, and processes could be affected by the proposed change.
- Includes identifying dependencies between systems.

#### CMDB (Configuration Management Database)
- A database that stores information about the organization's IT assets and their configurations.
- Used to track what changed, when, and by whom.
- Feeds into change management and incident response processes.

### Version Control
- Applies to software code, configurations, and documentation.
- Tracks changes over time and allows rollback to previous versions.
- Tools: Git, SVN, Azure DevOps.
- Critical in DevSecOps environments where code and infrastructure-as-code changes frequently.

### Security Implications of Change Management
- **Unauthorized changes** = potential insider threat or attacker activity.
- **Poorly tested changes** = new vulnerabilities introduced.
- **Undocumented changes** = difficulty troubleshooting incidents and audits.
- Change logs should be reviewed as part of incident response to identify what changed before an incident.

## Why This Topic Matters
Change management is tested on Security+ because security professionals must understand how organizational processes control risk. Exam questions may ask about the purpose of a CAB, what a backout plan is, or why a maintenance window is used. The SY0-701 places extra emphasis on the relationship between change management and security operations.
