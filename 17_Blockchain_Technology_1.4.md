# Blockchain Technology
**Professor Messer – CompTIA Security+ SY0-701 – Objective 1.4**

## Overview
Blockchain is a distributed, immutable ledger technology that uses cryptographic hashing to create a tamper-evident chain of records. This video explains the core concepts of how blockchain works and its security applications beyond cryptocurrency.

## Key Topics Covered

### What Is a Blockchain?
- A blockchain is a **distributed ledger** — a database that is shared and synchronized across many nodes (computers).
- Records are grouped into **blocks**, and each block is cryptographically linked to the previous one, forming a **chain**.
- Once data is written to the blockchain, it is extremely difficult to alter without detection.

### How Blockchain Achieves Immutability

#### Blocks
Each block contains:
1. **Data** – The transactions or records stored in the block.
2. **Hash** – A cryptographic hash of the block's own contents.
3. **Previous block's hash** – The hash of the block that came before it in the chain.

#### The Chain
- Linking each block to the previous one via its hash creates the "chain."
- If an attacker tries to alter data in a past block, its hash changes.
- This invalidates the hash stored in the *next* block (since it recorded the old hash).
- This causes a cascade — every subsequent block's hash becomes invalid.
- To successfully alter history, the attacker would have to recalculate every subsequent block **and** control more than 50% of the network's computing power simultaneously (51% attack).

### Decentralization
- No single point of control or failure.
- Copies of the blockchain are stored across thousands of nodes.
- A majority of nodes must agree (consensus) for new blocks to be added.
- Consensus mechanisms: **Proof of Work** (Bitcoin), **Proof of Stake** (Ethereum), and others.

### Security Properties of Blockchain
1. **Integrity** – Cryptographic hashing makes tampering detectable.
2. **Availability** – Decentralization means no single point of failure.
3. **Transparency** – All participants can view the ledger (in public blockchains).
4. **Non-repudiation** – Transactions are signed with digital signatures; participants cannot deny their actions.

### Security Applications of Blockchain (Beyond Cryptocurrency)
- **Supply chain tracking** – Immutable record of a product's journey from manufacturer to consumer. Detects counterfeiting and tampering.
- **Certificate transparency** – Public logs of all issued TLS certificates, used to detect rogue certificates issued by compromised CAs.
- **Identity management** – Decentralized identifiers (DIDs) and self-sovereign identity.
- **Smart contracts** – Self-executing code stored on the blockchain; automatically enforces contract terms.
- **Voting systems** – Tamper-evident, auditable digital voting.
- **Healthcare records** – Immutable, auditable patient records.

### Limitations of Blockchain
- **Scalability** – Most blockchains process transactions slowly compared to centralized databases.
- **Energy consumption** – Proof of Work blockchains (Bitcoin) are extremely energy-intensive.
- **"Garbage in, garbage out"** – Blockchain ensures data isn't altered after entry, but cannot verify that the initial data was accurate.
- **Smart contract bugs** – Code vulnerabilities in smart contracts can be exploited and are immutable once deployed.
- **Not always decentralized in practice** – Many enterprise blockchains are permissioned and centrally controlled.

### Public vs. Private Blockchain
- **Public blockchain** – Anyone can read, write, and participate. Examples: Bitcoin, Ethereum.
- **Private (permissioned) blockchain** – Access is controlled; participants are known and vetted. Examples: Hyperledger Fabric. Used in enterprise settings.
- **Consortium blockchain** – Shared between a group of organizations.

## Why This Topic Matters
The Security+ exam includes blockchain as a cryptographic concept, focused on its security properties (integrity, non-repudiation, immutability) rather than its investment/currency aspects. Key exam points: how cryptographic hashing creates immutability, what certificate transparency is, and why blockchain is resistant to tampering. This is a shorter video and a narrower topic — understand the core mechanism and a few use cases.
