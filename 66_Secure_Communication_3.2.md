# Secure Communication
**Professor Messer – CompTIA Security+ SY0-701 – Objective 3.2**

## Overview
Secure communication protocols protect data in transit from interception, tampering, and forgery. This video covers VPNs, TLS, SSH, and other secure communication technologies — how they work, when to use each, and how they protect communications.

## Key Topics Covered

### VPN (Virtual Private Network)

#### What Is a VPN?
- Creates an **encrypted tunnel** over an untrusted network (typically the internet).
- Makes remote resources appear as if they're on the local network.
- Provides confidentiality, integrity, and sometimes authentication for network communications.

#### VPN Types by Deployment

##### Remote Access VPN
- Individual users connect to the corporate network over the internet.
- User's device establishes an encrypted tunnel to a VPN concentrator.
- After authentication, the user has access to internal network resources.
- **Use case:** Remote workers, traveling employees, secure access from home.

##### Site-to-Site VPN
- Connects two entire networks over the internet.
- No individual user authentication — the tunnel is always up between two endpoints (VPN gateways).
- **Use case:** Connecting branch offices to headquarters; connecting on-premises to cloud.

##### Client-to-Site (Same as Remote Access)
- Also called "host-to-site" — individual host to a network.

#### VPN Protocols

##### IPsec (Internet Protocol Security)
- **Most common enterprise VPN protocol.**
- Operates at Layer 3 (Network Layer).
- **Two modes:**
  - **Transport mode:** Encrypts only the payload; IP header is unchanged. Used between hosts.
  - **Tunnel mode:** Encrypts the entire original packet (including IP header); adds new IP header. Used for site-to-site VPN.
- **Two protocols:**
  - **AH (Authentication Header):** Provides authentication and integrity but NOT confidentiality (no encryption).
  - **ESP (Encapsulating Security Payload):** Provides authentication, integrity, AND confidentiality (encryption). Most commonly used.
- **IKE (Internet Key Exchange):** Used to establish and manage IPsec security associations (SAs) and key exchange.

##### SSL/TLS VPN
- Uses TLS (formerly SSL) to create a VPN tunnel.
- **Advantage:** Works through most firewalls and proxies (uses standard HTTPS port 443).
- Client connects via a web browser or lightweight VPN client.
- **Examples:** Cisco AnyConnect, OpenVPN, WireGuard.
- **No special firewall rules** needed to allow client access (443 is almost always open).

##### WireGuard
- Modern, lightweight VPN protocol.
- Simpler code base than OpenVPN or IPsec (easier to audit for security bugs).
- Uses state-of-the-art cryptography (ChaCha20, Curve25519).
- Very fast and efficient.
- Growing adoption as an alternative to OpenVPN and IPsec.

#### Split Tunneling vs. Full Tunneling
- **Full tunnel:** ALL traffic from the VPN client goes through the encrypted tunnel (including internet browsing). Most secure; internet traffic is inspected by corporate security tools.
- **Split tunnel:** Only traffic destined for corporate resources goes through the VPN tunnel; other internet traffic goes direct. Better performance; less bandwidth; but internet traffic bypasses corporate security controls.

### TLS (Transport Layer Security)

#### What Is TLS?
- Cryptographic protocol that provides secure communication over a network.
- Provides: **Confidentiality** (encryption), **Integrity** (MAC/HMAC), **Authentication** (certificates).
- Used in HTTPS, FTPS, SMTPS, secure email, VoIP.
- Successor to SSL (SSL is deprecated — do not use).

#### TLS Handshake (Simplified)
1. Client sends ClientHello (supported TLS version, cipher suites, nonce).
2. Server sends ServerHello (chosen cipher suite) + Certificate.
3. Client verifies server certificate.
4. Key exchange (ECDHE/DHE — generates shared secret).
5. Both parties derive session keys from the shared secret.
6. Encrypted communication begins.

#### TLS Versions
- **TLS 1.0 / 1.1:** Deprecated — vulnerable to BEAST, POODLE (in SSLv3 fallback).
- **TLS 1.2:** Current minimum acceptable version; widely deployed.
- **TLS 1.3:** Latest standard; removes weak cipher suites; requires PFS (ephemeral key exchange); faster handshake. Recommended for all new deployments.

#### SSL vs. TLS
- SSL (Secure Sockets Layer) was the predecessor to TLS. All versions of SSL are deprecated.
- In practice, "SSL certificate" refers to a TLS certificate — the term SSL is commonly misused to mean TLS.
- Exam: SSL is insecure and deprecated; TLS (especially 1.3) is current.

### SSH (Secure Shell)

#### What Is SSH?
- Cryptographic protocol for secure remote administration and file transfer.
- Replaces insecure protocols: Telnet, rsh, rlogin, rcp.
- Operates on TCP port 22.
- Provides: Encrypted channel, server authentication, optional client authentication.

#### SSH Features
- **Remote command execution:** Securely run commands on a remote system.
- **Secure file transfer:** SFTP (SSH File Transfer Protocol) and SCP (Secure Copy).
- **Port forwarding (SSH tunneling):** Forward other protocols through an SSH tunnel.
  - **Local forwarding:** Forward a local port to a remote service through SSH.
  - **Remote forwarding:** Forward a remote port back to the local machine.
  - **Dynamic forwarding (SOCKS proxy):** Create an encrypted proxy for arbitrary traffic.

#### SSH Authentication Methods
- **Password authentication:** Simple but vulnerable to brute force.
- **Public key authentication:** Client presents a private key; server verifies against stored public key. More secure than passwords; enables passwordless login.
- **Certificate-based:** Uses SSH certificates signed by an SSH CA. Manages trust at scale.

### HTTPS (HTTP over TLS)
- Standard web browsing protocol secured with TLS.
- All data between browser and server is encrypted and authenticated.
- **Port 443** (vs. HTTP on port 80).
- HSTS (HTTP Strict Transport Security) forces browsers to only use HTTPS for a domain.

### Email Security Protocols
- **SMTPS:** SMTP over TLS (port 465 or STARTTLS on port 587).
- **IMAPS:** IMAP over TLS (port 993).
- **POP3S:** POP3 over TLS (port 995).
- **S/MIME:** Email message-level encryption and signing (not just transport encryption).
- **PGP/GPG:** End-to-end email encryption.

### RDP (Remote Desktop Protocol)
- Microsoft's protocol for remote desktop sessions.
- **Port 3389** (default).
- **Security concerns:** Frequently targeted by brute-force attacks; exposed RDP on the internet is a major risk.
- **Defenses:** NLA (Network Level Authentication), strong passwords, MFA, VPN (don't expose RDP directly to internet), change default port (minor obfuscation).

### FTPS and SFTP

#### FTPS (FTP Secure)
- FTP over TLS.
- Two modes: Explicit FTPS (STARTTLS) and Implicit FTPS.
- Still uses FTP's dual-channel architecture (control + data ports).

#### SFTP (SSH File Transfer Protocol)
- File transfer over SSH — NOT "FTP over SSH."
- Single channel; simpler to firewall.
- More commonly used than FTPS in modern environments.
- **Port 22** (same as SSH).

## Why This Topic Matters
Secure communication protocols are fundamental Security+ knowledge. Key exam concepts: IPsec modes (transport vs. tunnel) and protocols (AH vs. ESP), TLS versions (1.0/1.1 deprecated; 1.3 recommended), SSH vs. Telnet (SSH is secure; Telnet is cleartext), split vs. full tunnel VPN, FTPS vs. SFTP distinction, and how VPN types (remote access vs. site-to-site) differ. Expect questions that ask which protocol provides which security property or which protocol should replace an insecure one.
