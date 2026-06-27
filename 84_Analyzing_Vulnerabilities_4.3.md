# Analyzing Vulnerabilities
**Professor Messer – CompTIA Security+ SY0-701 – Objective 4.3**

## Overview
After performing vulnerability scans or penetration tests, security professionals must analyze the results to understand the true risk, prioritize remediation, and eliminate false positives. This video covers how to interpret vulnerability scan outputs, prioritize findings, validate results, and make informed remediation decisions.

## Key Topics Covered

### The Vulnerability Analysis Process

After scanning, raw results need analysis:
1. **Validate findings** — confirm vulnerabilities are real (eliminate false positives).
2. **Assess impact and context** — not all vulnerabilities are equal risk.
3. **Prioritize** — determine what to fix first.
4. **Plan remediation** — choose the appropriate fix.
5. **Document** — record findings for compliance and tracking.

### Understanding Scan Output

#### Vulnerability Details to Review
Each vulnerability finding typically includes:
- **CVE identifier** — the specific vulnerability ID.
- **CVSS score** — severity rating (0-10).
- **Plugin/check name** — what the scanner detected.
- **Affected system and port/service** — where the vulnerability was found.
- **Description** — what the vulnerability is.
- **Solution** — recommended remediation.
- **References** — links to CVE details, vendor advisories, patches.
- **Evidence** — specific output that triggered the finding.

### False Positives and False Negatives

#### False Positive
- Scanner reports a vulnerability that doesn't actually exist.
- Common causes:
  - The vulnerable software version has been patched but the scanner can't verify the patch was applied.
  - Version detection incorrectly identified the software version.
  - A compensating control makes the vulnerability unexploitable.
- **Impact:** Wasted remediation effort; can cause alert fatigue.
- **Validation:** Manually verify the finding; attempt exploitation; consult vendor advisories.

#### False Negative
- Scanner misses a real vulnerability.
- Common causes:
  - Vulnerability was published after scanner's last update.
  - Scanner doesn't have a check for that vulnerability.
  - Non-credentialed scan couldn't detect a local vulnerability.
  - Custom or obscure software with no scanner signature.
- **Impact:** False sense of security; actual risk goes unaddressed.
- **Mitigation:** Keep scanner updated; use credentialed scans; supplement with manual testing.

#### Validating Findings
- **Verification:** Confirm the vulnerable software/component is actually present.
- **Exploitation testing:** Attempt to actually exploit the vulnerability (if authorized).
- **Manual inspection:** Log in to the system and verify patch level, service version, configuration.
- **Vendor advisories:** Check if the vendor considers the system affected.

### Vulnerability Prioritization Framework

#### CVSS Score (Base Score)
- Primary quantitative measure of severity.
- **Critical (9.0-10.0):** Patch immediately; may warrant emergency response.
- **High (7.0-8.9):** Patch within 30 days (or per policy).
- **Medium (4.0-6.9):** Patch within 90 days.
- **Low (0.1-3.9):** Address as resources allow.

#### CVSS Contextual Scoring
Beyond the base score, consider:
- **Temporal score:** Adjusts base score based on exploit availability and remediation status.
  - Is a public exploit available? Score is higher.
  - Is there a patch available? Score is lower.
- **Environmental score:** Adjusts for your specific environment.
  - Is the vulnerable system mission-critical? Score is higher.
  - Is the vulnerability behind multiple compensating controls? Score is lower.

#### EPSS (Exploit Prediction Scoring System)
- Probability-based score predicting the likelihood a vulnerability will be exploited in the next 30 days.
- Complementary to CVSS — a medium-CVSS vulnerability being actively exploited may need immediate attention.
- Maintained by FIRST (Forum of Incident Response and Security Teams).

#### CISA KEV (Known Exploited Vulnerabilities) Catalog
- CISA maintains a catalog of vulnerabilities confirmed to be actively exploited in the wild.
- **Critical resource for prioritization:** A vulnerability in the KEV catalog must be treated with the highest priority regardless of CVSS score.
- Federal agencies are required to patch KEV vulnerabilities within specified timeframes.
- Best practice for all organizations: treat KEV vulnerabilities as urgent.

### Prioritization Decision Framework

When prioritizing, ask:
1. **Is this vulnerability in the CISA KEV?** → Emergency priority.
2. **What is the CVSS score?** → Baseline priority level.
3. **Is there a public exploit or exploit kit?** → Increases priority.
4. **Is the system internet-facing?** → Increases priority significantly.
5. **Is the system critical to business operations?** → Increases priority.
6. **What data does the system store or process?** → Sensitive data = higher priority.
7. **Are there existing compensating controls?** → May temporarily reduce priority.
8. **What is the blast radius if exploited?** → High connectivity = higher priority.

### Special Vulnerability Scenarios

#### Legacy System Vulnerabilities
- Systems running end-of-life software with permanent, unpatched vulnerabilities.
- Standard remediation (patch) is not available.
- **Options:**
  - Replace the system (ideal but may be infeasible).
  - Network isolation — remove from internet; limit internal access.
  - Compensating controls — IPS signatures, additional monitoring.
  - Vendor extended support (if available).
  - Accept the risk (formally document the risk acceptance decision).

#### Third-Party / Vendor Vulnerabilities
- Vulnerability is in software owned by a vendor; you can't patch it yourself.
- Must: Report to vendor; await vendor patch; apply when available.
- **Compensating controls** in the meantime.

#### Configuration vs. Patch Vulnerabilities
- Some vulnerabilities are misconfigurations — no patch needed, just fix the setting.
- These are typically faster to remediate than vulnerabilities requiring patches.
- Example: Default credentials; disabled audit logging; cleartext protocol enabled.

### Risk Acceptance
- Not all vulnerabilities will or can be remediated immediately.
- Some may be accepted as residual risk.
- **Requirements for risk acceptance:**
  - Formal documentation of the vulnerability, risk level, and justification.
  - Signature from an appropriate business owner.
  - Review period — re-evaluate accepted risks periodically.
  - Compensating controls where possible.
- **Risk register:** Document all accepted risks.

### Vulnerability Reporting
- Reports must communicate findings to different audiences:
  - **Technical reports:** Full detail for remediation teams.
  - **Management reports:** Risk-focused; business impact; remediation priorities and timelines.
  - **Compliance reports:** Map findings to compliance frameworks (PCI-DSS controls, NIST controls).
- Track remediation progress over time — trend data (are you making progress?).

## Why This Topic Matters
Analyzing vulnerabilities is a core security analyst skill tested on Security+. Key exam concepts: false positives (scanner reports wrong) vs. false negatives (scanner misses real vulnerability), CVSS scoring and severity levels, CISA KEV as highest priority, EPSS for exploitation likelihood, risk acceptance documentation, and how to prioritize patching when everything can't be fixed at once. Scenario questions may present a list of findings and ask how to prioritize or what response is appropriate.
