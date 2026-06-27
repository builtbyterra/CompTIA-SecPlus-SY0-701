# Encryption Technologies
**Professor Messer – CompTIA Security+ SY0-701 – Objective 1.4**

## Overview
This video surveys the specific encryption technologies used across different contexts — from securing communications to protecting stored data and device integrity. It covers TPM, HSM, key management systems, and secure enclaves, as well as practical encryption implementations.

## Key Topics Covered

### Trusted Platform Module (TPM)
- A **hardware chip** built into (or attached to) a motherboard.
- Provides hardware-based cryptographic functions:
  - Generates and stores encryption keys securely.
  - Provides hardware-based random number generation.
  - Supports secure boot (verifies boot process integrity).
  - Stores measurements (hashes) of the boot process to detect tampering.
- **Used by:** BitLocker (Windows full disk encryption) stores its encryption keys in the TPM.
- **Versions:** TPM 2.0 is the current standard; required for Windows 11.
- **Key advantage:** Keys stored in the TPM cannot be extracted — even if the drive is removed and put in another machine, the data is inaccessible.

### Hardware Security Module (HSM)
- A dedicated hardware device designed to **manage, generate, and protect cryptographic keys**.
- More powerful and flexible than a TPM; used at the enterprise level.
- Often used by Certificate Authorities and financial institutions.
- Can be a physical appliance, a PCI card, or a cloud-based service (e.g., AWS CloudHSM, Azure Dedicated HSM).
- **FIPS 140-2/140-3** validated HSMs meet government security standards.
- **Key advantage:** Keys never leave the HSM in plaintext; all cryptographic operations happen inside the device.

### Key Management System (KMS)
- Software (or a cloud service) for managing the **full lifecycle of cryptographic keys**:
  - Generation, storage, rotation, distribution, revocation, and destruction.
- **Examples:** AWS KMS, Azure Key Vault, HashiCorp Vault, Google Cloud KMS.
- Centralizes key management to reduce operational complexity and risk.
- Supports key rotation policies — automatically replacing keys after a defined period.

### Secure Enclave
- An isolated, hardware-protected region of a processor that provides a **trusted execution environment (TEE)**.
- Code and data inside the enclave are protected even from the OS or hypervisor.
- **Examples:**
  - **Apple Secure Enclave** – In iPhones/Macs; stores biometric data (Face ID, Touch ID) and encryption keys.
  - **Intel SGX (Software Guard Extensions)** – Allows applications to create enclaves.
  - **AMD SEV (Secure Encrypted Virtualization)** – Protects VM memory from the hypervisor.

### Full Disk Encryption (FDE)
- Encrypts the **entire contents** of a storage device.
- Data is automatically decrypted when accessed by an authorized user; encrypted when at rest.
- **Examples:**
  - **BitLocker** (Windows) – Uses AES; integrates with TPM for pre-boot authentication.
  - **FileVault** (macOS) – Uses XTS-AES-128.
  - **LUKS** (Linux) – Standard Linux disk encryption.
- **Use case:** Protects data if a laptop is stolen — without the decryption key (from TPM + PIN/password), the data is unreadable.

### File and Volume Encryption
- Encrypts specific files, folders, or logical volumes rather than the entire disk.
- **EFS (Encrypting File System)** – Windows NTFS feature; encrypts individual files/folders using the user's certificate.
- **VeraCrypt** – Open-source tool for creating encrypted containers or volumes.

### Database Encryption
- **Transparent Data Encryption (TDE)** – Encrypts the database files at the storage level; transparent to applications.
- **Column-level encryption** – Encrypts specific sensitive fields (e.g., SSN, credit card numbers).
- **Application-level encryption** – Application encrypts data before writing to the database.

### Communication Encryption Technologies
- **TLS (Transport Layer Security)** – Secures data in transit for HTTPS, email, VoIP.
- **IPsec** – Network-layer encryption; used in VPNs.
- **SSH** – Secure shell; encrypts remote administration sessions.
- **S/MIME** – Encrypts and signs email messages.
- **PGP/GPG** – End-to-end email encryption using web of trust.

### Cryptographic Agility
- The ability to switch between cryptographic algorithms without redesigning the entire system.
- Important as algorithms age and become vulnerable (e.g., replacing SHA-1 with SHA-256).
- Systems should be designed so the algorithm is configurable, not hardcoded.

## Why This Topic Matters
The Security+ exam tests knowledge of specific encryption technologies and when each is appropriate. Key distinctions: TPM (hardware chip for device security) vs. HSM (enterprise-grade key management hardware), full disk encryption vs. file encryption, and KMS vs. HSM. Understanding what each technology does and its appropriate use case is essential for scenario-based questions.
