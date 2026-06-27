# Hashing and Digital Signatures
**Professor Messer – CompTIA Security+ SY0-701 – Objective 1.4**

## Overview
Hashing and digital signatures are two of the most important cryptographic tools for ensuring data integrity and authenticity. This video explains how hashing algorithms work, the properties that make them secure, and how digital signatures use asymmetric cryptography to provide authentication, integrity, and non-repudiation.

## Key Topics Covered

### Hashing

#### What Is a Hash?
- A hash (or message digest) is the output of a **one-way mathematical function** applied to data.
- **Input:** Any amount of data (a file, a message, a password).
- **Output:** A fixed-length string (the hash value/digest), regardless of input size.
- **One-way:** You cannot reverse a hash to recover the original input.
- **Deterministic:** The same input always produces the same hash.

#### Properties of a Secure Hash Function
1. **Pre-image resistance** – Given a hash, it is computationally infeasible to find the input that produced it.
2. **Second pre-image resistance** – Given an input and its hash, it is infeasible to find a different input with the same hash.
3. **Collision resistance** – It is infeasible to find any two different inputs that produce the same hash (a "collision").
4. **Avalanche effect** – A tiny change in input (even one bit) produces a completely different hash.

#### Common Hash Algorithms
| Algorithm | Output Size | Status |
|---|---|---|
| MD5 | 128-bit | Deprecated (collisions found) |
| SHA-1 | 160-bit | Deprecated (collisions found) |
| SHA-256 | 256-bit | Current standard (SHA-2 family) |
| SHA-384 | 384-bit | Current standard (SHA-2 family) |
| SHA-512 | 512-bit | Current standard (SHA-2 family) |
| SHA-3 | Variable | Current; different design than SHA-2 |
| BLAKE2/BLAKE3 | Variable | Fast, modern; used in password hashing |

#### Hash Use Cases
- **File integrity verification** – Hash a downloaded file and compare with the published hash; if they match, the file was not tampered with.
- **Password storage** – Never store passwords in plaintext; store the hash. On login, hash the entered password and compare. Use salted hashes to prevent rainbow table attacks.
- **Digital signatures** – Hash the message first, then sign the hash (signing the full message is too slow).
- **Blockchain** – Each block contains the hash of the previous block, creating an immutable chain.
- **Certificates** – Certificates are signed with a hash of the certificate content.

#### Salting
- A **salt** is a random value added to a password before hashing.
- Ensures that two users with the same password have different hashes.
- Defeats **rainbow table attacks** (pre-computed hash tables).
- Stored alongside the hash; salt is not secret.

#### HMAC (Hash-based Message Authentication Code)
- Combines a hash with a **secret key** to produce a MAC (Message Authentication Code).
- Provides both **integrity** (data wasn't changed) and **authentication** (came from someone with the secret key).
- Example: HMAC-SHA256 is used in TLS and JWT (JSON Web Tokens).

### Digital Signatures

#### What Is a Digital Signature?
A digital signature is a cryptographic mechanism that provides:
1. **Authentication** – Confirms who created or sent the message.
2. **Integrity** – Confirms the message was not altered.
3. **Non-repudiation** – The sender cannot deny creating the signature.

#### How Digital Signatures Work
1. The **sender** hashes the message (e.g., with SHA-256).
2. The sender **encrypts the hash with their private key** — this is the digital signature.
3. The sender transmits the message + the signature.
4. The **recipient** receives both.
5. The recipient **decrypts the signature with the sender's public key** — this produces the original hash.
6. The recipient independently hashes the received message.
7. If the two hashes match → the signature is valid: the message came from the sender and was not altered.

#### Digital Signature Algorithms
- **RSA** – Can be used for both encryption and signing. Sign with private key, verify with public key.
- **DSA (Digital Signature Algorithm)** – Government standard; signing only (not encryption).
- **ECDSA (Elliptic Curve DSA)** – Like DSA but with ECC key efficiency. Used in TLS, Bitcoin.
- **EdDSA (Edwards-curve DSA)** – Modern; faster and more secure than ECDSA. Used in SSH (Ed25519 keys).

#### Digital Signatures vs. Encryption
| | Encryption | Digital Signature |
|---|---|---|
| Purpose | Confidentiality | Authentication + Integrity |
| Encrypt with | Recipient's public key | Sender's private key |
| Decrypt/Verify with | Recipient's private key | Sender's public key |

### Code Signing
- Software publishers sign their code with a digital signature.
- When you install software, the OS verifies the signature.
- If invalid: the software has been tampered with or came from an unknown publisher.
- Prevents malware from masquerading as legitimate software.

## Why This Topic Matters
Hashing and digital signatures are foundational cryptographic concepts heavily tested on Security+. Key exam takeaways: MD5 and SHA-1 are deprecated (vulnerable to collisions), SHA-256 is the current standard, digital signatures use the sender's private key to sign and the sender's public key to verify, and HMAC adds authentication to hashing. Expect questions about what happens at each step of the digital signature verification process.
