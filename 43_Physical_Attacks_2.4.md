# Physical Attacks
**Professor Messer – CompTIA Security+ SY0-701 – Objective 2.4**

## Overview
Physical attacks bypass digital security controls by targeting the physical environment — hardware, people, and facilities. This video covers malicious USB attacks, card skimming, and other physical-layer attack techniques that security professionals must recognize and defend against.

## Key Topics Covered

### Why Physical Attacks Matter
- Even the strongest logical security (firewalls, encryption, MFA) can be bypassed if an attacker can physically access a system.
- Physical attacks often provide direct, trusted access — bypassing network security entirely.
- "Air-gapped" systems (not connected to any network) can only be attacked physically.

### Malicious USB / Removable Media Attacks

#### USB Malware Delivery
- Infected USB drives that automatically run malware when inserted.
- **Baiting:** Leaving infected USB drives in a parking lot or common area — curious employees plug them in.
- USB drives may exploit **autorun/autoplay** features (largely disabled by default in modern Windows).
- Can deliver any malware type: ransomware, RAT, keylogger, etc.

#### USB HID (Human Interface Device) Attacks
- A malicious USB device that **presents itself to the computer as a keyboard**.
- The computer trusts it because keyboards are expected.
- The device then **types pre-programmed commands at machine speed** — faster than a human could type.
- **Examples:**
  - **USB Rubber Ducky** – Popular pentest/red team tool; looks like a USB drive, acts as a keyboard, executes scripted keystroke attacks in seconds.
  - **Malicious charging cables** – Cables with hidden electronics (O.MG Cable) that can inject keystrokes or execute code.
- **Defense:** Disable USB ports in BIOS/firmware, use USB port blockers, endpoint USB device control policies, monitor for unexpected HID devices.

#### Bad USB
- Firmware-level attack where a USB device's controller firmware is reprogrammed to perform malicious actions.
- A USB drive can be reprogrammed to present itself as a keyboard, network adapter, or other device.
- **Danger:** No visual indicator that the device is malicious.
- **Defense:** Only use trusted, organization-provided USB devices; disable USB ports where not needed.

#### USB Killstick
- A device that delivers a high-voltage electrical surge through the USB port.
- Physically destroys the USB port and potentially the entire motherboard.
- Used by advanced attackers to quickly destroy hardware/evidence, or as sabotage.

### Card Skimming

#### What Is Card Skimming?
- Attackers attach **skimming devices** to payment card readers (ATMs, gas pump terminals, retail POS) to steal card data.
- The skimmer reads the magnetic stripe data (track 1 and 2) as the card is swiped.
- A separate hidden **camera or PIN pad overlay** captures the PIN.
- Stolen data is used to clone cards or for online fraud.

#### Shimming (Chip Card Skimming)
- EMV chip cards were introduced to defeat traditional skimming.
- **Shimmers** are thin devices inserted into the card slot that sit between the chip and the reader.
- Capture the data transmitted during the chip transaction.
- Less effective than skimming magnetic stripes but still a threat.

#### Bluetooth Skimmers
- Some skimmers transmit stolen data wirelessly via Bluetooth.
- Attacker can collect the data from nearby without retrieving the physical device.

#### Detecting Skimmers
- Look for anything that seems loose, out of place, or doesn't match the device's design.
- Tug on the card reader — skimmers are often attached and may come off.
- Check for hidden cameras near the PIN pad.
- Prefer ATMs at bank branches (monitored) over standalone ATMs.
- Use contactless payment (NFC) — the data transmitted differs from magnetic stripe and is harder to intercept.
- Monitor bank statements for unauthorized charges.

#### Defenses for Organizations
- Regularly inspect payment terminals for tampering (physical inspection program).
- Use tamper-evident seals on devices.
- Deploy encrypted PIN pads.
- Enable alerts for unusual transaction patterns.
- Deploy point-to-point encryption (P2PE) — card data is encrypted from the swipe/dip.

### Physical Access Attacks

#### Tailgating and Piggybacking (Covered Previously)
- Following someone through a secured door.
- **Defense:** Mantrap, security awareness, escort policies.

#### Dumpster Diving
- Searching through physical trash for sensitive information — discarded documents, passwords on sticky notes, decommissioned hardware with data on it.
- **Defense:** Shredding policy, secure disposal of media, degaussing or destruction of hard drives.

#### Shoulder Surfing
- Observing someone's screen or keyboard while they work.
- Can capture passwords, PINs, or sensitive information.
- Common in public places (airports, coffee shops, trains).
- **Defense:** Screen privacy filters (physical privacy screens), awareness of surroundings, positioning the screen away from observers.

#### Equipment Theft
- Physically stealing laptops, phones, USB drives, hard drives.
- If devices are unencrypted, data is directly accessible.
- **Defense:** Full disk encryption, device locks, cable locks for laptops, secure storage, remote wipe capability.

### Environmental Attacks
- Cutting power to a facility to disable security systems.
- Flooding or environmental damage to damage hardware.
- **Defense:** Redundant power, UPS, environmental monitoring, geographically distributed backups.

## Why This Topic Matters
Physical attacks remind security professionals that digital defenses are useless if physical access is compromised. Security+ exam questions may describe a scenario involving a USB device, card skimmer, or physical access issue and ask you to identify the attack type or appropriate defense. Key terms: USB Rubber Ducky (HID attack), Bad USB, skimming/shimming, shoulder surfing, dumpster diving.
