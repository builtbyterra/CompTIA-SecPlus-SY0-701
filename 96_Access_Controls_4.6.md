# Access Controls
**Professor Messer – CompTIA Security+ SY0-701 – Objective 4.6**

## Overview
Access control models define how subjects (users, processes) are granted access to objects (files, systems, resources). Different models enforce different levels of control and are appropriate for different environments. This video covers the major access control models — DAC, MAC, RBAC, ABAC, and Rule-BAC — along with the principle of least privilege and need-to-know.

## Key Topics Covered

### Access Control Fundamentals
- **Subject:** The entity requesting access (user, process, application).
- **Object:** The resource being accessed (file, database, system).
- **Access control:** The mechanism that decides whether a subject can access an object, and what operations are permitted (read, write, execute, delete).
- **Policy:** The rules that define who can access what.

### Access Control Models

#### DAC — Discretionary Access Control
- **Definition:** The resource owner has discretion over who can access their resource.
- The owner of a file/resource controls permissions and can grant access to others.
- **How it works:** Each object has an owner; owner sets permissions for other users or groups.
- **Example:** Unix/Linux file permissions — the file owner sets read/write/execute for owner/group/other.
- **Strengths:** Flexible; easy for users to manage their own files.
- **Weaknesses:** Access decisions left to individual users — inconsistent; Trojan horse risk (malicious program inherits user's permissions).
- **Used in:** Standard operating systems (Windows NTFS ACLs, Linux file permissions).

#### MAC — Mandatory Access Control
- **Definition:** The operating system enforces access based on security labels — users cannot override.
- Both subjects (users) and objects (files) have security labels (classification levels and categories).
- Access is granted only when the subject's clearance level ≥ the object's classification level, AND categories match.
- **Subjects can't change labels** — the system administrator (security administrator) controls labels.
- **Models:**
  - **Bell-LaPadula:** Confidentiality model. "No read up, no write down." (Subjects can't read above their level; can't write below their level — prevents data leakage downward.)
  - **Biba:** Integrity model. "No read down, no write up." (Prevents contamination of higher-integrity objects by lower-integrity subjects.)
- **Examples:** SELinux, AppArmor, military/government classified systems.
- **Strengths:** Strong control; users cannot accidentally or intentionally share classified data with unauthorized users.
- **Weaknesses:** Administratively complex; inflexible for dynamic environments.

#### RBAC — Role-Based Access Control
- **Definition:** Access permissions are assigned to roles; users are assigned to roles.
- A user's access is determined by their role in the organization.
- **Examples of roles:** Helpdesk Analyst, Security Analyst, HR Manager, Finance Team.
- **Benefits:**
  - Simplifies administration — change a role's permissions, all users in that role are updated.
  - Easier provisioning — assign a role to a new user.
  - Prevents privilege creep (with proper role management and access reviews).
- **Use case:** Enterprise environments; most IAM systems use RBAC as the primary model.
- **Active Directory Groups:** A practical implementation of RBAC — group = role.

#### ABAC — Attribute-Based Access Control
- **Definition:** Access decisions based on attributes of the subject, object, and environment.
- Attributes can include: User department, job title, location, time of day, device type, data classification, project membership.
- More flexible than RBAC — supports complex, dynamic access policies.
- **Example policy:** "Allow access to the financial database if: user.department == 'Finance' AND user.location == 'Office' AND time == 'Business hours'."
- **Use cases:** Cloud IAM (AWS IAM policies use attribute conditions), zero trust environments.
- **Challenge:** More complex to design and manage than RBAC.

#### Rule-Based Access Control (Rule-BAC)
- **Definition:** Access based on rules set by the administrator — not user discretion.
- Often used interchangeably with MAC in some contexts, but refers specifically to rule-based policies applied by the system.
- **Example:** Firewall ACL rules — rules that allow or deny traffic regardless of who is asking.
- Time-of-day restrictions: "Users can only access the payroll system between 8am-6pm on weekdays."
- Focuses on the rule rather than the role or label.

### Access Control Principles

#### Principle of Least Privilege
- Grant subjects only the minimum permissions necessary to perform their job function.
- **Why:** Limits the blast radius of a compromised account; reduces insider threat risk.
- **Application:**
  - Users should not have local administrator rights by default.
  - Service accounts should have only the permissions needed for their function.
  - Database accounts used by applications should have only SELECT/INSERT, not DBA rights.
- **Privilege creep:** Over time, users accumulate permissions from role changes — combat with regular access reviews.

#### Need to Know
- Access to information is granted only to those with a legitimate need for that specific information.
- Even if a user has the clearance level (MAC) or the role (RBAC), they must also have a specific need.
- Particularly important in classified government environments.
- Limits insider threat damage — a compromised account only accesses what it legitimately needed.

#### Separation of Duties
- Divide sensitive tasks among multiple people so no single person can complete a high-risk action alone.
- **Examples:**
  - The person who initiates a wire transfer cannot also approve it.
  - A developer cannot also promote their own code to production.
  - The person who creates vendor accounts cannot also authorize payments.
- Prevents fraud and limits the damage of a single compromised insider.

#### Dual Control (Two-Person Rule)
- Require two authorized individuals to both be present for certain sensitive actions.
- **Example:** Nuclear launch codes require two officers. Opening the safe at a bank requires two employees.
- Used for highest-sensitivity operations.

### Privileged Accounts

#### Standard vs. Privileged Accounts
- **Standard user accounts:** Limited to personal files and standard application access.
- **Privileged accounts:** Admin, root, DBA, service accounts — have elevated rights.
- **Best practice:** Separate accounts for standard use and admin use. Use the standard account for normal work; only use the admin account when performing admin tasks.

#### Account Types
- **User accounts:** Regular employees; limited permissions.
- **Administrator accounts:** Elevated privileges for IT staff.
- **Service accounts:** Used by applications and automated processes.
- **Shared accounts:** Multiple people using one account — avoid (breaks audit trail).
- **Guest accounts:** Temporary access with limited permissions; disable when not needed.

### Access Control in Practice

#### Access Reviews / Recertification
- Periodic (quarterly, annual) review of who has access to what.
- Manager certifies that their team members still need their current access.
- Removes orphaned access, prevents privilege creep.
- Required by: SOC 2, PCI-DSS, ISO 27001.

#### Logging and Auditing
- All access to sensitive resources should be logged.
- Logs enable: Detecting unauthorized access, investigating incidents, proving compliance.
- Review logs for: Successful and failed access attempts; unusual patterns.

## Why This Topic Matters
Access control models are one of the most frequently tested topics on Security+. Key exam concepts: DAC (owner controls, discretionary), MAC (system enforces based on labels, mandatory, Bell-LaPadula/Biba), RBAC (permissions assigned to roles), ABAC (attribute-based, most flexible), Rule-BAC (admin-defined rules). Know the principle of least privilege, need-to-know, and separation of duties. Common exam scenario: "Which access control model is used in a military classified environment?" → MAC.
