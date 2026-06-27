# Digital Forensics
**Professor Messer – CompTIA Security+ SY0-701 – Objective 4.8**

## Overview
Digital forensics is the process of collecting, preserving, analyzing, and presenting digital evidence in a way that is legally defensible. It is used in incident investigations, criminal prosecutions, civil litigation, and internal investigations. This video covers forensic principles, evidence collection procedures, analysis techniques, and the legal considerations that govern forensic investigations.

## Key Topics Covered

### Forensic Principles

#### Legal Admissibility
- Digital evidence must be collected and handled in a way that makes it admissible in legal proceedings.
- Any misstep in collection or handling can result in evidence being excluded.
- **Key requirements:**
  - Evidence must be collected without altering it.
  - Chain of custody must be maintained.
  - Collection must be authorized (warrant, consent, or scope of employment).
  - Methods used must be reproducible and accepted.

#### Order of Volatility
- Evidence must be collected in order from most volatile (ephemeral) to least volatile (persistent).
- Volatile evidence is lost when power is lost or the system is rebooted.
- **Order (most to least volatile):**
  1. CPU registers and cache.
  2. RAM (running processes, network connections, encryption keys, credentials).
  3. Running processes and network connections.
  4. Swap space / pagefile.
  5. Local disk (files, logs, installed software).
  6. Remote logging systems.
  7. Physical media (optical discs, backup tapes).
- **Never reboot before capturing RAM** — volatile evidence is lost.

#### Write Blockers
- Hardware or software device that prevents any write operations to a storage device being imaged.
- Ensures the original evidence is not modified during collection.
- Without a write blocker, even mounting a drive can modify timestamps.
- Essential for forensically sound disk acquisition.

### Chain of Custody
- A documented record of everyone who handled the evidence, when, and for what purpose.
- **What to document:**
  - Who collected the evidence (name, role).
  - Date and time of collection.
  - Location where evidence was collected.
  - Description of the evidence (make, model, serial number, hash value).
  - How it was packaged and transported.
  - Every person who subsequently accessed the evidence.
  - Storage location.
- **Why it matters:** Proves evidence integrity; demonstrates it hasn't been tampered with; required for court admissibility.
- Evidence bags, tamper-evident seals, and access logs all support chain of custody.

### Evidence Collection

#### Memory Acquisition (RAM Dump)
- Captures the contents of RAM at a specific moment in time.
- **Contains:** Running processes, network connections, decrypted content, credentials, encryption keys, malware in memory (fileless malware only exists here).
- **Tools:** WinPmem, Magnet RAM Capture, FTK Imager (live), DumpIt, LiME (Linux).
- Must be done before the system is powered off.

#### Disk Imaging
- Create a bit-for-bit copy (forensic image) of a storage device.
- The image is an exact duplicate including deleted files, slack space, and unallocated space.
- **Tools:** dd / dc3dd (Linux), FTK Imager, Guymager, X-Ways Forensics.
- **Process:**
  1. Attach write blocker.
  2. Hash the original drive (MD5 or SHA-256).
  3. Create forensic image.
  4. Hash the image — must match the original hash.
  5. Work from the image, never the original.
- Store original evidence; analyze only the copy.

#### Network Traffic Capture
- Capture packets during an incident for analysis.
- **Tools:** Wireshark, tcpdump.
- Capture to pcap files; analyze later.
- May require court order to capture traffic in certain jurisdictions.

#### Log Collection
- Gather logs from: SIEM, firewalls, web servers, directory services, EDR, cloud platforms.
- Preserve logs as-is; do not filter or modify.
- Hash log files to prove integrity.
- Collect from centralized log storage (not just local system logs that may have been tampered with).

#### Mobile Device Forensics
- More complex than traditional disk forensics — encryption, diverse OS versions.
- **Types of extraction:**
  - Logical: File system level; what the device OS presents.
  - Physical: Bit-level image; harder; may require jailbreaking.
  - Cloud extraction: Pull data from associated cloud accounts.
- **Tools:** Cellebrite UFED, Oxygen Forensic, GrayKey.

### Forensic Analysis

#### File System Analysis
- Examine: File metadata (creation/modification/access times), directory structure, file signatures (magic bytes vs. extension), deleted files in unallocated space, slack space.
- **MAC times (Windows: MACE):**
  - **M:** Modified (when file content last changed).
  - **A:** Accessed (when file was last opened).
  - **C:** Changed / Created (metadata or creation time).
- **Anti-forensics:** Attackers may modify timestamps (timestomping) to confuse timelines.

#### Memory Analysis
- Examine RAM dump for: Running processes (including hidden/injected), network connections, registry hives in memory, plaintext credentials, encryption keys, malware artifacts.
- **Tools:** Volatility (most common), Rekall.
- **Key commands:** pslist (process list), netscan (network connections), dlllist (loaded DLLs), malfind (injected code).

#### Artifact Analysis
- **Windows Registry:** Contains evidence of: Executed programs, user activity, USB connections, network history, persistence mechanisms.
- **Prefetch files:** Windows caches info about program execution; forensic evidence of what ran.
- **Event Logs:** Authentication events, privilege use, process creation, service installation.
- **Browser artifacts:** History, cookies, downloads, cache.
- **Recycle Bin:** Deleted files with original path and deletion time.
- **LNK files:** Windows shortcut files created when a file is opened — evidence of file access.

#### Timeline Analysis
- Build a chronological sequence of events across multiple artifact types.
- Correlate: File creation times, log entries, registry changes, network connections.
- Identify: When the initial access occurred, attacker movements, data access/exfiltration timeline.
- **Tools:** Plaso (log2timeline), Autopsy timeline view.

### Legal Considerations

#### Authorization
- Forensic investigation must be authorized.
- **Corporate investigations:** Generally authorized by employment agreements and corporate policies.
- **Criminal investigations:** Search warrant required; scope defines what can be examined.
- Exceed scope = evidence may be inadmissible; investigator may face legal liability.

#### Privacy
- Balance forensic investigation with employee privacy rights.
- Different jurisdictions have different rules (GDPR, state laws).
- Consult legal counsel before investigation, especially for cross-border investigations.

#### E-Discovery
- Legal process of identifying, preserving, collecting, and producing electronic evidence for litigation.
- Organizations must be able to preserve and produce relevant electronic records when required.
- **Legal hold:** Directive to preserve all relevant records when litigation is anticipated.

### Reporting

#### Forensic Report Contents
- Executive summary: What happened, in plain language.
- Scope and methodology: What was examined; tools used; methods applied.
- Findings: Detailed technical analysis with supporting evidence.
- Timeline: Chronological sequence of events.
- Conclusions: What the evidence shows; root cause; attribution (if possible).
- Recommendations: Remediation and prevention recommendations.
- Appendices: Raw evidence references, tool output, hashes.

## Why This Topic Matters
Digital forensics is tested on Security+ in the security operations domain. Key exam concepts: order of volatility (collect RAM before disk, volatile before persistent), chain of custody (documented record of evidence handling), write blockers (prevent modification of original evidence), forensic imaging (bit-for-bit copy with hash verification), the difference between MAC times (Modified/Accessed/Changed), Volatility for memory analysis, and the legal requirement for authorization. Scenario questions often ask about the correct order to collect evidence or why a write blocker is used.
