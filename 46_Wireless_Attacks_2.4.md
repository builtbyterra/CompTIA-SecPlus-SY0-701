# Wireless Attacks
**Professor Messer – CompTIA Security+ SY0-701 – Objective 2.4**

## Overview
Wireless networks present unique attack surfaces because the radio signals they use can be intercepted, spoofed, and disrupted by anyone within range — without requiring physical access to the network. This video covers the major wireless attack types against Wi-Fi and other wireless protocols.

## Key Topics Covered

### Wi-Fi Attack Types

#### Evil Twin / Rogue Access Point
- Attacker sets up a **fake wireless access point** with the same (or very similar) SSID as a legitimate network.
- Victims connect to the evil twin thinking it's the real network.
- The attacker can then:
  - Intercept all traffic (man-in-the-middle).
  - Capture credentials entered on websites.
  - Serve malware.
  - Redirect to phishing sites.
- **More sophisticated versions:** Attacker deauthenticates clients from the real AP so they reconnect to the evil twin.
- **Defense:** VPN on all public Wi-Fi, 802.1X authentication (clients verify the AP's certificate), WPA3 (Simultaneous Authentication of Equals / SAE prevents offline brute-force).

#### Deauthentication Attack (Wi-Fi Jamming)
- 802.11 deauthentication frames are management frames that tell a client to disconnect.
- In older Wi-Fi standards (WPA2 and below), these frames are **unauthenticated** — anyone can send them.
- Attacker sends spoofed deauthentication frames to kick clients off the network.
- **Uses:**
  - Facilitate evil twin attacks (force clients to reconnect to the fake AP).
  - Capture the WPA2 handshake for offline cracking (client must re-authenticate after deauth).
  - Simple denial of service against wireless clients.
- **Defense:** 802.11w (Management Frame Protection / Protected Management Frames) authenticates management frames. WPA3 makes deauth attacks much less effective.

#### WPA2 Password Cracking (Handshake Capture)
- WPA2 uses a 4-way handshake during authentication.
- Attacker captures the 4-way handshake (by waiting for a client to connect, or forcing a reconnect via deauth).
- The handshake contains enough information to perform an **offline dictionary/brute-force attack**.
- If the password is weak or in a dictionary, it can be cracked.
- **Tools:** Aircrack-ng, Hashcat.
- **Defense:** Use strong, long, random passwords; WPA3 (SAE prevents offline cracking — even if the handshake is captured, it can't be cracked offline).

#### WEP Cracking
- **WEP (Wired Equivalent Privacy)** – Deprecated wireless encryption protocol from the 1990s.
- WEP is severely broken — can be cracked in seconds with widely available tools.
- IV (Initialization Vector) reuse and other fundamental design flaws make it trivially attackable.
- **Never use WEP** — it provides essentially no security.
- Even **WPA** and **TKIP** are deprecated and should not be used.
- **Use WPA2 minimum, WPA3 preferred.**

#### KRACK (Key Reinstallation Attack)
- Vulnerability in the WPA2 handshake process (2017).
- Allows an attacker to decrypt traffic and potentially inject malicious data on a WPA2 network.
- Patched by vendor updates to affected devices.
- **Defense:** Ensure all devices are patched.

#### Dragonblood
- Vulnerabilities in WPA3's SAE (Dragonfly) handshake (2019).
- Allowed downgrade attacks and cache-based side-channel attacks against WPA3.
- Patched in updated implementations.

#### SSID Spoofing
- Attacker broadcasts the same SSID as a legitimate network (without needing the same password for open networks).
- Used for evil twin attacks and general confusion.

### Wireless Reconnaissance and Wardriving

#### Wardriving
- Driving around with a Wi-Fi adapter and scanning software to map wireless networks.
- **Tools:** Kismet, NetStumbler, Wireshark.
- Identifies: SSIDs, encryption types, signal strength, GPS coordinates.
- Used for reconnaissance and finding poorly secured networks.

#### Warflying / Warwalking
- Same concept but on foot or via drone.

#### WPS (Wi-Fi Protected Setup) Attacks
- WPS is designed to make connecting devices easier — via a PIN or button.
- **WPS PIN vulnerability:** The PIN is verified in two halves, making brute-force attack against the PIN feasible (~11,000 attempts vs. 100 million for a full PIN).
- Cracking WPS PIN reveals the WPA2 passphrase.
- **Defense:** Disable WPS on all access points.

### Bluetooth Attacks

#### Bluejacking
- Sending **unsolicited messages** to a nearby Bluetooth device.
- Mostly a nuisance; relatively harmless.
- **Defense:** Keep Bluetooth non-discoverable.

#### Bluesnarfing
- **Unauthorized access to data** on a Bluetooth device (contacts, messages, calendar) by exploiting Bluetooth protocols.
- More serious than Bluejacking — results in data theft.
- **Defense:** Keep Bluetooth in non-discoverable mode; pair only with trusted devices; update firmware.

#### Bluebugging
- Attacker gains **full control** of a Bluetooth device — can make calls, send messages, access data.
- Exploits flaws in Bluetooth protocol implementations.
- **Defense:** Keep Bluetooth off when not needed; update firmware; use devices from vendors with good security practices.

#### Bluetooth Sniffing
- Capturing Bluetooth traffic passively.
- With the right equipment (Ubertooth), Bluetooth traffic can be captured and analyzed.

### RFID Attacks
- **RFID (Radio Frequency Identification):** Used in access badges, contactless payment cards, inventory tracking.
- **RFID skimming:** Attacker with a reader near the victim captures the RFID data from an access card or payment card.
- **Replay attack:** Replays captured RFID credentials to gain access.
- **Defense:** RFID-blocking wallets/holders for cards; challenge-response authentication in access systems; Faraday cages for storage.

### NFC Attacks
- **NFC (Near Field Communication):** Used in contactless payment (Apple Pay, Google Pay), access cards, and data sharing. Very short range (~4 cm).
- **NFC eavesdropping:** Capture NFC transactions (requires proximity).
- **Relay attacks:** Attacker uses two devices to relay NFC communications over distance, enabling transactions far from the card.
- **Defense:** Tokenization in contactless payments (the actual card number is never transmitted); detection of relay attacks by limiting transaction time.

## Why This Topic Matters
Wireless attacks are a significant portion of the Security+ exam. Key topics: evil twin (fake AP), deauthentication attack (requires 802.11w), WPA2 cracking (handshake capture → offline brute-force), WEP being completely broken, WPS vulnerabilities, and Bluetooth attacks (bluejacking/bluesnarfing/bluebugging). Know which defense applies to which attack — especially that WPA3 addresses many WPA2 weaknesses.
