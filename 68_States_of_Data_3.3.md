# States of Data
**Professor Messer – CompTIA Security+ SY0-701 – Objective 3.3**

## Overview
Data exists in three states, each requiring different security controls. Understanding these states is fundamental to designing a comprehensive data protection strategy. This video covers data at rest, data in transit, and data in use — the security challenges and controls for each.

## Key Topics Covered

### The Three States of Data

#### 1. Data at Rest
- **Definition:** Data stored on a persistent medium — hard drives, SSDs, USB drives, CDs/DVDs, cloud storage, databases, backup tapes.
- **Risk:** Physical theft of storage media; unauthorized access to storage systems; backup theft; cloud storage misconfiguration.
- Data at rest is vulnerable if the storage medium is accessed without authorization.

#### Protecting Data at Rest

##### Full Disk Encryption (FDE)
- Encrypts the **entire storage device**.
- When the device is powered off or the drive is removed, data is inaccessible without the encryption key.
- **Windows:** BitLocker (AES encryption; integrates with TPM for pre-boot authentication).
- **macOS:** FileVault (XTS-AES-128; can integrate with iCloud for key recovery).
- **Linux:** LUKS (Linux Unified Key Setup); standard for Linux disk encryption.
- **Use case:** Laptops, workstations, removable media.
- **Key consideration:** If the system is powered on and unlocked, FDE doesn't protect against attacks on the running system.

##### File/Folder Encryption
- Encrypts specific files or directories rather than the full disk.
- More granular than FDE.
- **EFS (Encrypting File System):** Windows NTFS feature; encrypts files tied to user's certificate. Transparent to the user when logged in.
- **VeraCrypt:** Open-source; creates encrypted containers/volumes.

##### Database Encryption
- **TDE (Transparent Data Encryption):** Encrypts the database files at the storage level. Transparent to the application — it doesn't need to be modified.
  - SQL Server TDE, Oracle TDE, MySQL Encryption at Rest.
- **Column-level encryption:** Encrypt specific columns containing sensitive data (SSNs, credit card numbers). More targeted but requires application changes.
- **Application-level encryption:** Application encrypts data before writing to the database; most granular control.

##### Storage Media Encryption
- Encrypt backup tapes before storing/shipping offsite.
- Encrypt data in cloud object storage (S3, Azure Blob — using server-side encryption).

##### Secure Destruction of Storage Media
- When decommissioning storage:
  - **Overwriting (disk wiping):** Multiple passes of random data (NIST 800-88 media sanitization guidelines).
  - **Degaussing:** Strong magnetic field demagnetizes hard drive platters. Not effective on SSDs.
  - **Physical destruction:** Shredding, crushing, drilling — most secure; ensures data is irrecoverable.
  - **Cryptographic erasure:** Destroy the encryption key — all encrypted data becomes unrecoverable.

---

#### 2. Data in Transit (Data in Motion)
- **Definition:** Data actively moving across a network — between client and server, between data centers, between systems.
- **Risk:** Interception (eavesdropping); on-path (MITM) attacks; data modification in transit; replay attacks.
- Unencrypted protocols (HTTP, FTP, Telnet, SMTP) transmit data in plaintext.

#### Protecting Data in Transit

##### TLS (Transport Layer Security)
- The primary protocol for encrypting data in transit.
- Used in: HTTPS, FTPS, SMTPS, IMAPS, secure API communications.
- Provides: Confidentiality (encryption), integrity (HMAC), authentication (server certificate).
- **TLS 1.3** is the current standard; provides perfect forward secrecy and stronger cipher suites.

##### VPN (Virtual Private Network)
- Encrypts all traffic between endpoints (or networks) regardless of the application protocol.
- Protects traffic that doesn't support native encryption.
- **IPsec:** Common for site-to-site VPN; encrypts at network layer.
- **SSL/TLS VPN:** User-friendly; works through firewalls.

##### Secure Protocols (Replacing Insecure Ones)
| Insecure Protocol | Secure Alternative |
|---|---|
| HTTP | HTTPS (HTTP + TLS) |
| FTP | SFTP or FTPS |
| Telnet | SSH |
| SMTP (cleartext) | SMTPS or SMTP with STARTTLS |
| IMAP (cleartext) | IMAPS |
| SNMPv1/v2 | SNMPv3 |

##### End-to-End Encryption (E2EE)
- Data is encrypted on the sender's device and only decrypted on the recipient's device.
- Not even the service provider can read the content.
- **Examples:** Signal, WhatsApp, iMessage (with Apple devices only), S/MIME, PGP.

---

#### 3. Data in Use (Data in Processing)
- **Definition:** Data actively being processed by a CPU — loaded into RAM, being computed on, displayed on screen.
- **Risk:** Memory scraping (reading RAM contents), cold boot attacks, DMA attacks, insider threats, screenshot capture.
- Most difficult state to protect — encryption would need to be decrypted for the CPU to process it.

#### Protecting Data in Use

##### Trusted Execution Environments (TEE)
- Isolated, hardware-protected region of the processor.
- Code and data inside the TEE are protected even from the OS and hypervisor.
- **Examples:**
  - **Intel SGX (Software Guard Extensions):** Create "enclaves" where sensitive processing occurs.
  - **ARM TrustZone:** Hardware security boundary; used in mobile devices.
  - **Apple Secure Enclave:** Protects Face ID, Touch ID, and encryption keys in Apple devices.

##### Homomorphic Encryption (Emerging Technology)
- Allows computation directly on **encrypted data** without decrypting it first.
- The result, when decrypted, is the same as if the computation had been performed on plaintext.
- **Potential use case:** Process sensitive data in untrusted cloud environments without ever exposing plaintext.
- Currently very computationally expensive; limited practical deployment.

##### Secure Multi-Party Computation (SMPC)
- Multiple parties jointly compute a function over their private inputs without revealing those inputs to each other.
- Used in privacy-preserving data analysis.

##### Data Minimization
- Only load the minimum necessary data into memory for a given operation.
- Reduces the exposure window.

##### Memory Protection
- OS-level controls prevent processes from reading each other's memory.
- ASLR (Address Space Layout Randomization) makes memory attacks harder.
- DEP/NX prevents data in memory from being executed as code.

##### Secure Display Practices
- Lock screens when stepping away.
- Privacy filters on monitors in public areas.
- Prevent screen capture in sensitive applications.

### Data Sovereignty
- Applies to all three states.
- Data may be subject to the laws of the country where it is stored or processed.
- Organizations must know where their data is at all times (especially in cloud environments).
- GDPR, China's PIPL, Russia's data localization laws — all specify where data about their residents can be stored/processed.

## Why This Topic Matters
The three data states are a foundational framework tested throughout Security+. Key exam concepts: FDE and what it protects against (offline theft of media); TLS for data in transit; TEEs and homomorphic encryption for data in use; and the relationship between data states and specific encryption tools (BitLocker = at rest; TLS = in transit; SGX = in use). Questions often present a scenario and ask which protection applies to which state.
