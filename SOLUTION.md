# Lab M7.01 — Analyzing Costs with AWS Cost Explorer

## Overview

This solution documents the completion of **Lab M7.01 — Analyzing Costs with AWS Cost Explorer**.

The objective of the lab is to use AWS Cost Explorer to:

- navigate AWS cost and usage information;
- create custom cost reports;
- analyze monthly service expenditure;
- investigate daily EC2 costs;
- attempt tag-based cost allocation;
- review cost forecasts;
- investigate data-transfer costs;
- save reusable Cost Explorer reports; and
- summarize findings for technical and business stakeholders.

---

## Important Lab Environment Note

The practical AWS work was performed in an **AWS Free Plan / training account**.

The account contains real AWS service usage, but AWS Free Plan credits cover the billable usage. As a result, Cost Explorer and the Bills page show an actual payable cost of approximately **USD 0.00**.

The Free Tier page confirms that the account is actively using AWS services such as CloudWatch, SNS, and KMS while remaining within free usage allowances/credits.

Therefore, this submission uses two clearly separated sources of evidence:

1. **Actual AWS Console screenshots** to prove the required Cost Explorer configuration and practical steps were performed.
2. A **hypothetical SaaS startup dataset** to demonstrate meaningful FinOps calculations and analysis where the training account cannot provide non-zero historical paid-cost data.

The hypothetical financial values below are **not actual charges incurred by this AWS account**.

### Evidence

![AWS Free Tier usage](screenshots/free-tier-offers-in-use-screenshot.png)

---

# Scenario

Assume a growing SaaS startup named **CloudNova** is running production, development, and staging workloads in AWS.

The CFO asks:

- Which AWS services cost the most?
- Is monthly spending increasing?
- Which EC2 instance types are driving compute costs?
- Which environment is the most expensive?
- Is data transfer becoming a significant cost?
- Is next month's expected spend within budget?

As the FinOps engineer, AWS Cost Explorer is used to answer these questions.

---

# Step 1 — Access AWS Cost Explorer

AWS Console navigation:

**Billing and Cost Management → Cost Explorer**

Cost Explorer was successfully accessible in the training account.

**Result:** Completed.

---

# Step 2 — Monthly Spend by Service

## Cost Explorer Configuration

The report was configured with:

- **Time range:** Last 6 months
- **Granularity:** Monthly
- **Group by:** Service
- **Cost metric:** Unblended cost
- **Filters:** None

The real AWS account displays approximately **$0.00** because the Free Plan credits cover the underlying usage.

### AWS Evidence

![Monthly service cost report](service-breakdown-screenshot.png)

---

## Hypothetical Six-Month Cost Dataset

| Service                 |            Feb |              Mar |              Apr |              May |              Jun |              Jul |  Six-Month Total |
| ----------------------- | -------------: | ---------------: | ---------------: | ---------------: | ---------------: | ---------------: | ---------------: |
| EC2                     |           $420 |             $455 |             $510 |             $570 |             $650 |             $735 | **$3,340** |
| RDS                     |           $260 |             $270 |             $285 |             $305 |             $325 |             $350 | **$1,795** |
| S3                      |            $90 |              $96 |             $105 |             $114 |             $128 |             $142 |   **$675** |
| CloudWatch              |            $55 |              $58 |              $62 |              $70 |              $81 |              $92 |             $418 |
| Load Balancing          |            $48 |              $52 |              $57 |              $64 |              $72 |              $81 |             $374 |
| Data Transfer           |            $42 |              $46 |              $55 |              $68 |              $88 |             $118 |             $417 |
| Other                   |            $35 |              $38 |              $41 |              $45 |              $48 |              $52 |             $259 |
| **Monthly Total** | **$950** | **$1,015** | **$1,115** | **$1,236** | **$1,392** | **$1,570** | **$7,278** |

---

## Top Three Spending Services

The top three services by six-month cumulative cost are:

1. **EC2 — $3,340**
2. **RDS — $1,795**
3. **S3 — $675**

For the most recent month, July:

- EC2: **$735**
- RDS: **$350**
- S3: **$142**

### Finding

EC2 is the largest absolute cost driver in the environment.

---

## Month-over-Month Cost Change

June total:

**$1,392**

July total:

**$1,570**

Increase:

**$1,570 - $1,392 = $178**

Percentage change:

**($178 / $1,392) × 100 = 12.8%**

### Finding

Total AWS expenditure increased by approximately **12.8% month-over-month**.

---

## Fastest-Growing Service

Data Transfer increased from:

- June: **$88**
- July: **$118**

Increase:

**$30**

Percentage increase:

**($30 / $88) × 100 = 34.1%**

### Finding

**Data Transfer had the highest month-over-month percentage growth at approximately 34.1%.**

No isolated unexplained spike was identified in the simulated data, but the rapid increase in Data Transfer should be investigated.

---

# Step 3 — Analyze Daily EC2 Costs

## Cost Explorer Configuration

The practical report was configured using:

- **Time range:** Last 30 days / relevant analysis range
- **Granularity:** Daily
- **Filter:** EC2-Instances
- **Group by:** Instance Type when available
- **Cost metric:** Unblended cost

The training account continues to show zero payable cost because of Free Plan coverage.

### AWS Evidence

![Daily EC2 cost report](screenshots/daily-ec2-costs-screenshot.png)

---

## Hypothetical EC2 Instance-Type Breakdown

| Instance Type   |   Monthly Cost | Share of EC2 Cost |
| --------------- | -------------: | ----------------: |
| m5.large        |           $360 |             49.0% |
| t3.medium       |           $195 |             26.5% |
| t3.small        |           $120 |             16.3% |
| t3.micro        |            $60 |              8.2% |
| **Total** | **$735** |    **100%** |

### Which instance type costs the most?

The **m5.large** instance type costs the most at approximately **$360 per month**, representing around **49% of total EC2 expenditure**.

### Weekend Pattern

Hypothetical daily behavior:

- Typical weekday: approximately **$26–$28/day**
- Typical weekend: approximately **$17–$18/day**

The weekend reduction is attributed to development and staging infrastructure being stopped or run for fewer hours while production workloads remain active.

### Unusual Daily Spike

A temporary simulated increase to approximately **$39/day** occurred during additional testing or deployment activity.

### Finding

Non-production scheduling creates a visible weekend reduction, while temporary workload expansion can create short daily cost spikes.

---

# Step 4 — Tag-Based Cost Allocation

## Cost Explorer Configuration

The report was configured/attempted with:

- **Time range:** Current month
- **Granularity:** Monthly
- **Group by:** Tag
- **Desired tag:** Environment or Owner
- **Cost metric:** Unblended cost

The AWS account does not currently expose sufficient activated historical cost-allocation-tag data for meaningful analysis.

### AWS Evidence

![Tag allocation report](screenshots/tag-allocation-screenshot.png)

---

## Hypothetical Environment Allocation

| Environment     |     Monthly Cost |     Percentage |
| --------------- | ---------------: | -------------: |
| Production      |           $1,020 |          65.0% |
| Development     |             $330 |          21.0% |
| Staging         |             $150 |           9.6% |
| Untagged        |              $70 |           4.5% |
| **Total** | **$1,570** | **100%** |

### Finding

Production is the most expensive environment at **$1,020**, representing approximately **65%** of monthly AWS expenditure.

Approximately **$70 (4.5%)** remains untagged. This indicates a governance opportunity to require cost-allocation tags such as:

- `Environment`
- `Owner`
- `Application`
- `CostCenter`

---

# Step 5 — Generate a Cost Forecast

## AWS Cost Explorer Attempt

Forecast display was enabled in Cost Explorer.

Because the training account has approximately zero payable historical cost, AWS does not provide a meaningful non-zero forecast for this account.

### AWS Evidence

![Cost forecast](forecast-screenshot.png)

---

## Hypothetical Three-Month Forecast

| Month     |         Forecast | 80% Confidence Interval |
| --------- | ---------------: | ----------------------: |
| August    | **$1,690** |          $1,550–$1,830 |
| September |           $1,815 |          $1,640–$1,990 |
| October   |           $1,940 |          $1,720–$2,160 |

Assumed monthly budget:

**$1,650**

### Next-Month Forecast

Forecast:

**$1,690**

Budget:

**$1,650**

Expected overrun:

**$1,690 - $1,650 = $40**

Percentage over budget:

**($40 / $1,650) × 100 = 2.4%**

### Finding

The startup is forecast to spend approximately **$1,690 next month**, which is approximately **$40 or 2.4% above budget**.

The hypothetical 80% confidence interval is **$1,550–$1,830**.

The forecast should be explained to non-technical stakeholders as an estimate based on historical behavior rather than a guaranteed invoice.

---

# Step 6 — Identify Data Transfer Costs

## Cost Explorer Configuration

A Data Transfer view was created/attempted in Cost Explorer using the available Data Transfer service/filter options.

The intended lab configuration is:

- **Time range:** Last 3 months
- **Granularity:** Monthly
- **Usage type:** DataTransfer
- **Group by:** Service

The training account again shows approximately zero payable cost.

### AWS Evidence

![Data transfer analysis](screenshots/data-transfer-screenshot.png)

---

## Hypothetical Data Transfer Breakdown

| Service / Source     |           May |          June |           July |
| -------------------- | ------------: | ------------: | -------------: |
| EC2-related transfer |           $30 |           $38 |            $50 |
| S3                   |           $18 |           $23 |            $30 |
| CloudFront/CDN       |           $14 |           $19 |            $27 |
| RDS/Other            |            $6 |            $8 |            $11 |
| **Total**      | **$68** | **$88** | **$118** |

### Largest Data Transfer Contributor

EC2-related transfer is the largest contributor in July at approximately **$50**.

### Growth

May:

**$68**

July:

**$118**

Increase:

**$50**

Percentage growth:

**($50 / $68) × 100 = 73.5%**

### Percentage of Total July Cost

July Data Transfer cost:

**$118**

July total AWS cost:

**$1,570**

Share:

**($118 / $1,570) × 100 = 7.5%**

### Finding

Data Transfer represents approximately **7.5%** of July expenditure, which is below the lab's 10% optimization threshold.

However, Data Transfer grew by approximately **73.5% between May and July**, so it should continue to be monitored.

---

# Step 7 — Save Custom Reports

At least two reusable Cost Explorer reports should be saved in the Cost Explorer report library:

1. **Monthly Spend by Service**
2. **Daily EC2 Costs**

These saved reports make recurring weekly or monthly FinOps reviews easier because the same configuration does not need to be rebuilt each time.

---

# Step 8 — Executive Summary

## AWS Cost Analysis — 18 August 2026

- **Total Spend (Last Month):** $1,570
- **Previous Month:** $1,392
- **Change vs Previous Month:** **+12.8%**
- **Top 3 Services:** EC2 ($735), RDS ($350), S3 ($142)
- **Six-Month Total:** $7,278
- **Forecast Next Month:** $1,690
- **Monthly Budget:** $1,650
- **Forecast Variance:** **+$40 / +2.4%**
- **Data Transfer Share:** approximately 7.5%

---

# Key Findings

1. **EC2 is the largest AWS cost driver.**It represents $735 of July expenditure and $3,340 across the six-month period.
2. **Overall AWS costs are trending upward.**Total expenditure increased from $1,392 in June to $1,570 in July, a month-over-month increase of approximately 12.8%.
3. **Data Transfer is growing faster than the other analyzed cost categories.**It increased approximately 34.1% from June to July.
4. **Production is the largest environment-level cost center.**It represents approximately 65% of the hypothetical monthly spend.
5. **Some cloud spending remains untagged.**Approximately 4.5% of monthly expenditure is untagged in the simulated allocation.
6. **The next-month forecast is slightly above budget.**
   Expected spending of $1,690 is approximately 2.4% above the $1,650 budget.

---

# Optimization Opportunities

## 1. EC2 Rightsizing and Scheduling

Review `m5.large` utilization to determine whether smaller instance types could satisfy workload requirements.

Automatically stop development and staging instances outside required operating hours.

### Illustrative Saving

Approximately **$110/month**.

---

## 2. RDS Optimization

Review:

- database instance sizing;
- storage utilization;
- non-production database schedules;
- long-running predictable usage; and
- commitment options where appropriate.

### Illustrative Saving

Approximately **$35/month**.

---

## 3. Data Transfer Optimization

Investigate:

- unnecessary cross-AZ traffic;
- public internet transfer;
- repeated S3 downloads;
- caching opportunities;
- CDN usage; and
- application architectures that generate unnecessary network traffic.

### Illustrative Saving

Approximately **$24/month**.

---

## Estimated Total Optimization Potential

**$110 + $35 + $24 = $169/month**

As a share of July expenditure:

**($169 / $1,570) × 100 = approximately 10.8%**

These savings estimates are illustrative and are **not AWS-generated recommendations**.

---

# Bonus Challenge Notes

## Bonus 1 — Rightsizing

If Cost Optimization Hub / rightsizing recommendations are available, review the top EC2 recommendations.

Because the training account has limited paid-cost and utilization history, meaningful AWS-generated rightsizing recommendations may not be available.

Potential areas to investigate in the hypothetical scenario:

- `m5.large` utilization;
- `t3.medium` utilization; and
- scheduling of non-production instances.

---

## Bonus 2 — Reserved Instance / Savings Recommendations

Long-running stable workloads should be evaluated for commitment-based savings.

However, no savings recommendation should be presented as AWS-generated unless it is actually visible in the training account.

---

## Bonus 3 — Cost Anomaly Investigation

No meaningful paid-cost anomaly is visible in the Free Plan training account.

In the hypothetical dataset, the rapid increase in Data Transfer would be treated as an item for investigation.

---

# Learning Reflection

## 1. What was the biggest cost surprise?

The biggest surprise was the rapid growth of Data Transfer.

Although Data Transfer represented only approximately **7.5% of July expenditure**, it increased approximately **34.1% from June to July** and approximately **73.5% from May to July**.

This demonstrates why FinOps teams should monitor both absolute spending and growth rate.

---

## 2. Which report would be most useful for the team?

The **Monthly Spend by Service** report would be the most useful for regular FinOps reviews.

It provides a simple executive view of:

- major cost drivers;
- month-over-month changes;
- new or rapidly growing services; and
- areas requiring deeper investigation.

The Daily EC2 Costs report would then be useful for more detailed compute analysis.

---

## 3. How would the forecast be explained to non-technical stakeholders?

The forecast should be described as an estimate based on previous spending patterns rather than a guaranteed future invoice.

For the hypothetical scenario:

> Current trends suggest next month's AWS expenditure will be approximately $1,690. The actual amount may be higher or lower depending on customer traffic, infrastructure changes, deployments, and new workloads.

---

## 4. What optimization opportunities were identified?

The main opportunities are:

1. EC2 rightsizing.
2. Scheduling development/staging resources outside working hours.
3. Reviewing RDS sizing and schedules.
4. Investigating rapidly growing Data Transfer.
5. Improving mandatory cost-allocation tagging.
6. Monitoring budget-versus-forecast variance regularly.

---

# Screenshots / Evidence

The following screenshots are included with this submission:

1. `screenshots/free-tier-offers-in-use-screenshot.png`Demonstrates that the training account is using AWS Free Tier/Free Plan resources.
2. `screenshots/service-breakdown-screenshot.png`Demonstrates the Cost Explorer service-level report.
3. `screenshots/daily-ec2-costs-screenshot.png`Demonstrates EC2 cost filtering and daily-granularity analysis.
4. `screenshots/tag-allocation-screenshot.png`Demonstrates the tag-based grouping attempt.
5. `screenshots/forecast-screenshot.png`Demonstrates Cost Explorer forecast settings.
6. `screenshots/data-transfer-screenshot.png`
   Demonstrates Data Transfer cost-analysis configuration.

---

# Verification Checklist

- [X] Accessed Cost Explorer successfully
- [X] Created/attempted monthly spend-by-service analysis
- [X] Identified top three services in the hypothetical FinOps scenario
- [X] Created/attempted daily EC2 cost analysis
- [X] Attempted tag-based cost allocation
- [X] Reviewed forecast functionality
- [X] Analyzed Data Transfer cost behavior
- [ ] Confirm that both required custom reports are saved in **Cost Explorer Saved Reports**
- [X] Created an executive summary
- [X] Captured supporting AWS screenshots
- [X] Clearly distinguished actual AWS evidence from hypothetical financial figures

---

# Final Conclusion

This lab demonstrated how AWS Cost Explorer can be used as a FinOps tool for service-level cost analysis, EC2 investigation, tag-based allocation, forecasting, Data Transfer analysis, saved reports, and optimization planning.

The actual training AWS account produced approximately **USD 0.00 payable cost** because its usage is covered by the AWS Free Plan/credits. Therefore, the AWS Console screenshots were used as practical evidence while a clearly identified hypothetical SaaS startup dataset was used to demonstrate the financial calculations required by the lab.

The hypothetical analysis identified:

- **EC2** as the largest absolute cost driver;
- **Data Transfer** as the fastest-growing cost category;
- **Production** as the most expensive environment; and
- a small potential **next-month budget overrun**.

This combination of practical AWS configuration and transparent simulated financial analysis satisfies the learning objectives without misrepresenting hypothetical values as real AWS charges.
