# Zero-Day Vulnerabilities
**Professor Messer – CompTIA Security+ SY0-701 – Objective 2.3**

## Overview
Zero-day vulnerabilities represent the most challenging type of security threat — vulnerabilities that are unknown to the vendor and for which no patch exists. This video explains what zero-days are, how they're discovered, traded, and used, and what defenses organizations can apply even when no patch is available.

## Key Topics Covered

### What Is a Zero-Day Vulnerability?
- A **zero-day vulnerability** is a flaw in software, hardware, or firmware that is **unknown to the vendor** (or publicly unknown) — meaning **zero days** have elapsed since the vendor became aware of it.
- Because the vendor doesn't know about it, there is no patch available.
- Defenders have **no signature-based protection** because the vulnerability has never been seen before.
- The term "zero-day exploit" refers to malicious code that takes advantage of a zero-day vulnerability.

### The Zero-Day Lifecycle

1. **Discovery** – A researcher, attacker, or nation-state discovers the vulnerability.
2. **Exploitation (often covert)** – The discoverer may exploit it quietly before it's known to anyone.
3. **Disclosure or Sale:**
   - Responsible disclosure to the vendor.
   - Sold on the vulnerability market.
   - Used exclusively by the discoverer (stockpiled).
4. **Vendor awareness** – At this point, the clock starts for patching.
5. **Patch development** – Vendor creates and tests a fix.
6. **Public disclosure and patch release** – Vulnerability becomes public knowledge; patch is released.
7. **Patch deployment** – Organizations must deploy the patch (but many will lag).
8. **N-day vulnerability** – Once a patch exists, it becomes an "n-day" vulnerability; systems that haven't patched are still at risk.

### Zero-Day Vulnerability Markets

#### Bug Bounty Programs (Responsible Disclosure)
- Vendors and organizations pay researchers for responsibly disclosing vulnerabilities.
- **Responsible disclosure (coordinated disclosure):** Researcher reports to vendor privately, gives time to patch, then discloses publicly.
- **Full disclosure:** Researcher publishes immediately without notifying the vendor — controversial.
- **Bug bounty platforms:** HackerOne, Bugcrowd, Synack.

#### The Vulnerability Market (Gray/Black Market)
- Zero-days have significant monetary value — especially for high-impact targets (browsers, OS, mobile devices).
- **Gray market brokers:** Companies like Zerodium offer large sums for zero-days (e.g., $2.5M for an iOS full-chain exploit).
- **Black market:** Zero-days sold to criminal groups or nation-states without vendor notification.
- **Nation-states:** Intelligence agencies (NSA, FSB, Unit 8200) actively collect zero-days for offensive cyber operations.
  - **EternalBlue** – NSA-developed exploit for an SMB zero-day in Windows; leaked by the Shadow Brokers; used in WannaCry and NotPetya attacks.

### Why Zero-Days Are So Dangerous
- **No patch available** – Nothing the vendor can do immediately once exploited.
- **No signatures** – Antivirus and IDS won't recognize the exploit.
- **Dwell time** – Attackers can use zero-days for months or years before discovery.
- **Supply chain integration** – Zero-days in widely-used software affect millions simultaneously.
- **High value for targeted attacks** – Nation-states and APTs use zero-days for espionage and sabotage.

### Real-World Zero-Day Examples
- **Stuxnet (2010)** – Used 4 zero-days simultaneously to attack Iranian nuclear centrifuges.
- **EternalBlue** – NSA zero-day for Windows SMB, leaked 2017; used in WannaCry ransomware (affected 200,000+ systems in 150 countries).
- **Log4Shell (2021)** – Zero-day in Apache Log4j; affected hundreds of millions of Java applications worldwide; critical 10.0 CVSS score.
- **FORCEDENTRY (2021)** – NSA Group used this Apple zero-day to deploy Pegasus spyware on iPhones with zero user interaction.

### Defenses When No Patch Exists

Since you can't patch a zero-day you don't know about, defense relies on:

#### Defense-in-Depth
- Multiple layers of security so that if the zero-day bypasses one layer, others may stop or detect it.

#### Behavioral Detection / EDR
- Instead of looking for known signatures, look for **suspicious behavior** (e.g., unusual memory access, unexpected network connections, privilege escalation attempts).
- EDR (Endpoint Detection and Response) tools can detect and respond to zero-day exploits through behavioral analysis.
- **UEBA (User and Entity Behavior Analytics)** flags anomalous activity.

#### Network Segmentation
- Limit what an exploited system can reach — even if a zero-day compromises one system, segmentation prevents lateral movement.

#### Principle of Least Privilege
- If exploited software runs with minimal privileges, the exploit's impact is limited.
- Don't run browsers, email clients, or servers as administrator/root.

#### Application Sandboxing
- Run potentially vulnerable applications in isolated sandboxes.
- Modern browsers use sandboxing for rendering processes.
- Even if the browser is exploited, the sandbox limits what the attacker can access.

#### Attack Surface Reduction
- Remove unnecessary software, services, and features.
- Fewer components = fewer potential zero-days.

#### Threat Intelligence
- Subscribe to threat intelligence feeds to get early warning when zero-days are being actively exploited in the wild.
- CISA Known Exploited Vulnerabilities (KEV) catalog tracks actively exploited CVEs.

#### Intrusion Prevention Systems (IPS)
- Can block exploit attempts based on anomalous traffic patterns even without specific signatures.
- **Virtual patching** – IPS rules can block network-based exploit attempts for known vulnerability classes.

## Why This Topic Matters
Zero-days represent the hardest problem in security — defending against the unknown. The Security+ exam tests: what a zero-day is (unknown to vendor, no patch), why they're valuable and dangerous, real-world examples (EternalBlue/WannaCry), and what defenses apply when no patch exists (behavioral detection, defense-in-depth, segmentation, least privilege). Expect scenario questions about how to defend against an unknown vulnerability.
