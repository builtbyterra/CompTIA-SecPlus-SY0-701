# Zero Trust
**Professor Messer – CompTIA Security+ SY0-701 – Objective 1.2**

## Overview
Zero Trust is a modern security model that rejects the traditional "trust but verify" approach in favor of "never trust, always verify." This video explains the philosophy behind Zero Trust, its core principles, the planes it operates on, and how it is implemented in real-world environments.

## Key Topics Covered

### The Problem with Traditional Security
Traditional network security relied on a **perimeter model**:
- Everything inside the network was trusted.
- Firewalls protected the edge.
- Once inside, users and devices had broad access.

**Problems with this model:**
- Insider threats are not addressed.
- Once an attacker breaches the perimeter, they have near-unrestricted lateral movement.
- Modern environments (cloud, remote work, BYOD) have dissolved the traditional perimeter.

### What Is Zero Trust?
Zero Trust assumes that **no user, device, or network segment is inherently trustworthy** — even those inside the corporate network. Every access request must be continuously verified.

**Core philosophy:** "Never trust, always verify."

### Zero Trust Principles

1. **Verify Explicitly** – Always authenticate and authorize based on all available data points: identity, location, device health, service/workload, data classification, and anomalies.

2. **Use Least Privilege Access** – Limit user access with just-in-time (JIT) and just-enough-access (JEA). Minimize the blast radius of a breach.

3. **Assume Breach** – Design systems as if attackers are already inside. Use micro-segmentation, end-to-end encryption, and analytics to minimize damage and detect attacks early.

### The Two Planes of Zero Trust

#### Control Plane
The **policy decision point** — where access decisions are made.
- **Policy Engine** – Evaluates access requests against policy.
- **Policy Administrator** – Communicates decisions to enforcement points.
- Components: Identity providers, risk analytics, threat intelligence feeds.

#### Data Plane
The **policy enforcement point** — where traffic is allowed or blocked based on control plane decisions.
- Network devices, proxies, API gateways, firewalls enforce the policies set by the control plane.

### Key Zero Trust Components

- **Identity Verification** – Strong MFA, SSO, identity providers (Azure AD, Okta).
- **Device Health / Posture** – Is the device patched? Is it managed? Does it meet compliance standards?
- **Micro-Segmentation** – Dividing the network into small zones so that a breach in one zone doesn't compromise others. Each segment requires separate authentication/authorization.
- **Least Privilege** – Users only get what they need, when they need it.
- **Continuous Monitoring** – Ongoing validation; trust is never assumed to be permanent.
- **Encryption** – All traffic (internal and external) is encrypted.

### Zero Trust vs. Traditional Security
| Feature | Traditional | Zero Trust |
|---|---|---|
| Trust assumption | Inside = trusted | No implicit trust |
| Perimeter | Defined, hard edge | Soft, identity-based |
| Lateral movement | Easy once inside | Blocked by micro-segmentation |
| Verification | At login | Continuous |

### Real-World Implementation
- **Google BeyondCorp** – One of the first large-scale Zero Trust implementations.
- **NIST SP 800-207** – NIST's Zero Trust Architecture publication.
- Cloud platforms (Azure, AWS, GCP) all offer Zero Trust-aligned services.

## Why This Topic Matters
Zero Trust is a high-priority topic on the SY0-701 exam, reflecting its growing importance in modern security architecture. Expect questions about the core principles, the control vs. data plane distinction, micro-segmentation, and how Zero Trust differs from traditional perimeter-based security.
