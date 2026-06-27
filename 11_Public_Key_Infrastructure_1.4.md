# Public Key Infrastructure (PKI)
**Professor Messer – CompTIA Security+ SY0-701 – Objective 1.4**

## Overview
Public Key Infrastructure (PKI) is the framework of technologies, policies, and procedures that enables secure digital communications through the use of public and private key cryptography. This video explains how PKI works, the components involved, and how trust is established and maintained.

## Key Topics Covered

### Asymmetric Cryptography Basics
PKI is built on **asymmetric (public key) cryptography**:
- Each entity has a **key pair**: a **public key** (shared openly) and a **private key** (kept secret).
- Data encrypted with the public key can only be decrypted with the corresponding private key.
- Data signed with a private key can be verified with the corresponding public key.
- The two keys are mathematically linked but computationally infeasible to derive one from the other.

### Key PKI Use Cases
1. **Encryption** – Secure data in transit (HTTPS/TLS) and at rest.
2. **Digital signatures** – Authenticate the sender and ensure integrity.
3. **Authentication** – Certificate-based login (smart cards, client certificates).
4. **Non-repudiation** – Proof of action that cannot be denied.

### PKI Components

#### Certificate Authority (CA)
- A trusted entity that issues, signs, and revokes **digital certificates**.
- Acts as the "trust anchor" — if you trust the CA, you trust certificates it has signed.
- **Types:**
  - **Root CA** – The highest-level CA. Its certificate is self-signed. Stored offline in high-security environments.
  - **Intermediate CA (Subordinate CA)** – Signed by the root CA. Issues end-entity certificates. Allows the root CA to remain offline (reducing risk).
  - **Issuing CA** – The CA that directly issues certificates to users, servers, and devices.

#### Certificate
- A digital document that binds a public key to an identity (person, server, organization).
- Issued and signed by a CA.
- Contains: subject name, public key, issuer name, validity period, serial number, signature algorithm, extensions.
- Standard format: **X.509**.

#### Registration Authority (RA)
- Handles identity verification on behalf of the CA before a certificate is issued.
- Offloads the verification workload from the CA.
- Does not issue certificates itself — it verifies and forwards requests to the CA.

#### Certificate Revocation
When a certificate is no longer valid (private key compromised, employee left, etc.):
- **CRL (Certificate Revocation List)** – A periodically published list of revoked certificates. Clients check this list.
- **OCSP (Online Certificate Status Protocol)** – Real-time check of certificate validity. Client queries OCSP responder for a specific certificate's status.
- **OCSP Stapling** – The server periodically fetches and caches the OCSP response and "staples" it to the TLS handshake, reducing latency and privacy concerns.

### Chain of Trust (Certificate Chain)
- Trust flows from the **root CA** → **intermediate CA(s)** → **end-entity certificate**.
- A client verifies the certificate by walking up the chain to a trusted root CA stored in its trust store.
- If any link in the chain is broken (expired, revoked, not trusted), the certificate is rejected.

### Certificate Types
- **DV (Domain Validation)** – Verifies domain ownership only. Cheapest and fastest.
- **OV (Organization Validation)** – Verifies the organization's identity. More trustworthy.
- **EV (Extended Validation)** – Rigorous identity verification. Browser displays the company name (historically showed green bar). Highest trust level.
- **Wildcard certificate** – Covers a domain and all its subdomains (e.g., `*.example.com`).
- **SAN (Subject Alternative Name) certificate** – Covers multiple specific domains in one certificate.
- **Self-signed certificate** – Signed by the entity itself, not a CA. Not trusted by default; used for internal systems or testing.

### PKI Trust Models
- **Single CA** – Simple; one CA issues all certificates. Single point of failure.
- **Hierarchical (most common)** – Root → Intermediate → End-entity. Root stays offline.
- **Cross-certification** – Two separate PKI hierarchies mutually trust each other.
- **Web of Trust** – Used in PGP; no central CA; users vouch for each other's keys.

## Why This Topic Matters
PKI is one of the most exam-heavy topics in the SY0-701 cryptography domain. Expect questions on the role of CAs, certificate types, the chain of trust, revocation methods (CRL vs. OCSP), and how certificates are used in TLS/HTTPS. Understanding PKI is also foundational for later topics like VPNs, email security (S/MIME), and code signing.
