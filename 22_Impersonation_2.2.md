# Impersonation
**Professor Messer – CompTIA Security+ SY0-701 – Objective 2.2**

## Overview
Impersonation is a social engineering technique where an attacker pretends to be someone else — a trusted person, organization, or authority — to manipulate victims into revealing information or taking harmful actions. This video covers the tactics attackers use and how organizations can defend against identity deception.

## Key Topics Covered

### What Is Impersonation?
Impersonation is the act of posing as a trusted entity to gain the victim's confidence and exploit that trust. It can be done in person, over the phone, via email, or through digital accounts.

Unlike purely technical attacks, impersonation exploits human trust and authority bias — people tend to comply with requests from authority figures without fully verifying identity.

### Common Impersonation Targets

#### Vendor/Supplier Impersonation
- Attacker poses as a known vendor (software vendor, IT supplier, cloud provider).
- "Hi, I'm from your firewall vendor. We need to remotely update your configuration."
- Goal: Gain remote access or extract credentials.

#### Tech Support Impersonation
- Attacker calls claiming to be IT support or Help Desk.
- "We detected suspicious activity on your account. I need your password to reset it."
- Often paired with vishing (voice phishing).

#### Executive Impersonation (Business Email Compromise)
- Attacker impersonates a CEO, CFO, or senior manager.
- Sends emails (spoofed or from look-alike domains) to employees.
- "This is urgent — I need you to wire $50,000 to this account immediately. Keep this confidential."
- Exploits authority bias — employees comply without verifying.

#### Government / Authority Impersonation
- Posing as the IRS, FBI, law enforcement, or regulatory bodies.
- Creates fear and urgency: "You owe back taxes and will be arrested unless you pay now."
- Often targets less technically sophisticated victims.

#### Trusted Colleague Impersonation
- Using a compromised account or spoofed email to impersonate a known colleague.
- "Hey, can you send me the client list? I'm working from home and can't access the server."

### Social Engineering Principles Used in Impersonation
Attackers exploit well-known psychological principles:

1. **Authority** – People comply with requests from authority figures (bosses, law enforcement, IT admins).
2. **Urgency** – "Act now or your account will be deleted" removes time for critical thinking.
3. **Intimidation** – Threatening consequences (arrest, account suspension, termination) to force compliance.
4. **Trust** – Using a familiar name, company, or relationship to lower the victim's guard.
5. **Social proof** – "Your colleague already did this" — normalizing the request.
6. **Scarcity** – "This offer expires in 10 minutes" — reduces deliberation.

### Identity Fraud and Pretexting
- **Pretexting** – Creating a false but believable backstory (pretext) to justify the impersonation.
- Example: An attacker researches a target company on LinkedIn, learns who the CFO is, and calls the accounting department pretending to be a new vendor that the CFO approved.
- The pretext makes the impersonation more convincing and reduces the victim's skepticism.

### Brand Impersonation
- Faking communications from well-known brands (Microsoft, Apple, Google, banks, PayPal).
- Mass phishing campaigns rely on brand impersonation.
- Creates trust because victims recognize and trust the brand.

### Identity Theft
- Using stolen PII (name, SSN, date of birth) to impersonate a victim to financial institutions, government agencies, or service providers.
- Can result in fraudulent accounts, loans, or tax filings in the victim's name.

### Defending Against Impersonation

#### Verification Procedures
- **Callback verification** – Hang up and call back using an independently verified number (not one provided by the caller).
- **Out-of-band verification** – Confirm requests through a different communication channel (e.g., confirm an email request via phone call to a known number).
- **Identity verification challenges** – Ask questions only the real person would know (within reason — these can also be social-engineered).

#### Technical Controls
- **Email authentication (SPF/DKIM/DMARC)** – Makes email spoofing harder.
- **DMARC with reject policy** – Blocks spoofed emails from reaching recipients.
- **Multi-factor authentication** – Even if credentials are obtained, MFA provides a second barrier.
- **Domain monitoring** – Watch for lookalike domain registrations (`micros0ft.com`, `paypa1.com`).
- **Email banners** – Flag emails coming from outside the organization ("External Email").

#### Administrative Controls
- **Security awareness training** – Teach employees to recognize social engineering tactics.
- **Clear escalation procedures** – Define how to handle requests for sensitive actions.
- **Dual control / four-eyes principle** – Require two people to authorize large transactions or critical changes.
- **Never reveal credentials over the phone or email** – Legitimate IT support will never ask for your password.

## Why This Topic Matters
Impersonation is a core social engineering concept on the Security+ exam. Expect questions about which psychological principle an attacker is exploiting (authority, urgency, intimidation) and which defenses apply. The exam may present a scenario where an attacker is pretending to be someone else and ask you to identify the attack type or appropriate countermeasure.
