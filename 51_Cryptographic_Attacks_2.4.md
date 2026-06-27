# Cryptographic Attacks
**Professor Messer – CompTIA Security+ SY0-701 – Objective 2.4**

## Overview
Cryptographic attacks target weaknesses in encryption algorithms, implementations, or key management to break confidentiality, forge signatures, or defeat authentication. This video covers the major cryptographic attack techniques and what makes modern cryptographic systems resistant to them.

## Key Topics Covered

### Brute Force Attack
- Try every possible key until the correct one is found.
- **Effectiveness depends on key length:**
  - Short keys (40-56 bit like DES): Feasible with modern hardware.
  - AES-128, AES-256: Brute-forcing is computationally infeasible in any practical timeframe.
- **Against passwords:** Brute-force all possible password combinations.
- **Defense:** Use sufficiently long keys and strong passwords; key stretching (bcrypt, PBKDF2, scrypt, Argon2) makes brute force slower.

### Dictionary Attack
- Instead of trying all possible combinations, use a list of likely passwords (dictionary).
- Very effective against weak, common, or predictable passwords.
- **Tools:** Hashcat, John the Ripper.
- **Defense:** Strong, random passwords; MFA; account lockout policies.

### Rainbow Table Attack
- Pre-computed table mapping plaintext passwords to their hashes.
- Instead of computing hashes on-the-fly, look them up in the table.
- Extremely fast — trading storage space for computation time.
- **Effective against:** Unsalted password hashes.
- **Defense:** **Password salting** — add a unique random salt to each password before hashing. Even if two users have the same password, their hashes differ. Renders rainbow tables useless because a new table would have to be built for each unique salt.

### Downgrade Attack
- Tricks two parties into negotiating a weaker, older, less secure protocol or cipher suite.
- **Examples:**
  - **POODLE (Padding Oracle On Downgraded Legacy Encryption, 2014):** Forced SSLv3 usage (deprecated); then exploited SSLv3 padding oracle.
  - **BEAST (2011):** Exploited CBC mode in TLS 1.0.
  - **FREAK (2015):** Forced use of export-grade RSA keys (512-bit).
  - **Logjam (2015):** Forced use of export-grade Diffie-Hellman (512-bit).
- **Defense:** Disable support for old protocol versions and weak cipher suites; use TLS 1.2 minimum, TLS 1.3 preferred.

### Birthday Attack
- Exploits the **birthday paradox** — in a room of 23 people, there's a >50% chance two share a birthday.
- In cryptography: finds two inputs that produce the same hash output (**hash collision**).
- **Probability of collision is much higher than intuition suggests** — finding a collision requires far fewer attempts than finding a specific pre-image.
- **MD5 and SHA-1** are considered broken because practical collision attacks exist.
- **Impact:** Forge digital signatures, create malicious certificates with the same hash as a legitimate one.
- **Defense:** Use collision-resistant hash algorithms (SHA-256 or better).

### Collision Attack
- Finding two different inputs that produce the same hash output.
- **MD5 collision attacks** are trivially easy with modern hardware.
- **SHA-1 collision:** Demonstrated in 2017 by Google's SHAttered attack — created two different PDFs with the same SHA-1 hash.
- **Application:** If a digital signature is computed over a hash, a collision allows creating a second document with the same signature as a legitimate document → forgery.

### Pre-Image Attack
- Given a hash H(x), find any input x' such that H(x') = H.
- Harder than finding a collision (finding any two inputs that collide vs. finding an input that matches a specific hash).
- Modern hash functions (SHA-256, SHA-3) are designed to be pre-image resistant.

### Pass-the-Hash (Replay of Hash)
- In NTLM authentication, the hash of a password is used as the credential (not the password itself).
- Attacker steals the hash from memory and uses it directly to authenticate.
- Covered in more detail in Replay Attacks.
- **Defense:** Kerberos, disable NTLM; use Protected Users security group.

### Padding Oracle Attack
- **Padding oracles** reveal whether decrypted data has valid padding (a side-channel).
- Attacker sends modified ciphertext and uses the oracle's responses to decrypt data byte-by-byte.
- **POODLE** exploited a padding oracle in SSL 3.0 CBC mode.
- **Defense:** Authenticate-then-Encrypt (use AEAD cipher modes like GCM that combine encryption and authentication); disable CBC mode where vulnerable.

### Timing Attack
- Measure how long cryptographic operations take.
- Time differences reveal information about secret values being processed.
- Example: A string comparison function returns faster if the first character doesn't match than if it does → attacker can discover a secret byte-by-byte.
- **Defense:** Constant-time implementations (all code paths take the same time regardless of input).

### Side-Channel Attacks
- Exploit physical characteristics of cryptographic implementations.
- **Types:** Power analysis, electromagnetic analysis, timing attacks, acoustic analysis.
- Particularly relevant for hardware tokens, smart cards, and embedded devices.
- Covered in more depth in Hardware Vulnerabilities.

### Quantum Computing Threats to Cryptography
- **Shor's algorithm** (on a sufficiently powerful quantum computer) can factor large integers and compute discrete logarithms efficiently.
- This breaks: **RSA**, **ECC**, **Diffie-Hellman**, and **DSA** (all based on these hard math problems).
- **Grover's algorithm** reduces the effective security of symmetric keys by half (AES-128 → 64-bit effective security).
- **Post-quantum cryptography:** NIST has selected new algorithms designed to resist quantum attacks:
  - **CRYSTALS-Kyber** – Key encapsulation.
  - **CRYSTALS-Dilithium**, **SPHINCS+**, **FALCON** – Digital signatures.
- Symmetric algorithms (AES-256, SHA-384) remain secure against quantum computers with current key sizes.

### Weak Random Number Generation
- Many cryptographic operations depend on truly random values.
- Predictable or biased random number generators weaken the entire cryptographic system.
- **Dual EC DRBG backdoor (2006):** NIST standardized a random number generator suspected to contain an NSA backdoor that allowed predicting generated values.
- **Defense:** Use cryptographically secure pseudorandom number generators (CSPRNG); use hardware entropy sources (TPM, HSM).

## Why This Topic Matters
Cryptographic attacks are heavily tested on Security+. Key exam concepts: birthday attack and collision attacks (why MD5/SHA-1 are deprecated), rainbow tables (defeated by salting), downgrade attacks (POODLE, BEAST), pass-the-hash, padding oracle, and the quantum computing threat to asymmetric cryptography. Know which algorithms are current vs. deprecated and why. SHA-1 is broken (collisions demonstrated); SHA-256 is current; MD5 is broken for integrity but still used in non-security contexts.
