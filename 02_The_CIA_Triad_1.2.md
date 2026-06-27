# The CIA Triad
**Professor Messer – CompTIA Security+ SY0-701 – Objective 1.2**

## Overview
The CIA Triad is the cornerstone model of information security. It defines the three fundamental goals that all security programs are built to protect: Confidentiality, Integrity, and Availability. Every security decision, control, and policy can be mapped back to one or more of these principles.

## Key Topics Covered

### Confidentiality
Ensuring that information is accessible only to those who are authorized to access it.

- **Goal:** Prevent unauthorized disclosure of data.
- **Threats to confidentiality:** Eavesdropping, man-in-the-middle attacks, data breaches, social engineering, shoulder surfing.
- **Controls:** Encryption (data in transit and at rest), access controls, authentication, need-to-know policies, data classification.
- **Example:** Encrypting a file so only the intended recipient can read it.

### Integrity
Ensuring that data is accurate, complete, and has not been altered in an unauthorized manner.

- **Goal:** Prevent unauthorized modification of data (whether accidental or malicious).
- **Threats to integrity:** Malware, insider threats, man-in-the-middle attacks, database corruption, unauthorized edits.
- **Controls:** Hashing (MD5, SHA-256), digital signatures, checksums, file integrity monitoring, version control.
- **Example:** A hash value attached to a downloaded file lets you verify it was not tampered with during transit.

### Availability
Ensuring that systems, applications, and data are accessible to authorized users when needed.

- **Goal:** Prevent disruption of access to resources.
- **Threats to availability:** Denial-of-Service (DoS) attacks, ransomware, hardware failure, natural disasters, power outages.
- **Controls:** Redundancy, failover systems, backups, UPS (Uninterruptible Power Supplies), load balancing, disaster recovery plans.
- **Example:** A web server cluster with load balancing ensures the site stays up even if one server fails.

### Balancing the Triad
The three goals often create tension with each other:
- **More confidentiality** (e.g., heavy encryption, strict access) can reduce **availability** (e.g., slower access, more friction).
- **More availability** (e.g., open access) can reduce **confidentiality**.
- Security professionals must find the right balance based on the organization's risk tolerance and business needs.

### Beyond the Triad – Additional Concepts
Some models extend the CIA Triad with additional properties:
- **Non-repudiation** – Ensuring a party cannot deny an action they took (covered separately in 1.2).
- **Authentication** – Verifying identity before granting access.
- **Authorization** – Determining what an authenticated user is allowed to do.

## Why This Topic Matters
The CIA Triad appears throughout the entire Security+ exam. Nearly every scenario question can be analyzed through the lens of which CIA property is at risk and which control addresses it. It is the single most fundamental concept in information security.
