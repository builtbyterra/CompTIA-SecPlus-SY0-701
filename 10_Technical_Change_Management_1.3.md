# Technical Change Management
**Professor Messer – CompTIA Security+ SY0-701 – Objective 1.3**

## Overview
Technical change management covers the hands-on, operational aspects of implementing changes safely in IT environments. While the previous video addressed the organizational process, this video focuses on the technical procedures — allow lists, deny lists, downtime, restarts, and the specifics of how changes are actually executed from a security standpoint.

## Key Topics Covered

### Allow Lists and Deny Lists

#### Allow Lists (Whitelists)
- Define what is **explicitly permitted**; everything else is blocked by default.
- **Approach:** Default-deny. Only pre-approved items (applications, IPs, domains) are allowed.
- **Pros:** Very secure; drastically reduces attack surface.
- **Cons:** High administrative overhead; new legitimate software must be manually added.
- **Examples:** Application whitelisting (only approved apps can run), firewall rules permitting specific IPs, email filtering allowing only known senders.

#### Deny Lists (Blacklists)
- Define what is **explicitly blocked**; everything else is permitted by default.
- **Approach:** Default-allow. Only known bad items are blocked.
- **Pros:** Lower administrative burden; less user friction.
- **Cons:** Must constantly update with new threats; unknown malicious items are not blocked.
- **Examples:** Antivirus signature databases, spam filters blocking known bad domains, firewall rules blocking known malicious IPs.

#### Choosing Between Them
- High-security environments (government, financial, critical infrastructure) often use allow lists.
- Lower-security or general-purpose environments often rely more on deny lists.
- A combination of both is common in enterprise environments.

### Downtime Planning

#### Scheduled Downtime
- Changes that require system restarts or service interruptions should be scheduled during maintenance windows.
- Users and stakeholders must be notified in advance.
- Critical systems may require longer lead times for notification.

#### Legacy Systems
- Older systems may not support rolling updates or have limited testing options.
- Extra care is needed; some legacy systems cannot be easily rolled back.
- Downtime windows for legacy systems may need to be longer and more carefully planned.

### Restarts and Dependencies

#### Service Restarts
- Many configuration changes (e.g., firewall rule updates, certificate installations) require service or daemon restarts to take effect.
- Plan for restart impact: other services that depend on the restarted service may also be affected.

#### System Reboots
- Some OS-level changes (kernel patches, driver updates) require a full system reboot.
- In clustered environments, rolling reboots allow updates without full service downtime.

#### Dependency Mapping
- Before making a change, identify all services and systems that depend on what is being changed.
- Changing a shared library, database, or network configuration can have cascading effects.

### Legacy Systems and Change Risk
- Legacy systems are often poorly documented and deeply integrated.
- Even small changes can have unpredictable consequences.
- Testing in a mirrored environment is even more critical for legacy systems.
- Many organizations operate with "freeze" policies for certain legacy systems — no changes unless absolutely necessary.

### Testing Before Implementation

#### Test Environments
- Changes should be validated in a **development** or **staging** environment before being pushed to production.
- Test environments should mirror production as closely as possible.

#### Sandboxing
- Isolated environments where changes (especially software) can be tested without risk to production systems.
- Common in malware analysis and software development.

#### Pilot/Phased Rollout
- Deploying a change to a small group of users first before rolling out organization-wide.
- Allows issues to be caught with minimal impact.

### Documentation
- All changes must be documented: what changed, when, by whom, and the result.
- Post-implementation notes should record any unexpected behavior or follow-up actions needed.
- Documentation feeds into the CMDB and supports future audits and incident investigations.

### Version Control for Configurations
- Network device configurations, firewall rules, and server configs should be version-controlled just like code.
- Enables rollback to a known-good state.
- Tools: Ansible, Terraform, Git-based config management.

## Why This Topic Matters
Technical change management is the bridge between policy (organizational change management) and practice (actually making changes safely). The Security+ exam tests knowledge of allow/deny lists, the importance of testing, downtime planning, and how these practices reduce risk. Expect scenario questions about which approach (allow list vs. deny list) is more appropriate for a given security context.
