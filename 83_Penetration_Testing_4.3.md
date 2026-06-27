# Penetration Testing
**Professor Messer – CompTIA Security+ SY0-701 – Objective 4.3**

## Overview
Penetration testing (pen testing) is an authorized, simulated cyberattack against an organization's systems to identify exploitable vulnerabilities before real attackers do. Unlike vulnerability scanning, pen testing actively attempts to exploit vulnerabilities. This video covers pen testing types, methodologies, phases, and the important legal and ethical considerations.

## Key Topics Covered

### What Is Penetration Testing?
- A **simulated attack** conducted by authorized security professionals.
- Goal: Find and exploit vulnerabilities to demonstrate real-world risk.
- Provides proof of exploitability — not just theoretical risk.
- Results in a detailed report with findings, evidence of exploitation, and remediation recommendations.
- **Authorized and contracted** — a key distinction from malicious hacking.

### Why Pen Testing vs. Vulnerability Scanning?
| Feature | Vulnerability Scan | Penetration Test |
|---|---|---|
| Exploitation | No | Yes |
| Depth | Broad but shallow | Deep; specific chains |
| Proof of risk | Theoretical | Demonstrated |
| Cost | Low | High |
| Frequency | Weekly/monthly | Annually or after major changes |
| Purpose | Find known vulnerabilities | Assess real-world risk |

### Penetration Testing Knowledge Levels

#### Black Box Testing
- Tester has **no prior knowledge** of the target environment.
- Simulates an external attacker with no insider information.
- Most realistic external attacker simulation.
- **Limitations:** Takes longer; may miss internal vulnerabilities that need knowledge to find.

#### White Box Testing
- Tester has **full knowledge** of the environment: network diagrams, source code, credentials.
- Most thorough — can test internal logic, authentication bypass, code-level vulnerabilities.
- Most efficient use of testing time (no time wasted on reconnaissance).
- **Use case:** Code review, internal audit, thorough pre-deployment testing.

#### Gray Box Testing
- Tester has **partial knowledge** — like a regular employee or a compromised insider.
- Most commonly used in practice.
- Balances realism with efficiency.

### Penetration Testing Teams

#### Red Team
- The offensive team — simulates attackers.
- Uses real-world attack techniques to breach defenses.
- May conduct long-duration campaigns to simulate APT behavior.

#### Blue Team
- The defensive team — the organization's security operations team.
- Defends against red team attacks during an exercise.
- May or may not know a red team engagement is happening.

#### Purple Team
- Red and blue teams working together in a structured exercise.
- Red team attacks; blue team tries to detect and respond; both share knowledge and improve together.
- More collaborative than traditional red vs. blue; maximizes learning.

#### White Team
- The administrators and referees of the exercise.
- Set the rules of engagement; adjudicate disputes; ensure safety.

### Legal and Authorization Requirements

#### Rules of Engagement (ROE)
- A document defining the scope and parameters of the pen test.
- **Must define:**
  - Which systems/networks are in scope (and which are explicitly out of scope).
  - What attack techniques are allowed (e.g., phishing allowed? DoS attacks not allowed).
  - Timeline and testing hours.
  - Emergency contacts if testing causes disruption.
  - How to report critical findings immediately.

#### Written Authorization
- **MUST have explicit written permission** before conducting any penetration testing.
- Without authorization, pen testing is illegal regardless of intent.
- **Get-out-of-jail-free letter:** Some testers carry a letter from the client's executive on their person while testing in case they are stopped by law enforcement.

#### Scope Considerations
- **In scope:** The systems and networks the client has authorized you to test.
- **Out of scope:** Third-party systems, cloud providers, business partners — anything not explicitly authorized.
- **Cloud environments:** Require provider approval (AWS, Azure, GCP have pen testing policies — many activities require advance notification or approval).

### Penetration Testing Methodology

#### Phase 1: Reconnaissance (Information Gathering)
- Gather information about the target before attacking.
- **Passive reconnaissance:** OSINT; no direct interaction with target. (WHOIS, Google, LinkedIn, Shodan, DNS records.)
- **Active reconnaissance:** Direct interaction with target. (Port scanning, web application crawling.)

#### Phase 2: Scanning and Enumeration
- Identify open ports, services, OS versions, application versions.
- Find potential entry points.
- **Tools:** Nmap, Nessus, Nikto (web scanning), enum4linux (SMB/Windows enumeration).

#### Phase 3: Exploitation
- Actively attempt to exploit discovered vulnerabilities.
- Goal: Gain initial access.
- **Tools:** Metasploit, Burp Suite, custom exploits, social engineering.

#### Phase 4: Post-Exploitation / Privilege Escalation
- After gaining initial access, expand access.
- Escalate privileges (standard user → local admin → domain admin).
- Move laterally to other systems.
- Exfiltrate sensitive data (to demonstrate data breach risk).
- Maintain persistence.

#### Phase 5: Reporting
- Document everything: what was found, how it was exploited, evidence (screenshots, command output).
- **Executive summary:** High-level findings for non-technical audience.
- **Technical findings:** Detailed vulnerability descriptions, reproduction steps, severity ratings.
- **Remediation recommendations:** How to fix each finding.

### Common Pen Testing Frameworks and Standards
- **PTES (Penetration Testing Execution Standard):** Comprehensive pen test methodology.
- **OWASP Testing Guide:** For web application penetration testing.
- **OSSTMM (Open Source Security Testing Methodology Manual):** Formal security testing methodology.
- **NIST SP 800-115:** Technical guide for IT security assessment.

### Physical Penetration Testing
- Testing physical security controls.
- **Includes:** Attempting to tailgate into facilities, test badge reader security, social engineering reception/security staff, testing camera coverage.
- Requires explicit written authorization for specific facilities.

### Social Engineering in Pen Tests
- **Phishing simulations:** Test employee security awareness.
- **Vishing (voice phishing):** Call employees pretending to be IT support.
- **Physical social engineering:** Impersonate vendors, delivery personnel.
- Must be explicitly authorized in the rules of engagement.

## Why This Topic Matters
Penetration testing is explicitly tested on Security+ as part of the assessment and testing domain. Key exam concepts: black/white/gray box testing, red/blue/purple team roles, the importance of written authorization (rules of engagement), the phases of a pen test (reconnaissance → scanning → exploitation → post-exploitation → reporting), and the difference between a pen test (exploits vulnerabilities) and a vulnerability scan (identifies vulnerabilities without exploitation). Know when each testing type is appropriate.
