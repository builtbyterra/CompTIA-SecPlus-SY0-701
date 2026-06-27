# Hardware Vulnerabilities
**Professor Messer – CompTIA Security+ SY0-701 – Objective 2.3**

## Overview
Hardware vulnerabilities exist at the firmware, microcode, and physical chip level — below the operating system. They are often more difficult to patch and detect than software vulnerabilities. This video covers firmware vulnerabilities, hardware implants, side-channel attacks, and end-of-life hardware concerns.

## Key Topics Covered

### What Are Hardware Vulnerabilities?
- Vulnerabilities that exist in physical components — CPUs, BIOS/UEFI, network cards, drives, IoT devices, printers.
- Unlike software, hardware flaws may be impossible to fully remediate without replacing the hardware.
- Often exist in firmware (software embedded in hardware devices).

### Firmware Vulnerabilities

#### What Is Firmware?
- Low-level software stored in non-volatile memory (ROM, flash) on hardware devices.
- Controls hardware initialization and provides basic hardware functionality.
- Examples: BIOS/UEFI (motherboard), router firmware, NIC firmware, printer firmware.

#### BIOS/UEFI Vulnerabilities
- **BIOS (Basic Input/Output System)** / **UEFI (Unified Extensible Firmware Interface)** – The firmware that initializes hardware before the OS loads.
- UEFI vulnerabilities are particularly severe because:
  - They execute before the OS — before antivirus, before security tools.
  - A UEFI rootkit persists even after OS reinstallation or hard drive replacement.
  - Very hard to detect and remove.
- **Secure Boot** – A UEFI feature that verifies the digital signature of the bootloader before executing it. Prevents unauthorized boot code from running.
- Firmware vulnerabilities require firmware updates (flashing) from the vendor.

#### IoT and Embedded Device Firmware
- IoT devices (cameras, thermostats, routers, medical devices) often have long-lived firmware with poor update mechanisms.
- Default credentials hardcoded into firmware.
- Many never receive updates from manufacturers.
- Vulnerable firmware is a persistent attack surface.

### Hardware Implants and Supply Chain Attacks
- Physical implants can be inserted into hardware during manufacturing or shipping.
- **Government/nation-state concern:** Interdiction attacks — tampering with hardware in the supply chain.
- Implants can be:
  - Chips added to circuit boards.
  - Modified firmware preinstalled on drives, network cards.
  - Hardware keystroke loggers.
- Extremely difficult to detect — requires physical inspection or specialized scanning.
- Mitigation: Trusted supply chains, verified vendors, hardware attestation.

### Side-Channel Attacks
Side-channel attacks exploit physical characteristics of hardware implementation rather than logical vulnerabilities:

#### Timing Attacks
- Measure how long cryptographic operations take.
- Variations in timing can reveal information about secret keys.
- **Defense:** Constant-time implementations (operations take the same time regardless of inputs).

#### Power Analysis
- Measure power consumption of a device during cryptographic operations.
- **Simple Power Analysis (SPA):** Single measurement reveals operation details.
- **Differential Power Analysis (DPA):** Statistical analysis of many measurements extracts secret keys.
- **Defense:** Power line filtering, randomized operations, masking.

#### Electromagnetic (EM) Analysis
- Measure electromagnetic emissions from circuits during operations.
- Can recover cryptographic keys or data being processed.
- **TEMPEST** – US government program for protecting against EM emanation attacks.

#### Cache Side-Channel Attacks
- **Spectre and Meltdown (2018)** – Exploited speculative execution in modern CPUs.
  - Allowed unprivileged code to read memory it shouldn't have access to (including kernel memory, secrets from other VMs in cloud environments).
  - Affected virtually all modern CPUs (Intel, AMD, ARM).
  - Required microcode updates from CPU vendors + OS patches.
- These attacks exploit CPU optimization features (speculative execution, cache behavior) not originally designed with security in mind.

### Rowhammer
- A DRAM (memory) vulnerability.
- Rapidly reading the same memory row causes bit flips in adjacent rows.
- Can be used to flip bits in page table entries, escalating privileges.
- Does not require special privileges — just the ability to read memory rapidly.
- **Defenses:** ECC (Error-Correcting Code) memory, memory isolation, software mitigations.

### Hardware End-of-Life
- When hardware reaches end-of-life, vendors stop releasing firmware updates.
- Any new vulnerabilities in that hardware will never be patched.
- Physical replacement is often the only remedy.
- Risk is compounded when old hardware runs old, unpatched OSes.

### Defenses Against Hardware Vulnerabilities

- **Firmware updates** – Apply vendor-supplied firmware updates regularly.
- **Secure Boot** – Enable UEFI Secure Boot to prevent unauthorized firmware/bootloaders.
- **Hardware attestation** – Verify hardware integrity using TPM and measured boot.
- **Trusted supply chains** – Source hardware from reputable vendors; inspect for tampering.
- **Disable unnecessary hardware** – Disable unused ports (USB, Thunderbolt, FireWire) in firmware.
- **Physical security** – Prevent physical access to hardware.
- **TEMPEST-rated equipment** – Shielded equipment for EM protection in sensitive environments.
- **Microcode updates** – CPU manufacturer microcode patches address some speculative execution vulnerabilities.

## Why This Topic Matters
Hardware vulnerabilities are increasingly important as nation-state actors target supply chains and persistent firmware implants become more common. For Security+, know: what firmware is and why UEFI rootkits are particularly dangerous, what Spectre/Meltdown demonstrated, what side-channel attacks are (timing, power analysis, EM), and why EOL hardware is a security risk. These are more conceptual questions than technical deep-dives.
