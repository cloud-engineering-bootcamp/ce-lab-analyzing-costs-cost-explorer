# Lab M7.01 — Analyzing Costs with AWS Cost Explorer

## Overview

This repository contains the completed AWS Cost Explorer cost-analysis lab.

The purpose of the lab was to use AWS Cost Explorer from a FinOps perspective to understand cloud spending, identify major cost drivers, analyze trends, forecast future expenditure, and identify potential optimization opportunities.

## Learning Objectives

The lab demonstrates how to:

- Navigate AWS Cost Explorer
- Create custom cost reports
- Filter AWS expenditure
- Group costs by service
- Analyze EC2 costs by instance type
- Analyze expenditure using cost allocation tags
- Investigate Data Transfer expenditure
- Generate a cost forecast
- Save Cost Explorer reports
- Identify cloud-cost optimization opportunities

---

## AWS Environment

The practical lab was completed using an AWS Free Plan account.

AWS credits covered the service charges associated with the training account, resulting in an actual payable bill of **USD 0.00**.

AWS Cost Explorer was still used to perform the required report configuration, filtering, grouping, and saved-report activities.

Because the account did not contain meaningful paid historical cost information, a clearly identified **hypothetical SaaS startup dataset** was used for the FinOps analytical portions of the exercise.

The hypothetical values are not presented as charges actually incurred by the AWS account.

---

## Scenario

The analysis assumes a growing SaaS startup operating several workloads in AWS.

Management requested answers to the following questions:

- Which AWS services cost the most?
- How quickly is expenditure increasing?
- Which EC2 instance types cost the most?
- Which environment consumes the largest portion of the AWS budget?
- Are Data Transfer costs becoming significant?
- Is next month's expenditure expected to exceed budget?

---

## Cost Explorer Reports

### Monthly Spend by Service

Configuration:

- Time Range: Last 6 months
- Granularity: Monthly
- Group By: Service
- Cost Metric: Unblended Cost

### Daily EC2 Costs

Configuration:

- Time Range: Last 30 days
- Granularity: Daily
- Filter: EC2
- Group By: Instance Type
- Cost Metric: Unblended Cost

### Tag-Based Cost Allocation

Configuration:

- Time Range: Current month
- Granularity: Monthly
- Group By: Environment tag

### Data Transfer Analysis

Configuration:

- Time Range: Last 3 months
- Granularity: Monthly
- Usage Type: DataTransfer
- Group By: Service

---

## Key Results

The hypothetical scenario produced the following results:

- Last-month AWS expenditure: **$1,570**
- Previous-month expenditure: **$1,392**
- Month-over-month increase: **12.8%**
- Six-month expenditure: **$7,278**
- Largest service: **EC2**
- EC2 July expenditure: **$735**
- Second-largest service: **RDS — $350**
- Third-largest service: **S3 — $142**
- Fastest-growing category: **Data Transfer**
- July Data Transfer cost: **$118**
- Data Transfer share of July expenditure: **7.5%**
- Most expensive environment: **Production — $1,020**
- Next-month forecast: **$1,690**
- Assumed monthly budget: **$1,650**
- Forecast budget variance: **+$40 / +2.4%**

---

## Top Three AWS Services

The top three services by six-month cumulative cost were:

1. EC2 — $3,340
2. RDS — $1,795
3. S3 — $675

EC2 was the largest absolute cost driver.

---

## Cost Trend

Monthly AWS expenditure increased from approximately:

**$950 in February**

to:

**$1,570 in July**

The most recent month-over-month increase was approximately:

**12.8%**

This indicates a consistent upward cost trend.

---

## Cost Forecast

The hypothetical next-month forecast was:

**$1,690**

with an 80% confidence range of:

**$1,550–$1,830**

Against a hypothetical monthly budget of $1,650, expenditure is expected to exceed budget by approximately:

**$40 or 2.4%**

---

## Optimization Opportunities

The analysis identified several areas for potential optimization:

1. Right-size underutilized EC2 instances.
2. Automatically stop development and staging resources outside working hours.
3. Review RDS sizing and operating schedules.
4. Investigate growing Data Transfer expenditure.
5. Improve mandatory resource-tagging policies.
6. Monitor budget and forecast variance regularly.

Illustrative potential monthly savings were approximately:

**$169/month**

or approximately:

**10.8% of July expenditure**

These are hypothetical estimates and are not AWS-generated recommendations.

---

## Saved Reports

The following Cost Explorer reports were saved:

- `Monthly Spend by Service`
- `Daily EC2 Costs`

---

## Repository Structure

```text
ce-lab-analyzing-costs-cost-explorer/
├── README.md
├── cost-analysis.md
├── forecast-screenshot.png
├── service-breakdown-screenshot.png
└── screenshots/
    ├── daily-ec2-costs-screenshot.png
    ├── tag-allocation-screenshot.png
    ├── data-transfer-screenshot.png
    └── saved-reports-screenshot.png
```

Only the required screenshots must be included. The additional screenshots provide supporting evidence.

---

## Evidence

### Required Screenshots

- `service-breakdown-screenshot.png`
- `forecast-screenshot.png`

### Optional Supporting Screenshots

- Daily EC2 report
- Tag allocation report
- Data Transfer report
- Saved Cost Explorer reports

The AWS screenshots represent the actual training AWS account.

Where meaningful financial values were unavailable because Free Plan credits covered the account, hypothetical values were clearly identified in the written analysis.

---

## Learning Reflection

### What was the biggest cost surprise?

The rapid growth of Data Transfer was the biggest surprise. It increased approximately 34.1% from June to July despite representing only approximately 7.5% of total monthly expenditure.

### Which report would be most useful?

The Monthly Spend by Service report would be the most useful report for weekly or monthly FinOps reviews because it provides a clear overview of the largest AWS cost drivers.

### How would the forecast be explained to non-technical stakeholders?

The forecast represents an estimate based on previous spending trends rather than a guaranteed future invoice. Actual expenditure may vary because of customer growth, infrastructure changes, workload variation, or new services.

### What optimization opportunities were identified?

The primary optimization opportunities were EC2 rightsizing, non-production resource scheduling, RDS optimization, Data Transfer analysis, and stronger cost-allocation tagging.

---

## Conclusion

This lab demonstrated how AWS Cost Explorer can support FinOps activities through cost reporting, filtering, grouping, trend analysis, forecasting, tagging, and optimization investigation.

The exercise also demonstrated how cost information can be translated into business-focused findings for technical teams and financial stakeholders.