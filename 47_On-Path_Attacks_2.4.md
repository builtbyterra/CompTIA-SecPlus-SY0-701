# On-Path Attacks
**Professor Messer – CompTIA Security+ SY0-701 – Objective 2.4**

## Overview
On-path attacks (formerly called "man-in-the-middle" attacks) occur when an attacker secretly intercepts communications between two parties, potentially reading, modifying, or injecting data. This video covers the mechanisms behind on-path attacks and the techniques used to establish and maintain an intercepted position.

## Key Topics Covered

### What Is an On-Path Attack?
- Attacker positions themselves **between two communicating parties**.
- Both parties believe they are communicating directly with each other.
- The attacker can:
  - **Intercept:** Read all communication (eavesdropping, credential theft).
  - **Modify:** Alter data in transit (integrity attack).
  - **Inject:** Insert malicious content into the communication.
  - **Replay:** Record and later retransmit captured data.
- Formerly called "Man-in-the-Middle (MitM)" — the SY0-701 exam uses the term "on-path."

### Establishing the On-Path Position

#### ARP Spoofing / ARP Poisoning
- **ARP (Address Resolution Protocol)** maps IP addresses to MAC addresses on a local network.
- ARP has no authentication — any device can claim any IP/MAC mapping.
- **Attack:**
  1. Attacker sends gratuitous ARP replies to the network: "I am 192.168.1.1 (the gateway), my MAC is [attacker's MAC]."
  2. All devices update their ARP cache with the false mapping.
  3. Traffic destined for the gateway now goes to the attacker first.
  4. Attacker forwards traffic to the real gateway (so neither party notices).
  5. Attacker is now in-path; can read and modify all traffic.
- **Tools:** Ettercap, arpspoof, Cain & Abel.
- **Defense:** Dynamic ARP Inspection (DAI) on managed switches; static ARP entries; HTTPS/TLS (encrypts intercepted traffic).

#### DNS Spoofing / DNS Poisoning
- Redirect traffic by providing false DNS responses.
- When the victim tries to reach `bank.com`, they're redirected to the attacker's IP.
- Covered in detail in the DNS attacks video.

#### SSL Stripping
- **SSL/TLS stripping** — A technique to downgrade an HTTPS connection to HTTP.
- **How:**
  1. Victim's browser connects to attacker in HTTP.
  2. Attacker connects to the real server in HTTPS.
  3. The connection between victim and attacker is unencrypted HTTP.
  4. Attacker reads everything; victim may not notice (browser doesn't show HTTPS).
- **Defense:** HSTS (HTTP Strict Transport Security) — server tells browser to always use HTTPS; browser won't accept HTTP for this domain. HSTS preloading bakes this into the browser.

#### Rogue DHCP Server
- **DHCP** assigns IP configuration including DNS server and default gateway.
- Attacker runs a rogue DHCP server on the network.
- Victims receive DHCP leases pointing to attacker's DNS and gateway.
- All traffic flows through the attacker.
- **Defense:** DHCP snooping on managed switches — only allows DHCP responses from trusted ports.

#### Evil Twin (Wireless On-Path)
- Rogue wireless access point that victims connect to (covered in Wireless Attacks video).
- All wireless traffic flows through the attacker's AP.

#### BGP Hijacking
- **BGP (Border Gateway Protocol)** – The routing protocol that directs internet traffic between autonomous systems.
- Attacker announces more specific routes than the legitimate route owner.
- Internet traffic for a prefix is redirected through the attacker's network.
- Advanced attack — requires control of a BGP-speaking router (typically ISP-level access).
- **Defense:** RPKI (Resource Public Key Infrastructure) – cryptographically validates BGP route announcements.

### What Attackers Do Once In-Path

#### Passive Interception (Eavesdropping)
- Read all unencrypted traffic (HTTP, FTP, Telnet, clear-text email).
- Capture credentials, session tokens, sensitive data.

#### SSL Inspection / HTTPS Interception
- If the attacker controls a root CA (or installed a rogue CA on the victim), they can decrypt HTTPS traffic.
- Corporate SSL inspection proxies work the same way (legitimately) — they install a trusted corporate CA on endpoints.

#### Session Hijacking
- Steal a session cookie from intercepted HTTP traffic.
- Use the cookie to impersonate the victim in their active session.
- **Defense:** Use HTTPS everywhere; Secure and HttpOnly cookie flags.

#### Data Modification
- Alter data in transit — change a bank transfer amount, modify a software download to include malware.
- **Defense:** TLS provides integrity (via MAC/HMAC) in addition to encryption — modification is detected.

### On-Path Attack Against SSL/TLS

#### Certificate Spoofing
- Attacker presents a **fraudulent certificate** to the victim's browser.
- If the browser trusts the attacker's CA (because the CA is in the trust store), the victim sees a valid HTTPS connection.
- The attacker decrypts the traffic before re-encrypting and forwarding to the real server.
- **Defense:** Certificate pinning (app only trusts a specific certificate); HSTS; CT logs.

### On-Path Browser Attack (MITB)
- **Man-in-the-Browser:** Malware installed in the victim's browser intercepts and modifies transactions at the browser level.
- Bypasses HTTPS because the malware operates inside the trusted browser context.
- Can modify banking transactions after authentication, changing the recipient and amount.
- **Defense:** Transaction anomaly detection on the bank side; out-of-band transaction verification.

### Defenses Against On-Path Attacks

| Attack Technique | Primary Defense |
|---|---|
| ARP Poisoning | Dynamic ARP Inspection (DAI), HTTPS |
| Rogue DHCP | DHCP Snooping |
| DNS Spoofing | DNSSEC, DoH/DoT |
| SSL Stripping | HSTS, HSTS Preloading |
| Evil Twin | 802.1X, VPN, WPA3 |
| BGP Hijacking | RPKI |

**Universal defenses:**
- **Encryption (TLS)** – Even if intercepted, data is unreadable and modification is detectable.
- **Certificate validation** – Verify server certificates; use certificate pinning for high-value apps.
- **VPN** – Encrypts all traffic, including against local network on-path attacks.
- **Mutual authentication (mTLS)** – Both parties authenticate each other; prevents impersonation.

## Why This Topic Matters
On-path attacks are a foundational attack category and are tested extensively on Security+. The exam uses the term "on-path" not "man-in-the-middle." Key mechanisms: ARP poisoning (local network), SSL stripping + HSTS defense, rogue DHCP + DHCP snooping, and how encryption defeats passive interception but not necessarily active modification (hence TLS also provides integrity). Know the specific defense for each establishment technique.
