# Valuation Methods & Time Value of Money

## Overview
Understanding valuation helps you make investment decisions, assess business worth, and communicate with investors. This guide covers key valuation concepts and methods.

---

## Time Value of Money (TVM)

### Core Principle:
```
Money today is worth more than the same amount in the future
```

### Why?
1. **Opportunity Cost**: Money today can be invested
2. **Inflation**: Future money has less purchasing power
3. **Risk**: Future money is uncertain

### Key Formulas:

```mermaid
flowchart LR
    A[Present Value<br>PV] -->|Compound| B[Future Value<br>FV]
    B -->|Discount| A
```

---

## Future Value (FV)

**Question**: What will today's money be worth in the future?

### Formula:
```
FV = PV × (1 + r)^n

Where:
FV = Future Value
PV = Present Value (today's amount)
r = Interest rate (decimal)
n = Number of periods
```

### Example:
```
Invest NPR 100,000 at 10% for 5 years

FV = 100,000 × (1 + 0.10)^5
FV = 100,000 × 1.6105
FV = NPR 161,051
```

### Compound Interest Table (NPR 100,000):

| Years | 5% | 10% | 15% | 20% |
|-------|-----|-----|-----|-----|
| 1 | 105,000 | 110,000 | 115,000 | 120,000 |
| 3 | 115,763 | 133,100 | 152,088 | 172,800 |
| 5 | 127,628 | 161,051 | 201,136 | 248,832 |
| 10 | 162,889 | 259,374 | 404,556 | 619,174 |

---

## Present Value (PV) - Discounting

**Question**: What is future money worth today?

### Formula:
```
PV = FV / (1 + r)^n

Or equivalently:
PV = FV × (1 + r)^(-n)
```

### Example:
```
What is NPR 500,000 in 5 years worth today at 12% discount rate?

PV = 500,000 / (1 + 0.12)^5
PV = 500,000 / 1.7623
PV = NPR 283,713
```

### Discount Factor Table:

| Years | 8% | 10% | 12% | 15% |
|-------|-----|-----|-----|-----|
| 1 | 0.926 | 0.909 | 0.893 | 0.870 |
| 2 | 0.857 | 0.826 | 0.797 | 0.756 |
| 3 | 0.794 | 0.751 | 0.712 | 0.658 |
| 5 | 0.681 | 0.621 | 0.567 | 0.497 |
| 10 | 0.463 | 0.386 | 0.322 | 0.247 |

---

## Choosing a Discount Rate

### Factors to Consider:

```mermaid
flowchart TD
    A[Discount Rate]
    A --> B[Risk-free Rate<br>Government bonds]
    A --> C[Risk Premium<br>Business risk]
    A --> D[Opportunity Cost<br>Alternative returns]
```

### Typical Rates by Risk Level:

| Risk Level | Description | Rate |
|------------|-------------|------|
| Very Low | Government bonds | 4-6% |
| Low | Established business | 8-12% |
| Medium | Growing business | 12-18% |
| High | Startup, unproven | 20-35% |
| Very High | Pre-revenue startup | 35-50%+ |

### Nepal Context:
- Bank deposit rates: 7-10%
- Bank lending rates: 10-15%
- Inflation rate: 5-8%
- Real discount rate should exceed inflation

---

## Net Present Value (NPV)

**Question**: Is this investment worth making?

### Formula:
```
NPV = -Initial Investment + Σ(Cash Flow_t / (1 + r)^t)

Decision Rule:
NPV > 0 → Accept investment
NPV < 0 → Reject investment
```

### Example Calculation:

```
Investment: NPR 1,000,000
Expected cash flows over 5 years
Discount rate: 15%

Year 0: -1,000,000 (investment)
Year 1: +200,000
Year 2: +300,000
Year 3: +400,000
Year 4: +400,000
Year 5: +500,000

NPV Calculation:
Year 0: -1,000,000 × 1.000     = -1,000,000
Year 1:    200,000 × 0.870     =    173,913
Year 2:    300,000 × 0.756     =    226,843
Year 3:    400,000 × 0.658     =    263,006
Year 4:    400,000 × 0.572     =    228,701
Year 5:    500,000 × 0.497     =    248,588

NPV = 141,051 ✓ Positive - Accept
```

### NPV Decision Framework:

```mermaid
flowchart TD
    A[Calculate NPV]
    A --> B{NPV > 0?}
    B -->|Yes| C[Investment adds value]
    B -->|No| D[Investment destroys value]
    C --> E{Compare alternatives}
    D --> F[Reject or renegotiate]
    E --> G[Choose highest NPV]
```

---

## Internal Rate of Return (IRR)

**Question**: What rate of return does this investment generate?

### Definition:
```
IRR is the discount rate that makes NPV = 0
```

### Decision Rule:
```
IRR > Required Return → Accept
IRR < Required Return → Reject
```

### Example:
```
From previous example:
Investment: NPR 1,000,000
Cash flows: 200K, 300K, 400K, 400K, 500K

Using trial and error or Excel/calculator:
IRR ≈ 22%

If required return is 15%:
22% > 15% → Accept investment
```

### IRR Limitations:
- Multiple IRRs possible with unusual cash flows
- Can't compare different sized investments
- Assumes reinvestment at IRR rate

---

## Payback Period

**Question**: How long until I recover my investment?

### Simple Payback:
```
Payback Period = Initial Investment / Annual Cash Flow

(For uneven cash flows, calculate cumulative)
```

### Example:
```
Investment: NPR 1,000,000
Annual cash flows: 200K, 300K, 400K, 400K, 500K

Cumulative:
Year 1: 200,000 (800K remaining)
Year 2: 500,000 (500K remaining)
Year 3: 900,000 (100K remaining)
Year 4: 1,300,000 (recovered!)

Payback = 3 + (100,000/400,000) = 3.25 years
```

### Discounted Payback:
Same concept but using discounted cash flows.

### Payback Rules of Thumb:

| Business Type | Acceptable Payback |
|---------------|-------------------|
| Low risk, stable | 5-7 years |
| Medium risk | 3-5 years |
| High risk, startup | 2-3 years |
| Very high risk | 1-2 years |

---

## Business Valuation Methods

### Method Overview:

```mermaid
flowchart TD
    A[Valuation Methods]
    A --> B[Income-Based]
    A --> C[Market-Based]
    A --> D[Asset-Based]

    B --> B1[DCF]
    B --> B2[Earnings Multiple]

    C --> C1[Comparable Companies]
    C --> C2[Recent Transactions]

    D --> D1[Book Value]
    D --> D2[Liquidation Value]
```

---

## Discounted Cash Flow (DCF)

**Best for**: Established businesses with predictable cash flows

### Formula:
```
Business Value = Σ(FCF_t / (1+r)^t) + Terminal Value

Where:
FCF = Free Cash Flow
r = Discount rate (WACC)
Terminal Value = Value beyond projection period
```

### Terminal Value Methods:

**Gordon Growth Model:**
```
Terminal Value = FCF × (1 + g) / (r - g)

Where:
g = Long-term growth rate (typically 2-4%)
r = Discount rate
```

### DCF Example:

```
Free Cash Flows (NPR millions):
Year 1: 10
Year 2: 15
Year 3: 20
Year 4: 25
Year 5: 30

Discount Rate: 18%
Terminal Growth: 3%

Present Value of Cash Flows:
Year 1: 10 / 1.18¹ = 8.47
Year 2: 15 / 1.18² = 10.77
Year 3: 20 / 1.18³ = 12.18
Year 4: 25 / 1.18⁴ = 12.89
Year 5: 30 / 1.18⁵ = 13.11

Sum of PV: 57.42 million

Terminal Value:
TV = 30 × 1.03 / (0.18 - 0.03) = 206 million
PV of TV = 206 / 1.18⁵ = 90.03 million

Business Value = 57.42 + 90.03 = 147.45 million
```

---

## Comparable Company Analysis

**Best for**: When similar companies have known valuations

### Common Multiples:

| Multiple | Formula | Best For |
|----------|---------|----------|
| P/E | Price / Earnings | Profitable companies |
| EV/Revenue | Enterprise Value / Revenue | High growth |
| EV/EBITDA | EV / EBITDA | Capital intensive |
| P/S | Price / Sales | Early stage |

### Process:
1. Identify comparable companies
2. Calculate their multiples
3. Apply average/median to your company

### Example:
```
Comparable companies trade at 3x Revenue

Your Revenue: NPR 50 million
Implied Value: 50 × 3 = NPR 150 million
```

### Nepal Context:
Limited public company data, but can use:
- Recent acquisition prices
- Industry rule of thumb
- Regional comparables (India, SE Asia)

---

## Startup Valuation Methods

### Pre-Revenue Valuation:

| Method | Approach |
|--------|----------|
| Berkus Method | Assign values to milestones |
| Scorecard | Compare to average funded startup |
| Risk Factor | Start high, discount for risks |
| Venture Capital | Work backward from exit |

### Berkus Method:

| Element | If Exists | Value |
|---------|-----------|-------|
| Sound Idea | Yes | up to $500K |
| Prototype | Yes | up to $500K |
| Quality Team | Yes | up to $500K |
| Strategic Relationships | Yes | up to $500K |
| Product Rollout/Sales | Yes | up to $500K |
| **Maximum** | | **$2.5M** |

*Adjust amounts for Nepal market (typically 10-20% of US values)*

### Venture Capital Method:

```
Post-money Valuation = Exit Value / Expected Return

Pre-money = Post-money - Investment Amount

Example:
Expected exit: NPR 500 million in 5 years
Required return: 10x (for early stage)
Post-money today: 500M / 10 = NPR 50 million

If investing NPR 10 million:
Pre-money = 50M - 10M = NPR 40 million
```

---

## Opportunity Cost Analysis

### Definition:
```
Opportunity Cost = Value of Next Best Alternative
```

### Framework:

```mermaid
flowchart TD
    A[Decision]
    A --> B[Option A<br>Start Business]
    A --> C[Option B<br>Job Salary]
    A --> D[Option C<br>Invest in Stocks]

    B --> E[Calculate NPV]
    C --> E
    D --> E

    E --> F[Choose Highest Value]
```

### Example:
```
Option A: Start business
- Investment: NPR 2 million
- Expected NPV of returns: NPR 5 million
- Time commitment: Full time

Option B: Keep job
- Salary over 5 years (PV): NPR 3 million
- No capital at risk

Option C: Invest capital
- Expected return at 12%: NPR 3.5 million
- Keep salary: NPR 3 million
- Total: NPR 6.5 million

Analysis:
Option A gives NPR 5M but sacrifices salary
True NPV of A = 5M - 3M = 2M (accounting for lost salary)
Option C gives NPR 6.5M

Decision: Unless business has strategic value, Option C wins
```

---

## Quick Reference: When to Use Each Method

| Situation | Best Method |
|-----------|-------------|
| Stable cash flows | DCF |
| Comparable data exists | Multiples |
| Pre-revenue startup | Berkus/Scorecard |
| Raising investment | VC Method |
| Buying existing business | DCF + Multiples |
| Simple go/no-go | NPV |
| Comparing investments | IRR |
| Cash planning | Payback Period |

---

## Valuation Template

```
VALUATION SUMMARY

Business: ________________
Date: ________________

METHOD 1: DCF
Projected FCFs: ________________
Discount Rate: ______%
Terminal Growth: ______%
Value: NPR ________________

METHOD 2: Comparable Multiples
Multiple used: ______x ______
Comparable basis: ________________
Value: NPR ________________

METHOD 3: (Other)
Approach: ________________
Value: NPR ________________

VALUATION RANGE:
Low: NPR ________________
Mid: NPR ________________
High: NPR ________________

KEY ASSUMPTIONS:
1. ________________
2. ________________
3. ________________
```

---

## Next Steps

After understanding valuation:
1. Learn [Startup Metrics](startup-metrics.md)
2. Build [Financial Projections](financial-projections-template.md)
