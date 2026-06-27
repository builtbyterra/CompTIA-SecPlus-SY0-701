# Memory Injections
**Professor Messer – CompTIA Security+ SY0-701 – Objective 2.3**

## Overview
Memory injection attacks target the running processes of a computer system, injecting malicious code directly into the memory space of a legitimate process. This allows attackers to execute malicious code under the cover of a trusted process, evading detection. This video covers the key memory injection techniques relevant to the Security+ exam.

## Key Topics Covered

### What Is Memory Injection?
- Instead of writing a malicious file to disk (where it might be detected by antivirus), an attacker injects malicious code directly into a running process's **memory space**.
- The malicious code executes within the context of a legitimate process.
- **Advantages for attackers:**
  - Fileless — no malicious file written to disk; harder for AV to detect.
  - Inherits the privileges and trust of the legitimate process.
  - Can evade application whitelisting.

### DLL Injection
- **DLL (Dynamic Link Library)** – A shared library that processes load to access common functions.
- **DLL injection:** Forcing a legitimate process to load a malicious DLL.
- **How it works:**
  1. Attacker writes a malicious DLL to disk.
  2. Attacker uses Windows API calls (e.g., `CreateRemoteThread`, `WriteProcessMemory`) to force a running process to load the DLL.
  3. The malicious DLL now runs inside the legitimate process's memory space.
- **DLL hijacking (a related technique):** Placing a malicious DLL where an application will find it before the legitimate DLL (exploiting search order).
- **Detection:** Monitor for unusual DLL loads in critical processes; application behavior monitoring.

### Process Hollowing
- A more sophisticated injection technique.
- **How it works:**
  1. Attacker starts a legitimate process (e.g., `svchost.exe`) in a **suspended state**.
  2. The attacker **hollows out** (unmaps) the legitimate code from the process's memory.
  3. The attacker writes **malicious code** into the now-empty process memory space.
  4. The process is resumed — it now runs the malicious code under the identity of the legitimate process.
- Very difficult to detect because the process name and PID appear legitimate.
- Used by advanced malware and APT groups.

### Thread Injection (Remote Thread Injection)
- Injects a new thread of execution into an existing process.
- Uses `CreateRemoteThread` API to start a new thread in another process's context.
- The injected thread runs the malicious payload.
- Simpler than process hollowing but still effective.

### Reflective DLL Injection
- A variant where the malicious DLL is loaded directly from memory, **without being written to disk first**.
- The DLL maps itself into memory, bypassing the normal Windows loader.
- Much harder to detect — no file on disk, no DLL load event in normal monitoring.
- Used by tools like Metasploit's Meterpreter payload.

### Code Injection via API Abuse
- Many injection techniques rely on Windows API calls:
  - `OpenProcess` – Opens a handle to another process.
  - `VirtualAllocEx` – Allocates memory in a remote process.
  - `WriteProcessMemory` – Writes data to a remote process's memory.
  - `CreateRemoteThread` – Creates a thread in a remote process.
- Legitimate tools (debuggers, security software) also use these APIs — attackers blend in.
- EDR (Endpoint Detection and Response) tools monitor these API calls for suspicious patterns.

### Heap Spraying
- A technique used with browser exploits.
- The attacker fills large portions of the **heap** (dynamic memory area) with malicious code (shellcode) combined with NOP sleds.
- When an exploit causes the program to jump to a predictable memory address, it's likely to land in the sprayed region and execute the shellcode.
- Mitigated by ASLR (Address Space Layout Randomization).

### Defenses Against Memory Injection

#### Address Space Layout Randomization (ASLR)
- Randomizes the memory addresses used by system components and applications.
- Makes it harder for attackers to reliably jump to injected code.
- Enabled by default in modern operating systems.

#### Data Execution Prevention (DEP) / No-Execute (NX) Bit
- Marks certain memory regions as non-executable (data can be stored there, but code cannot run from there).
- Prevents shellcode injected into the stack or heap from executing.
- Implemented in hardware (NX bit on CPUs) and OS (DEP in Windows).

#### Endpoint Detection and Response (EDR)
- Monitors process behavior in real time.
- Detects suspicious API call sequences, unusual DLL loads, and process hollowing indicators.
- Can terminate malicious processes and alert security teams.

#### Control Flow Integrity (CFI)
- Restricts where a program's execution can jump.
- Prevents attackers from redirecting execution to injected code.

#### Privilege Separation and Least Privilege
- Running processes with minimal necessary privileges limits the damage from a successful injection.

## Why This Topic Matters
Memory injection techniques are tested on Security+ as part of application vulnerabilities (objective 2.3). The exam focuses on understanding what these attacks are and how they work conceptually, not on executing them. Key terms to know: DLL injection, process hollowing, reflective DLL injection, and the defenses ASLR and DEP/NX. These techniques are associated with advanced malware and fileless attack methods.
