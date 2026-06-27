# Backups
**Professor Messer – CompTIA Security+ SY0-701 – Objective 3.4**

## Overview
Backups are the last line of defense against data loss from ransomware, hardware failure, human error, and disasters. This video covers backup types, strategies, the 3-2-1 rule, storage options, and the specific considerations for protecting backups from ransomware.

## Key Topics Covered

### Why Backups Are Critical
- Data loss can occur from: ransomware encryption, hardware failure, accidental deletion, corruption, natural disaster, fire/flood.
- Backups are the only guaranteed way to recover data after a destructive event.
- **"An untested backup is not a backup."**
- Ransomware specifically targets backups — if backups are encrypted too, there's no recovery without paying the ransom.

### Backup Types

#### Full Backup
- Backs up **all selected data** every time.
- **Pros:** Simplest to restore — only one backup set needed.
- **Cons:** Longest backup time; largest storage requirement.
- **Best practice:** Perform full backups periodically (weekly); supplement with incremental or differential.

#### Incremental Backup
- Backs up only data that has **changed since the last backup** (whether full or incremental).
- **Pros:** Fastest backup; smallest individual backup size.
- **Cons:** Slowest restore — must apply the full backup + every incremental since.
  - Example: Full Sunday + Mon + Tue + Wed + Thu + Fri incrementals to restore to Friday.
- **Best for:** Minimizing backup windows; environments where backup time is constrained.

#### Differential Backup
- Backs up data that has **changed since the last full backup**.
- **Pros:** Faster restore than incremental — only full + latest differential needed.
- **Cons:** Differential backups grow over time as more data changes since the last full.
  - Example: Full Sunday + Saturday differential to restore to Saturday.
- **Middle ground** between full and incremental.

#### Synthetic Full Backup
- Combines a previous full backup with subsequent incrementals to create a new "synthetic" full backup — without re-backing up all data from the source.
- **Benefit:** Faster restore times of a full backup without the long backup window of taking a new full backup.

### Backup Media Types

#### Disk Backup (HDD/SSD)
- **Fastest backup and restore.**
- NAS (Network-Attached Storage) devices commonly used for on-site backup.
- Deduplication and compression reduce storage requirements.
- Cost-effective for shorter-term retention.

#### Tape Backup
- Magnetic tape — still widely used for long-term archival.
- **Pros:** Very low cost per GB for large volumes; long shelf life (30+ years); portable; air-gappable.
- **Cons:** Slow restore; sequential access (not random); requires tape drive hardware.
- **LTO (Linear Tape-Open):** Most common tape format; LTO-9 provides up to 45TB native capacity per cartridge.
- Still used in enterprises and regulatory environments requiring long-term archival.

#### Cloud Backup
- Back up data to cloud storage (AWS S3, Azure Blob, Backblaze B2, Veeam Cloud Connect).
- **Pros:** Off-site automatically; geographically redundant; scalable; accessible from anywhere.
- **Cons:** Bandwidth-dependent; ongoing cost; restore speed limited by download bandwidth.
- **Immutable cloud storage:** Some providers offer write-once storage that can't be deleted for a defined retention period — protects against ransomware or malicious deletion.

### The 3-2-1 Backup Rule
A fundamental best practice:
- **3** copies of data (1 primary + 2 backups).
- **2** different media types (e.g., disk + tape; disk + cloud).
- **1** copy off-site (geographically separated from the primary site).

**Why each:**
- 3 copies: Redundancy against any single backup failure.
- 2 media types: Protection against media-specific failure (e.g., fire that destroys all local disks wouldn't affect tape sent off-site).
- 1 off-site: Protection against site-wide disaster (fire, flood, ransomware encrypting everything on the network).

**Extended versions:**
- **3-2-1-1:** Add 1 immutable or air-gapped backup.
- **3-2-1-1-0:** Add 0 errors on verified restore testing.

### Protecting Backups from Ransomware

Ransomware specifically targets backup systems to prevent recovery:
- Modern ransomware deletes shadow copies (Volume Shadow Copies in Windows).
- Ransomware spreads laterally to backup servers and NAS devices.
- Attackers discover and encrypt or delete cloud backup repositories.

#### Air-Gapped Backups
- Backups stored on media **physically disconnected** from all networks.
- Cannot be reached by ransomware through the network.
- **Tape backups sent off-site** are a traditional air gap solution.
- Downside: Must be physically connected to write/restore — creates a window of vulnerability.

#### Immutable Backups / Object Lock
- Backup data stored in a write-once, cannot-be-deleted format.
- Even if ransomware or an admin account compromises the backup system, it cannot modify or delete locked backups.
- **AWS S3 Object Lock, Azure immutable storage, Veeam immutable backups** provide this capability.
- **WORM (Write Once Read Many):** Hardware-based or software-based immutability.

#### Separate Backup Credentials
- Backup systems should use separate, privileged credentials not shared with production systems.
- If production AD is compromised, backup credentials shouldn't be compromised too.

#### Network Isolation of Backup Infrastructure
- Backup servers on an isolated VLAN/network.
- No direct access from endpoints — backup traffic flows to backup server, not the reverse.
- Limits ransomware's ability to reach backup systems laterally.

### Backup Storage Locations

#### On-Site Backup
- Stored in the same facility as production systems.
- **Fast access:** Quick restore from local backup.
- **Risk:** Vulnerable to the same site-wide disasters as production (fire, flood, ransomware).
- Should always be supplemented with off-site.

#### Off-Site Backup
- Stored at a geographically separate location.
- **Traditional:** Tape rotation — tapes are physically transported to a secure off-site vault.
- **Modern:** Cloud backup provides automatic off-site protection.
- Required for compliance with most regulations.

### Backup Verification
- **Verify backups work** — a backup that can't be restored is worthless.
- **Hash verification:** Verify backup integrity by comparing hashes.
- **Test restores:** Regularly restore from backup to a test system and verify the data.
- **Backup logs:** Monitor backup jobs for errors and failures.
- **Reporting:** Track backup completion rates, success rates, and restore times.

### Recovery from Backup (Key Metrics)
- **RTO (Recovery Time Objective):** How quickly must systems be restored?
  - Full backup: Fastest restore.
  - Incremental: Slowest restore (apply full + all incrementals).
  - Differential: Middle (apply full + latest differential).
- **RPO (Recovery Point Objective):** How much data can we lose?
  - Backup frequency determines RPO.
  - Hourly backups → max 1 hour of data loss.
  - Daily backups → max 24 hours of data loss.

## Why This Topic Matters
Backups are one of the most important — and most tested — resiliency topics on Security+. Key exam concepts: full vs. incremental vs. differential (and their restore complexity), the 3-2-1 rule, protecting backups from ransomware (air-gap, immutable storage, isolated credentials), RTO/RPO relationships to backup type and frequency, and why testing backups is critical. The exam may present a ransomware scenario and ask what backup strategy would have enabled recovery.
