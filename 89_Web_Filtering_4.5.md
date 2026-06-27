# Web Filtering
**Professor Messer – CompTIA Security+ SY0-701 – Objective 4.5**

## Overview
Web filtering controls which websites and web content users can access, protecting against malware delivery, phishing sites, and policy violations. This video covers web filtering technologies, content categorization, DNS-based filtering, URL filtering, and how these controls integrate into a defense-in-depth strategy.

## Key Topics Covered

### Why Web Filtering Matters
- The web is the primary malware delivery channel — drive-by downloads, phishing pages, malicious ads.
- Users visiting inappropriate or dangerous sites creates legal liability and security risk.
- Filtering enforces acceptable use policies.
- Reduces attack surface by blocking access to known-malicious infrastructure.
- Provides visibility into web traffic for security monitoring.

### Web Filtering Methods

#### URL Filtering
- Maintains a database of URLs categorized by content type and threat status.
- Blocks or allows based on URL reputation and category.
- **Categories examples:** Gambling, adult content, social media, streaming media, malware, phishing, peer-to-peer.
- Policies can: Block categories entirely, allow with warning, limit by time of day, allow for specific users/groups.
- **Limitation:** Category databases must be kept current; new malicious sites may not be categorized yet.

#### DNS Filtering
- Intercepts DNS queries and blocks resolution for malicious or prohibited domains.
- **How it works:** When a user queries a blocked domain, the DNS filter returns a blocked page IP instead of the real IP.
- **Advantages:** Operates at DNS layer — blocks before any HTTP connection is established; very low overhead.
- **Use cases:** Block malware C2 domains, phishing domains, DNS tunneling.
- **Examples:** Cisco Umbrella (OpenDNS), Cloudflare Gateway, Palo Alto DNS Security.
- **Limitation:** Only works if DNS queries go through the filter — encrypted DNS (DoH/DoT) can bypass network-level DNS filtering.

#### Content Inspection
- Inspects the actual content of web pages and downloads.
- Can detect malware in files being downloaded.
- More CPU intensive than URL or DNS filtering.
- Often integrated into NGFW or web proxy solutions.

#### SSL/TLS Inspection
- Web filtering is most effective when it can see encrypted HTTPS traffic.
- Requires SSL inspection (decrypt → inspect → re-encrypt).
- Without SSL inspection, filtering is limited to domain-level blocking.

### Web Proxy

#### Forward Proxy
- An intermediary between internal users and the internet.
- All web traffic passes through the proxy.
- **Functions:**
  - Content filtering and URL blocking.
  - Caching (reduce bandwidth; speed up repeated requests).
  - Authentication — require users to authenticate before browsing.
  - Logging — detailed record of all web traffic by user.
  - Malware scanning of downloads.
- **Explicit proxy:** Client is configured to send traffic to the proxy (browsers must be configured).
- **Transparent proxy:** Traffic is redirected to proxy without client configuration; common in enterprise networks.

#### Proxy Authentication
- Require users to log in before the proxy allows traffic.
- Ties web activity to specific users rather than just IP addresses.
- Integrate with Active Directory/LDAP for seamless authentication.

### Content Categorization

#### Reputation-Based Filtering
- Sites are assigned a reputation score based on:
  - Age of the domain (new = higher risk).
  - Historical malware hosting.
  - Geographic location of hosting.
  - Certificate status.
  - Association with known-bad infrastructure.
- Low-reputation sites are blocked or flagged.

#### Category-Based Filtering
- Sites classified by content type.
- Organization configures which categories are allowed/blocked for which user groups.
- **Example policy:** Block gambling for all users; allow social media only during lunch hours; block anonymizing proxies for all users.

### Acceptable Use Policy (AUP) Enforcement
- Web filtering is a technical enforcement mechanism for the organization's AUP.
- AUP defines what internet use is permitted on company networks and devices.
- Filters enforce: Prohibited content categories, bandwidth-intensive sites (streaming), personal use limits.
- Filtering logs provide evidence of policy violations.

### Agent-Based Filtering for Remote Users
- Traditional proxy-based filtering only works when users are on the corporate network.
- Remote and mobile users need filtering too.
- **Endpoint agent:** Software installed on the device that enforces filtering regardless of network.
- **Examples:** Cisco Umbrella Roaming Client, Zscaler Client Connector.
- DNS-over-HTTPS (DoH) routed through corporate infrastructure maintains filtering for remote users.

### Bypassing Web Filters
Attackers and users may attempt to bypass filters using:
- **VPN or proxy services:** Route traffic through an unfiltered third party.
- **Anonymizing proxies:** Tor, personal proxy servers.
- **DNS over HTTPS (DoH):** Bypasses DNS filtering by encrypting DNS queries to external resolvers.
- **Newly registered domains:** May not be categorized yet.

**Defenses against bypass:**
- Block known VPN and proxy services.
- Disable DoH in managed browsers; route all DNS through corporate resolver.
- Block categories for anonymizers and proxy avoidance.
- Monitor for large encrypted tunnel traffic.

### SASE (Secure Access Service Edge)
- Cloud-delivered security that combines networking and security functions.
- **Includes:** Web filtering, CASB, ZTNA (Zero Trust Network Access), SD-WAN, FWaaS (Firewall as a Service).
- Provides consistent web filtering policy regardless of user location (office, home, mobile).
- **Examples:** Zscaler Internet Access (ZIA), Palo Alto Prisma Access, Netskope.

## Why This Topic Matters
Web filtering is tested on Security+ as part of network security controls. Key exam concepts: URL filtering vs. DNS filtering (know the difference), forward proxy for content control and caching, SSL inspection necessity for filtering HTTPS traffic, content categorization for AUP enforcement, and agent-based filtering for remote users. Understand how DNS-based filtering works and why encrypted DNS (DoH) can undermine it.
