# Multifactor Authentication
**Professor Messer – CompTIA Security+ SY0-701 – Objective 4.6**

## Overview
Multifactor authentication (MFA) is one of the most impactful security controls available — it dramatically reduces the risk of account compromise even when passwords are stolen. This video covers authentication factors, MFA implementations, authenticator types, and the relative strength of different MFA methods.

## Key Topics Covered

### Authentication Factors

Authentication methods fall into three primary categories (factors):

#### Something You Know (Knowledge Factor)
- Information only the user should know.
- **Examples:** Password, PIN, passphrase, security question answer.
- **Weaknesses:**
  - Can be guessed or brute-forced.
  - Can be phished (user tricked into entering on fake site).
  - Can be stolen from databases (credential stuffing).
  - Can be observed (shoulder surfing).
  - Users reuse passwords across sites.
- The weakest factor used alone.

#### Something You Have (Possession Factor)
- A physical object the user possesses.
- **Examples:** Smartphone (authenticator app), hardware token (RSA SecurID), smart card (CAC/PIV), FIDO2 hardware key (YubiKey).
- **Strengths:** Attacker must physically steal the device or intercept the OTP.
- **Weaknesses:** Device can be lost, stolen; some OTP methods are phishable (SMS, TOTP).

#### Something You Are (Inherence Factor / Biometrics)
- A biological characteristic of the user.
- **Examples:** Fingerprint, facial recognition, iris scan, voice recognition, retinal scan.
- **Strengths:** Difficult to steal or replicate; user always "has" it.
- **Weaknesses:**
  - Cannot be changed if compromised (unlike a password).
  - False positives/negatives (FAR — False Acceptance Rate; FRR — False Rejection Rate).
  - Privacy concerns.
  - Liveness detection attacks (photos, deepfakes).

#### Additional Factors
- **Somewhere You Are (Location Factor):** Geographic location — access restricted to certain locations, IP ranges, or countries. Not considered a primary authentication factor; used as a contextual condition.
- **Something You Do (Behavioral Factor):** Keystroke dynamics, typing rhythm, gait analysis — continuous authentication.

### What Makes MFA "Multi"
- True MFA requires at least **two different factor types**.
- Two passwords = single factor (both are "something you know") — NOT MFA.
- Password + TOTP code = MFA (something you know + something you have).
- Password + fingerprint = MFA (something you know + something you are).

### MFA Implementations

#### TOTP (Time-Based One-Time Password)
- Generates a 6-8 digit code that changes every 30 seconds.
- Shared secret between user's authenticator app and the server.
- **RFC 6238 standard.**
- **Apps:** Google Authenticator, Microsoft Authenticator, Authy.
- **Strengths:** No server infrastructure for OTP delivery; works offline; more secure than SMS.
- **Weaknesses:** Phishable — attacker can relay the OTP in real time during a man-in-the-middle attack.

#### HOTP (HMAC-Based One-Time Password)
- Counter-based OTP — code changes each time a button is pressed, not on a time schedule.
- **RFC 4226 standard.**
- Used in hardware tokens (RSA SecurID, older Yubico models).
- **Weakness:** Counter can drift; tokens can be used out of order.

#### SMS / Email OTP
- One-time code sent via text message or email.
- Easy to use; no app required.
- **Weaknesses:**
  - SIM swapping: Attacker convinces carrier to transfer phone number to their SIM.
  - SS7 network vulnerabilities: Legacy telecom protocol weaknesses allow SMS interception.
  - Still much better than no MFA — prevents most automated credential stuffing attacks.
  - Phishable (relay attack).

#### Push Notification Authentication
- Server sends a push notification to the user's registered mobile device.
- User approves or denies the login request.
- **Examples:** Microsoft Authenticator, Duo Security, Okta Verify.
- **MFA fatigue / push bombing attack:** Attacker floods user with push notifications hoping they approve one out of annoyance or confusion.
- **Defense against push bombing:** Number matching (user must enter a code shown on the login screen into the push notification), geographic context displayed in push.

#### Hardware Security Keys (FIDO2 / WebAuthn)
- Physical USB/NFC/Bluetooth device that performs cryptographic authentication.
- **Standard:** FIDO2 (combining WebAuthn + CTAP2).
- **Examples:** YubiKey, Google Titan Key.
- **How it works:** Device contains a private key; server stores the public key; authentication is a challenge-response using public key cryptography.
- **Phishing-resistant:** The key is bound to the specific website URL — won't authenticate to a phishing site.
- **Strongest MFA method available** — resists phishing, MFA fatigue, SIM swapping.
- Requires a compatible device with USB-A/USB-C/NFC.

#### Smart Cards (CAC / PIV)
- **CAC (Common Access Card):** US military/DoD identification smart card.
- **PIV (Personal Identity Verification):** Federal civilian smart card standard.
- Contains: Chip with PKI certificate; physical identification.
- Authentication: Insert card + enter PIN (something you have + something you know).
- Used in government environments requiring high assurance authentication.

#### Biometric Authentication
- Fingerprint readers, facial recognition, iris scanners.
- Often used as device unlock (Windows Hello, Touch ID) rather than online authentication.
- **FAR (False Acceptance Rate):** Probability of accepting an unauthorized user.
- **FRR (False Rejection Rate):** Probability of rejecting an authorized user.
- **CER (Crossover Error Rate):** The point where FAR = FRR; lower CER = better biometric system.

### FIDO2 and Passwordless Authentication
- **Passwordless:** Eliminate the password entirely; authenticate with hardware key + PIN or biometric.
- **Passkeys:** A FIDO2-based credential stored on the device; syncs across trusted devices.
- Passkeys replace passwords — no shared secret that can be phished or stolen from databases.
- Supported by: Apple, Google, Microsoft; major websites (GitHub, Google, Apple, Dropbox).

### MFA Resistance to Attacks

| Attack | SMS OTP | TOTP App | Push | FIDO2 Key |
|---|---|---|---|---|
| Password theft alone | Protected | Protected | Protected | Protected |
| Phishing (relay) | Vulnerable | Vulnerable | Vulnerable | **Resistant** |
| SIM swapping | Vulnerable | Protected | Protected | Protected |
| Push bombing | N/A | N/A | Vulnerable | **Resistant** |
| Database breach | Protected | Protected | Protected | Protected |

### Implementing MFA
- **Prioritize high-risk accounts:** Privileged admins, remote access, email, finance.
- **Require for all remote access:** VPN, RDP, cloud console.
- **Conditional access:** Require MFA only in certain conditions (new device, new location, high-risk sign-in).
- **Backup methods:** Users need alternative MFA methods if they lose their primary device (recovery codes, backup phone number).

## Why This Topic Matters
MFA is one of the most heavily tested topics on Security+. Key exam concepts: the three factors (something you know/have/are), TOTP (30-second rotating code), HOTP (counter-based), SMS weaknesses (SIM swapping), push notification fatigue attacks, FIDO2/hardware keys as phishing-resistant, CAC/PIV for government smart card authentication, FAR/FRR/CER for biometrics. Scenario questions frequently ask: "Which MFA method would prevent phishing?" → FIDO2/hardware key.
