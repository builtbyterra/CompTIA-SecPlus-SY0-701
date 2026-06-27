# Common Threat Vectors
**Professor Messer – CompTIA Security+ SY0-701 – Objective 2.2**

## Overview
A threat vector is the path or method an attacker uses to gain unauthorized access to a system or network. This video covers the wide range of vectors attackers exploit — from digital channels like email and removable media to human-based vectors like social engineering — and how organizations can defend against them.

## Key Topics Covered

### What Is a Threat Vector?
- The **route** an attacker takes to reach a target.
- Different from a threat actor (who) — a threat vector is the *how*.
- Also called an **attack vector**.
- Understanding vectors helps defenders prioritize controls for the most likely paths of attack.

### Message-Based Vectors

#### Email
- The most common initial access vector.
- Used for: **phishing**, **spear phishing**, **malware delivery** (attachments/links), **BEC (Business Email Compromise)**.
- Defenses: email filtering, SPF/DKIM/DMARC, sandboxing attachments, user training.

#### SMS / Text Messages (Smishing)
- Phishing delivered via SMS.
- Users are less suspicious of text messages than emails.
- Links lead to malicious sites or trigger drive-by downloads.

#### Instant Messaging
- Platforms like Slack, Teams, Discord, and WhatsApp used to deliver malicious links or files.
- Often less filtered than email in corporate environments.

### Image-Based Vectors
- Malicious code embedded in image files (steganography, or exploiting image-parsing vulnerabilities).
- Opening a specially crafted image can trigger code execution in vulnerable software.

### File-Based Vectors
- Malicious documents (Word, Excel, PDF) with embedded macros, scripts, or exploits.
- **Macro malware** – VBA macros in Office documents that execute when enabled.
- **PDF exploits** – Malicious JavaScript or embedded exploits in PDFs.
- **Archive files** – Malware hidden in ZIP/RAR archives to bypass scanning.

### Voice-Based Vectors (Vishing)
- Voice phishing over phone calls.
- Attackers impersonate IT support, banks, government agencies.
- Goal: Extract credentials, payment info, or convince the victim to take a harmful action.

### Removable Devices
- **USB drives** – One of the most dangerous physical vectors.
  - **Baiting attack:** Leaving infected USB drives in a parking lot; curious employees plug them in.
  - **HID (Human Interface Device) attacks:** A malicious USB device that presents itself as a keyboard and types commands at machine speed (e.g., USB Rubber Ducky).
  - **Bad USB:** Firmware-level USB attacks.
- **Optical media, external hard drives** – Can carry malware into air-gapped networks.
- Defenses: Disable USB ports, endpoint DLP, USB device control policies.

### Vulnerable Software

#### Client-Side Software
- Vulnerabilities in web browsers, email clients, Office suites, PDF readers.
- Drive-by download attacks exploit browser or plugin vulnerabilities when visiting a malicious site.

#### Unpatched Systems
- Systems running outdated software with known, public CVEs.
- Script kiddies and automated scanners constantly probe for unpatched systems.
- Defenses: Patch management, vulnerability scanning.

#### Unsupported/Legacy Software
- Software past its end-of-life (EOL) receives no security patches.
- Extremely dangerous — vulnerabilities are known and will never be fixed.

### Unsecure Networks

#### Wireless Networks
- Open/public Wi-Fi – No encryption, traffic easily intercepted.
- Weak encryption (WEP, WPA) – Easily cracked.
- **Evil twin attacks** – Rogue access point mimicking a legitimate one.
- Defenses: Use WPA3, VPN on public Wi-Fi, 802.1X authentication.

#### Wired Networks
- Unauthorized devices connected to network ports.
- **Network tap** – Physical device inserted into a cable to intercept traffic.
- Defenses: 802.1X port-based authentication, NAC.

#### Bluetooth
- Short-range wireless vector.
- **Bluejacking:** Sending unsolicited messages via Bluetooth.
- **Bluesnarfing:** Unauthorized access to data via Bluetooth.
- **Bluebugging:** Taking control of a device via Bluetooth.
- Defenses: Keep Bluetooth off when not in use, disable discoverability.

### Open Service Ports and Protocols
- Every open port is a potential attack surface.
- Unused services left running expose vulnerabilities.
- Defenses: Port scanning/inventory, close unnecessary ports, host-based firewalls.

### Default Credentials
- Network devices, printers, IoT devices often ship with default username/password.
- Attackers scan for devices using default credentials (Shodan is commonly used).
- Defenses: Change defaults immediately upon deployment.

### Supply Chain
- Attacks that compromise software, hardware, or services before they reach the target organization.
- **SolarWinds attack** – Malicious code injected into a software update.
- **Third-party code libraries** – Malicious packages in npm, PyPI (typosquatting, dependency confusion).
- Hardware implants in supply chain (theoretical but government-level concern).

### Human Vectors (Social Engineering)
- Exploiting human psychology rather than technical vulnerabilities.
- Covered in detail in subsequent videos (Phishing, Impersonation, etc.).
- The most effective vectors because humans are often the weakest link.

## Why This Topic Matters
Threat vectors are a high-frequency exam topic in SY0-701. Questions often describe an attack and ask which vector was used, or ask which control would mitigate a specific vector. Know the differences between email/SMS/voice phishing, the risks of removable media and unsecure wireless networks, and why supply chain attacks are particularly dangerous.
