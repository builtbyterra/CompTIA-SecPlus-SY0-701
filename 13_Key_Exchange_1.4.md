# Key Exchange
**Professor Messer – CompTIA Security+ SY0-701 – Objective 1.4**

## Overview
Key exchange is the process by which two parties securely establish a shared cryptographic key over an insecure channel — without ever transmitting the key itself. This video explains the fundamental challenge of key exchange and the cryptographic solutions, particularly Diffie-Hellman and its variants.

## Key Topics Covered

### The Key Exchange Problem
- Symmetric encryption requires both parties to share the same secret key.
- But how do you securely share a key if you don't already have a secure channel?
- This "chicken and egg" problem is what key exchange protocols solve.

### Out-of-Band Key Exchange
- Sharing keys through a separate, secure channel (e.g., in person, via encrypted email, over the phone).
- Impractical for internet-scale systems — you can't meet every website owner in person.
- Still used for initial key distribution in some high-security environments.

### Diffie-Hellman (DH) Key Exchange
- Developed by Whitfield Diffie and Martin Hellman in 1976.
- Allows two parties to independently derive the same shared secret over a public channel — without ever transmitting the secret itself.
- Based on the mathematical difficulty of the **discrete logarithm problem**.

#### How It Works (Conceptually)
1. Both parties agree on public parameters (a large prime number `p` and a generator `g`).
2. Each party generates a private key and computes a public value from it.
3. They exchange their public values.
4. Each independently computes the same shared secret using their own private key and the other's public value.
5. An eavesdropper who sees the exchange cannot compute the shared secret without solving the discrete logarithm — computationally infeasible for large values.

#### Diffie-Hellman Variants
- **DHE (Diffie-Hellman Ephemeral)** – New DH key pair generated for every session. Provides **Perfect Forward Secrecy (PFS)**.
- **ECDHE (Elliptic Curve Diffie-Hellman Ephemeral)** – Uses elliptic curve mathematics for smaller key sizes with equivalent security. Used in TLS 1.3.

### Perfect Forward Secrecy (PFS)
- If the server's long-term private key is ever compromised, past session recordings cannot be decrypted.
- **Why:** With PFS (using ephemeral keys), each session uses a unique, temporary key. The session key is never stored.
- **Without PFS:** An attacker who records encrypted traffic and later obtains the server's private key could decrypt all past sessions.
- PFS is provided by **DHE** and **ECDHE** key exchanges.
- **TLS 1.3** mandates ephemeral key exchange — PFS is required.

### RSA Key Exchange (Legacy)
- In older TLS versions (TLS 1.0–1.2), the client could encrypt the session key with the server's RSA public key and send it.
- **No PFS** — if the server's private key is compromised, all past sessions encrypted this way can be decrypted.
- RSA key exchange is deprecated in TLS 1.3.

### Key Encapsulation Mechanisms (KEM)
- A modern approach used in post-quantum cryptography.
- One party generates a key and uses the other's public key to "encapsulate" (encrypt) it.
- The recipient decapsulates (decrypts) to obtain the shared key.
- Used in algorithms like **CRYSTALS-Kyber** (NIST post-quantum standard).

### Post-Quantum Key Exchange
- Current key exchange algorithms (DH, RSA) are vulnerable to quantum computers running **Shor's algorithm**.
- NIST is standardizing post-quantum cryptography algorithms:
  - **CRYSTALS-Kyber** – Selected for key encapsulation.
- Organizations are preparing for "harvest now, decrypt later" attacks where adversaries collect encrypted traffic today to decrypt when quantum computers are available.

## Why This Topic Matters
Key exchange is fundamental to understanding how encrypted communications work (HTTPS, VPNs, SSH). The Security+ exam tests knowledge of Diffie-Hellman, Perfect Forward Secrecy, and the difference between ephemeral and static key exchange. Understanding PFS is especially important for questions about TLS configuration and the risk of private key compromise.
