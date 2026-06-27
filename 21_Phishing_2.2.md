# Phishing
**Professor Messer – CompTIA Security+ SY0-701 – Objective 2.2**

## Overview
Phishing is one of the most prevalent and effective social engineering attacks, using deceptive communications to trick victims into revealing credentials, clicking malicious links, or installing malware. This video covers the various forms of phishing and the technical/organizational defenses against them.

## Key Topics Covered

### What Is Phishing?
Phishing is a social engineering attack where an attacker **masquerades as a legitimate entity** to deceive victims into:
- Clicking a malicious link.
- Downloading malware.
- Entering credentials on a fake login page.
- Providing sensitive information directly.
- Authorizing fraudulent transactions.

### Types of Phishing

#### Standard Phishing
- **Mass phishing** – Sent to thousands/millions of recipients at once.
- Generic messaging: "Your account has been suspended. Click here to verify."
- Low success rate per target, but huge volume means many victims.
- Relies on urgency, fear, and trust in familiar brands (banks, Microsoft, Amazon, IRS).

#### Spear Phishing
- **Targeted phishing** aimed at a specific individual or organization.
- Attacker researches the target first (LinkedIn, social media, company website).
- Message is personalized: uses the target's name, role, colleagues' names, internal jargon.
- Much higher success rate than generic phishing.
- Example: "Hi Kevin, here's the Q4 report you requested from accounting. [Malicious attachment]"

#### Whaling
- Spear phishing targeting **senior executives** (CEOs, CFOs, board members).
- High-value targets with broad access and authority.
- Often used in **Business Email Compromise (BEC)** — convincing an executive to authorize a fraudulent wire transfer.
- Also targets executives' credentials to gain access to sensitive corporate systems.

#### Vishing (Voice Phishing)
- Phishing conducted over **voice calls** (phone/VoIP).
- Attacker impersonates IT support, IRS, bank fraud department, tech support.
- Uses **caller ID spoofing** to appear as a legitimate number.
- Creates urgency: "Your computer has been compromised. I need your password to fix it."

#### Smishing (SMS Phishing)
- Phishing via **text messages (SMS)**.
- Links in SMS messages are harder to inspect than in email.
- Example: "Your package is delayed. Click to reschedule delivery: [malicious link]"
- Common impersonations: FedEx, UPS, banks, government agencies.

#### Pharming
- Redirecting victims to a **fake website** even when they type the correct URL.
- Achieved by poisoning the user's DNS cache or compromising DNS servers.
- Victim's browser shows the correct URL but the site is fake (serving a credential-harvesting page).
- Harder to detect than a simple phishing link.

### Phishing Techniques

#### Typosquatting / URL Spoofing
- Registering domain names that look like legitimate ones:
  - `paypa1.com` (numeral 1 instead of letter l)
  - `micros0ft.com`
  - `amazon-support.com`
- Used to create convincing phishing sites.

#### Link Manipulation
- Hyperlink text shows a legitimate URL, but the actual link points elsewhere.
- Hover over links before clicking — check the actual destination in the status bar.
- **Shortened URLs** (bit.ly, tinyurl) hide the real destination.

#### Look-Alike Websites
- Pixel-perfect copies of legitimate websites (banking sites, Microsoft login, VPN portals).
- Often use HTTPS (valid certificate) to appear more legitimate.
- Having HTTPS does NOT mean the site is legitimate — it only means the connection is encrypted.

#### Pretexting
- Creating a fabricated scenario (pretext) to manipulate the victim.
- Example: "I'm calling from your bank's fraud department. We detected suspicious activity and need to verify your identity."
- Builds trust through a believable context before making the request.

### Phishing in Campaigns

#### Watering Hole (Related)
- Rather than targeting victims directly, attackers compromise websites that the targets frequently visit.
- Covered in more detail in a separate video.

#### Business Email Compromise (BEC)
- Attacker impersonates a trusted executive or vendor.
- Goal: Trick employees into transferring money to attacker-controlled accounts.
- Extremely costly — FBI's IC3 reports BEC causes billions in losses annually.

### Defenses Against Phishing

#### Technical Controls
- **Email filtering** – Block known phishing domains, suspicious attachments, and malicious links.
- **SPF (Sender Policy Framework)** – Verifies that the sending server is authorized to send email for the domain.
- **DKIM (DomainKeys Identified Mail)** – Digital signature on outgoing email; verifies message integrity and sender.
- **DMARC (Domain-based Message Authentication Reporting and Conformance)** – Policy that tells receiving servers what to do with emails that fail SPF/DKIM checks.
- **URL filtering / proxy** – Block access to known malicious sites.
- **Anti-phishing browser extensions** – Warn users about suspicious sites.
- **MFA** – Even if credentials are stolen, MFA prevents account access.
- **Sandboxing** – Open attachments in an isolated environment to detect malware before delivery.

#### Administrative Controls
- **Security awareness training** – Train employees to recognize phishing indicators.
- **Phishing simulations** – Send fake phishing emails to employees; track who clicks and provide immediate training.
- **Reporting procedures** – Empower employees to report suspicious emails easily.
- **Clear communication protocols** – Establish procedures for sensitive actions (wire transfers, credential changes) that require verification.

## Why This Topic Matters
Phishing is consistently the number-one initial access vector in real-world breaches and is heavily tested on Security+. Know the full family of phishing attack types (spear phishing, whaling, vishing, smishing, pharming), what pretexting is, and the technical email authentication controls (SPF, DKIM, DMARC). Expect scenario questions asking which type of phishing is described or which control would prevent it.
