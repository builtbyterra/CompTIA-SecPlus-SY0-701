# DNS Attacks
**Professor Messer – CompTIA Security+ SY0-701 – Objective 2.4**

## Overview
The Domain Name System (DNS) is the internet's phonebook — converting domain names to IP addresses. Because DNS is critical infrastructure used by virtually every internet communication, it is a frequent target for attackers. This video covers DNS attack techniques and defenses.

## Key Topics Covered

### DNS Fundamentals (Brief Review)
- DNS translates human-readable domain names (e.g., `google.com`) into IP addresses (e.g., `142.250.80.78`).
- **DNS hierarchy:** Root servers → TLD (Top-Level Domain) servers → Authoritative name servers → Recursive resolvers → Clients.
- DNS uses UDP port 53 (and TCP 53 for larger responses/zone transfers).
- DNS responses are cached for a period defined by the **TTL (Time to Live)** value.

### DNS Poisoning / DNS Cache Poisoning (DNS Spoofing)

#### What Is DNS Cache Poisoning?
- An attack that **injects malicious DNS records into a resolver's cache**.
- When a victim queries the poisoned resolver for a domain, they receive the attacker's fake IP instead of the legitimate one.
- Victim is redirected to an attacker-controlled server while thinking they're visiting the real site.

#### How It Works
1. Client asks recursive resolver: "What is the IP of `bank.com`?"
2. Recursive resolver queries the authoritative server.
3. **Attacker floods the resolver with forged DNS responses** before the legitimate response arrives.
4. Resolver accepts the forged response (especially if the attack guesses the correct transaction ID and port).
5. Malicious IP is stored in the resolver's cache.
6. All clients using that resolver are redirected to the attacker's server for the duration of the TTL.

#### Kaminsky Attack (2008)
- Dan Kaminsky discovered a serious DNS cache poisoning technique.
- Rather than waiting for a specific query, he could poison NS (name server) records for an entire domain zone.
- Patched through port randomization (making the source port unpredictable in addition to the transaction ID).

#### Defense Against DNS Poisoning
- **DNSSEC (DNS Security Extensions)** – Adds cryptographic signatures to DNS records. Resolvers verify signatures; forged records fail verification.
- **Source port randomization** – Makes transaction IDs harder to guess (Kaminsky patch).
- **DNS over HTTPS (DoH)** and **DNS over TLS (DoT)** – Encrypt DNS queries, preventing interception and manipulation.

### DNS Hijacking

#### What Is DNS Hijacking?
- Redirecting DNS queries to an attacker-controlled DNS server.
- The attacker controls the DNS responses and can redirect any domain.

#### Methods
- **Router compromise:** Change DNS settings on a router; all clients on the network use the attacker's DNS.
- **Malware:** Modify DNS settings on an individual system.
- **Registrar account compromise:** Take over the domain registrar account and change the authoritative name server settings.
- **BGP hijacking:** Advanced; reroute internet traffic at the routing level.
- **ISP-level DNS tampering:** ISP or government may redirect DNS queries (censorship or surveillance).

### DNS Amplification (DDoS)
- Use DNS to amplify DDoS attacks (covered in the DoS video).
- Attacker sends small DNS queries with spoofed source IP (victim); large responses sent to victim.
- Open recursive resolvers are exploited.
- **Defense:** Configure resolvers to only serve authorized clients; rate limiting; Response Rate Limiting (RRL).

### DNS Tunneling
- **Encoding data within DNS queries and responses** to create a covert communication channel.
- DNS traffic is allowed through most firewalls (it's required for internet connectivity).
- Attackers use DNS tunneling for:
  - **C2 communication** – Malware communicates with its C2 server through DNS queries, bypassing firewalls.
  - **Data exfiltration** – Exfiltrate data by encoding it in DNS query hostnames (e.g., `secretdata.attacker.com`).

#### How DNS Tunneling Works
- Data is encoded in the subdomain portion of DNS queries: `encodeddata.tunnel.attacker.com`
- The attacker controls the authoritative DNS server for `tunnel.attacker.com`.
- Queries are forwarded to the attacker's server, which decodes the data.
- Responses carry data back encoded in DNS TXT records or other record types.

#### Detection of DNS Tunneling
- **High DNS query volume** from a single host (unusual).
- **Long subdomain names** (encoding data makes subdomains very long).
- **Unusual DNS record types** (TXT, NULL, CNAME queries from clients).
- **DNS traffic to unusual domains.**
- **DNS inspection** by security tools (Zeek/Bro, Cisco Umbrella, Infoblox).

#### Defense Against DNS Tunneling
- DNS inspection at the firewall/proxy.
- Block or alert on anomalous DNS patterns.
- Restrict DNS to only trusted resolvers (block direct port 53 outbound to non-approved servers).
- Use a DNS firewall / RPZ (Response Policy Zone).

### DNS Zone Transfer Attacks
- **Zone transfer** – A mechanism for replicating DNS records from a primary to a secondary name server.
- If zone transfers are not restricted, an attacker can request a full zone transfer and receive a complete list of all hostnames and IPs for a domain.
- This provides a **comprehensive map of the organization's internal infrastructure** (essentially a free network reconnaissance report).
- **Defense:** Restrict zone transfers to known secondary name servers only (via ACLs on the DNS server).

### Fast Flux DNS
- Technique used by botnets and cybercriminals to rapidly change the IP addresses associated with a domain.
- DNS TTLs are very short; the IP changes every few seconds or minutes.
- Makes it very difficult to block or take down malicious infrastructure (C2 servers, phishing sites).
- The domain may resolve to a different IP from a pool of hundreds of compromised hosts each time.

### DNSSEC (DNS Security Extensions)
- Adds **digital signatures** to DNS records.
- Resolvers can verify that DNS responses came from the legitimate authoritative server and haven't been tampered with.
- **Does not encrypt DNS** — it authenticates.
- **Limitation:** Adds complexity; not universally deployed; doesn't protect against some attacks (e.g., DNS tunneling still works).
- Complementary to DoH/DoT (which provide encryption).

### Subdomain Takeover
- If a DNS record points to a cloud resource (e.g., an S3 bucket, Azure blob, GitHub Pages) that has been deleted, an attacker can register that resource.
- The DNS record still points to what looks like the legitimate domain but now resolves to attacker-controlled content.
- Used for phishing, cookie theft (if session cookies are scoped to the subdomain).
- **Defense:** Audit DNS records regularly; remove records for decommissioned resources.

## Why This Topic Matters
DNS attacks are heavily tested on Security+. Key exam concepts: DNS cache poisoning (fake records in the cache), DNSSEC (signed records to prevent poisoning), DNS hijacking, DNS tunneling (data exfiltration/C2 through DNS), zone transfers (reconnaissance via unrestricted zone transfer), and fast flux. Know how each attack works and the corresponding defense.
