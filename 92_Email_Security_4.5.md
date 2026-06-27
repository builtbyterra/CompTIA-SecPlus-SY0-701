# Email Security
**Professor Messer – CompTIA Security+ SY0-701 – Objective 4.5**

## Overview
Email is the most common attack vector for phishing, malware delivery, business email compromise, and spam. This video covers email security technologies — including SPF, DKIM, DMARC, S/MIME, and email gateway controls — that protect against email-based threats at the sender, receiver, and transport layers.

## Key Topics Covered

### Email Threat Landscape
- Email is the #1 initial access vector in cyberattacks.
- **Threats:**
  - Phishing: Deceptive emails tricking users to click links or provide credentials.
  - Spear phishing: Targeted phishing using personal information.
  - Malware delivery: Attachments containing malicious code.
  - Business Email Compromise (BEC): Impersonating executives to trick employees into wire transfers.
  - Spam: Unsolicited bulk email; may contain fraud or malware.
  - Email spoofing: Forging the From address to impersonate a trusted sender.

### Email Authentication Standards

#### SPF (Sender Policy Framework)
- A DNS TXT record that lists which IP addresses are authorized to send email for a domain.
- **How it works:**
  1. Receiving mail server gets an email claiming to be from @example.com.
  2. Server queries the DNS TXT record for example.com to find the SPF record.
  3. SPF record lists approved sending IPs.
  4. If the sending IP is not listed → SPF fails → mark as suspicious or reject.
- **Protects against:** Domain spoofing in the SMTP envelope (Return-Path).
- **Limitation:** SPF only checks the envelope sender, not the visible From header (which is what users see).
- **SPF record example:** `v=spf1 include:_spf.google.com ~all`
  - `~all` = SoftFail (mark suspicious); `-all` = HardFail (reject).

#### DKIM (DomainKeys Identified Mail)
- Adds a **digital signature** to outgoing email headers.
- **How it works:**
  1. Sending server signs the email with a private key.
  2. The corresponding public key is published in DNS.
  3. Receiving server retrieves the public key and verifies the signature.
  4. Valid signature = email not modified in transit; came from authorized sender.
- **Protects against:** Email tampering and spoofing.
- **Advantage over SPF:** Works even if email is forwarded (SPF breaks on forwarding).
- DKIM survives forwarding because it signs the message content, not just the IP.

#### DMARC (Domain-based Message Authentication, Reporting, and Conformance)
- Builds on SPF and DKIM to define what happens when authentication fails.
- Also requires alignment: The From header domain must match SPF and/or DKIM domain.
- **DMARC policies (p=):**
  - `none`: Monitor only — don't take action, but send reports.
  - `quarantine`: Send failing emails to spam/junk folder.
  - `reject`: Block and reject emails that fail DMARC checks.
- **Reporting:** DMARC sends aggregate reports (rua) and forensic reports (ruf) to the domain owner — shows who is sending email on your behalf.
- **Full implementation:** SPF + DKIM configured → DMARC policy set to `reject` → email spoofing of your domain is blocked.
- **DMARC record example:** `v=DMARC1; p=reject; rua=mailto:dmarc@example.com`

#### Summary: SPF + DKIM + DMARC Together
| Standard | What it Does | Protects Against |
|---|---|---|
| SPF | Authorizes sending IPs | Envelope sender spoofing |
| DKIM | Signs email with cryptographic signature | Content tampering; header spoofing |
| DMARC | Policy for SPF/DKIM failures; requires alignment | Domain spoofing in visible From header |

### Email Encryption

#### TLS for Email Transport
- Encrypts email in transit between mail servers.
- **STARTTLS:** Upgrades cleartext SMTP connection to TLS.
- **MTA-STS (Mail Transfer Agent Strict Transport Security):** Enforces TLS for mail delivery; prevents downgrade attacks.
- Only protects email in transit — not end-to-end.

#### S/MIME (Secure/Multipurpose Internet Mail Extensions)
- **End-to-end email encryption and digital signing.**
- Uses asymmetric cryptography (public/private key pairs with certificates).
- **Signing:** Sender signs with their private key → receiver verifies with sender's public certificate → proves sender identity and message integrity.
- **Encryption:** Sender encrypts with recipient's public key → only recipient can decrypt with their private key.
- Both sender and recipient need certificates from a trusted CA.
- **Use cases:** High-security environments, legal/compliance requirements, executive communications.
- **Limitation:** Requires certificate management; difficult to implement at scale for general users.

#### PGP (Pretty Good Privacy)
- Alternative end-to-end email encryption standard.
- Uses a web of trust model (no central CA required).
- Less common in enterprise environments than S/MIME.

### Email Gateway Security

#### Spam Filters / Anti-Spam
- Analyzes email content, headers, sender reputation, and attachment types.
- Uses: Bayesian filtering, reputation databases, content analysis, RBLs (Real-time Blackhole Lists).
- Blocks or quarantines spam before it reaches user inboxes.

#### Anti-Malware / Attachment Scanning
- Scans attachments for malware signatures.
- **Sandboxing:** Execute suspicious attachments in an isolated environment to detect malicious behavior.
- Block dangerous file types by extension: .exe, .bat, .js, .vbs, .ps1, .macro-enabled Office files.

#### URL Rewriting
- Email gateway rewrites links in emails to route through a security proxy.
- When user clicks, the proxy checks if the destination is malicious at time of click (protects against delayed phishing page activation).

#### Data Loss Prevention (DLP)
- Email DLP scans outbound emails for sensitive data (credit card numbers, SSNs, PHI).
- Blocks or quarantines emails that violate DLP policies.
- Prevents accidental or intentional data exfiltration via email.

#### Email Gateway Deployment
- **On-premises:** Physical/virtual appliance in the organization's mail path.
- **Cloud-based:** Email filtered by cloud service before delivery.
  - Examples: Proofpoint, Mimecast, Cisco Email Security, Microsoft Defender for Office 365.
- MX records point to the email security gateway, which then forwards clean email to internal mail servers.

### User Education
- Technology cannot stop all email attacks — user awareness is essential.
- Train users to: Verify sender identity, not click unexpected links, report suspicious emails.
- **Phishing simulations:** Regular simulated phishing campaigns to test and train employees.
- Reporting button: Easy way for users to report suspicious emails to the security team.

## Why This Topic Matters
Email security is heavily tested on Security+. Key exam concepts: SPF (DNS record authorizing sending IPs), DKIM (cryptographic signature added to email), DMARC (policy that uses SPF+DKIM results and enforces action on failure), S/MIME (end-to-end encryption and signing), TLS for transport encryption, and email gateway controls (spam filtering, attachment scanning, sandboxing, DLP). Know the purpose of each control and the attack each prevents. DMARC with `p=reject` is the gold standard for preventing domain spoofing.
