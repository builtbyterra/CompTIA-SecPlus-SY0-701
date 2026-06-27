# Encrypting Data
**Professor Messer – CompTIA Security+ SY0-701 – Objective 1.4**

## Overview
Encryption is the process of converting readable data (plaintext) into an unreadable format (ciphertext) to protect it from unauthorized access. This video covers the major encryption types, algorithms, and practical use cases for protecting data in transit and at rest.

## Key Topics Covered

### Encryption Fundamentals

#### Plaintext vs. Ciphertext
- **Plaintext** – Original, readable data.
- **Ciphertext** – Encrypted, unreadable data.
- **Encryption** – The process of converting plaintext to ciphertext using an algorithm and a key.
- **Decryption** – Reversing the process using the appropriate key.

#### Keys and Key Length
- The **key** is a piece of data used by the encryption algorithm.
- **Longer keys = stronger encryption** (harder to brute-force).
- Key length is measured in bits (e.g., 128-bit AES, 256-bit AES, 2048-bit RSA).

### Symmetric Encryption
- **One key** is used for both encryption and decryption.
- **Fast** — suitable for encrypting large amounts of data.
- **Key distribution problem** — both parties must securely share the same secret key.

#### Common Symmetric Algorithms
- **AES (Advanced Encryption Standard)** – Current gold standard. Block cipher supporting 128, 192, or 256-bit keys. Used in TLS, disk encryption, VPNs.
- **DES (Data Encryption Standard)** – Legacy. 56-bit key — too short, easily brute-forced. Deprecated.
- **3DES (Triple DES)** – Applies DES three times. Stronger than DES but slower than AES. Being phased out.
- **RC4** – Stream cipher. Fast but has known weaknesses. Deprecated in TLS.
- **Blowfish / Twofish** – Block ciphers. Blowfish has weaknesses; Twofish is more secure.
- **ChaCha20** – Modern stream cipher, used as an AES alternative in environments without hardware AES acceleration.

### Asymmetric Encryption
- **Two keys** — a public key (shared openly) and a private key (kept secret).
- What one key encrypts, only the other can decrypt.
- **Slow** — not suited for encrypting large data; used for key exchange and digital signatures.

#### Common Asymmetric Algorithms
- **RSA (Rivest–Shamir–Adleman)** – Most widely used. Common key sizes: 2048-bit, 4096-bit. Used in TLS, email, certificates.
- **ECC (Elliptic Curve Cryptography)** – Provides equivalent security to RSA with much smaller key sizes (e.g., 256-bit ECC ≈ 3072-bit RSA). More efficient — used in mobile, TLS 1.3.
- **DSA (Digital Signature Algorithm)** – Used for digital signatures, not encryption.
- **Diffie-Hellman** – Key exchange protocol, not encryption itself (covered separately).

### Hybrid Encryption
- Real-world systems (TLS/HTTPS) use **both** symmetric and asymmetric encryption:
  1. **Asymmetric** is used to securely exchange a symmetric session key.
  2. **Symmetric** is used to encrypt the actual data (faster).
- Combines the security of asymmetric with the speed of symmetric.

### Encryption Use Cases

#### Data in Transit
- Protects data as it moves across networks.
- **TLS (Transport Layer Security)** – Used in HTTPS, FTPS, SMTPS, secure email.
- **VPN** – Encrypts all traffic between endpoints.
- **IPsec** – Network-layer encryption; used in VPNs.
- **SSH** – Encrypts remote command-line sessions.

#### Data at Rest
- Protects stored data (disks, files, databases).
- **Full Disk Encryption (FDE)** – Encrypts the entire disk. Example: BitLocker (Windows), FileVault (macOS).
- **File/Folder Encryption** – Encrypts specific files or directories. Example: EFS (Encrypting File System in Windows).
- **Database encryption** – Transparent Data Encryption (TDE) in SQL Server; field-level encryption.

#### Data in Use
- Emerging area — protecting data while it is actively being processed.
- **Homomorphic encryption** – Allows computation on encrypted data without decrypting first. Computationally intensive; still largely theoretical for most use cases.
- **Trusted Execution Environments (TEE)** – Isolated secure areas of a processor.

### Encryption Modes (for Block Ciphers)
- **ECB (Electronic Code Book)** – Each block encrypted independently. Insecure — identical plaintext blocks produce identical ciphertext blocks (reveals patterns).
- **CBC (Cipher Block Chaining)** – Each block is XOR'd with the previous ciphertext block before encryption. More secure; requires an IV (Initialization Vector).
- **CTR (Counter)** – Converts a block cipher into a stream cipher. Allows parallel processing.
- **GCM (Galois/Counter Mode)** – Provides both encryption and authentication (AEAD). Used in TLS 1.3.

## Why This Topic Matters
Encryption is one of the most tested areas on the Security+ exam. You need to know the difference between symmetric and asymmetric, which algorithms are current vs. deprecated, and the specific use cases for data in transit vs. at rest. AES, RSA, and ECC are the most important algorithms to memorize for the exam.
