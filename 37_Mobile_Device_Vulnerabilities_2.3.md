# Mobile Device Vulnerabilities
**Professor Messer – CompTIA Security+ SY0-701 – Objective 2.3**

## Overview
Mobile devices (smartphones, tablets) are ubiquitous in the workplace and carry sensitive personal and corporate data. Their portability, constant connectivity, and mixed personal/professional use create unique security challenges. This video covers the key mobile device vulnerabilities and the defenses organizations deploy.

## Key Topics Covered

### Unique Challenges of Mobile Security
- Always on and always connected (cellular, Wi-Fi, Bluetooth).
- Carry sensitive data (email, documents, contacts, credentials, financial apps).
- Used for both personal and work purposes (mixed-use).
- Frequently lost or stolen.
- Third-party app ecosystems with inconsistent security review.
- Multiple wireless attack surfaces: cellular, Wi-Fi, Bluetooth, NFC.

### Key Mobile Vulnerabilities

#### Sideloading
- Installing apps from outside the official app store (Apple App Store, Google Play).
- **iOS:** Requires jailbreaking or enterprise provisioning profiles.
- **Android:** Can be enabled via "Unknown Sources" setting.
- **Risk:** Apps from unofficial sources bypass the app store's security vetting process and may contain malware.
- **Defense:** MDM policies to prevent sideloading; detect jailbroken/rooted devices.

#### Jailbreaking (iOS) and Rooting (Android)
- **Jailbreaking (iOS):** Removing Apple's OS restrictions, allowing installation of unapproved apps and OS modifications.
- **Rooting (Android):** Gaining root (superuser) access to the device.
- **Security impact:**
  - Removes built-in security sandbox and restrictions.
  - OS security updates may not apply correctly.
  - Device is much more vulnerable to malware.
  - Corporate data on the device is no longer protected by the OS security model.
- **Defense:** MDM with jailbreak/root detection; deny access to corporate resources on jailbroken/rooted devices.

#### Malicious Apps
- Malware disguised as legitimate apps in official app stores (especially Google Play).
- Apps that exceed their declared permissions, silently exfiltrating data.
- Adware, spyware, stalkerware, banking trojans delivered as apps.
- **Defense:** Only install from official stores; review app permissions before installation; use mobile security apps.

#### Excessive App Permissions
- Apps requesting permissions they don't need for their function.
- Example: A flashlight app requesting access to contacts, microphone, and location.
- Permissions may be used for data collection or surveillance.
- **Defense:** Review permissions before installing; revoke unnecessary permissions in OS settings; apply principle of least privilege.

#### Outdated Operating Systems
- Mobile OSes receive security updates, but:
  - Users don't always install updates promptly.
  - Many Android devices stop receiving updates quickly (fragmentation).
  - Some organizations use MDM to lock down OS versions, preventing updates (counterproductive security risk).
- **Defense:** MDM policies requiring minimum OS version; user education; automatic update policies.

#### Insecure Wi-Fi Connections
- Connecting to public/open Wi-Fi exposes traffic to interception.
- **Evil twin access points** — rogue access points mimicking legitimate networks.
- **Defense:** Always use VPN on public Wi-Fi; use cellular data for sensitive operations; WPA3.

#### Bluetooth Vulnerabilities
- **Bluejacking:** Sending unsolicited messages.
- **Bluesnarfing:** Unauthorized access to phone data via Bluetooth.
- **Bluebugging:** Full device control via Bluetooth.
- KNOB attack and other Bluetooth protocol vulnerabilities.
- **Defense:** Keep Bluetooth off when not in use; disable discoverability; keep firmware updated.

#### SMS Vulnerabilities
- **Smishing:** SMS-based phishing.
- **SIM swapping:** Attackers convince carrier to transfer victim's phone number to attacker's SIM → hijacks SMS-based MFA.
- **SS7 attacks:** Exploiting telecom signaling protocol weaknesses to intercept calls/texts.
- **Defense:** Use authenticator apps instead of SMS for MFA; SIM PIN; beware of carrier-based attacks.

#### Physical Loss/Theft
- Mobile devices are frequently lost or stolen — significant data exposure risk.
- **Defense:** Full device encryption (standard on modern iOS and Android), strong PIN/biometric lock, remote wipe capability via MDM.

### Mobile Device Management (MDM)
The primary enterprise control for mobile security:
- **Remote wipe** – Erase device data remotely if lost/stolen.
- **Encryption enforcement** – Require device encryption.
- **Passcode policies** – Enforce minimum PIN complexity.
- **Application management** – Control which apps can be installed (MAM — Mobile Application Management).
- **Jailbreak/root detection** – Detect compromised devices and restrict access.
- **VPN enforcement** – Require VPN for corporate resource access.
- **OS version enforcement** – Require minimum OS version.
- **Geofencing** – Restrict device use or wipe automatically in unauthorized geographic areas.
- **Containerization** – Separate corporate apps and data from personal apps in a secure container (e.g., Samsung Knox, Microsoft Intune managed apps).

### BYOD vs. Corporate-Owned Devices
- **BYOD (Bring Your Own Device):** Employees use personal devices for work.
  - Privacy concerns with MDM on personal devices.
  - Corporate data mixed with personal data.
  - Harder to enforce security policies.
- **COPE (Corporate-Owned, Personally Enabled):** Company owns device; employee can use it personally within limits.
- **CYOD (Choose Your Own Device):** Employee chooses from a pre-approved list of devices.
- **Corporate-owned:** Full control; no privacy conflicts.

## Why This Topic Matters
Mobile security is explicitly tested in SY0-701. Key exam concepts: jailbreaking/rooting and why it's a risk, sideloading, MDM capabilities (remote wipe, encryption enforcement, jailbreak detection), BYOD security challenges, and Bluetooth attack names (bluejacking, bluesnarfing, bluebugging). Questions may present a scenario about a lost/stolen device or unauthorized app and ask for the appropriate control.
