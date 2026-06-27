# Password Security
**Professor Messer – CompTIA Security+ SY0-701 – Objective 4.6**

## Overview
Passwords remain the most common authentication mechanism despite their weaknesses. This video covers password security best practices, password policies, password storage mechanisms, password managers, and the ongoing evolution toward passwordless authentication.

## Key Topics Covered

### Why Password Security Matters
- Weak or reused passwords are involved in a majority of data breaches.
- Password attacks are automated and fast — billions of guesses per second with modern hardware.
- Even strong passwords are vulnerable to phishing, keylogging, and database breaches.
- Password security is a defense-in-depth effort: strong passwords + secure storage + MFA.

### Password Characteristics

#### Password Length
- **The most important factor in password strength** — length matters more than complexity.
- Each additional character exponentially increases the search space.
- **Recommendations:**
  - Minimum 12 characters for most accounts.
  - 16+ characters for privileged accounts.
  - Passphrases (correct-horse-battery-staple) are long, memorable, and strong.
- NIST SP 800-63B (current standard): Recommends length over complexity; support up to 64+ characters.

#### Password Complexity
- Traditional complexity: Uppercase, lowercase, numbers, special characters.
- **NIST current guidance:** Don't require complex rules that users work around (e.g., Password1!); focus on length.
- **Complexity rules problems:** Users predictably substitute (p@ssw0rd); store them on sticky notes; forget them; use the same password everywhere.

#### Password History
- Prevent users from reusing recent passwords.
- History setting: Remember last N passwords (e.g., last 24 passwords).
- **Limitation:** Users still cycle (Password1! → Password2! → Password3!).

#### Password Age / Expiration
- **Traditional:** Require password changes every 90 days.
- **NIST current guidance:** Don't force periodic expiration unless there's evidence of compromise — forced expiration leads to weaker, predictable passwords.
- Do require immediate change if: Password was part of a known breach, account shows signs of compromise.

#### Password Reuse
- **The biggest real-world password problem.**
- Users reuse passwords across personal and work accounts.
- One website breach → credentials stuffed into corporate login → account compromise.
- **Defense:** Password manager encourages unique passwords; monitor Have I Been Pwned (hibp) for employee credentials in breach databases.

### Password Policies

#### Account Lockout
- Lock the account after a certain number of failed login attempts.
- **Settings:**
  - **Lockout threshold:** Number of failed attempts before lockout (common: 5-10).
  - **Lockout duration:** How long the account stays locked (5-30 minutes, or until admin unlock).
  - **Observation window:** Time period in which failed attempts are counted.
- **Trade-off:** Too aggressive → easy to DoS accounts; too lenient → allows brute force.
- **Clipping levels:** The threshold of failed attempts before action is taken.

#### NIST Password Guidelines (SP 800-63B)
Current NIST recommendations:
- Minimum 8 characters (12+ recommended).
- No mandatory complexity requirements (but allow all characters).
- No mandatory periodic expiration.
- Check new passwords against known-breached password lists.
- Allow password managers / no paste blocking.
- Rate limit failed attempts; implement lockout.
- Use MFA in addition to passwords.

### Password Storage

#### Why Storage Matters
- Databases get breached — if passwords are stored in cleartext, every user's password is immediately exposed.
- Passwords must be stored in a way that makes recovery computationally infeasible.

#### Cleartext Storage
- **Never do this.** Passwords stored exactly as entered.
- One breach = all passwords immediately exposed.

#### Encrypted Storage
- Better than cleartext, but still problematic.
- If the encryption key is compromised, all passwords are decrypted.
- Encryption is reversible — the original password can be recovered.

#### Hashing (One-Way)
- Apply a one-way hash function to the password; store the hash.
- Verification: Hash the entered password; compare to stored hash.
- **Cannot reverse a hash** to get the original password.
- **Problem with simple hashing (MD5, SHA-1):**
  - Rainbow tables: Precomputed hash-to-password mappings for common passwords.
  - Two users with same password have the same hash (reveals reuse).

#### Salting
- Add a random value (salt) to the password before hashing.
- **Effect:**
  - Same password produces different hash for each user (unique salt per user).
  - Defeats rainbow table attacks — precomputed tables can't account for unique salts.
  - Attacker must crack each password individually.
- Salt is stored alongside the hash (not secret) — its purpose is uniqueness, not secrecy.

#### Modern Password Hashing Algorithms
| Algorithm | Notes |
|---|---|
| **bcrypt** | Designed for password storage; configurable cost factor (makes it slow); widely used |
| **Argon2** | Winner of Password Hashing Competition (2015); memory-hard; recommended by NIST |
| **scrypt** | Memory-hard; computationally expensive; good alternative to bcrypt |
| **PBKDF2** | Key derivation function; widely used; FIPS-approved |

- **MD5 and SHA-1:** Fast hash functions — NOT appropriate for password storage (too easy to brute force).
- **SHA-256/SHA-512:** Better than MD5/SHA-1 but still fast — use bcrypt/Argon2 instead.
- The key property: Password hashing algorithms must be **deliberately slow** to resist brute force.

#### Key Stretching
- Applying a hash function thousands or millions of times to make hashing computationally expensive.
- PBKDF2 and bcrypt both use key stretching with configurable iteration counts.
- Cost factor: Can increase over time as hardware gets faster.

### Password Managers
- Generate and store unique, random, strong passwords for every site.
- User only needs to remember one master password.
- **Types:**
  - **Local:** KeePass — database stored on device.
  - **Cloud-based:** 1Password, Bitwarden, LastPass, Dashlane — synced across devices.
  - **Browser-integrated:** Built-in managers in Chrome, Safari, Edge.
- **Enterprise password managers:** Provide organizational vault, audit logging, policy enforcement.
- **Security considerations:** Master password becomes a single point of failure; vault backup is critical.

### Passwordless Authentication
- Replace passwords with stronger authentication methods.
- **Options:** FIDO2 hardware keys, passkeys (device-bound cryptographic credentials), biometrics.
- Eliminates password-specific attacks: Phishing, credential stuffing, brute force, database breaches of password hashes.
- Growing adoption: Microsoft, Google, Apple all support passwordless sign-in.

### Default Credentials
- Many devices, applications, and services ship with well-known default passwords.
- **Examples:** admin/admin, admin/password, root/root.
- Default credentials are publicly documented and attackers scan for them.
- **Always change default credentials immediately on first deployment.**
- IoT devices are particularly prone to remaining on default credentials.

## Why This Topic Matters
Password security is tested throughout Security+. Key exam concepts: password length as the primary strength factor, salting to defeat rainbow tables, bcrypt/Argon2 for proper password storage, why MD5 is inappropriate for passwords (fast, no salt, rainbow table vulnerable), account lockout settings (threshold/duration/observation window), NIST guidance against mandatory expiration, password managers, and the problems with password reuse. Know the difference between encrypted storage (reversible) and hashed storage (one-way) for passwords.
