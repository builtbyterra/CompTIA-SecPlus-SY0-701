# Wireless Security Settings
**Professor Messer – CompTIA Security+ SY0-701 – Objective 4.1**

## Overview
Configuring wireless networks securely requires understanding specific protocols, authentication mechanisms, and security settings available on modern access points. This video dives deeper into the technical details of wireless security configurations, including RADIUS integration, EAP methods, and common configuration settings.

## Key Topics Covered

### AAA and RADIUS for Wireless

#### AAA Framework for Wi-Fi
- **Authentication:** Who are you? (verify identity before allowing connection)
- **Authorization:** What can you access? (assign appropriate VLAN, apply policies)
- **Accounting:** What did you do? (log connection start/stop, data usage)

#### RADIUS (Remote Authentication Dial-In User Service)
- The centralized AAA server for enterprise wireless.
- Wireless APs act as **RADIUS clients** — they forward authentication requests to the RADIUS server.
- RADIUS server validates credentials and responds with access-accept or access-reject.
- **Can dynamically assign VLAN** based on user group — e.g., HR users → HR VLAN; Engineering → Engineering VLAN.
- **RADIUS protocol:** UDP; not encrypted by default (except for password field); best practice is to use RADIUS over TLS (RadSec) or run RADIUS only on trusted management networks.

#### RADIUS Servers
- **Microsoft NPS (Network Policy Server):** Built into Windows Server; integrates with Active Directory.
- **Cisco ISE (Identity Services Engine):** Enterprise NAC + RADIUS; comprehensive policy engine.
- **FreeRADIUS:** Popular open-source RADIUS server.
- **Aruba ClearPass:** Enterprise AAA platform.

#### RADIUS Accounting
- RADIUS Start/Stop records: When a user connected, from which AP, how long, how much data used.
- Used for: Usage tracking, security investigations (who was connected when an attack occurred?), billing (for paid Wi-Fi services).

### EAP Methods (Extensible Authentication Protocol)

#### PEAP (Protected EAP)
- Wraps EAP authentication in a TLS tunnel.
- **Two phases:**
  1. Server authenticates with its TLS certificate (client verifies server certificate — important!).
  2. User authenticates inside the encrypted tunnel using username/password (typically MS-CHAPv2).
- **Most common enterprise Wi-Fi method** for username/password authentication.
- **Security consideration:** Client must verify the server's certificate — otherwise susceptible to evil twin attacks where the attacker uses their own RADIUS server.

#### EAP-TLS
- **Most secure EAP method.**
- Mutual authentication: **Both** client and server authenticate with certificates.
- Client has a certificate installed (via PKI/MDM).
- **Benefits:**
  - No password to steal or guess.
  - Certificates can be tied to specific devices (device certificates) or users (user certificates).
  - Very strong identity assurance.
- **Disadvantages:** Requires a PKI infrastructure; distributing client certificates adds complexity.
- **Commonly used by:** High-security enterprises; government; anywhere strong device authentication is needed.

#### EAP-TTLS (Tunneled TLS)
- Similar to PEAP — creates a TLS tunnel using the server's certificate.
- More flexible inner authentication methods inside the tunnel.
- Less common than PEAP in practice.

#### LEAP (Cisco Lightweight EAP)
- **Deprecated and insecure.** Known vulnerabilities (offline dictionary attacks against the MS-CHAPv1-based design).
- Should not be used.

### Wireless Network Profiles and Configuration

#### SSID Management
- **SSID (Service Set Identifier):** The name of the wireless network.
- **Multiple SSIDs:** Most enterprise APs support 8-16 SSIDs, each with different security settings.
- **SSID visibility:** Disabling SSID broadcast provides minimal security (SSIDs can still be discovered with passive monitoring) but reduces casual drive-by connections.

#### Wireless Frequency Bands
- **2.4 GHz:** Longer range; fewer channels (3 non-overlapping in the US); more interference from other devices (microwaves, Bluetooth).
- **5 GHz:** Shorter range; more channels; faster; less interference.
- **6 GHz (Wi-Fi 6E):** Even more spectrum; highest performance; shortest range.
- Security: More channels on 5/6 GHz reduce the density of clients per channel (less shared medium).

#### Wi-Fi Standards Relevant to Security
- **802.11i:** Defines the RSN (Robust Security Network) — the security standard that WPA2 is based on.
- **802.11w (Protected Management Frames):** Authenticates management frames; prevents deauthentication attacks. Mandatory in WPA3; optional in WPA2.
- **802.11r (Fast BSS Transition):** Allows faster roaming between APs — security-relevant because authentication state is maintained.

### Key Wireless Security Settings to Know

#### For WPA2-Personal
- AES (CCMP) encryption: Required (not TKIP).
- Strong passphrase: Long and random.
- Disable WPS.
- Enable 802.11w (PMF) if supported.

#### For WPA2/WPA3-Enterprise
- RADIUS server IP and shared secret configured on APs.
- EAP method: PEAP or EAP-TLS.
- Certificate configuration: Server certificate loaded; clients verify server cert.
- VLAN assignment: RADIUS returns VLAN attribute for proper network placement.
- 802.11w (PMF): Enable.

#### WPA3 Specific Settings
- SAE (Simultaneous Authentication of Equals) for PSK networks.
- OWE (Opportunistic Wireless Encryption) for open networks.
- PMF: Mandatory.
- GCMP-256 cipher (in WPA3-Enterprise 192-bit mode).

### Common Wireless Security Misconfigurations
- Using TKIP instead of AES.
- WPS enabled (easily cracked).
- Not requiring server certificate validation in PEAP (allows MITM).
- Using WEP or WPA.
- Default SSID revealing router model (helps fingerprint the AP for attacks).
- Default credentials on the AP admin interface.
- Management interface accessible from the wireless network (should only be accessible from a wired management network).
- Insufficient signal level management (signal leaking far outside the building).

### Wireless Site Survey
- **Active site survey:** Use a laptop with wireless adapter and survey software to map signal strength, channel utilization, and interference across a facility.
- **Passive site survey:** Listen-only; captures all wireless activity without connecting to any network.
- **Predictive site survey:** Use facility floor plans and modeling software to predict AP placement before installation.
- **Importance for security:** Ensures coverage without excessive signal bleed outside the perimeter; identifies rogue APs.

## Why This Topic Matters
Wireless security settings are heavily tested on Security+. Key exam concepts: PEAP vs. EAP-TLS (PEAP uses username/password within TLS tunnel; EAP-TLS uses mutual certificate authentication), RADIUS as the authentication server for enterprise Wi-Fi, why clients must validate the RADIUS server certificate in PEAP, 802.11w preventing deauthentication attacks, WPS being a vulnerability that should be disabled, and the differences between WPA2 and WPA3. Know these protocol details cold.
