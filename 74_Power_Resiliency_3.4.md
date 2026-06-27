# Power Resiliency
**Professor Messer – CompTIA Security+ SY0-701 – Objective 3.4**

## Overview
Power failures are a leading cause of system downtime. Power resiliency ensures that critical systems remain operational during power disruptions through redundant power infrastructure, battery backup, and generators. This video covers UPS systems, generators, and best practices for power resiliency in data centers and enterprise environments.

## Key Topics Covered

### Why Power Resiliency Matters
- Power failures cause immediate, unplanned downtime.
- Unclean power shutdowns can corrupt data (especially databases).
- Modern data centers are designed with multiple layers of power protection.
- Even brief power quality issues (spikes, sags, surges) can damage sensitive electronics.

### Power Threats

#### Outage
- Complete loss of power.
- Caused by: utility failure, blown transformers, natural disasters, facility wiring faults.

#### Power Sag / Undervoltage (Brownout)
- Temporary drop in voltage below normal levels.
- Causes: Heavy electrical load, utility issues.
- Can cause hardware to behave unpredictably or shut down.

#### Power Surge / Overvoltage
- Temporary spike in voltage above normal levels.
- Can damage or destroy electronic components.
- Causes: Lightning strikes, utility switching events.

#### Spike
- Very brief, extremely high voltage pulse.
- Often associated with lightning nearby.
- Can destroy unprotected equipment instantly.

#### Noise (EMI/RFI)
- Electromagnetic or radio frequency interference on power lines.
- Can cause data corruption or erratic system behavior.
- Caused by: Motors, fluorescent lights, industrial equipment.

#### Frequency Variation
- Variation in power frequency (60 Hz in North America, 50 Hz in Europe).
- Can affect equipment sensitive to power frequency.

### Power Protection Equipment

#### Surge Protector
- Absorbs power surges/spikes using metal oxide varistors (MOVs) or similar components.
- **Basic protection** — not sufficient for server-grade equipment.
- MOVs degrade after absorbing surges — effectiveness decreases over time.
- **Does NOT provide battery backup.**

#### Line Conditioner / Power Conditioner
- Regulates power quality — smooths out sags, surges, and noise.
- Provides cleaner, more consistent power.
- Does not provide battery backup or backup during outages.
- Used for sensitive equipment in environments with poor power quality.

#### UPS (Uninterruptible Power Supply)
- **Provides battery power during an outage or power quality event.**
- Keeps connected equipment running while the generator starts or power is restored.
- Also conditions power — protects against surges, sags, noise.

##### UPS Types

**Offline (Standby) UPS:**
- Equipment runs on utility power; UPS switches to battery when power fails.
- Brief transfer time (~milliseconds) — most servers tolerate this.
- Less expensive; basic protection.

**Line-Interactive UPS:**
- Actively regulates voltage without switching to battery (handles sags/surges without battery drain).
- Only switches to battery during a full outage.
- Best for environments with frequent power quality issues.

**Online (Double-Conversion) UPS:**
- Equipment always runs from the UPS inverter; utility power constantly charges the battery.
- **Zero transfer time** — no interruption during power failure.
- Best power quality protection; most expensive.
- Required for extremely sensitive equipment (medical, financial, critical servers).

##### UPS Specifications
- **VA (Volt-Ampere) rating:** Apparent power; determines what loads can be connected.
- **Watts:** Actual power consumption; always lower than VA.
- **Runtime:** How long the UPS can power connected equipment on battery alone.
- **Scalability:** Modular UPS systems allow adding battery packs to extend runtime.

#### Generator
- Provides power during extended outages (hours to days).
- Runs on diesel, natural gas, or propane.
- **Generator start time:** Typically 10-30 seconds — UPS bridges the gap.
- **Automatic Transfer Switch (ATS):** Automatically detects power failure and switches to generator power.
- **Fuel storage:** Must have sufficient fuel on-site for the expected outage duration + supply chain delays.
- **Load testing:** Generators must be regularly tested under load (not just started — actually powered equipment from them) to ensure reliability.
- **Periodic maintenance:** Oil changes, load bank testing, battery checks.

#### PDU (Power Distribution Unit)
- Distributes power from UPS or generator to equipment in a rack.
- **Managed PDUs:** Monitor power consumption per outlet; control individual outlets remotely; detect failures.
- **Metered PDUs:** Show real-time current draw.

### Data Center Power Resiliency Architecture

#### Redundant Power Feeds
- Data centers typically receive power from **two separate utility substations**.
- Servers have **dual power supplies** — each connected to a separate power feed (A-side and B-side).
- If one utility feed fails, the other takes over; neither power supply is a single point of failure.

#### N+1 Redundancy
- N = number of power components needed to support the full load.
- N+1 = one extra component for redundancy.
- **Example:** If 4 UPS units can handle the full load, have 5 — if one fails, the others handle everything.

#### 2N Redundancy
- Fully duplicated power infrastructure — everything doubled.
- Most resilient; most expensive.
- Used in Tier 4 data centers.

### Data Center Tier Classification (Uptime Institute)
- **Tier 1:** 99.671% uptime; no redundancy; ~28 hours downtime/year.
- **Tier 2:** 99.741% uptime; partial redundancy; ~22 hours downtime/year.
- **Tier 3:** 99.982% uptime; N+1 redundancy; ~1.6 hours downtime/year; concurrently maintainable.
- **Tier 4:** 99.995% uptime; 2N redundancy; ~26 minutes downtime/year; fault tolerant.

### Environmental Controls Relationship
- Power resiliency ties closely to cooling — data center cooling systems also require power.
- HVAC systems must also have UPS/generator support.
- If power to cooling is lost, hardware temperature rises within minutes; servers will shut down to prevent damage.

## Why This Topic Matters
Power resiliency is part of the physical and environmental security coverage in Security+. Key exam concepts: types of power threats (surge, sag, spike, noise, outage), UPS types (offline/standby vs. line-interactive vs. online double-conversion — online has zero transfer time), the relationship between UPS and generators (UPS bridges the gap while generator starts), and why generators must be regularly tested. These appear in infrastructure security and resiliency scenario questions.
