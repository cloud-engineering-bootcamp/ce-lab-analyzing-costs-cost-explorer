# AWS Cost Analysis - March 23, 2026

## Executive Summary
- **Total Spend (Last Month / Feb 2026):** ~$0.01 (very low usage account)
- **Change vs Previous Month:** Spike observed in Feb 2026 (EC2-Other charges appeared)
- **Top 3 Services:** EC2-Other, Data Transfer, VPC
- **Forecast Next Month (avg):** $19.36/month (rising trend projected toward ~$40 by June 2026)

---

## Step 2: Monthly Spend by Service (Last 6 Months)

**Report Settings:**
- Time range: 2025-09-01 — 2026-02-28 (Last 6 months)
- Granularity: Monthly
- Group by: Service
- Report saved as: "Monthly Spend by Service 1"

**Top 3 Services by Cost:**
1. **EC2-Other** — Appeared as the largest charge in Feb 2026 (red bar, ~$0.01)
2. **Data Transfer** — Consistent small charges across months (blue)
3. **VPC** — Small recurring charges (purple)

**Other services observed:** Elastic Load Balancing, S3, CloudShell, Glue

**Month-over-Month Analysis:**
- Sept–Jan 2026: Near-zero spend (account mostly idle or free tier)
- Feb 2026: Notable spike driven by EC2-Other charges
- No consistent weekend patterns detectable at this granularity

**Unusual Spikes:**
- Feb 2026 shows the first significant EC2-Other charge — likely first EC2 usage outside free tier

---

## Step 3: Daily EC2 Costs (Last 30 Days)

**Report Settings:**
- Time range: Last 30 days
- Granularity: Daily
- Filter: Service = EC2
- Group by: Instance Type

*(To be completed after running the EC2 daily report in Cost Explorer)*

**Questions to answer:**
- Which instance types cost the most? *(document after running report)*
- Weekend patterns (cost drops Sat/Sun)? *(document after running report)*
- Any unusual daily spikes? *(document after running report)*

---

## Step 4: Tag-Based Cost Allocation

**Status:** Tags not yet activated / resources not yet tagged.

- Navigated to Billing → Cost Allocation Tags to check activation status
- No Environment or Owner tags currently active
- **Action item:** Activate cost allocation tags and tag resources before next review

*(This section will be updated once tags are active and data propagates — allow 24 hours)*

---

## Step 5: Cost Forecast (Next 3 Months)

**Report Settings:**
- Time range: 2025-09-01 — 2026-06-30 (Last 6 months + Next 3 months)
- Granularity: Monthly
- Group by: None

**Forecast Results:**
- **Average forecasted cost per month: $19.36**
- **Projected trend:** Rising — graph shows costs increasing toward ~$40/month by June 2026
- **Confidence interval:** 80% confidence band visible in forecast (widening range toward June)

**Analysis:**
- Current actual spend is very low (cents), but forecast reflects a significant projected increase
- This suggests Cost Explorer is anticipating growth based on recent usage patterns (Feb 2026 spike)
- **Recommendation:** Review the Feb 2026 EC2 spike — if it was a one-time event, the forecast may overestimate future costs

**Screenshot:** See `forecast-screenshot.png`

---

## Step 6: Data Transfer Costs

**Report Settings:**
- Time range: Last 3 months
- Filter: Usage Type contains "DataTransfer"
- Group by: Service
- Granularity: Monthly

**Findings:**
- Data Transfer is visible as a service in the monthly breakdown (blue in chart)
- Charges are minimal (sub-cent) — consistent with free tier or very low traffic
- Data transfer does **not** represent >10% of costs at current scale
- **No optimization needed at this time** — revisit when workloads scale

---

## Key Findings

1. **Account is in early/low-usage phase** — most costs are sub-cent across Sept 2025–Jan 2026, with the first notable EC2-Other charge appearing in Feb 2026
2. **Forecast projects ~$19.36/month average** with an upward trend toward ~$40/month by June 2026 — driven by the Feb usage spike signal
3. **No cost allocation tags active** — cost attribution by environment/team is not yet possible; this is a gap to address before spend grows

---

## Optimization Opportunities

1. **Enable and enforce resource tagging** — Without tags, costs cannot be attributed to teams/environments. Implement a tagging policy (Environment, Owner, Project) before workloads scale. Estimated benefit: full cost visibility per team.
2. **Investigate Feb 2026 EC2-Other spike** — Determine if this is recurring (e.g., EBS snapshots, Elastic IPs, or stopped instance charges). If one-time, no action needed; if recurring, evaluate whether resources are needed.
3. **Set up a billing alert** — Given the forecast of $19.36+/month, create a CloudWatch billing alarm at a threshold (e.g., $25/month) to catch unexpected spend early.

---

## Saved Reports

| Report Name | Settings | Purpose |
|---|---|---|
| Monthly Spend by Service 1 | 6 months, Monthly, Group by Service | CFO overview — which services cost most |
| *(Add: Daily EC2 Costs)* | 30 days, Daily, Filter EC2, Group by Instance Type | Engineering — EC2 usage patterns |

---

## Screenshots
- See `forecast-screenshot.png` (Step 5 — cost forecast next 3 months)
- See `service-breakdown-screenshot.png` (Step 2 — monthly spend by service)
