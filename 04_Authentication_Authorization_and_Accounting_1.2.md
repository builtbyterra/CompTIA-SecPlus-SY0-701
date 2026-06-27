# Authentication, Authorization, and Accounting (AAA)
**Professor Messer – CompTIA Security+ SY0-701 – Objective 1.2**

## Overview
Authentication, Authorization, and Accounting — collectively known as AAA — form the backbone of access control in information security. This video explains each component in detail, how they work together, and the technologies used to implement them.

## Key Topics Covered

### Authentication – "Who are you?"
Authentication is the process of verifying that someone is who they claim to be.

#### Authentication Factors
- **Something you know** – Password, PIN, security question answers.
- **Something you have** – Smart card, hardware token, mobile device, OTP app.
- **Something you are** – Biometrics: fingerprint, retina scan, facial recognition, voice.
- **Somewhere you are** – Geolocation-based authentication (IP address, GPS).
- **Something you do** – Behavioral biometrics: typing rhythm, mouse movement patterns.

#### Multi-Factor Authentication (MFA)
- Uses **two or more different factor types** to verify identity.
- Significantly stronger than single-factor (e.g., password alone).
- Example: Password (something you know) + OTP from phone (something you have).

#### Authentication Models
- **Local authentication** – Credentials verified against a local database.
- **Centralized authentication** – Credentials verified by a dedicated server (e.g., Active Directory, RADIUS, LDAP).
- **Federated identity** – Trust is extended across organizations (e.g., SSO, OAuth, SAML).

### Authorization – "What can you do?"
Authorization determines what resources and actions an authenticated user is permitted to access.

#### Access Control Models
- **DAC (Discretionary Access Control)** – Resource owners control access (e.g., file permissions in Windows/Linux).
- **MAC (Mandatory Access Control)** – Access based on classification labels set by the system (e.g., government Top Secret / Secret systems).
- **RBAC (Role-Based Access Control)** – Access determined by the user's role in the organization (e.g., "HR staff can view payroll records").
- **ABAC (Attribute-Based Access Control)** – Access based on attributes of the user, resource, and environment.
- **Rule-Based Access Control** – Access based on system-wide rules (e.g., firewall ACLs).

#### Principle of Least Privilege
- Users should only be granted the minimum level of access necessary to perform their job functions.
- Reduces the blast radius of a compromised account or insider threat.

### Accounting – "What did you do?"
Accounting (also called auditing) tracks and logs what authenticated, authorized users do with their access.

- Provides an audit trail for forensic investigations and compliance.
- Logs typically include: who accessed a resource, when, from where, and what actions were taken.
- Must be protected against tampering to remain useful.
- Tools: SIEM systems, syslog servers, Windows Event Viewer, centralized logging.

### AAA Protocols and Systems
- **RADIUS (Remote Authentication Dial-In User Service)** – Centralized AAA for network access (VPNs, Wi-Fi). Uses UDP.
- **TACACS+ (Terminal Access Controller Access-Control System Plus)** – Cisco's AAA protocol, separates authentication, authorization, and accounting. Uses TCP and encrypts the entire payload.
- **LDAP (Lightweight Directory Access Protocol)** – Used to query directory services (like Active Directory) for authentication info.
- **Kerberos** – Ticket-based authentication used in Windows Active Directory environments.

## Why This Topic Matters
AAA is a core framework for understanding how access is controlled in any organization. Security+ exam questions frequently test knowledge of the three components, the different factor types, access control models, and AAA protocols. Knowing the difference between authentication and authorization is especially critical.
