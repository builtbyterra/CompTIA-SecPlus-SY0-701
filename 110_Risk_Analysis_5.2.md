# Risk Analysis
**Professor Messer – CompTIA Security+ SY0-701 – Objective 5.2**

## Overview
Risk analysis provides the quantitative and qualitative methods organizations use to measure and express risk in meaningful terms. This video covers both qualitative (descriptive) and quantitative (numeric) risk analysis methods, with particular focus on the key formulas used to calculate expected financial loss from security events.

## Key Topics Covered

### Qualitative vs. Quantitative Risk Analysis

#### Qualitative Risk Analysis
- Uses descriptive categories to express risk: Low / Medium / High / Critical.
- Subjective — relies on expert judgment and experience.
- **Advantages:**
  - Doesn't require precise financial data.
  - Faster and simpler to perform.
  - Good for initial risk prioritization.
  - Works when historical data is unavailable.
- **Disadvantages:**
  - Subjective — two analysts may disagree.
  - Hard to compare risks across different categories.
  - Doesn't support cost-benefit analysis of security investments.
- **Output:** Risk matrix (heat map) with risks plotted by likelihood × impact.

#### Quantitative Risk Analysis
- Assigns numeric values (usually monetary) to risk components.
- More objective and comparable than qualitative analysis.
- **Advantages:**
  - Enables cost-benefit analysis (cost of control vs. expected loss).
  - Supports insurance decisions (how much coverage is needed?).
  - Communicates risk in financial terms executives understand.
- **Disadvantages:**
  - Requires historical data that may not be available.
  - Can create false precision — calculations are only as good as the input data.
  - Time-consuming.

### Quantitative Risk Analysis Formulas

#### Asset Value (AV)
- The monetary value of an asset.
- Includes: Acquisition cost, replacement cost, value of data stored, regulatory penalties if compromised, reputational value.
- **Example:** A server that stores customer PII, worth $500,000 in total value including data.

#### Exposure Factor (EF)
- The percentage of the asset's value that would be lost if a specific threat occurred.
- A decimal value between 0 and 1 (0% to 100%).
- **Example:** If a fire damages 40% of the server room: EF = 0.40.

#### Single Loss Expectancy (SLE)
- The expected monetary loss from a single occurrence of a threat event.
- **Formula: SLE = AV × EF**
- **Example:** AV = $500,000; EF = 0.40 → SLE = $500,000 × 0.40 = $200,000.

#### Annual Rate of Occurrence (ARO)
- How many times per year the threat event is expected to occur.
- Based on: Historical data, threat intelligence, industry statistics.
- **Examples:**
  - Ransomware attack: ARO = 0.1 (once every 10 years = 0.1 per year).
  - Power surge: ARO = 1.5 (1.5 times per year).
  - Phishing click by an employee: ARO = 5 (5 times per year).

#### Annual Loss Expectancy (ALE)
- The expected monetary loss per year from a specific threat.
- **Formula: ALE = SLE × ARO**
- **Example:** SLE = $200,000; ARO = 0.1 → ALE = $200,000 × 0.1 = $20,000 per year.
- The ALE is the maximum a rational organization should spend per year to mitigate this specific risk.

#### Cost-Benefit Analysis of Security Controls
- **Formula: Benefit = ALE (before control) − ALE (after control) − Annual Cost of Control**
- If the benefit is positive, the control is financially justified.
- **Example:**
  - ALE before control: $20,000.
  - ALE after control: $5,000.
  - Annual cost of control: $3,000.
  - Benefit = $20,000 − $5,000 − $3,000 = **$12,000 positive** → Control is justified.

#### Complete Formula Chain
```
AV  = Asset Value
EF  = Exposure Factor
SLE = AV × EF        (Single Loss Expectancy)
ARO = Annual Rate of Occurrence
ALE = SLE × ARO      (Annual Loss Expectancy)
```

### Risk Analysis Techniques

#### Probability × Impact Matrix
- Classic risk scoring: Risk Score = Probability × Impact.
- Both scales can be numeric (1-5) or qualitative.
- Produces a numeric risk score for ranking and comparing risks.

#### Monte Carlo Simulation
- Statistical technique that runs thousands of simulations with random variable values within defined ranges.
- Produces a probability distribution of outcomes rather than a single point estimate.
- Used for complex risk scenarios with multiple uncertain variables.
- More sophisticated than simple ALE calculations.

#### Scenario Analysis
- Define specific threat scenarios and analyze the consequences.
- **Example scenarios:**
  - "Ransomware encrypts our production database — what is the business impact?"
  - "Our primary cloud region goes down for 24 hours — what is the revenue loss?"
- Useful for identifying worst-case and most-likely scenarios.

### Risk Prioritization Using Risk Analysis

#### Risk Scoring and Ranking
- Calculate risk scores for all identified risks.
- Rank from highest to lowest risk score.
- Focus remediation resources on highest-priority risks first.

#### Risk Prioritization Factors
Beyond the basic formula, consider:
- **Threat intelligence:** Is this risk being actively exploited in the wild?
- **Control feasibility:** How hard and expensive is it to mitigate?
- **Regulatory impact:** Does this risk carry regulatory penalty exposure?
- **Concentration risk:** Does this risk affect many assets simultaneously?
- **Detection capability:** Would we even know if this risk materialized?

### Communicating Risk Analysis Results

#### To Technical Teams
- Provide detailed risk scores, vulnerability details, specific exploitability.
- Prioritized vulnerability lists with remediation recommendations.

#### To Management and Executives
- Translate to financial terms: ALE, potential regulatory fines, revenue impact.
- Use risk matrix to visualize: "These 5 risks are critical; these 12 are high."
- Frame as business decisions: "Spending $100K on control X reduces our expected annual loss by $500K."

#### To the Board
- Strategic summary: Top 5-10 enterprise security risks.
- Trend: Is overall risk increasing or decreasing?
- Benchmark: How does our risk profile compare to industry?

## Why This Topic Matters
Risk analysis formulas are heavily tested on Security+. Key exam concepts — **memorize these formulas**:
- **SLE = AV × EF** (what a single incident costs)
- **ALE = SLE × ARO** (what the risk costs per year)
- **Cost-benefit = ALE(before) − ALE(after) − Annual Control Cost**
- Know the difference between qualitative (Low/Medium/High) and quantitative (numeric/monetary) analysis.
- Common exam question: Given AV, EF, and ARO, calculate SLE and ALE.
