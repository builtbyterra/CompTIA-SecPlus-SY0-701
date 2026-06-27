# Non-Repudiation
**Professor Messer – CompTIA Security+ SY0-701 – Objective 1.2**

## Overview
Non-repudiation is the security property that ensures a party cannot deny having performed an action. It provides proof of origin and proof of delivery, making it critical for legal, financial, and audit contexts. This video explains the concept and the technologies that enforce it.

## Key Topics Covered

### What Is Non-Repudiation?
Non-repudiation means that once an action is taken — such as sending a message, signing a document, or completing a transaction — the actor cannot later claim they did not do it. It creates an undeniable audit trail.

- **Repudiation** = denying that an action occurred ("I never sent that email").
- **Non-repudiation** = proving the action did occur and who performed it.

### Why It Matters
- Critical in e-commerce, legal agreements, and financial transactions.
- Supports accountability and forensic investigations.
- Required in many compliance frameworks (e.g., HIPAA, PCI-DSS).

### Technologies That Provide Non-Repudiation

#### Digital Signatures
- A digital signature uses **asymmetric cryptography** to bind a message to a specific private key holder.
- The sender signs with their **private key**; the recipient verifies with the sender's **public key**.
- If the signature verifies correctly, it proves:
  1. The message came from the holder of that private key (authentication).
  2. The message was not altered in transit (integrity).
  3. The sender cannot deny sending it (non-repudiation).

#### Hashing
- Hashing algorithms (SHA-256, MD5) generate a fixed-length "fingerprint" of data.
- If even one bit of the data changes, the hash changes completely.
- Used alongside digital signatures to confirm data integrity.

#### Audit Logs
- System logs record who did what and when.
- Logs must be protected from tampering (e.g., write-once storage, SIEM systems) to be useful for non-repudiation.
- Centralized logging and log integrity checks are key practices.

#### Certificates and PKI
- Public Key Infrastructure (PKI) ties a digital identity to a public key via a certificate issued by a trusted Certificate Authority (CA).
- This creates a chain of trust that supports non-repudiation at scale.

### Real-World Example
When you sign a contract digitally (e.g., via DocuSign):
- Your digital signature is applied using your private key.
- The platform logs the timestamp, IP address, and certificate used.
- Later, you cannot claim "I never signed that" — the signature and logs are undeniable evidence.

### Non-Repudiation vs. Authentication
- **Authentication** proves *who you are* at a point in time.
- **Non-repudiation** proves *what you did* and ensures you can't deny it later.
- Both work together, but non-repudiation goes a step further by creating a durable, verifiable record.

## Why This Topic Matters
Non-repudiation is tested on the Security+ exam in the context of cryptography and PKI. Expect questions about which technology (digital signatures, hashing, logging) provides non-repudiation, and how it differs from authentication and integrity.
