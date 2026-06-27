# Intrusion Prevention
**Professor Messer – CompTIA Security+ SY0-701 – Objective 3.2**

## Overview
Intrusion Detection Systems (IDS) and Intrusion Prevention Systems (IPS) are critical network security controls that monitor traffic for malicious activity. This video covers how IDS/IPS work, their detection methods, deployment modes, and the difference between detection and prevention.

## Key Topics Covered

### IDS vs. IPS

#### IDS (Intrusion Detection System)
- **Passively monitors** network traffic or host activity for suspicious patterns.
- **Alerts** security personnel when suspicious activity is detected.
- **Does NOT block traffic** — it observes and reports.
- Like a smoke detector — it alerts you but doesn't put out the fire.
- **Lower risk:** A misconfigured IDS won't block legitimate traffic.
- **Deployment:** Out-of-band; receives a copy of traffic (via SPAN port or tap).

#### IPS (Intrusion Prevention System)
- **Actively monitors AND can block** malicious traffic.
- Inline with traffic — all traffic passes through the IPS.
- Can drop malicious packets, reset connections, block IPs.
- Like a sprinkler system — it alerts AND responds.
- **Higher risk:** A misconfigured IPS can block legitimate traffic (false positives cause outages).
- **Deployment:** Inline between network segments.

#### Combining IDS and IPS
- Deploy IPS at critical chokepoints (internet edge, DMZ boundary).
- Deploy IDS out-of-band for additional monitoring and visibility.
- Many modern systems are "IDS/IPS" capable and can operate in either mode.

### IDS/IPS Detection Methods

#### Signature-Based Detection (Pattern Matching)
- Compares traffic against a database of known attack signatures (byte sequences, patterns).
- Very fast and accurate for known attacks.
- **Low false positive rate** for signatures matched exactly.
- **Limitation:** Cannot detect new/unknown attacks (zero-days) — no signature exists.
- **Requires regular signature updates** — like antivirus.
- **Example:** Detect the EternalBlue exploit by matching the specific SMB byte pattern.

#### Anomaly-Based Detection (Behavioral / Statistical)
- Establishes a baseline of "normal" network behavior.
- Alerts when activity deviates significantly from the baseline.
- **Can detect zero-days** and novel attacks — any unusual behavior triggers an alert.
- **Higher false positive rate** — legitimate but unusual activity may trigger alerts.
- Requires a learning period to establish an accurate baseline.
- **Example:** Alert if a host that normally sends 100MB/day suddenly sends 10GB in one hour.

#### Heuristic-Based Detection
- Uses rules and algorithms to identify suspicious patterns (without requiring exact signature match).
- More flexible than signature-based; can catch variants of known attacks.
- Between signature-based (low FP) and anomaly-based (high FP) in terms of false positive rate.

#### Protocol Analysis
- Verifies that traffic conforms to protocol specifications.
- Detects protocol abuse, tunneling, and malformed packets used in exploits.
- Example: An HTTP packet with an anomalous user-agent or malformed headers.

### IDS/IPS Deployment Modes

#### Network-Based IDS/IPS (NIDS/NIPS)
- Monitors network traffic at a chokepoint.
- Sees traffic flowing between segments.
- **NIDS:** Connected to a SPAN port or tap — sees a copy of traffic.
- **NIPS:** Inline between segments — all traffic passes through it.
- **Blind spot:** Cannot inspect encrypted traffic (unless TLS inspection is implemented).

#### Host-Based IDS/IPS (HIDS/HIPS)
- Software installed on individual hosts.
- Monitors system calls, process behavior, file system changes, and registry activity.
- Can see traffic after decryption (since it runs on the host).
- Provides visibility into the endpoint beyond what network-based systems can see.
- **Examples:** OSSEC, Tripwire, Windows Defender (HIPS component), many EDR solutions.

#### Wireless IDS/IPS (WIDS/WIPS)
- Monitors wireless network traffic for rogue access points, deauthentication attacks, and wireless protocol anomalies.
- Dedicated sensors deployed to monitor wireless spectrum.

### IDS/IPS Performance Considerations

#### False Positives
- Legitimate traffic incorrectly identified as malicious.
- In IDS: Generates unnecessary alerts; alert fatigue.
- In IPS: **Blocks legitimate traffic** — can cause outages.
- Require tuning to reduce false positives.

#### False Negatives
- Malicious traffic not detected.
- Missing an attack.
- The fundamental limitation of signature-based detection against unknown attacks.

#### Alert Fatigue
- Too many alerts overwhelms security analysts; real attacks are missed.
- Caused by: too many false positives, poorly tuned rules, or inadequate analyst staffing.
- Mitigated by: SIEM with correlation rules (reduce noise), proper IDS tuning, prioritization.

### TLS Inspection (SSL Inspection)
- **Problem:** IDS/IPS cannot inspect encrypted TLS traffic — malware can hide in HTTPS.
- **Solution:** TLS inspection (SSL inspection / TLS decryption):
  1. The IPS/proxy decrypts the TLS traffic using a trusted CA cert installed on endpoints.
  2. Inspects the plaintext.
  3. Re-encrypts and forwards to the destination.
- **Privacy consideration:** The organization can read all encrypted communications passing through the proxy.
- Requires installing a corporate CA certificate on all managed endpoints.
- **Use with care:** Cannot inspect traffic from non-managed devices; some services (certificate pinning) may break.

### Unified Threat Management (UTM)
- An all-in-one security appliance combining multiple security functions:
  - Firewall
  - IDS/IPS
  - VPN
  - Anti-spam
  - Web filtering
  - Antivirus
  - DLP
- **Pros:** Simplified management; single vendor; cost-effective for small/medium organizations.
- **Cons:** Single point of failure; may not be as performant as dedicated appliances; "jack of all trades, master of none."

### NGFW (Next-Generation Firewall)
- Traditional firewalls operate at Layer 3/4 (IP and port).
- **NGFW adds:**
  - Layer 7 (application-layer) inspection — identify applications regardless of port.
  - IDS/IPS capabilities.
  - TLS inspection.
  - User identity awareness (integrate with Active Directory).
  - Threat intelligence integration.
- **Examples:** Palo Alto Networks, Fortinet FortiGate, Cisco Firepower, Check Point.

## Why This Topic Matters
IDS vs. IPS is a critical Security+ distinction: IDS alerts but doesn't block; IPS blocks but can cause false-positive outages. Know detection methods: signature (known attacks, low FP), anomaly (unknown attacks, high FP), heuristic (middle ground). Know deployment modes: network-based vs. host-based, and inline vs. out-of-band. The exam also tests understanding of TLS inspection trade-offs and what NGFWs add over traditional firewalls.
