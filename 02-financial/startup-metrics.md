# Startup Metrics & KPIs

## Overview
Tracking the right metrics helps you understand business health, make data-driven decisions, and communicate with stakeholders. This guide covers essential startup metrics.

---

## Metric Categories

```mermaid
flowchart TD
    A[Startup Metrics]
    A --> B[Growth Metrics]
    A --> C[Revenue Metrics]
    A --> D[Unit Economics]
    A --> E[Cash Metrics]
    A --> F[Engagement Metrics]
```

---

## Growth Metrics

### 1. Monthly Recurring Revenue (MRR)

**Definition**: Predictable revenue generated each month

```
MRR = Number of Customers × Average Revenue Per Customer

Growth Rate = (MRR This Month - MRR Last Month) / MRR Last Month × 100
```

### MRR Breakdown:

| Component | Description |
|-----------|-------------|
| New MRR | From new customers |
| Expansion MRR | Upgrades, cross-sells |
| Churned MRR | Lost customers |
| Contraction MRR | Downgrades |
| Net New MRR | New + Expansion - Churn - Contraction |

### 2. Annual Recurring Revenue (ARR)
```
ARR = MRR × 12
```

### 3. User Growth Rate

```
Growth Rate = (Users End - Users Start) / Users Start × 100

Month-over-Month (MoM)
Year-over-Year (YoY)
```

### Growth Benchmarks:

| Stage | Good Growth (MoM) |
|-------|-------------------|
| Early | 15-20%+ |
| Growth | 8-15% |
| Mature | 3-8% |

---

## Customer Metrics

### 1. Customer Acquisition Cost (CAC)

**Definition**: Cost to acquire one new customer

```
CAC = Total Sales & Marketing Cost / Number of New Customers

Example:
Marketing spend: NPR 500,000/month
Sales salaries: NPR 300,000/month
New customers: 100

CAC = 800,000 / 100 = NPR 8,000
```

### CAC by Channel:
Track separately for each channel to optimize spend.

| Channel | Spend | Customers | CAC |
|---------|-------|-----------|-----|
| Facebook | 200K | 30 | 6,667 |
| Google | 150K | 20 | 7,500 |
| Referral | 50K | 35 | 1,429 |
| Content | 100K | 15 | 6,667 |

### 2. Customer Lifetime Value (LTV/CLV)

**Definition**: Total revenue expected from a customer

```
Simple LTV = Average Revenue per Customer × Customer Lifespan

Better Formula:
LTV = (ARPU × Gross Margin) / Churn Rate

Where:
ARPU = Average Revenue Per User (monthly)
Gross Margin = (Revenue - COGS) / Revenue
Churn Rate = Monthly customer churn
```

### Example:
```
ARPU: NPR 2,000/month
Gross Margin: 60%
Monthly Churn: 5%

LTV = (2,000 × 0.60) / 0.05 = NPR 24,000
```

### 3. LTV:CAC Ratio

**Definition**: Return on customer acquisition investment

```
LTV:CAC = Customer Lifetime Value / Customer Acquisition Cost

Benchmarks:
< 1:1 → Losing money on each customer
1:1 - 3:1 → Unsustainable
3:1 → Good
> 5:1 → Great (or under-investing in growth)
```

### Payback Period

```
CAC Payback = CAC / (ARPU × Gross Margin)

Example:
CAC: NPR 8,000
ARPU: NPR 2,000
Gross Margin: 60%

Payback = 8,000 / (2,000 × 0.60) = 6.7 months
```

---

## Revenue Metrics

### 1. Average Revenue Per User (ARPU)

```
ARPU = Total Revenue / Number of Active Users

Monthly ARPU
Annual ARPU
```

### 2. Average Order Value (AOV)

```
AOV = Total Revenue / Number of Orders

Example:
Monthly revenue: NPR 1,000,000
Orders: 2,000

AOV = 1,000,000 / 2,000 = NPR 500
```

### 3. Revenue Per Employee

```
Revenue per Employee = Total Revenue / Number of Employees

Benchmark varies by industry:
- Tech/SaaS: $200K-$500K per employee
- Service: $100K-$200K per employee
```

---

## Unit Economics

### Definition:
Direct revenues and costs associated with a single unit (customer, order, transaction)

```mermaid
flowchart LR
    A[Revenue per Unit] --> B[Gross Profit per Unit]
    C[COGS per Unit] --> B
    B --> D{Positive?}
    D -->|Yes| E[Scalable]
    D -->|No| F[Fix before scaling]
```

### Unit Economics Template:

```
UNIT ECONOMICS ANALYSIS

Revenue per Unit:         NPR _______
(-) Variable Costs:
    Product/Service Cost: NPR _______
    Delivery/Fulfillment: NPR _______
    Payment Processing:   NPR _______
    Customer Support:     NPR _______
    ─────────────────────────────────
    Total Variable Cost:  NPR _______

Contribution Margin:      NPR _______
Contribution Margin %:    _______%

Customer Metrics:
    Average Orders/Year:  _______
    Annual Contribution:  NPR _______
    Customer Lifespan:    _______ years
    Lifetime Contribution: NPR _______
    CAC:                  NPR _______
    ─────────────────────────────────
    Lifetime Value - CAC: NPR _______
```

### Example: Food Delivery

```
Revenue per Order: NPR 600
- Restaurant payout (75%): NPR 450
- Rider payment: NPR 80
- Payment processing (2%): NPR 12
= Gross Profit: NPR 58

Average orders per customer: 4/month
Monthly gross profit per customer: NPR 232
Customer lifespan: 12 months
LTV: NPR 2,784

CAC: NPR 500
LTV:CAC = 5.6:1 ✓
```

---

## Churn Metrics

### 1. Customer Churn Rate

```
Customer Churn Rate = Customers Lost / Customers at Start × 100

Example:
Start of month: 1,000 customers
End of month: 950 customers
New customers: 80

Churned = 1,000 - 950 + 80 = 130
Churn Rate = 130 / 1,000 = 13%
```

### 2. Revenue Churn (Net Revenue Retention)

```
Net Revenue Retention =
(Starting MRR + Expansion - Contraction - Churn) / Starting MRR × 100

NRR > 100% → Growth even without new customers
NRR < 100% → Leaking revenue
```

### Churn Benchmarks:

| Business Type | Monthly Churn | Annual Churn |
|---------------|---------------|--------------|
| Enterprise B2B | 0.5-1% | 5-12% |
| SMB B2B | 3-5% | 30-50% |
| B2C Subscription | 5-8% | 50-70% |
| B2C Consumer | 10-15% | 70-90% |

### 3. Cohort Analysis

Track retention by customer cohort (when they joined):

```
         Month 1  Month 2  Month 3  Month 4  Month 5
Jan '24   100%     85%      75%      70%      68%
Feb '24   100%     82%      72%      65%       -
Mar '24   100%     88%      78%       -        -
Apr '24   100%     84%       -        -        -
May '24   100%      -        -        -        -
```

---

## Cash Metrics

### 1. Burn Rate

```
Gross Burn = Total Monthly Expenses
Net Burn = Monthly Expenses - Monthly Revenue

Example:
Monthly expenses: NPR 2,000,000
Monthly revenue: NPR 800,000

Gross Burn: NPR 2,000,000
Net Burn: NPR 1,200,000
```

### 2. Runway

```
Runway = Cash on Hand / Net Burn Rate

Example:
Cash: NPR 10,000,000
Net Burn: NPR 1,200,000

Runway = 10,000,000 / 1,200,000 = 8.3 months
```

### Runway Guidelines:

| Stage | Minimum Runway |
|-------|----------------|
| Pre-seed | 12-18 months |
| Seed | 18-24 months |
| Series A+ | 18-24 months |

### 3. Cash Conversion Cycle

```
CCC = Days Inventory + Days Receivables - Days Payables

Lower is better (cash circulates faster)
```

---

## Engagement Metrics

### 1. Daily/Monthly Active Users (DAU/MAU)

```
DAU = Unique users in 24 hours
MAU = Unique users in 30 days
```

### 2. Stickiness

```
Stickiness = DAU / MAU × 100

Example:
DAU: 500
MAU: 2,000

Stickiness = 500 / 2,000 = 25%
```

### Stickiness Benchmarks:

| Level | DAU/MAU |
|-------|---------|
| Low | < 10% |
| Average | 10-20% |
| Good | 20-40% |
| Excellent | > 40% |

### 3. Session Metrics

- **Session Duration**: Time spent per visit
- **Sessions per User**: How often users return
- **Pages/Actions per Session**: Depth of engagement

---

## Conversion Metrics

### 1. Conversion Rate

```
Conversion Rate = Conversions / Visitors × 100

Example:
Website visitors: 10,000
Sign-ups: 500

Conversion = 500 / 10,000 = 5%
```

### 2. Funnel Analysis

```mermaid
flowchart TD
    A[Visitors: 10,000] -->|50% view product| B[Product Page: 5,000]
    B -->|20% add to cart| C[Cart: 1,000]
    C -->|30% start checkout| D[Checkout: 300]
    D -->|70% complete| E[Purchase: 210]
```

### Conversion Benchmarks:

| Stage | Typical Rate |
|-------|--------------|
| Visit → Sign-up | 2-5% |
| Sign-up → Activation | 20-40% |
| Free → Paid | 3-10% |
| Cart → Purchase | 60-80% |

### 3. Activation Rate

```
Activation Rate = Users Who Complete Key Action / Total Sign-ups × 100
```

Define your "aha moment" - the action that predicts retention.

---

## Marketing Metrics

### 1. Return on Ad Spend (ROAS)

```
ROAS = Revenue from Ads / Ad Spend

Example:
Ad spend: NPR 100,000
Revenue attributed: NPR 400,000

ROAS = 400,000 / 100,000 = 4x
```

### 2. Cost Per Lead (CPL)

```
CPL = Marketing Spend / Leads Generated
```

### 3. Customer Concentration

```
Revenue from Top 10% Customers / Total Revenue

< 25% → Healthy
> 50% → Risky concentration
```

---

## Metrics Dashboard Template

```
WEEKLY METRICS DASHBOARD

Week of: ________________

GROWTH
┌─────────────────────────────────────────┐
│ New Users:          _____ (↑↓ __%)     │
│ Active Users (WAU): _____ (↑↓ __%)     │
│ Revenue:         NPR _____ (↑↓ __%)    │
│ Orders:             _____ (↑↓ __%)     │
└─────────────────────────────────────────┘

UNIT ECONOMICS
┌─────────────────────────────────────────┐
│ AOV:             NPR _____              │
│ Contribution:    NPR _____              │
│ CAC:             NPR _____              │
│ LTV:             NPR _____              │
│ LTV:CAC:         _____:1                │
└─────────────────────────────────────────┘

CASH
┌─────────────────────────────────────────┐
│ Cash on Hand:    NPR _____              │
│ Net Burn:        NPR _____              │
│ Runway:          _____ months           │
└─────────────────────────────────────────┘

ENGAGEMENT
┌─────────────────────────────────────────┐
│ DAU:                _____               │
│ WAU:                _____               │
│ Stickiness:         _____%              │
│ Retention (Week 1): _____%              │
└─────────────────────────────────────────┘

KEY OBSERVATIONS:
1. _____________________________________
2. _____________________________________
3. _____________________________________

ACTIONS FOR NEXT WEEK:
1. _____________________________________
2. _____________________________________
3. _____________________________________
```

---

## Metrics by Business Stage

### Pre-Launch:
- Market research metrics
- Landing page conversion
- Waitlist size
- Engagement with content

### Early Stage (0-100 customers):
- Activation rate
- Retention (cohort)
- NPS/Customer feedback
- Product usage

### Growth Stage (100-1000 customers):
- CAC and LTV
- Unit economics
- Conversion funnel
- Channel efficiency

### Scale Stage (1000+ customers):
- Net revenue retention
- CAC payback
- Gross margin
- Revenue per employee

---

## Common Mistakes

### 1. Vanity Metrics
Bad: Total downloads, page views, social followers
Better: Active users, conversion rates, revenue

### 2. Not Tracking Cohorts
Bad: Overall retention
Better: Retention by cohort, by acquisition channel

### 3. Ignoring Leading Indicators
Bad: Only tracking revenue (lagging)
Better: Also tracking engagement, activation (leading)

### 4. Too Many Metrics
Bad: Tracking 50 metrics
Better: 5-7 key metrics that matter most

---

## Next Steps

After understanding metrics:
1. Build [Financial Projections](financial-projections-template.md)
2. Create tracking dashboards
3. Set up analytics tools
