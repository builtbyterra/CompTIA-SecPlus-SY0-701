# Identity and Access Management
**Professor Messer – CompTIA Security+ SY0-701 – Objective 4.6**

## Overview
Identity and Access Management (IAM) is the discipline of ensuring the right people have the right access to the right resources at the right time. This video covers IAM concepts including identity lifecycle management, directory services, federation, single sign-on, and privileged access management — all fundamental to controlling who can access organizational systems and data.

## Key Topics Covered

### IAM Fundamentals
- **Identity:** Who you are (username, account, digital identity).
- **Authentication:** Proving who you are (password, MFA, certificate).
- **Authorization:** What you are allowed to do (permissions, roles).
- **IAM brings these together** into a unified system for managing user access across the enterprise.

### Identity Lifecycle Management

#### Provisioning
- Creating user accounts and granting appropriate access when someone joins the organization.
- **Joiner process:** New hire → HR system triggers account creation → accounts created in AD, cloud apps, email → role-based access assigned.
- **Role-Based Access Control (RBAC):** Assign permissions based on job role rather than individually.
- **Principle of Least Privilege:** Grant only the minimum access needed to perform the job.

#### Modification
- Updating access when someone changes roles or responsibilities.
- **Mover process:** Employee transfers departments → old permissions revoked → new role permissions granted.
- **Access recertification (access reviews):** Periodic review of who has access to what — manager certifies that their team members still need their current access.
- Prevents privilege creep — accumulation of permissions over time.

#### Deprovisioning
- Removing access when someone leaves the organization.
- **Leaver process:** Employee termination → accounts disabled → access revoked → credentials changed where necessary.
- **Timing is critical:** Accounts should be disabled on the effective termination date.
- Disabling vs. deleting: Disable first (preserve data, mailbox); delete later after data is archived.
- Offboarding checklist: Revoke physical access, VPN, cloud accounts, third-party service accounts.

#### Orphaned Accounts
- Accounts that still exist after a user has left the organization.
- Major security risk — former employees or attackers may exploit them.
- **Detection:** Regular account audits comparing accounts to HR records.
- **Prevention:** Automated deprovisioning triggered by HR system.

### Directory Services

#### Active Directory (AD)
- Microsoft's on-premises directory service; the dominant enterprise identity system.
- Stores: User accounts, computer accounts, group memberships, policies.
- **Domain:** Logical grouping of users and computers under a single AD instance.
- **Domain Controller (DC):** Server running Active Directory.
- **LDAP:** Protocol used to query and update Active Directory.
- **Kerberos:** Authentication protocol used by Active Directory.
- **Group Policy (GPO):** Centrally enforce security settings on all domain members.

#### Azure Active Directory (Azure AD / Microsoft Entra ID)
- Cloud-based identity platform — Microsoft's identity service for cloud and hybrid environments.
- Manages: Microsoft 365 accounts, Azure resource access, SaaS application SSO.
- Can synchronize with on-premises Active Directory (Azure AD Connect).
- Supports: MFA, conditional access, identity protection, privileged identity management.

#### LDAP (Lightweight Directory Access Protocol)
- Protocol for querying and modifying directory services.
- Port: 389 (cleartext) / 636 (LDAPS, encrypted).
- Used to: Authenticate users, look up account attributes, manage groups.
- Used by: Active Directory, OpenLDAP, many applications that need directory authentication.

### Federation and Single Sign-On (SSO)

#### Single Sign-On (SSO)
- Authenticate once; access multiple systems without re-authenticating.
- **Benefit:** Better user experience; fewer passwords to manage; reduce password fatigue.
- **Security benefit:** Fewer credentials to steal; centralized authentication control and monitoring.
- **How it works:** Central identity provider (IdP) authenticates the user; issues a token; relying party systems (SPs) accept the token.

#### Federation
- Extending SSO across organizational boundaries.
- **Use case:** Employee uses their corporate credentials to access a partner organization's system or SaaS application.
- **Trust relationship:** Two organizations establish a federated trust — "I trust your identity provider."
- **Technologies:** SAML, OAuth, OpenID Connect.

#### SAML (Security Assertion Markup Language)
- XML-based standard for exchanging authentication and authorization data between an Identity Provider (IdP) and a Service Provider (SP).
- **Roles:**
  - **Identity Provider (IdP):** Authenticates the user and issues assertions (e.g., Azure AD, Okta, ADFS).
  - **Service Provider (SP):** The application the user wants to access (e.g., Salesforce, ServiceNow).
- **Flow:** User accesses SP → SP redirects to IdP → User authenticates at IdP → IdP sends SAML assertion back to SP → SP grants access.
- Primary standard for enterprise SSO/federation.

#### OAuth 2.0
- Authorization framework — allows third-party applications to access resources on behalf of a user without sharing credentials.
- Example: "Sign in with Google" — the application gets an OAuth token to access your Google account data.
- **OAuth is authorization, not authentication.**

#### OpenID Connect (OIDC)
- Authentication layer built on top of OAuth 2.0.
- Adds an ID token (JWT — JSON Web Token) that contains user identity information.
- **OAuth + OIDC together = both authorization and authentication.**
- Used by consumer services: Google, Microsoft, Apple Sign-In.

### Privileged Access Management (PAM)

#### What Is Privileged Access?
- Administrator accounts, root accounts, service accounts with elevated permissions.
- The most dangerous accounts in the environment — if compromised, maximum damage.

#### PAM Solutions
- Dedicated systems to manage, monitor, and control privileged access.
- **Key features:**
  - **Privileged Account Vault:** Stores privileged credentials securely; rotates passwords automatically.
  - **Just-in-Time (JIT) Access:** Grant elevated access only when needed; automatically expire after use.
  - **Session Recording:** Record all privileged sessions for audit and forensics.
  - **Least Privilege Enforcement:** Limit what even admins can do.
  - **Multi-party authorization:** Require approval from a second person before granting privileged access.
- **Examples:** CyberArk, BeyondTrust, Delinea (formerly Thycotic), HashiCorp Vault.

#### Privileged Identity Management (PIM) — Azure
- Microsoft's cloud PAM solution in Azure AD.
- Just-in-time privileged role activation — request elevated role → approval → time-limited elevation.
- All activations logged and auditable.

### Service Accounts
- Accounts used by applications and services (not humans).
- Often have high privileges; frequently overlooked in security reviews.
- **Best practices:**
  - Use dedicated service accounts for each service (not shared accounts).
  - Apply least privilege.
  - Use managed service accounts (automatically handle password rotation).
  - Avoid interactive login on service accounts.
  - Monitor service account activity for anomalies.

## Why This Topic Matters
IAM is heavily tested throughout Security+. Key exam concepts: joiner/mover/leaver lifecycle (provisioning, modification, deprovisioning), orphaned accounts as a risk, Active Directory and LDAP, SSO benefits, SAML (IdP/SP roles and the assertion flow), OAuth (authorization) vs. OpenID Connect (authentication + authorization), federation for cross-organization access, PAM for privileged account security, and access recertification to prevent privilege creep. Know the definitions of Identity Provider and Service Provider in the SAML context.
