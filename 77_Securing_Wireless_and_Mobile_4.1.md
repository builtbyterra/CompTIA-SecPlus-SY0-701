# Securing Wireless and Mobile
**Professor Messer – CompTIA Security+ SY0-701 – Objective 4.1**

## Overview
Wireless and mobile environments present unique security challenges due to the broadcast nature of wireless signals, the mobility of devices, and the diverse ways users connect to corporate resources. This video covers secure Wi-Fi deployment, authentication, mobile device management, and deployment models.

## Key Topics Covered

### Wireless Security Protocols

#### WEP (Wired Equivalent Privacy)
- **Completely broken — never use.**
- Uses RC4 stream cipher with static keys and weak IV (Initialization Vector) implementation.
- Can be cracked in seconds with widely available tools.
- Should not exist in any modern network.

#### WPA (Wi-Fi Protected Access)
- **Deprecated — do not use.**
- Introduced TKIP (Temporal Key Integrity Protocol) to fix WEP weaknesses.
- TKIP itself has vulnerabilities; considered insecure.

#### WPA2
- Current minimum acceptable standard for most environments.
- Uses AES-CCMP for encryption (much stronger than TKIP).
- **Two modes:**
  - **WPA2-Personal (PSK — Pre-Shared Key):** Shared password for all users. Simple but weaker for enterprise use.
  - **WPA2-Enterprise (802.1X):** Each user authenticates individually via RADIUS. Stronger; provides per-user credentials.
- **Known weaknesses:** Vulnerable to deauthentication attacks, handshake capture for offline cracking (KRACK vulnerability).

#### WPA3
- **Current recommendation — deploy WPA3 where supported.**
- **Improvements over WPA2:**
  - **SAE (Simultaneous Authentication of Equals / Dragonfly)** replaces PSK:
    - Prevents offline dictionary attacks against captured handshakes.
    - Forward secrecy even in PSK mode.
  - **Protected Management Frames (PMF) / 802.11w:** Mandatory in WPA3; prevents deauthentication attacks.
  - **Enhanced Open:** Provides encryption even on open (no-password) networks using OWE (Opportunistic Wireless Encryption).
  - **WPA3-Enterprise 192-bit mode:** Higher security for enterprise environments.

### Wireless Authentication Methods

#### PSK (Pre-Shared Key / Password)
- Single password shared by all users.
- **Limitations:**
  - If one user shares the password, security is compromised for everyone.
  - Changing the password requires notifying all users.
  - No per-user accountability in logs.
- **Appropriate for:** Home networks, small businesses without an authentication server.

#### 802.1X / Enterprise Authentication
- Each user has their own credentials (username/password or certificate).
- Credentials validated by a RADIUS server.
- **Benefits:**
  - Per-user authentication and accountability.
  - Revoke individual user access without changing the shared key.
  - MFA can be enforced per user.
  - Auditable — logs show which user connected when.
- **Required for:** Enterprise Wi-Fi, guest networks with individual access.
- **EAP methods used:** PEAP (username/password within TLS tunnel), EAP-TLS (certificate-based).

#### Captive Portal
- Web-based authentication page presented to users when they first connect.
- Users must log in or accept terms before getting network access.
- Used for: Guest Wi-Fi, hotel Wi-Fi, coffee shop Wi-Fi.
- **Security limitation:** Doesn't encrypt traffic itself — must be combined with HTTPS.

### Wireless Network Segmentation

#### SSIDs and VLANs
- Organizations typically deploy multiple SSIDs for different user groups.
- Each SSID maps to a separate VLAN with different access rights.

| SSID | Users | VLAN | Access |
|---|---|---|---|
| CorpNet | Employees (802.1X) | Corporate VLAN | Full internal access |
| CorpGuest | Guests (captive portal) | Guest VLAN | Internet only, isolated |
| CorpIOT | IoT devices | IoT VLAN | Limited, no corporate access |

### Mobile Device Management (MDM)
Organizations manage mobile security through MDM platforms:
- **Enrollment:** Devices register with MDM before accessing corporate resources.
- **Configuration profiles:** Push security settings to devices (Wi-Fi config, VPN, email, certificates).
- **Policy enforcement:** Require screen lock, encryption, OS version minimums.
- **Remote wipe:** Erase a lost/stolen device remotely.
- **Application management:** Allow/block specific apps; push required apps.
- **Geofencing:** Define allowed geographic zones; restrict access or wipe if device leaves.
- **Jailbreak/root detection:** Detect compromised devices and remove access.

**MDM Platforms:** Microsoft Intune, VMware Workspace ONE, Jamf (Apple), Ivanti.

### Mobile Device Deployment Models

#### BYOD (Bring Your Own Device)
- Employee uses their personal device for work.
- **Pros:** Lower hardware cost; employees use devices they're comfortable with.
- **Cons:**
  - Privacy concerns — MDM on personal device can potentially monitor personal activity.
  - Corporate data mixed with personal data.
  - Less control over device security (user may resist MDM).
  - User may leave the company with corporate data on their device.
- **Best practice:** Containerization — separate corporate apps/data from personal. Corporate data can be wiped from the container without affecting personal data.

#### COPE (Corporate-Owned, Personally Enabled)
- Company purchases and owns the device; employee can use it personally within limits.
- **Pros:** Full MDM control; known hardware; company can wipe if needed.
- **Cons:** Higher cost; device is company property.

#### CYOD (Choose Your Own Device)
- Employee selects a device from a pre-approved list.
- Organization purchases and owns it.
- Balance between user satisfaction and organizational control.

#### Corporate-Owned, Business Only (COBO)
- Device provided by the company; no personal use allowed.
- Maximum control; typically used for high-security environments.

### Wi-Fi Deployment Best Practices

#### Access Point Placement
- Cover required areas without excessive overlap.
- Minimize signal leakage outside the building (reduces the range at which attackers can connect).
- **Site survey:** Plan AP placement using a wireless site survey tool.

#### SSID Configuration
- Disable SSID broadcast for hidden networks (minor security through obscurity — not a strong control; SSIDs can still be discovered).
- Use meaningful SSIDs for corporate networks; avoid revealing organization details.

#### Rogue AP Detection (WIDS/WIPS)
- Wireless IDS/IPS sensors detect:
  - Rogue APs (unauthorized access points broadcasting in your frequency space).
  - Evil twin attacks (APs mimicking your SSID).
  - Deauthentication attacks.
  - Clients connecting to unauthorized networks.
- Alerts or automatically blocks rogue APs.

#### Wireless Protocols Best Practices
- **Use WPA3** where supported.
- **WPA2-Enterprise** (802.1X) for corporate SSIDs.
- **Disable older protocols:** WEP, WPA, TKIP — should not exist on any AP.
- **Disable WPS** on all APs — known vulnerability.
- **802.11w (PMF):** Enable protected management frames where WPA3 is not available.

## Why This Topic Matters
Wireless and mobile security is tested extensively on Security+. Key exam concepts: WEP (broken), WPA (deprecated), WPA2 (acceptable minimum), WPA3 (preferred), PSK vs. 802.1X enterprise mode, BYOD vs. COPE vs. CYOD, MDM capabilities, and why deauthentication attacks are addressed by 802.11w/WPA3. The exam will describe a wireless security requirement and ask which protocol or control meets it.
