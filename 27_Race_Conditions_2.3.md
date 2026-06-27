# Race Conditions
**Professor Messer – CompTIA Security+ SY0-701 – Objective 2.3**

## Overview
A race condition vulnerability occurs when the behavior of a system depends on the relative timing of events, such as multiple threads or processes accessing shared resources simultaneously. Attackers can exploit race conditions to manipulate program behavior in unintended ways. This video explains the mechanism, types, and defenses.

## Key Topics Covered

### What Is a Race Condition?
- Occurs when two or more processes/threads access shared resources concurrently, and the outcome depends on the order of execution.
- If an attacker can influence the timing, they can cause the program to behave in unintended ways.
- Related to **Time of Check to Time of Use (TOCTOU)** — a specific and important race condition type.

### Time of Check to Time of Use (TOCTOU)
- The most important race condition type for Security+.
- **Time of Check:** The moment the program verifies a condition (e.g., "Does this file exist? Does the user have permission?").
- **Time of Use:** The moment the program acts on that condition.
- **The gap:** If something changes between the check and the use, the program operates on stale/incorrect information.

#### Classic TOCTOU Example — File Access
1. Program checks: "Does `/tmp/safe_file` exist and is it a regular file?"
2. ✅ Check passes — yes, it's a regular file.
3. **Attacker replaces `/tmp/safe_file` with a symbolic link to `/etc/passwd` (in the window between check and use).**
4. Program opens and writes to `/tmp/safe_file` — but now writes to `/etc/passwd`.
5. Result: Privilege escalation / data corruption.

#### Financial TOCTOU Example
1. System checks: "Does the user have $1000 in their account?" → Yes.
2. **Two simultaneous withdrawal requests are processed before either deducts the balance.**
3. Both checks pass (the account had $1000 at the time of each check).
4. Both withdrawals execute → $2000 withdrawn from a $1000 account.
5. This type of race condition is called a **double-spend attack** in financial systems.

### Race Conditions in Multi-Threading
- Modern applications use multiple threads to improve performance.
- Threads share the same memory space.
- Without proper synchronization, two threads can read and write the same data simultaneously, causing corruption.
- **Critical section:** A block of code that must not be executed by multiple threads simultaneously.

### Race Conditions in Privilege Escalation
- A classic Unix exploit pattern:
  1. A setuid program (runs as root) checks if a file is accessible to the calling user.
  2. Attacker replaces the file with a symlink to a privileged file between the check and the access.
  3. The program (running as root) now reads/writes the privileged file on the attacker's behalf.

### Defenses Against Race Conditions

#### Mutual Exclusion (Mutex)
- A synchronization primitive that ensures only one thread/process can access a resource at a time.
- A thread "locks" the mutex before accessing the resource and "unlocks" it when done.
- Other threads must wait for the mutex to be released.
- Eliminates the race condition by serializing access.

#### Semaphores
- A generalized form of mutex that can allow a defined number of concurrent accesses (not just one).
- Used to control access to a resource pool.

#### Atomic Operations
- Operations that complete in a single, indivisible step — cannot be interrupted mid-execution.
- Many CPU architectures provide atomic compare-and-swap (CAS) instructions.
- Used in lock-free programming to avoid race conditions without mutexes.

#### Secure Coding Practices
- **Minimize the window between check and use** — perform the check and use atomically when possible.
- Use **open-time access checks** instead of separate check-then-act sequences.
- For file operations: use file descriptors (which are bound at open time) rather than re-checking paths.
- In Unix: Use `open()` with `O_NOFOLLOW` to prevent symlink-based TOCTOU attacks.

#### Transactions in Databases
- Database transactions use **ACID properties** (Atomicity, Consistency, Isolation, Durability) to prevent race conditions in concurrent database access.
- **Isolation** ensures transactions don't interfere with each other.
- **Locking** and **optimistic concurrency control** prevent double-spend scenarios.

### Race Conditions in Security Software
- Ironic but documented: security software itself can have TOCTOU vulnerabilities.
- Example: Antivirus scans a file, determines it's safe, but malware replaces it with a malicious version in the brief window before the OS executes it.
- Known as a **TOCTOU bypass** against antivirus scanners.

## Why This Topic Matters
Race conditions, and TOCTOU specifically, are tested on Security+ as application vulnerabilities. The exam focuses on understanding the concept — what a race condition is, what TOCTOU means, and which defenses apply (mutex, atomic operations, proper coding). Questions may present a scenario where a check is separated from an action and ask you to identify the vulnerability type.
