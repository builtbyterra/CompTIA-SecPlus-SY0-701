# Replay Attacks
**Professor Messer – CompTIA Security+ SY0-701 – Objective 2.4**

## Overview
A replay attack occurs when an attacker captures legitimate authentication credentials or session tokens and retransmits them later to gain unauthorized access — without needing to know the original password. This video explains how replay attacks work and the cryptographic and protocol defenses that prevent them.

## Key Topics Covered

### What Is a Replay Attack?
- An attacker **intercepts a legitimate authentication message or token** and retransmits ("replays") it later to authenticate as the legitimate user.
- The attacker doesn't need to decrypt or understand the captured data — just retransmit it.
- The server sees what looks like a valid authentication attempt (using the captured data) and may grant access.

### How Replay Attacks Work

#### Basic Scenario
1. Legitimate user authenticates to a server (login, network auth, etc.).
2. Authentication credentials or token are transmitted over the network.
3. Attacker captures the authentication data (via interception/sniffing).
4. Later (minutes, hours, or days), the attacker replays the captured data to the server.
5. If the server accepts the replayed data → unauthorized access.

#### Why It's Effective
- The attacker doesn't need the plaintext password.
- Even if the credentials were encrypted, the ciphertext itself is replayed.
- The server doesn't distinguish between the original transmission and the replay.

### Common Replay Attack Contexts

#### Pass-the-Hash (NTLM Replay)
- Windows NTLM authentication transmits a hash of the password (not the password itself).
- Attacker captures the NTLM hash from network traffic or memory.
- Replays the hash to authenticate to other services that accept NTLM.
- The attacker doesn't need to crack the hash — they just use it directly.
- **Tools:** Mimikatz, Impacket.
- **Defense:** Kerberos (requires additional proof); disable NTLM where possible; use SMB signing.

#### Session Token Replay
- Web applications use session cookies to maintain authenticated state.
- If an attacker steals a session cookie (via XSS, interception), they can replay it in their own browser.
- The server sees a valid session token and treats the attacker as the legitimate user.
- **Defense:** HTTPS (prevents interception), HttpOnly cookies (prevents XSS theft), short session timeouts, session binding (tie session to IP or device).

#### Wireless Authentication Replay
- Capturing WPA2 4-way handshakes.
- In some scenarios, replaying the handshake could manipulate the authentication process.
- KRACK (Key Reinstallation Attack) exploited handshake replay to reinstall cryptographic keys.

### Defenses Against Replay Attacks

#### Nonce (Number Used Once)
- A **nonce** is a random, unique value generated for each authentication attempt.
- The server includes the nonce in the challenge; the client must incorporate the nonce into its response.
- Even if the attacker captures the response, it's tied to that specific nonce — it cannot be replayed (the server only accepts a given nonce once).
- Used in: **Digest authentication**, **challenge-response protocols**, **OAuth tokens**.

#### Timestamps
- Include a current timestamp in the authentication data.
- The server rejects authentication data older than a defined window (e.g., 5 minutes).
- Even if captured, the replay will fail once the timestamp expires.
- **Used in:** Kerberos (tickets expire after a defined period, usually 8-10 hours; clock skew tolerance of 5 minutes).
- **Requirement:** Synchronized clocks (NTP) — if clocks are out of sync, valid tickets may be rejected.

#### Sequence Numbers
- Each packet or message includes an incrementing sequence number.
- The receiver tracks expected sequence numbers.
- Replayed packets have an old sequence number → rejected.
- Used in: **TLS**, **IPsec**, **TCP**.

#### Session Tokens with Short Expiry
- Session cookies and tokens that expire quickly limit the window of opportunity for replay.
- Revoking sessions after logout prevents replay of stolen tokens.

#### Kerberos Anti-Replay
- Kerberos tickets contain:
  - **Expiration timestamp** – Tickets expire after ~8-10 hours.
  - **Authenticator** – A one-time structure containing a timestamp; the KDC/server tracks recently seen authenticators.
  - **Clock skew tolerance** – 5 minutes maximum clock difference.
- Replaying a Kerberos ticket after the expiry or within the same session fails due to authenticator tracking.

#### IPsec Anti-Replay
- IPsec headers include a sequence number.
- The receiving end maintains a sliding window of accepted sequence numbers.
- Replayed packets with previously seen sequence numbers are dropped.

#### Challenge-Response Authentication
- Server sends a unique challenge to the client.
- Client must compute a response using the challenge + secret (e.g., HMAC with a password).
- Without knowing the secret, the attacker can't generate a valid response for a new challenge.
- Replaying an old response fails because the challenge has changed.

### HTTPS and Replay
- TLS session keys are derived using a nonce (random value), ensuring each session has unique keys.
- Even if TLS traffic is captured, replaying old ciphertext to the server fails because the session key is different for new sessions.
- TLS 1.3 also uses a session ticket mechanism with built-in replay protection.

### OTP (One-Time Passwords) Anti-Replay
- **TOTP (Time-Based OTP):** Generates a code that changes every 30 seconds. Even if captured, it's only valid briefly.
- **HOTP (HMAC-Based OTP):** Uses a counter; each OTP is used once.
- Neither can be replayed because they're time-limited or single-use.

## Why This Topic Matters
Replay attacks are tested on Security+ in the context of authentication protocols and network security. Key exam concepts: what a replay attack is (capturing and retransmitting legitimate credentials), pass-the-hash as a specific Windows replay attack, and the defenses (nonces, timestamps, sequence numbers, Kerberos ticket expiry). The exam may describe a scenario where captured credentials are reused and ask what type of attack it is or which defense would prevent it.
