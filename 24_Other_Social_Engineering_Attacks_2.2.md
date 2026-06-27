# Other Social Engineering Attacks
**Professor Messer – CompTIA Security+ SY0-701 – Objective 2.2**

## Overview
Beyond phishing, impersonation, and watering holes, there is a broader family of social engineering attacks that exploit human psychology and trust. This video covers typosquatting, credential harvesting, influence campaigns, and other techniques that complete the social engineering threat landscape for the Security+ exam.

## Key Topics Covered

### Typosquatting (URL Hijacking)
- Registering domain names that are slight misspellings of popular websites.
- Relies on users making typographical errors when typing URLs.
- **Examples:**
  - `googel.com`, `amaozn.com`, `faceb00k.com`
  - Homograph attacks: using characters from other alphabets that look identical (e.g., Cyrillic 'а' vs. Latin 'a' — `раурal.com` looks like `paypal.com`).
- **Goals:** Serve malware, harvest credentials on a fake login page, or simply profit from ad traffic.
- **Defenses:** HTTPS everywhere (so spoofed domains need real certificates), browser anti-phishing filters, domain monitoring for brand protection.

### Pretexting
- Creating a fabricated scenario (a "pretext") to manipulate a victim.
- The attacker builds a believable backstory before making a request.
- Example: An attacker calls HR pretending to be an employee who is traveling and locked out of their account, with a believable story about an urgent client meeting.
- Pretexting is the foundation of many social engineering attacks — it's the setup that makes other techniques work.

### Quid Pro Quo
- Offering something in return for information or access.
- **Classic example:** Attacker calls employees posing as IT support, offers to help with a "free computer checkup," and asks for login credentials in exchange.
- Creates a sense of obligation — the victim feels they're getting something and should cooperate.
- Also called a "something for something" attack.

### Tailgating and Piggybacking
- **Tailgating:** Following an authorized person through a secured door without their knowledge.
- **Piggybacking:** Following through with the authorized person's knowledge and (deceived) permission ("Hold the door for me, I'm carrying boxes").
- Physical access attacks — bypass badge readers and electronic locks.
- **Defenses:** Security awareness training, mantrap/access control vestibule, security guards, strict door-closing policies.

### Baiting
- Leaving infected physical media (USB drives, CDs) in places where targets will find them.
- Human curiosity drives the victim to plug in the device or insert the media.
- Example: Dropping USB drives labeled "Salary Information 2024" in a company parking lot.
- **Defenses:** Disable autorun/autoplay, endpoint USB control policies, user training.

### Invoice Fraud / Billing Fraud
- Sending fake invoices for services/products that were never ordered, hoping someone will pay without verifying.
- Often targets accounts payable departments.
- More sophisticated versions include compromising a real vendor's email to insert fake banking details into legitimate invoices.
- **Defense:** Verify invoice details via an independent channel before payment; dual-authorization controls for payments.

### Influence Campaigns
- Large-scale operations (often nation-state sponsored) designed to manipulate public opinion.
- Spread disinformation, propaganda, or divisive content through social media.
- Use fake accounts, bots, and coordinated inauthentic behavior.
- Goal: Influence elections, erode trust in institutions, create social division.
- Example: Social media disinformation campaigns around elections.
- Not a direct attack on systems but a significant threat to organizational reputation and democratic processes.

### Spear Phishing (Recap in Social Engineering Context)
- Covered in the phishing video but relevant here as a social engineering technique.
- Uses researched, personalized targeting to make the social engineering more convincing.
- Often combines pretexting with email-based deception.

### Credential Harvesting
- Collecting usernames and passwords through fake login pages, phishing, or malware (keyloggers).
- Often the end goal of many social engineering attacks.
- Harvested credentials may be used immediately or sold on dark web markets.
- **Defense:** MFA (credentials alone are insufficient), monitoring for credential stuffing attacks.

### Spam vs. Phishing
- **Spam** – Unsolicited bulk email; may be commercial, not necessarily malicious.
- **Phishing** – Deceptive email designed to cause harm (steal credentials, deliver malware).
- All phishing is unwanted, but not all spam is phishing.
- **SPIM** – Spam over Instant Messaging platforms.

### Common Social Engineering Principles (Summary)
| Principle | How It's Exploited |
|---|---|
| Authority | Impersonating executives, IT, law enforcement |
| Urgency | "Act now or lose access" |
| Scarcity | "This is your last chance" |
| Familiarity | Using the victim's name, colleagues' names |
| Social proof | "Everyone else on your team has done this" |
| Fear | Threatening consequences (legal action, account loss) |
| Reciprocity | Offering something first (quid pro quo) |

## Why This Topic Matters
The Security+ exam covers the full range of social engineering techniques. Knowing the names and mechanisms of these attacks — and which psychological principle each exploits — is essential. Exam questions often present a scenario and ask you to identify the attack type or choose the most effective defense. Focus on the distinctions between similar attacks (tailgating vs. piggybacking, spam vs. phishing, pretexting vs. impersonation).
