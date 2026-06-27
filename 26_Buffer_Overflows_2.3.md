# Buffer Overflows
**Professor Messer – CompTIA Security+ SY0-701 – Objective 2.3**

## Overview
A buffer overflow is a classic and dangerous vulnerability where a program writes more data to a memory buffer than it can hold, overwriting adjacent memory. This can allow attackers to crash applications, corrupt data, or execute arbitrary malicious code. This video explains how buffer overflows work and how they are mitigated.

## Key Topics Covered

### What Is a Buffer?
- A **buffer** is a contiguous area of memory allocated to temporarily store data.
- Programs use buffers to hold input data, strings, arrays, and other information.
- Each buffer has a defined maximum size — a fixed amount of memory allocated for it.

### What Is a Buffer Overflow?
- Occurs when a program writes **more data than the buffer can hold**.
- The excess data **overflows** into adjacent memory regions.
- What gets overwritten and how it's exploited determines the impact.

### Stack Buffer Overflow (Most Common)
The **stack** is a region of memory used for:
- Local variables
- Function parameters
- **Return addresses** (where to go after a function finishes)

#### How the Attack Works
1. Program allocates a stack buffer for user input (e.g., 64 bytes for a username).
2. Attacker provides input that is much longer than 64 bytes.
3. The excess bytes overflow and overwrite adjacent stack data.
4. Critically, the **return address** on the stack is overwritten with the attacker's chosen address.
5. When the function returns, execution jumps to the attacker's address (usually pointing to injected shellcode).
6. The shellcode executes with the privileges of the vulnerable process.

#### Practical Impact
- **Remote code execution (RCE)** – If the vulnerable service runs over a network, the attacker can execute arbitrary code remotely.
- **Privilege escalation** – If the vulnerable process runs as root/SYSTEM, the attacker gains elevated privileges.
- **Application crash** – Even without successful exploitation, malformed input can crash the program (denial of service).

### Heap Buffer Overflow
- The **heap** is a region of memory for dynamically allocated data (via `malloc`, `new`).
- Overflowing heap buffers can corrupt heap metadata, function pointers, and objects.
- More complex to exploit than stack overflows but still dangerous.
- Exploits differences in heap memory management structures.

### Integer Overflow
- Related vulnerability: occurs when an arithmetic operation produces a value too large for its data type.
- Example: A 16-bit unsigned integer overflows from 65535 to 0.
- Can lead to allocating buffers that are too small, enabling subsequent buffer overflows.

### Why Buffer Overflows Occur
- **Language choice:** Languages like C and C++ do not perform automatic bounds checking on arrays and string operations.
- **Unsafe functions:** Functions like `strcpy()`, `gets()`, `sprintf()` in C do not check input length.
- **Developer error:** Insufficient input validation.

### Safe vs. Unsafe Functions (C)
| Unsafe | Safer Alternative |
|---|---|
| `gets()` | `fgets()` |
| `strcpy()` | `strncpy()`, `strlcpy()` |
| `strcat()` | `strncat()` |
| `sprintf()` | `snprintf()` |

### Defenses Against Buffer Overflows

#### Address Space Layout Randomization (ASLR)
- Randomizes the memory addresses of stack, heap, and libraries.
- Makes it much harder for attackers to predict where to redirect execution.
- Enabled by default in all modern operating systems.

#### Data Execution Prevention (DEP) / No-Execute (NX) Bit
- Marks stack and heap memory as non-executable.
- Even if an attacker injects shellcode there, the CPU won't execute it.
- Implemented in hardware and OS.

#### Stack Canaries (Stack Cookies)
- A random value ("canary") placed on the stack between local variables and the return address.
- Before the function returns, the program checks if the canary has been altered.
- If the canary is changed (indicating an overflow), the program terminates with an exception.
- Implemented by modern compilers (GCC's `-fstack-protector`, MSVC's `/GS`).

#### Safe Libraries and Bounds Checking
- Use programming languages with built-in bounds checking (Java, Python, C#, Rust).
- In C/C++, use safe versions of string functions and smart pointers.

#### Input Validation
- Validate and sanitize all input before processing.
- Reject inputs that exceed expected lengths before they reach vulnerable functions.

#### Modern Exploit Mitigations Combined
- Modern exploitation requires bypassing ASLR + DEP + stack canaries + CFI simultaneously.
- While not impossible, these layered protections significantly raise the bar for successful exploitation.

### Control Flow Guard (CFG) and Return-Oriented Programming (ROP) Defense
- **ROP (Return-Oriented Programming)** – Advanced technique to bypass DEP by chaining existing code "gadgets" to build a payload.
- **CFG (Control Flow Guard)** – Microsoft's mitigation that validates indirect call targets, limiting ROP attacks.

## Why This Topic Matters
Buffer overflows have been one of the most exploited vulnerability classes in history. Security+ tests conceptual understanding: what a buffer overflow is, why it happens (no bounds checking), what parts of memory are affected (stack vs. heap), and the mitigation techniques (ASLR, DEP, stack canaries, input validation). You don't need to write exploit code — just understand the mechanism and defenses.
