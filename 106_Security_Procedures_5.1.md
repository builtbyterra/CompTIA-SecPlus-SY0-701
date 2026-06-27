# Security Procedures
**Professor Messer – CompTIA Security+ SY0-701 – Objective 5.1**

## Overview
Security procedures are the detailed, step-by-step instructions that tell employees exactly how to implement security policies and standards. They translate high-level requirements into actionable tasks. This video covers common security procedures, how they are developed and maintained, and how they support a consistent and compliant security program.

## Key Topics Covered

### What Are Security Procedures?
- Detailed, step-by-step instructions for performing specific security-related tasks.
- **Procedural document:** "Do exactly these steps, in this order."
- Fill the gap between policy ("what must be done") and daily operations ("exactly how to do it").
- Reduce errors, ensure consistency, enable training, and support compliance audits.
- Can be used by non-experts to correctly perform security-sensitive tasks.

### Common Security Procedures

#### Change Management Procedure
- Step-by-step process for requesting, reviewing, approving, implementing, and verifying changes.
- **Typical steps:**
  1. Submit change request (document what, why, impact, rollback plan).
  2. CAB review (assess risk and impact).
  3. Approval (or rejection with feedback).
  4. Schedule and notify stakeholders.
  5. Implement the change during the approved window.
  6. Test and verify the change.
  7. Document outcome; close the change record.
- Emergency change procedure: Streamlined path for urgent changes (implemented first, documented immediately after).

#### Onboarding Procedure (New User)
- Steps to provision a new employee's access securely.
- **Typical steps:**
  1. Receive notification from HR of new hire details and start date.
  2. Create user account in Active Directory.
  3. Assign to appropriate role-based access groups.
  4. Provision email, collaboration tools (Teams/Slack), required applications.
  5. Issue security tokens / enroll in MFA.
  6. Provide credentials via secure channel.
  7. Ensure employee receives security awareness training and signs AUP.
  8. Register assets issued (laptop, phone) in asset management system.

#### Offboarding Procedure (User Departure)
- Steps to securely remove access when an employee leaves.
- **Timing:** Must occur on the effective termination date.
- **Typical steps:**
  1. Receive notification from HR of termination.
  2. Disable all accounts (AD, email, cloud, VPN, applications) simultaneously.
  3. Revoke physical access (badges, facility access).
  4. Retrieve company-issued equipment.
  5. Preserve data from employee's accounts (mailbox, files) per retention policy.
  6. Transfer knowledge (files, documentation) to appropriate owner.
  7. Remove from all distribution lists and shares.
  8. Delete or archive accounts after retention period.
  9. Change shared passwords the employee knew.
  10. Update asset management — unassign devices.

#### Patch Management Procedure
- Step-by-step process for applying security patches.
- **Typical steps:**
  1. Monitor vendor bulletins and vulnerability feeds for new patches.
  2. Assess applicability to the environment.
  3. Prioritize based on CVSS score, CISA KEV, exposure.
  4. Test patch in lab/staging environment.
  5. Submit change request through change management process.
  6. Schedule patch deployment in approved maintenance window.
  7. Deploy patch using management tools.
  8. Verify patch applied successfully.
  9. Re-scan to confirm vulnerability is closed.
  10. Document and report.

#### Incident Response Procedure
- Step-by-step for responding to specific incident types (i.e., playbooks).
- **Ransomware example:**
  1. Isolate affected systems immediately (network disconnect or EDR isolation).
  2. Preserve evidence (memory dump, disk image if possible).
  3. Notify IR team lead and management.
  4. Determine scope: Which systems are affected?
  5. Identify initial infection vector.
  6. Check backup integrity and availability.
  7. Engage cyber insurance if applicable.
  8. Evaluate ransom demand (involve legal and executive leadership).
  9. Restore from clean backups.
  10. Conduct root cause analysis.
  11. Implement remediation to close attack vector.
  12. Document and conduct lessons learned review.

#### Backup and Recovery Procedure
- **Backup:** Steps for creating and verifying backups.
  1. Identify what data must be backed up.
  2. Configure backup jobs (full, incremental, differential schedule).
  3. Verify backups complete successfully.
  4. Test restore from backup regularly.
  5. Store backup copies off-site or air-gapped.
  6. Maintain backup logs and reports.
- **Recovery:** Steps for restoring from backup during an incident or disaster.
  1. Declare a recovery event.
  2. Identify most recent clean backup.
  3. Provision recovery environment.
  4. Restore data from backup.
  5. Verify data integrity.
  6. Test functionality before reconnecting to production.
  7. Document recovery actions and time.

#### Physical Security Procedure
- **Visitor management:** How visitors are signed in, escorted, and signed out.
- **Clean desk:** At end of day, clear all documents and lock screens.
- **Media disposal:** Step-by-step for sanitizing and disposing of physical media.
- **Lost/stolen device reporting:** Immediate steps when a device is lost or stolen.

#### Password Reset Procedure
- How users get their password reset in a way that verifies identity.
- Must prevent: Attackers impersonating users to reset passwords (social engineering).
- Verify identity via: In-person with ID, out-of-band verification, security questions (weak), manager approval.
- Document all resets with who authorized and when.

### Procedure Development Best Practices
- **Written by those who do the work:** SMEs who perform the task write the initial draft.
- **Reviewed by security team:** Ensure compliance with policy and standards.
- **Tested:** Walk through the procedure; confirm it works.
- **Version controlled:** Track changes; keep a revision history.
- **Reviewed regularly:** Update when technology, tools, or policies change.
- **Accessible:** Store where staff can find them; not locked in a folder no one accesses.

### Standard Operating Procedures (SOPs)
- Formal, documented procedures for routine operations.
- In security: SOPs for daily SOC tasks (alert triage, log review, vulnerability scanning).
- Enable consistency even when different team members perform the task.

### Runbooks
- A type of procedure specifically for IT and security operations.
- Often automated or semi-automated — operators follow the runbook to diagnose and resolve issues.
- SOAR playbooks are automated runbooks.

## Why This Topic Matters
Security procedures are tested on Security+ as part of the governance and program management domain. Key exam concepts: the relationship between policies (what) and procedures (how), common procedure types (onboarding/offboarding, change management, incident response, patch management), the importance of testing and updating procedures, and the role of procedures in compliance audits. Scenario questions may ask: "What document would guide a technician in the step-by-step process of provisioning a new employee's account?" → Onboarding procedure.
