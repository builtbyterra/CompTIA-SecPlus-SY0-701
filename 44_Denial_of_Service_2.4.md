# Denial of Service
**Professor Messer – CompTIA Security+ SY0-701 – Objective 2.4**

## Overview
Denial of Service (DoS) attacks aim to make a system, service, or network unavailable to legitimate users by overwhelming resources or exploiting vulnerabilities. This video covers DoS and DDoS attack types, amplification techniques, and organizational defenses.

## Key Topics Covered

### What Is a Denial of Service (DoS) Attack?
- An attack that attempts to **make a resource unavailable** to legitimate users.
- Targets the **Availability** pillar of the CIA Triad.
- Can target: web servers, networks, DNS, email servers, applications.
- **How:** Overwhelming resources (bandwidth, CPU, memory, connections) or exploiting a vulnerability that crashes the service.

### Distributed Denial of Service (DDoS)
- DoS from **multiple sources simultaneously** — usually a botnet.
- Far harder to defend against than single-source DoS — can't just block one IP.
- Hundreds of thousands to millions of compromised devices (bots) flood the target.
- **Volume:** Large DDoS attacks can generate terabits per second (Tbps) of traffic.
- **Notable examples:** 2016 Mirai botnet attack on Dyn DNS (took down Twitter, Netflix, Reddit); 2023 Google Cloud DDoS (largest ever recorded at 398 million requests/sec).

### Types of DoS/DDoS Attacks

#### Volumetric Attacks (Bandwidth-Based)
- Goal: **Saturate the victim's bandwidth** so no legitimate traffic can get through.
- **UDP Flood:** Attacker sends massive amounts of UDP packets to random ports; target sends back ICMP "port unreachable" messages; resources exhausted.
- **ICMP Flood (Ping Flood):** Flood target with ICMP Echo Requests; target wastes resources responding.
- **DNS Amplification:** See below.

#### Protocol Attacks (Connection/Resource Exhaustion)
- Exploit weaknesses in layer 3/4 protocols to consume server resources.

##### SYN Flood
- Exploits the TCP three-way handshake.
- Attacker sends many SYN packets with spoofed source IPs.
- Server responds with SYN-ACK and waits for ACK that never comes.
- Server maintains half-open connections until they time out.
- Connection table fills up → legitimate connections refused.
- **Defense:** SYN cookies, rate limiting, firewall rules.

#### Application Layer Attacks (Layer 7)
- Target specific applications rather than network bandwidth.
- Harder to detect — traffic looks legitimate.
- **HTTP Flood:** Attacker sends massive numbers of seemingly legitimate HTTP GET/POST requests.
- **Slowloris:** Opens many connections to a web server and keeps them open by sending partial HTTP headers very slowly; server holds all connections open, exhausting the connection pool.
- **ReDoS (Regular Expression DoS):** Exploits pathological regex patterns in applications that cause exponential processing time.

### Amplification Attacks
- Attacker sends a small request (with spoofed source IP = victim's IP) to a public server that generates a much larger response.
- The massive response is sent to the victim (who never requested it).
- **Amplification factor** = response size / request size.

#### DNS Amplification
- Send a small DNS query to open DNS resolvers; receive a large response (e.g., DNS EDNS0 allows large responses).
- Amplification factor: up to 70x.
- **Defense:** Configure DNS resolvers to only respond to authorized clients; rate limiting.

#### NTP Amplification
- Abuse NTP `monlist` command — returns a list of the last 600 clients; large response from a small request.
- Amplification factor: up to 556x.
- **Defense:** Disable `monlist` on NTP servers; NTP rate limiting.

#### SSDP Amplification
- Simple Service Discovery Protocol (used by UPnP).
- Amplification factor: up to 30x.

### DoS via Vulnerability Exploitation
- Some DoS attacks don't require floods — just one cleverly crafted packet.
- **Ping of Death:** Send an oversized ICMP packet; causes buffer overflow and crash (historical; largely patched).
- **Teardrop Attack:** Send fragmented packets with overlapping offsets; reassembly causes a crash (historical).
- **Land Attack:** Send a packet with the same IP and port as source and destination; causes systems to loop until crash (historical).
- Modern equivalents exist — vulnerabilities in specific OS networking stacks.

### Permanent DoS (PDoS) / Phlashing
- Attacks that permanently damage hardware by flashing corrupted firmware.
- Requires physical access or the ability to deliver a malicious firmware update.
- Result: Hardware bricked — cannot be recovered without physical replacement.

### DDoS-for-Hire (Booter/Stresser Services)
- Criminal services that allow anyone to pay for DDoS attacks on targets.
- Low barrier to entry — anyone with money can launch DDoS attacks.
- Used against gaming servers, competitors, or targets of hacktivism.

### Defenses Against DoS/DDoS

#### For Organizations
- **Rate limiting** – Limit the number of requests from a single source.
- **Traffic scrubbing / DDoS mitigation services** – Route all traffic through a scrubbing center that filters attack traffic (Cloudflare, Akamai, AWS Shield).
- **Content Delivery Networks (CDN)** – Distribute traffic across many servers; absorbs volumetric attacks.
- **Anycast routing** – Distribute attack traffic across a global network of scrubbing nodes.
- **Firewall rules** – Block known attack patterns and obviously spoofed traffic.
- **IDS/IPS** – Detect and drop attack traffic.
- **Blackhole routing / null routing** – Route attack traffic to a null interface (drops packets); protects the rest of the network but sacrifices the targeted IP.
- **Upstream ISP filtering** – Work with ISP to filter attack traffic before it reaches your network.
- **Overprovisioning bandwidth** – More bandwidth = harder to saturate (expensive but helps against small attacks).
- **SYN cookies** – Defense against SYN flood; server generates a cryptographic SYN-ACK without keeping state.

## Why This Topic Matters
DoS/DDoS attacks directly target availability — a core CIA Triad property. Security+ tests: the difference between DoS and DDoS, volumetric vs. protocol vs. application layer attacks, how amplification works, the SYN flood mechanism, and appropriate defenses. Expect scenario questions about which attack type is described and which defense is most appropriate.
