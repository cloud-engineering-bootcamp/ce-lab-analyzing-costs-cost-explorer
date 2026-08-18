# AWS Cost Analysis — 18 August 2026

## Lab Environment Note

This lab was completed using an AWS Free Plan account.

AWS credits covered the service charges associated with the training account, resulting in an actual payable bill of **USD 0.00**.

AWS Cost Explorer was used to demonstrate the practical configuration of cost reports, including time ranges, granularity, filtering, grouping, saved reports, and forecast functionality.

Because the training environment did not contain sufficient meaningful paid-cost history for financial trend analysis, a clearly identified **hypothetical SaaS startup dataset** was used for the analytical portions of this lab.

The hypothetical figures in this report are hypothetical figures in this report are not actual charges incurred by the AWS account.

---

# Executive Summary

- **Total Spend Last Month:** $1,570
- **Previous Month Spend:** $1,392
- **Month-over-Month Change:** +12.8%
- **Top 3 Services:** EC2 ($735), RDS ($350), S3 ($142)
- **Six-Month Total Spend:** $7,278
- **Forecast Next Month:** $1,690
- **Monthly Budget:** $1,650
- **Expected Budget Variance:** +$40 (+2.4%)
- **Data Transfer Share:** 7.5% of July expenditure

The hypothetical AWS environment shows consistent cost growth over the six-month analysis period. EC2 remains the largest cost driver, while Data Transfer is showing the most rapid percentage growth.

---

# 1. Monthly Spend by Service

The hypothetical six-month AWS cost data is:

| Service | Feb | Mar | Apr | May | Jun | Jul | Six-Month Total |
|---|---:|---:|---:|---:|---:|---:|---:|
| EC2 | $420 | $455 | $510 | $570 | $650 | $735 | $3,340 |
| RDS | $260 | $270 | $285 | $305 | $325 | $350 | $1,795 |
| S3 | $90 | $96 | $105 | $114 | $128 | $142 | $675 |
| CloudWatch | $55 | $58 | $62 | $70 | $81 | $92 | $418 |
| Load Balancing | $48 | $52 | $57 | $64 | $72 | $81 | $374 |
| Data Transfer | $42 | $46 | $55 | $68 | $88 | $118 | $417 |
| Other | $35 | $38 | $41 | $45 | $48 | $52 | $259 |
| **Total** | **$950** | **$1,015** | **$1,115** | **$1,236** | **$1,392** | **$1,570** | **$7,278** |

## Top Three Services

The top three services by total six-month expenditure were:

1. **EC2 — $3,340**
2. **RDS — $1,795**
3. **S3 — $675**

For July alone:

- EC2: $735
- RDS: $350
- S3: $142

EC2 remained the largest absolute AWS cost driver.

## Month-over-Month Trend

Total expenditure increased from:

- June: $1,392
- July: $1,570

This represents an increase of:

**($1,570 - $1,392) / $1,392 × 100 = approximately 12.8%**

Overall AWS expenditure is therefore trending upward.

## Fastest-Growing Service

Data Transfer increased from:

- June: $88
- July: $118

This represents approximately:

**34.1% month-over-month growth**

Data Transfer therefore showed the highest percentage growth among the analyzed services.

## Unusual Cost Patterns

No isolated unexplained service-cost spike was identified in the simulated data.

However, the rapid growth of Data Transfer is unusual relative to the other services and should be investigated.

---

# 2. Daily EC2 Cost Analysis

EC2 expenditure for July was approximately **$735**.

The hypothetical EC2 instance-type breakdown was:

| Instance Type | Monthly Cost | Share |
|---|---:|---:|
| m5.large | $360 | 49.0% |
| t3.medium | $195 | 26.5% |
| t3.small | $120 | 16.3% |
| t3.micro | $60 | 8.2% |
| **Total** | **$735** | **100%** |

## Highest-Cost Instance Type

The **m5.large** instance type was the largest EC2 cost contributor at approximately **$360 per month**, accounting for approximately **49% of EC2 expenditure**.

## Weekend Pattern

Typical weekday EC2 expenditure was approximately:

**$26–$28 per day**

Typical weekend expenditure declined to approximately:

**$17–$18 per day**

The weekend reduction was attributed to development and staging infrastructure being stopped or operated for fewer hours while production systems continued running.

## Daily Cost Spike

A temporary simulated daily increase to approximately **$39** occurred during additional compute activity associated with testing or deployment.

This indicates that temporary infrastructure expansion can produce visible daily cost increases even when monthly spending remains predictable.

---

# 3. Tag-Based Cost Allocation

The training AWS account did not contain sufficient historical tagged-cost information for meaningful tag-based financial analysis.

The required workflow was therefore demonstrated using a hypothetical `Environment` cost allocation tag.

| Environment | Monthly Cost | Percentage |
|---|---:|---:|
| Production | $1,020 | 65.0% |
| Development | $330 | 21.0% |
| Staging | $150 | 9.6% |
| Untagged | $70 | 4.5% |
| **Total** | **$1,570** | **100%** |

## Finding

Production is the most expensive environment at approximately **$1,020**, representing approximately **65% of monthly AWS expenditure**.

Development accounts for approximately $330, while staging represents approximately $150.

Approximately **$70 of spending remains untagged**.

The untagged expenditure indicates an opportunity to improve resource-tagging governance so that all cloud costs can be assigned to an environment, owner, application, or cost center.

---

# 4. Cost Forecast

The hypothetical next-three-month forecast is:

| Month | Forecast Cost | 80% Confidence Interval |
|---|---:|---:|
| August | $1,690 | $1,550–$1,830 |
| September | $1,815 | $1,640–$1,990 |
| October | $1,940 | $1,720–$2,160 |

## Next-Month Forecast

The forecasted cost for August is:

**$1,690**

The hypothetical monthly budget is:

**$1,650**

Expected variance:

**$1,690 - $1,650 = $40**

Percentage variance:

**$40 / $1,650 × 100 = approximately 2.4%**

The organization is therefore forecast to exceed the monthly budget by approximately **$40, or 2.4%**.

## Forecast Uncertainty

The hypothetical 80% confidence interval for August is:

**$1,550–$1,830**

This means actual expenditure could vary around the forecast depending on workload changes, customer growth, new infrastructure, and other operational factors.

---

# 5. Data Transfer Analysis

Data-transfer expenditure during the last three months was:

| Service | May | June | July |
|---|---:|---:|---:|
| EC2-related transfer | $30 | $38 | $50 |
| S3 | $18 | $23 | $30 |
| CloudFront/CDN | $14 | $19 | $27 |
| RDS/Other | $6 | $8 | $11 |
| **Total** | **$68** | **$88** | **$118** |

## Largest Contributor

EC2-related transfer was the largest contributor at approximately **$50 in July**.

## Growth

Total Data Transfer cost increased from:

- May: $68
- July: $118

Growth:

**($118 - $68) / $68 × 100 = approximately 73.5%**

Data-transfer expenditure therefore increased approximately **73.5% in two months**.

## Percentage of Total AWS Cost

July Data Transfer:

**$118**

July total AWS expenditure:

**$1,570**

Percentage:

**$118 / $1,570 × 100 = approximately 7.5%**

Data-transfer expenditure therefore represents approximately **7.5% of total monthly AWS spending**.

This is below the lab's 10% optimization threshold, but the rapid growth rate indicates that it should continue to be monitored.

---

# 6. Saved Cost Explorer Reports

The following reports were created and saved:

1. **Monthly Spend by Service**
2. **Daily EC2 Costs**

These reports can be reused during regular FinOps reviews without rebuilding the filters and grouping configuration.

---

# Key Findings

1. **EC2 is the largest AWS cost driver**, accounting for $735 of July expenditure and $3,340 during the six-month period.

2. **Overall AWS spending is increasing**, with total monthly expenditure increasing approximately 12.8% from June to July.

3. **Data Transfer has the highest percentage growth**, increasing approximately 34.1% from June to July.

4. **Production accounts for approximately 65% of monthly expenditure**, making it the most expensive environment.

5. **Approximately 4.5% of expenditure is untagged**, indicating an opportunity to improve cost-allocation governance.

6. **Next-month expenditure is forecast at approximately $1,690**, which is approximately 2.4% above the assumed $1,650 budget.

7. **Data Transfer currently represents approximately 7.5% of monthly expenditure**, below the 10% threshold but increasing quickly.

---

# Optimization Opportunities

## 1. EC2 Rightsizing and Scheduling

Review utilization of the `m5.large` instances to determine whether smaller instance types can satisfy workload requirements.

Development and staging EC2 instances should be automatically stopped outside business hours where appropriate.

### Illustrative Potential Saving

Approximately:

**$110/month**

---

## 2. RDS Optimization

Review:

- Database instance utilization
- Storage utilization
- Non-production database schedules
- Database sizing
- Long-term commitment options where suitable

### Illustrative Potential Saving

Approximately:

**$35/month**

---

## 3. Data Transfer Optimization

Investigate:

- Cross-Availability-Zone traffic
- Unnecessary public internet transfers
- Repeated S3 downloads
- CDN/cache opportunities
- Application architecture causing excessive network traffic

### Illustrative Potential Saving

Approximately:

**$24/month**

---

# Estimated Optimization Potential

Estimated illustrative monthly saving:

**$110 + $35 + $24 = $169/month**

Compared with July expenditure:

**$169 / $1,570 × 100 = approximately 10.8%**

The savings estimates are illustrative hypothetical values and are not AWS-generated recommendations.

---

# Learning Reflection

## 1. What was your biggest cost surprise?

The biggest cost surprise was the rapid growth in Data Transfer.

Although Data Transfer represented only approximately 7.5% of July expenditure, it increased by approximately 34.1% from June to July and approximately 73.5% between May and July.

This demonstrates that relatively small cost categories can become significant if their growth is not monitored.

## 2. Which report would be most useful for your team?

The **Monthly Spend by Service** report would be the most useful for regular FinOps reviews because it provides an immediate overview of major cost drivers and allows unusual cost growth to be identified quickly.

The Daily EC2 Costs report would then be useful when deeper compute-cost investigation is required.

## 3. How would you explain the forecast to non-technical stakeholders?

I would explain that the forecast is an estimate based on historical spending patterns rather than a guaranteed future invoice.

The organization currently expects approximately $1,690 of AWS expenditure next month, but actual spending could vary depending on traffic, new infrastructure, growth, or operational changes.

## 4. What optimization opportunities were identified?

The primary opportunities identified were:

1. Rightsizing EC2 instances.
2. Scheduling development and staging systems outside business hours.
3. Reviewing RDS utilization and sizing.
4. Investigating rapidly growing data-transfer expenditure.
5. Improving tagging so that all cloud costs can be assigned to an owner or environment.
6. Monitoring forecast-to-budget variance regularly.

---

# Screenshots

The following screenshots support the analysis:

- `service-breakdown-screenshot.png`
- `forecast-screenshot.png`

Additional optional evidence may include:

- `daily-ec2-costs-screenshot.png`
- `tag-allocation-screenshot.png`
- `data-transfer-screenshot.png`
- `saved-reports-screenshot.png`

---

# Conclusion

AWS Cost Explorer provides a practical centralized mechanism for investigating cloud spending, identifying major cost drivers, analyzing trends, comparing environments, forecasting future costs, and identifying optimization opportunities.

Although the training AWS account was covered by Free Plan credits and therefore had an actual payable bill of USD 0.00, the Cost Explorer workflow was completed in the AWS console and a clearly identified hypothetical startup dataset was used to demonstrate the required FinOps analysis.

The analysis identified EC2 as the largest absolute cost driver, Data Transfer as the fastest-growing cost category, Production as the highest-cost environment, and a small potential budget overrun for the next month.