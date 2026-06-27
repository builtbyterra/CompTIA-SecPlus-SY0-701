# Secure Protocols
**Professor Messer – CompTIA Security+ SY0-701 – Objective 4.5**

## Overview
Many legacy network protocols transmit data in cleartext, making them vulnerable to eavesdropping and interception. This video covers which protocols are insecure, their secure replacements, and the ports and use cases for each. Understanding which protocols to use — and which to avoid — is fundamental to network security.

## Key Topics Covered

### Why Protocol Security Matters
- Cleartext protocols transmit data that can be captured by anyone with network access.
- Attackers on the same network segment (or with access to network infrastructure) can read credentials, session data, and sensitive information.
- **Man-in-the-middle attacks** exploit cleartext protocols to intercept and modify traffic.
- Replacing insecure protocols with their encrypted equivalents is a foundational hardening step.

### Remote Access Protocols

#### Telnet → SSH
| Feature | Telnet | SSH |
|---|---|---|
| Port | TCP 23 | TCP 22 |
| Encryption | None (cleartext) | Encrypted |
| Authentication | Username/password in cleartext | Password or public key |
| Status | **Never use** | **Use always** |

- **SSH (Secure Shell):** Provides encrypted remote terminal access, file transfer (SCP/SFTP), and port forwarding.
- SSH key-based authentication is more secure than password — use it.
- SSH hardening: Disable password auth, disable root login, limit allowed users.

#### RDP (Remote Desktop Protocol)
- Port: TCP 3389.
- Built-in encryption in modern versions (TLS).
- **Security concerns:** Often targeted for brute force; exposed RDP is a common initial access vector.
- **Mitigations:** Require NLA (Network Level Authentication); use VPN before RDP; restrict port 3389 at the firewall; use strong passwords and MFA.

### File Transfer Protocols

#### FTP → FTPS or SFTP
| Protocol | Port | Encryption | Notes |
|---|---|---|---|
| FTP | TCP 20/21 | None (cleartext) | Never use for sensitive data |
| FTPS | TCP 990 (implicit) / 21 (explicit) | TLS | FTP with TLS/SSL |
| SFTP | TCP 22 | SSH | File transfer over SSH — different from FTPS |

- **FTPS:** FTP secured with TLS. Two modes: Explicit (starts cleartext, upgrades to TLS) and Implicit (starts encrypted on port 990).
- **SFTP:** Uses SSH protocol entirely — not FTP at all, just shares the name. Simpler firewall traversal (single port).
- **SCP (Secure Copy Protocol):** Also uses SSH; simpler than SFTP; good for scripted file copies.

### Email Protocols

#### Email Transmission (Server to Server)
- **SMTP:** Port 25 (cleartext server-to-server) or port 587 (with STARTTLS for client submission).
- **SMTPS:** Port 465 — SMTP over TLS (implicit TLS).
- Modern email servers should enforce TLS for server-to-server transmission.

#### Email Retrieval (Client to Server)
| Protocol | Cleartext Port | Encrypted Port | Encryption |
|---|---|---|---|
| POP3 | 110 | 995 | TLS |
| IMAP | 143 | 993 | TLS |

- Always use the TLS/encrypted port variants (995, 993).
- POP3 downloads and deletes mail; IMAP keeps mail on server (syncs).

### Web Protocols

#### HTTP → HTTPS
| Protocol | Port | Encryption |
|---|---|---|
| HTTP | TCP 80 | None |
| HTTPS | TCP 443 | TLS |

- **HTTPS = HTTP over TLS.** All web traffic containing any sensitive data must use HTTPS.
- **HSTS (HTTP Strict Transport Security):** Browser policy that forces HTTPS for a domain even if user types HTTP.
- Modern browsers mark HTTP sites as "Not Secure."

### DNS Security

#### Standard DNS → DNS over HTTPS (DoH) / DNS over TLS (DoT)
- Standard DNS (port 53 UDP/TCP): Queries are cleartext — can be intercepted and spoofed.
- **DNSSEC:** Adds digital signatures to DNS records to prevent spoofing; does not encrypt queries.
- **DoH (DNS over HTTPS):** Encrypts DNS queries inside HTTPS (port 443). Hides DNS queries from network observers but can bypass network-level DNS filtering.
- **DoT (DNS over TLS):** Encrypts DNS queries using TLS (port 853). More detectable than DoH.

### Network Management Protocols

#### SNMP (Simple Network Management Protocol)
| Version | Security |
|---|---|
| SNMPv1 | Community string in cleartext — never use |
| SNMPv2c | Community string in cleartext — avoid |
| SNMPv3 | Authentication (HMAC) + Encryption (AES/DES) — use this |

- SNMPv3 provides authentication and encryption — the only version appropriate for production.
- Community strings in SNMPv1/v2 act like passwords but are sent in cleartext.

#### TFTP (Trivial File Transfer Protocol)
- Port: UDP 69.
- No authentication, no encryption.
- Used for: Booting network devices, transferring configuration files.
- **Never use on untrusted networks.** Restrict to management VLANs.

### Directory Services

#### LDAP → LDAPS
| Protocol | Port | Encryption |
|---|---|---|
| LDAP | TCP 389 | None |
| LDAPS | TCP 636 | TLS |
| LDAP + StartTLS | TCP 389 | TLS (after negotiation) |

- LDAP is used for directory queries (Active Directory, OpenLDAP).
- Always use LDAPS or LDAP with StartTLS to encrypt directory traffic.
- Cleartext LDAP exposes credentials during bind (authentication) operations.

### Time Protocol

#### NTP (Network Time Protocol)
- Port: UDP 123.
- Accurate time is critical for: Log correlation, certificate validation, Kerberos authentication (5-minute clock skew tolerance).
- **NTPv4** improves security; **NTS (Network Time Security)** adds authentication and encryption.
- Attackers can manipulate time to cause certificate errors, log confusion, Kerberos failures.

### VPN Protocols

#### IPsec
- Operates at Layer 3 (network layer).
- **Transport mode:** Encrypts only the payload; original IP header preserved. Used for host-to-host.
- **Tunnel mode:** Encrypts the entire original packet; new IP header added. Used for VPNs.
- Protocols: AH (Authentication Header) for integrity; ESP (Encapsulating Security Payload) for encryption + integrity.
- **IKEv2 (Internet Key Exchange version 2):** Used to negotiate IPsec security associations.

#### TLS/SSL VPN
- VPN over HTTPS (port 443 TCP).
- Works through firewalls and NAT more easily than IPsec.
- **OpenVPN:** Open-source; uses TLS; widely deployed.
- **SSL VPN:** Browser-based or client-based; clientless options for web applications.

### Protocol Security Summary

| Insecure Protocol | Secure Replacement | Port Change |
|---|---|---|
| Telnet (23) | SSH (22) | Different port |
| FTP (21) | SFTP (22) or FTPS (990/21) | Different protocol/port |
| HTTP (80) | HTTPS (443) | Different port |
| SMTP cleartext | SMTPS (465) or SMTP+TLS (587) | Different port |
| POP3 (110) | POP3S (995) | Different port |
| IMAP (143) | IMAPS (993) | Different port |
| LDAP (389) | LDAPS (636) | Different port |
| SNMPv1/v2 | SNMPv3 | Same port (161), different version |
| DNS (53) | DoH (443) or DoT (853) | Different port |

## Why This Topic Matters
Secure protocols are heavily tested on Security+. Key exam concepts: know the insecure protocol, its secure replacement, and the ports for each. The most commonly tested: Telnet→SSH (23→22), FTP→SFTP/FTPS (21→22/990), HTTP→HTTPS (80→443), SMTP/POP3/IMAP secure ports (587/465, 995, 993), SNMPv1/v2→SNMPv3, LDAP→LDAPS (389→636). Scenario questions will ask: "Which protocol should be disabled/replaced?" or "Which port should be blocked?"
