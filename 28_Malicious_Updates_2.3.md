# Malicious Updates
**Professor Messer – CompTIA Security+ SY0-701 – Objective 2.3**

## Overview
Malicious updates exploit the software update mechanism — a process users typically trust — to deliver malware. This video explains how attackers compromise update channels and what defenses organizations can deploy to protect against this supply chain attack vector.

## Key Topics Covered

### What Are Malicious Updates?
- Software updates are typically trusted — they come from vendors and are meant to improve/fix software.
- Attackers can compromise this trust relationship by:
  1. **Compromising the vendor's build or distribution infrastructure** to insert malware into a legitimate update.
  2. **Intercepting the update process** (man-in-the-middle) to replace a legitimate update with a malicious one.
  3. **Spoofing an update server** to serve malware to clients that check for updates.

### Why This Attack Is Powerful
- Users and security policies often **explicitly allow** software updates — even disable AV scanning for update files.
- Updates come from a trusted source (the vendor), so users don't question them.
- A single compromised update can simultaneously infect thousands/millions of systems.
- Even security-conscious organizations may be vulnerable.

### High-Profile Example: SolarWinds Orion Attack (2020)
- One of the most significant supply chain attacks in history.
- Attackers (nation-state) compromised SolarWinds' build system.
- Malicious code (SUNBURST backdoor) was inserted into a legitimate software update for SolarWinds Orion (an IT monitoring product used by ~18,000 organizations).
- The update was digitally signed by SolarWinds — it appeared 100% legitimate.
- Organizations that installed the update received a backdoor that connected to attacker-controlled C2 servers.
- Victims included US government agencies (Treasury, Commerce, State, DHS) and major corporations.

### Other Examples
- **CCleaner attack (2017)** – Legitimate version of popular utility compromised; ~2.27 million users received malware via official update servers.
- **ASUS Live Update attack (2019)** – ASUS's update utility trojanized; delivered backdoor to ~57,000 users.
- **NotPetya (2017)** – Spread via a compromised update for Ukrainian accounting software (M.E.Doc).

### Attack Vectors for Malicious Updates

#### Compromised Build Pipeline
- Attacker gains access to the software development or build infrastructure.
- Malicious code is injected into the source code or build process before compilation.
- The resulting binary contains malware but is signed with the vendor's legitimate certificate.
- Hardest to detect — the malware is inside a legitimately signed package.

#### Compromised Update Server
- Attacker compromises the server that distributes updates.
- Swaps legitimate update packages with malicious ones.
- If the update mechanism doesn't verify signatures, clients receive malware.

#### Man-in-the-Middle (MitM)
- Attacker intercepts network traffic between client and update server.
- Substitutes the legitimate update file with a malicious one in transit.
- **Prevention:** Update downloads over HTTPS (encrypted + authenticated channel) and verified by digital signature.

#### DNS Poisoning
- Redirects clients trying to reach the update server to an attacker-controlled server.
- Serves malicious updates that look like they come from the real vendor.
- **Prevention:** DNSSEC, HTTPS, certificate pinning.

### Defenses Against Malicious Updates

#### Code Signing Verification
- All update packages should be **digitally signed** by the vendor using a private key.
- The update client should verify the signature against the vendor's public key before installation.
- If the signature is invalid or missing, the update should be rejected.
- **Limitation:** If the attacker compromises the vendor's signing key or build pipeline, the malicious update will still be validly signed (as in SolarWinds).

#### Secure Software Development Lifecycle (SSDLC)
- Integrate security into the development and build process.
- Protect build servers, source code repositories, and signing keys with strong access controls and MFA.
- Implement integrity checks on the build pipeline itself.

#### HTTPS for Update Distribution
- Encrypts the update channel, preventing MitM substitution.
- Verifies the server's identity via certificates.

#### Hash Verification
- Publish expected SHA-256 hashes of update packages.
- Clients (or administrators) verify the downloaded file's hash before installation.

#### Staged Rollouts and Monitoring
- Deploy updates to a small group of systems first before broad rollout.
- Monitor those systems for anomalous behavior before proceeding.
- Behavioral monitoring can detect unusual activity introduced by a malicious update.

#### Network Segmentation and Egress Filtering
- Limit what internal systems can connect to externally.
- A backdoor installed via a malicious update needs to call home to a C2 server — outbound filtering can detect or block this.

#### Supply Chain Risk Management
- Vet third-party vendors and software.
- Require vendors to demonstrate secure development practices.
- Use software composition analysis (SCA) tools to detect known-vulnerable or unexpected components.

## Why This Topic Matters
Malicious updates are a critical supply chain vulnerability heavily emphasized in SY0-701. The SolarWinds case is the defining real-world example. Security+ exam questions may describe a scenario where trusted update infrastructure is compromised and ask you to identify the attack type or appropriate defense. Key concepts: code signing (and its limits), HTTPS, hash verification, and build pipeline security.
