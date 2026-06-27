# Spyware and Bloatware
**Professor Messer – CompTIA Security+ SY0-701 – Objective 2.4**

## Overview
Spyware and bloatware represent two categories of unwanted software that affect system security and user privacy — one covertly, one overtly. This video covers how spyware monitors and exfiltrates data without consent, and how bloatware creates security risks through unnecessary software installed on systems.

## Key Topics Covered

### Spyware

#### What Is Spyware?
- Software that **covertly monitors user activity and transmits data** to an unauthorized third party — without the user's knowledge or meaningful consent.
- Goal: Gather sensitive information — credentials, financial data, personal information, browsing habits, communications.
- Can be delivered via malicious downloads, bundled with legitimate software ("foistware"), drive-by downloads, or phishing.

#### Types of Spyware

##### Keyloggers
- Record every keystroke the user makes.
- Captures: passwords, credit card numbers, messages, documents — anything typed.
- Can be software-based or hardware-based (physical device between keyboard and computer).
- **Stealth:** Often invisible in the process list, or disguised as a system process.
- **Defense:** Anti-keylogger software, on-screen keyboards for sensitive input, endpoint protection, regular AV scans.

##### Screen Capture Spyware
- Periodically takes screenshots of the user's screen.
- Captures what's on screen even if not typed (e.g., reading an email).

##### Adware (Overlap with Spyware)
- Software that **displays unwanted advertisements**.
- Many adware programs also include spyware components to track browsing behavior and target ads.
- Installed via free software bundles (PUPS — Potentially Unwanted Programs).
- Not always malicious but degrades experience and may expose browsing data to third parties.
- **Defense:** Be cautious of free software installations; read EULAs; use "Custom" install options.

##### Stalkerware
- A concerning form of spyware typically used in domestic surveillance/abuse situations.
- Installed covertly on a victim's device (usually by a partner, parent, or abuser) to monitor location, calls, texts, and activity.
- **Legal and ethical issues:** In most jurisdictions, installing stalkerware without consent is illegal.
- **Detection:** Unusual battery drain, data usage, or app behavior; dedicated anti-stalkerware tools.

##### Commercial Spyware / Surveillance Tools
- **Pegasus (NSO Group)** – Nation-state-grade spyware sold to governments.
- Can infect iOS and Android devices with zero-click exploits (no user interaction required).
- Accesses calls, messages, camera, microphone, location.
- Used against journalists, activists, and political opponents.

##### Credential Harvesters
- Specifically designed to steal passwords and authentication tokens.
- May inject fake login pages, monitor form inputs, or steal saved passwords from browsers.

#### Common Spyware Distribution Methods
1. **Software bundling** – Hidden alongside legitimate free software (games, utilities, PDF readers).
2. **Malicious email attachments.**
3. **Drive-by downloads** – From compromised or malicious websites.
4. **Trojanized apps** – Especially on Android via third-party app stores.
5. **Browser extensions** – Malicious extensions installed through unofficial channels.

#### Spyware Defenses
- **Anti-malware/anti-spyware software** – Regularly scan systems.
- **Endpoint Detection and Response (EDR)** – Behavioral monitoring for suspicious data collection and exfiltration.
- **Email and web filtering** – Block malicious downloads.
- **User education** – Be wary of free software; read permissions carefully.
- **Application whitelisting** – Only allow approved software to run.
- **DLP (Data Loss Prevention)** – Monitor and block unauthorized data exfiltration.
- **Regular software audits** – Review installed software and remove anything unnecessary.

---

### Bloatware

#### What Is Bloatware?
- **Unwanted, pre-installed software** that comes with a device or computer — often added by the manufacturer or carrier to generate revenue.
- Also called **crapware** or **PUPs (Potentially Unwanted Programs)**.
- Common on consumer PCs (purchased from retail), Android smartphones, and some enterprise hardware.

#### Security Concerns with Bloatware
1. **Attack surface expansion** – Every installed application is a potential vulnerability. More apps = more potential security flaws.
2. **Vulnerable software** – Bloatware often goes unpatched because users don't know it's there or how to update it.
3. **Privacy concerns** – Some bloatware collects usage data.
4. **Superfish (Lenovo, 2015)** – Lenovo pre-installed adware (Superfish) on consumer laptops that installed a **self-signed root CA certificate** to perform HTTPS inspection and inject ads — a severe security vulnerability that could be exploited by attackers to intercept all HTTPS traffic on affected machines.
5. **Carrier apps on smartphones** – Often cannot be uninstalled; may have their own vulnerabilities.
6. **Resource consumption** – Uses CPU, memory, storage, and battery — can slow devices.

#### Managing Bloatware
- **Removal** – Uninstall bloatware if possible (Control Panel/Settings > Apps).
- **Enterprise disk images** – Organizations use clean, standardized OS images that don't include bloatware — computers are wiped and reimaged before deployment.
- **Fresh OS install** – Consumer option: wipe the PC and perform a clean OS installation.
- **Mobile device management (MDM)** – Can manage and remove pre-installed apps on managed devices.
- **Evaluate before deployment** – IT departments should review and remove unnecessary software before issuing devices to employees.

## Why This Topic Matters
Security+ tests knowledge of both spyware types and the security risks of bloatware. Key exam points: what keyloggers capture, the risk of software bundling (spyware delivered with legitimate-seeming software), what makes stalkerware distinct, and why bloatware increases attack surface. The Superfish example is a real-world case of bloatware creating a serious security vulnerability worth knowing.
