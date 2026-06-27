# Threat Actors
**Professor Messer – CompTIA Security+ SY0-701 – Objective 2.1**

## Overview
Understanding who attacks systems — their motivations, resources, and methods — is fundamental to building appropriate defenses. This video categorizes the different types of threat actors and their characteristics so security professionals can tailor their threat models accordingly.

## Key Topics Covered

### What Is a Threat Actor?
A threat actor (also called a threat agent) is any individual, group, or entity that has the potential to cause harm to an organization's systems, data, or operations. Each type of threat actor has different:
- **Motivations** (why they attack)
- **Resources / Funding** (what tools and budget they have)
- **Sophistication** (skill level)
- **Intent** (targeted vs. opportunistic)

### Types of Threat Actors

#### Nation-State Actors (Advanced Persistent Threats / APT)
- **Who:** Government-sponsored or -affiliated hacking groups.
- **Motivation:** Espionage, sabotage, geopolitical advantage, intellectual property theft.
- **Sophistication:** Extremely high — access to zero-days, custom malware, large teams.
- **Resources:** Virtually unlimited (government-funded).
- **Examples:** Fancy Bear (Russia/GRU), Lazarus Group (North Korea), APT41 (China).
- **Characteristics:** Patient, persistent, highly targeted, often operate undetected for months or years.

#### Cybercriminals (Organized Crime)
- **Who:** Criminal organizations and individuals motivated by financial gain.
- **Motivation:** Money — ransomware, fraud, data theft/sale, banking trojans.
- **Sophistication:** Medium to high.
- **Resources:** Well-funded through criminal proceeds; operate ransomware-as-a-service (RaaS) ecosystems.
- **Characteristics:** Increasingly professional, use business-like models, sell access and tools.

#### Hacktivists
- **Who:** Politically or ideologically motivated attackers.
- **Motivation:** Promoting a cause, making a political statement, damaging reputation of ideological opponents.
- **Sophistication:** Low to medium.
- **Examples:** Anonymous, LulzSec.
- **Attacks:** DDoS, website defacement, data leaks.

#### Script Kiddies
- **Who:** Unskilled individuals using pre-written tools and exploits.
- **Motivation:** Curiosity, notoriety, thrill.
- **Sophistication:** Very low — they don't understand the tools they use.
- **Resources:** Minimal — use free/cheap tools found online.
- **Characteristics:** Opportunistic, noisy, likely to trigger alerts.
- **Risk:** Low individually but high in volume — they run automated scanners and exploit widely known vulnerabilities.

#### Insider Threats
- **Who:** Current or former employees, contractors, business partners.
- **Motivation:** Financial gain, revenge, disgruntlement, accidental.
- **Sophistication:** Varies, but they have **inside knowledge** and legitimate access.
- **Types:**
  - **Malicious insider** – Intentionally exfiltrates data, sabotages systems.
  - **Negligent insider** – Accidentally causes a breach (falls for phishing, misconfigures systems).
  - **Compromised insider** – Their account has been taken over by an external attacker.
- **Risk:** Extremely dangerous because they bypass perimeter defenses.

#### Competitors
- **Who:** Business rivals seeking competitive advantage.
- **Motivation:** Industrial espionage, stealing trade secrets, sabotage.
- **Sophistication:** Varies.
- **Characteristics:** Often use subtler methods (e.g., bribing insiders rather than direct hacking).

#### Shadow IT
- Employees or departments deploying unauthorized technology without IT approval.
- Not malicious but creates unmanaged attack surface.
- Example: Using personal Dropbox for work files, installing unapproved apps.

### Threat Actor Attributes

#### Internal vs. External
- **Internal:** Have physical access and/or legitimate credentials. Harder to detect.
- **External:** Must first gain access; easier to monitor at the perimeter.

#### Intent: Structured vs. Unstructured Threats
- **Structured:** Targeted, planned attacks with specific goals.
- **Unstructured:** Opportunistic, random — attacking anything vulnerable.

#### Level of Sophistication
- Ranges from novice (script kiddie) to expert (nation-state).
- Higher sophistication = ability to use zero-days, evade detection, maintain persistence.

### Threat Vectors vs. Threat Actors
- **Threat actor** = the "who" (person/group doing the attack).
- **Threat vector** = the "how" (the path or method used to attack — email, USB, network).

## Why This Topic Matters
Understanding threat actors is the foundation of threat modeling and risk assessment. Security+ exam questions often describe a scenario and ask you to identify the most likely threat actor. Key distinctions to remember: nation-state = most sophisticated + most resources, insider = bypasses perimeter controls, script kiddie = low skill but automated and opportunistic, hacktivist = politically motivated.
