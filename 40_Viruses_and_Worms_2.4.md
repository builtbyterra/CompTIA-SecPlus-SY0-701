# Viruses and Worms
**Professor Messer – CompTIA Security+ SY0-701 – Objective 2.4**

## Overview
Viruses and worms are two of the oldest and most foundational malware types. Although related, they differ significantly in how they spread and operate. This video explains the characteristics, propagation mechanisms, and variants of each, along with their defenses.

## Key Topics Covered

### Computer Viruses

#### What Is a Virus?
- A virus is self-replicating malware that **attaches itself to a host file or program** to spread.
- **Key characteristic:** Requires a host — it cannot spread on its own without a file or program to attach to.
- **Requires user action:** The infected file must be executed by a user (or the system) for the virus to activate.
- The virus code runs when the host file runs, infecting other files in the process.

#### How Viruses Spread
1. An infected file is placed on a system (via download, email attachment, USB drive).
2. A user runs the infected program.
3. The virus code executes and searches for other files to infect (other executables, documents).
4. The virus attaches copies of itself to those files.
5. When those files are shared (USB, email, network share), the virus spreads further.

#### Types of Viruses

##### File Infector Virus
- Attaches to executable files (`.exe`, `.com`, `.dll`).
- Runs when the infected executable is run.
- Infects other executables it can find.

##### Macro Virus
- Embeds itself in document **macros** (VBA code in Microsoft Word/Excel files).
- Spreads via infected Office documents shared via email, USB, etc.
- Very common in the 1990s–2000s; resurgent in modern malware campaigns.
- Execution requires the user to **enable macros** — which attackers encourage through social engineering.

##### Boot Sector Virus
- Infects the **Master Boot Record (MBR)** or **Volume Boot Record (VBR)** of a storage device.
- Runs before the OS loads — very persistent and hard to remove.
- A system that boots from an infected drive is infected.
- Modern UEFI Secure Boot is designed to prevent this type.

##### Polymorphic Virus
- Changes its code (signature) with each infection to evade signature-based detection.
- The core malicious function remains the same; the code wrapper changes.

##### Metamorphic Virus
- Completely rewrites itself with each infection.
- Even the code structure and logic change — not just the signature.
- Most sophisticated type of virus; very difficult to detect with traditional AV.

##### Stealth Virus
- Uses techniques to hide its presence from AV scanners.
- May intercept system calls to show original (uninfected) file content when scanned.

#### Virus Defenses
- **Antivirus software** – Signature-based and heuristic detection.
- **Email filtering** – Block infected attachments before delivery.
- **Disable macros** – Disable or restrict Office macro execution by default.
- **Application whitelisting** – Only allow known-good executables to run.
- **Write-protection** – Prevent modification of critical system files.
- **User training** – Don't execute unknown files; don't enable macros.

---

### Computer Worms

#### What Is a Worm?
- A worm is self-replicating malware that **spreads independently** — without needing to attach to a host file.
- **Key characteristic:** Self-contained; does not require user action to spread (though user action may trigger initial infection).
- Propagates by exploiting network vulnerabilities, scanning for vulnerable targets.
- Can spread extremely rapidly across networks.

#### How Worms Spread
1. A worm infects a system (via a vulnerability, phishing, social engineering).
2. The worm scans the network for other vulnerable systems.
3. It exploits vulnerabilities on discovered systems to propagate automatically.
4. Each newly infected system begins scanning and propagating in turn.
5. Exponential spread — can infect thousands of systems in minutes.

#### Worm Impact
- **Network congestion** – Worm scanning and propagation traffic can overwhelm networks.
- **Payload delivery** – Worms often carry payloads (ransomware, backdoors, DDoS agents).
- **Disruption** – Even without a destructive payload, mass infection causes operational disruption.

#### Famous Worm Examples
- **Morris Worm (1988)** – First major internet worm; crashed about 10% of the internet.
- **ILOVEYOU (2000)** – Spread via email; caused $10 billion in damage.
- **Code Red (2001)** – Exploited IIS vulnerability; defaced websites.
- **SQL Slammer (2003)** – Exploited SQL Server buffer overflow; caused massive internet slowdowns.
- **Conficker (2008)** – Exploited Windows vulnerability; infected 9–15 million machines.
- **WannaCry (2017)** – Ransomware worm; exploited EternalBlue (Windows SMB vulnerability); 200,000+ systems in 150 countries.
- **NotPetya (2017)** – Worm spreading via EternalBlue + Mimikatz credential theft; caused $10 billion in damages.

#### Worm Defenses
- **Patch management** – Most worms exploit known, patchable vulnerabilities. Rapid patching is the primary defense.
- **Firewalls and network segmentation** – Block worm propagation between network segments.
- **IDS/IPS** – Detect and block scanning behavior and known worm traffic.
- **Disable unnecessary services** – Reduce the attack surface worms exploit.
- **Antivirus/EDR** – Detect worm activity on endpoints.

### Virus vs. Worm — Key Differences

| Feature | Virus | Worm |
|---|---|---|
| Requires host file | Yes | No |
| Self-contained | No | Yes |
| Requires user action to spread | Usually yes | Usually no |
| Propagation speed | Slower | Very fast |
| Main concern | File infection | Network propagation |

## Why This Topic Matters
Viruses and worms are classic Security+ exam topics. The key distinction — viruses require a host file and user action; worms spread independently — is frequently tested. Know the virus subtypes (macro, boot sector, polymorphic) and be able to identify them from descriptions. For worms, know the famous examples and the primary defense (patching + network segmentation).
