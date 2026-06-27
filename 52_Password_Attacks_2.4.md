# Password Attacks
**Professor Messer – CompTIA Security+ SY0-701 – Objective 2.4**

## Overview
Passwords remain the most common authentication mechanism and are frequently the target of attackers. This video covers the major password attack techniques — from offline cracking to online spraying — and the organizational and technical defenses that protect against them.

## Key Topics Covered

### Why Passwords Are Targeted
- Passwords are the primary barrier to account access in most systems.
- Humans are bad at creating and remembering strong, unique passwords.
- Password reuse across sites means one breach compromises many accounts.
- Many systems store passwords insecurely (plain text, weak hashing).

### Password Attack Types

#### Brute Force Attack
- Systematically trying every possible password combination.
- **Online brute force:** Attempting login at a live authentication interface.
  - Slow (network latency, account lockout policies limit this).
  - **Defense:** Account lockout, CAPTCHA, rate limiting, MFA.
- **Offline brute force:** Attacker has obtained a hash database; cracks hashes locally.
  - Extremely fast (GPU-accelerated tools).
  - **Defense:** Strong hashing algorithms (bcrypt, Argon2), password salting.

#### Dictionary Attack
- Uses a wordlist of common passwords, dictionary words, and known leaked passwords.
- Much faster than pure brute force — targets likely passwords rather than all possibilities.
- **Tools:** Hashcat, John the Ripper with wordlists (RockYou, SecLists).
- **Defense:** Require passwords that aren't in common wordlists; use password managers.

#### Password Spraying
- Instead of trying many passwords against one account (which triggers lockout), tries **one common password against many accounts**.
- Avoids account lockout by staying under the threshold per account.
- Very effective against organizations with large numbers of users and common passwords.
- **Common passwords tried:** `Password1!`, `Summer2024!`, `Welcome1`, `CompanyName1!`
- **Defense:** Ban common passwords; MFA; monitor for distributed failed login attempts; UEBA.

#### Credential Stuffing
- Uses large lists of **previously breached username/password combinations** (from past data breaches).
- Automated tools try these combinations across many websites.
- Effective because of password reuse — if you use the same password on multiple sites and one is breached, all accounts are at risk.
- **Massive scale:** Billions of credential pairs are available from breach databases.
- **Tools:** Automated stuffing tools (Sentry MBA, SNIPR, OpenBullet).
- **Defense:** Unique passwords for each account (password manager); MFA; breach monitoring (Have I Been Pwned API); bot detection.

#### Rainbow Table Attack
- Precomputed table mapping passwords to their hashes.
- Attack: Look up a stolen hash in the table to find the original password.
- **Extremely fast** — lookup vs. computation.
- **Only effective against unsalted hashes.**
- **Defense:** Password salting — a unique random value prepended to each password before hashing, making rainbow tables inapplicable.

#### Pass-the-Hash
- Steal the hash itself and use it directly for authentication (NTLM).
- Doesn't require cracking the hash.
- Covered in Replay Attacks video.

#### Hybrid Attack
- Combines dictionary words with common modifications.
- Example: `password` → `Password1`, `password!`, `p@ssword`, `passw0rd123`.
- More effective than pure dictionary or pure brute force.

#### Mask Attack
- Brute force with constraints that reflect real password patterns.
- Example: "8 characters, starts with uppercase, ends with two digits."
- Much faster than pure brute force because the search space is reduced.

### How Passwords Are Stored and Why It Matters

#### Plaintext Storage (Never Acceptable)
- If the database is breached, all passwords are immediately exposed.
- Organizations that store plaintext passwords violate basic security hygiene.

#### Encrypted Storage (Not Ideal for Passwords)
- Encryption is reversible; if the key is compromised, all passwords are decrypted.
- Not recommended for passwords — use hashing instead.

#### Unsalted Hashing (Weak)
- Hashing is one-way but vulnerable to rainbow tables and pre-computation.
- Two users with the same password have the same hash — revealing one reveals both.

#### Salted Hashing (Better)
- Salt: a unique, random value stored alongside the hash.
- Password stored as: `hash(password + salt)`.
- Different salt per user → same password → different hashes.
- Defeats rainbow tables (each unique salt would require a separate rainbow table).

#### Key-Stretching Algorithms (Best Practice)
- Intentionally slow hashing algorithms designed for passwords.
- Make brute-force attacks impractically slow even with powerful hardware.
- **bcrypt:** One of the most widely used; configurable work factor.
- **PBKDF2 (Password-Based Key Derivation Function 2):** NIST recommended; iterates hash many times.
- **scrypt:** Memory-hard; makes hardware-accelerated cracking more expensive.
- **Argon2:** Winner of the 2015 Password Hashing Competition; recommended standard.

### Online Attack Defenses

#### Account Lockout
- Lock the account after N failed login attempts.
- Forces attackers to wait before retrying.
- **Risk:** Can be abused for denial-of-service (lock out legitimate users).
- **Balance:** Short lockout duration or increasing delay rather than permanent lockout.

#### Multi-Factor Authentication (MFA)
- Even if the password is compromised, attacker still needs the second factor.
- Most effective defense against password attacks.

#### CAPTCHA
- Distinguishes human users from automated attack tools.
- Slows down and defeats many automated attack tools.
- **Limitation:** Sophisticated tools and CAPTCHA solving services can bypass them.

#### Rate Limiting
- Limit the number of login attempts per IP/user/time period.
- Slow down brute force and credential stuffing.

#### Breach Monitoring
- Check new passwords against known breached password databases.
- NIST recommends checking passwords against breach databases when set.
- **Have I Been Pwned (HIBP) API** — free service to check if an email or password was in a known breach.

#### Password Policies
- Minimum length (NIST recommends ≥8 characters; longer is better).
- Complexity requirements (controversial — NIST no longer recommends mandatory complexity rules, as they lead to predictable patterns).
- No common/dictionary passwords.
- No password reuse.
- **NIST SP 800-63B** – Current best practice guidance on passwords.

#### Password Managers
- Generate and store unique, random, long passwords for every account.
- User only needs one strong master password.
- Eliminates password reuse.

## Why This Topic Matters
Password attacks are one of the most common real-world attack vectors and are heavily tested on Security+. Know all attack types (brute force, dictionary, spraying, stuffing, rainbow table), the critical difference between them (spraying = one password/many accounts; stuffing = breached credentials; rainbow table = precomputed lookup), and the defenses (salting defeats rainbow tables, account lockout addresses online brute force, MFA defeats stolen passwords, bcrypt/Argon2 for password storage).
