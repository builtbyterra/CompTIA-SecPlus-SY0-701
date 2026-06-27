# Certificates
**Professor Messer – CompTIA Security+ SY0-701 – Objective 1.4**

## Overview
Digital certificates are the mechanism by which public keys are bound to verified identities in a PKI system. This video provides a deep dive into certificate structure, types, lifecycle management, and the practical use of certificates in securing communications — particularly TLS/HTTPS.

## Key Topics Covered

### What Is a Digital Certificate?
- A digital certificate is an electronic document that:
  1. Contains a **public key**.
  2. Binds that public key to a **verified identity** (person, organization, server, device).
  3. Is **signed by a Certificate Authority (CA)** to attest to its authenticity.
- Standard format: **X.509 v3**.
- When you visit an HTTPS website, the server presents its certificate to prove its identity.

### Certificate Contents (X.509 Fields)
- **Subject** – The entity the certificate identifies (e.g., `CN=www.example.com, O=Example Corp`).
- **Issuer** – The CA that signed the certificate.
- **Serial Number** – Unique identifier within the CA's records.
- **Validity Period** – Not Before / Not After dates.
- **Public Key** – The subject's public key.
- **Signature Algorithm** – Algorithm used by the CA to sign the certificate (e.g., SHA-256 with RSA).
- **CA's Digital Signature** – Proves the certificate was issued by the CA.
- **Extensions** – Additional information (e.g., Subject Alternative Names, Key Usage, Basic Constraints).

### Certificate Types by Validation Level
- **DV (Domain Validation)** – CA verifies the applicant controls the domain. Fast (minutes). Cheapest. No organizational info shown. Suitable for personal/small sites.
- **OV (Organization Validation)** – CA verifies domain control AND the organization's legal existence. More trustworthy. Takes days.
- **EV (Extended Validation)** – Rigorous verification of organization identity, jurisdiction, and physical existence. Historically showed green address bar in browsers. Highest trust level.

### Certificate Types by Scope
- **Single-domain** – Covers exactly one domain (e.g., `www.example.com`).
- **Wildcard** – Covers a domain and one level of subdomains (e.g., `*.example.com` covers `mail.example.com`, `www.example.com`, but NOT `sub.mail.example.com`).
- **SAN (Subject Alternative Name) / Multi-domain** – Covers multiple specific domains in one certificate (e.g., `example.com`, `example.net`, `shop.example.com`).
- **Self-signed** – Signed by the entity itself, not a CA. Not trusted by browsers; used internally or for testing.

### Special Certificate Types
- **Root certificate** – The top-level CA certificate; self-signed; pre-installed in OS/browser trust stores.
- **Intermediate certificate** – Signed by the root CA; used to issue end-entity certificates without exposing the root CA.
- **Code signing certificate** – Used by software publishers to sign their code. Verifies the code is unmodified.
- **Email certificate (S/MIME)** – Used for signing and encrypting email.
- **Client authentication certificate** – Used by a client (user or device) to authenticate to a server.

### Certificate Lifecycle

#### Issuance
1. Applicant generates a key pair.
2. Creates a **CSR (Certificate Signing Request)** containing the public key and identity information.
3. Submits the CSR to the CA.
4. CA verifies identity (DV/OV/EV process).
5. CA issues and signs the certificate.

#### Renewal
- Certificates have a defined validity period (typically 1–2 years for public certs; 90 days for Let's Encrypt).
- Must be renewed before expiration to avoid service disruption.
- Let's Encrypt uses ACME protocol for automated renewal.

#### Revocation
When a certificate must be invalidated before its expiry:
- **CRL (Certificate Revocation List)** – CA publishes a list of revoked serial numbers. Clients download and check. Updated periodically; can be stale.
- **OCSP (Online Certificate Status Protocol)** – Client queries OCSP responder for real-time status of a specific certificate.
- **OCSP Stapling** – Server fetches and caches the OCSP response and includes it in the TLS handshake. Reduces latency and protects privacy (client doesn't need to contact CA directly).
- **Reasons for revocation:** Private key compromise, employee departure, CA compromise, incorrect issuance, certificate superseded.

### Certificate Pinning
- Hardcoding a specific certificate (or its public key hash) in an application so it only trusts that specific certificate.
- Prevents MITM attacks using rogue but CA-signed certificates.
- Used in high-security mobile apps.
- **Risk:** If the pinned certificate changes (renewal), the app breaks until updated.

### Certificate Transparency (CT)
- A public log of all certificates issued by public CAs.
- Allows anyone to detect rogue or misissued certificates.
- Browsers (Chrome) require CT logs for certificates issued after 2018.

### Trust Stores
- A collection of trusted root CA certificates built into operating systems and browsers.
- Windows: Certificate Store (MMC snapin). macOS: Keychain. Browsers may maintain their own (Firefox uses Mozilla's list).
- Enterprise environments can push custom root CAs via Group Policy (e.g., for internal CAs).

### TLS Certificate Process (Practical Example)
1. Browser connects to `https://example.com`.
2. Server sends its certificate.
3. Browser checks: Is the certificate signed by a trusted CA? Is the domain name correct? Is it within the validity period? Is it revoked?
4. If all checks pass, the TLS handshake proceeds and a secure session is established.

## Why This Topic Matters
Certificates are one of the most tested topics on the Security+ exam and appear throughout the course (PKI, HTTPS, VPNs, email security, code signing). Know the X.509 field names, the difference between DV/OV/EV, wildcard vs. SAN, CRL vs. OCSP vs. OCSP Stapling, and the certificate lifecycle. Performance-based questions may involve identifying certificate properties or troubleshooting certificate errors.
