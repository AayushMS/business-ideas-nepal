# Financial Projections Template

## Overview
Financial projections help you plan for the future, identify funding needs, and set targets. This template provides a framework for 3-5 year projections.

---

## Projection Components

```mermaid
flowchart TD
    A[Financial Projections]
    A --> B[Revenue Model]
    A --> C[Cost Structure]
    A --> D[Income Statement]
    A --> E[Cash Flow]
    A --> F[Balance Sheet]
    A --> G[Key Metrics]
```

---

## Step 1: Revenue Model

### Build From Unit Economics:

```
Revenue = Volume × Price

Where Volume = f(Marketing, Conversion, Retention)
```

### Revenue Drivers Template:

```
REVENUE MODEL

Business Type: ________________

PRIMARY REVENUE STREAM:
Name: ________________
Price per unit: NPR ________________
Units Year 1: ________________
Units Year 2: ________________
Units Year 3: ________________
Units Year 4: ________________
Units Year 5: ________________

Growth assumptions:
- Year 1-2: ___% growth
- Year 2-3: ___% growth
- Year 3-4: ___% growth
- Year 4-5: ___% growth

SECONDARY REVENUE STREAM:
Name: ________________
(Repeat above)
```

### Example: SaaS Business

```
PRICING TIERS:
Basic: NPR 2,000/month
Pro: NPR 5,000/month
Enterprise: NPR 15,000/month

Customer Mix:
Basic: 60%
Pro: 30%
Enterprise: 10%

Weighted Average: NPR 4,300/month
Annual ARPU: NPR 51,600

CUSTOMER GROWTH:
Year 1: 100 customers
Year 2: 300 customers (3x)
Year 3: 700 customers (2.3x)
Year 4: 1,200 customers (1.7x)
Year 5: 1,800 customers (1.5x)

Monthly Churn: 5%

REVENUE PROJECTION:
Year 1: 100 × 51,600 × 0.6 (avg tenure) = NPR 3.1M
Year 2: 300 × 51,600 × 0.8 = NPR 12.4M
Year 3: 700 × 51,600 × 0.9 = NPR 32.5M
Year 4: 1,200 × 51,600 × 0.9 = NPR 55.7M
Year 5: 1,800 × 51,600 × 0.95 = NPR 88.2M
```

---

## Step 2: Cost Structure

### Fixed vs Variable Costs:

```mermaid
flowchart LR
    subgraph Fixed Costs
        A[Salaries]
        B[Rent]
        C[Insurance]
        D[Software]
    end

    subgraph Variable Costs
        E[COGS]
        F[Marketing]
        G[Commissions]
        H[Payment Processing]
    end
```

### Cost Projection Template:

```
FIXED COSTS (Monthly)

Salaries & Wages:
- Founders (2): NPR ________
- Developers (n): NPR ________
- Sales (n): NPR ________
- Operations (n): NPR ________
- Admin (n): NPR ________
Total Salaries: NPR ________

Rent & Utilities: NPR ________
Software & Tools: NPR ________
Insurance: NPR ________
Legal & Accounting: NPR ________
Other Fixed: NPR ________

TOTAL FIXED (Monthly): NPR ________
TOTAL FIXED (Annual): NPR ________

VARIABLE COSTS (per Unit/Customer)

Cost of Goods Sold: NPR ________
Delivery/Fulfillment: NPR ________
Payment Processing: ________%
Sales Commission: ________%
Customer Support: NPR ________
Other Variable: NPR ________

TOTAL VARIABLE per Unit: NPR ________
```

### Headcount Planning:

| Role | Y1 | Y2 | Y3 | Y4 | Y5 | Monthly Salary |
|------|----|----|----|----|----|----|
| Founder | 1 | 1 | 1 | 1 | 1 | 100,000 |
| Developer | 1 | 2 | 4 | 6 | 8 | 80,000 |
| Sales | 0 | 1 | 2 | 4 | 6 | 50,000 |
| Operations | 1 | 2 | 3 | 5 | 7 | 40,000 |
| Marketing | 0 | 1 | 2 | 3 | 4 | 50,000 |
| **Total Staff** | 3 | 7 | 12 | 19 | 26 | |
| **Monthly Payroll** | 260K | 540K | 960K | 1.4M | 1.9M | |

---

## Step 3: Projected Income Statement

### 5-Year P&L Template:

```
PROJECTED INCOME STATEMENT (NPR '000)

                        Y1      Y2      Y3      Y4      Y5
─────────────────────────────────────────────────────────────
REVENUE
Gross Revenue           ____    ____    ____    ____    ____
(-) Discounts/Returns   ____    ____    ____    ____    ____
NET REVENUE             ____    ____    ____    ____    ____

COST OF GOODS SOLD
Direct Costs            ____    ____    ____    ____    ____
Payment Processing      ____    ____    ____    ____    ____
Delivery/Fulfillment    ____    ____    ____    ____    ____
TOTAL COGS              ____    ____    ____    ____    ____

GROSS PROFIT            ____    ____    ____    ____    ____
Gross Margin %          ____%   ____%   ____%   ____%   ____%

OPERATING EXPENSES
Salaries & Wages        ____    ____    ____    ____    ____
Marketing & Sales       ____    ____    ____    ____    ____
Rent & Utilities        ____    ____    ____    ____    ____
Technology & Software   ____    ____    ____    ____    ____
Professional Services   ____    ____    ____    ____    ____
Other Operating         ____    ____    ____    ____    ____
TOTAL OPEX              ____    ____    ____    ____    ____

OPERATING INCOME (EBITDA) ____  ____    ____    ____    ____
Operating Margin %      ____%   ____%   ____%   ____%   ____%

Depreciation            ____    ____    ____    ____    ____
Interest Expense        ____    ____    ____    ____    ____

INCOME BEFORE TAX       ____    ____    ____    ____    ____
Income Tax (25%)        ____    ____    ____    ____    ____

NET INCOME              ____    ____    ____    ____    ____
Net Margin %            ____%   ____%   ____%   ____%   ____%
─────────────────────────────────────────────────────────────
```

---

## Step 4: Cash Flow Projection

### Monthly Cash Flow (Year 1):

```
MONTHLY CASH FLOW - YEAR 1 (NPR '000)

                M1    M2    M3    M4    M5    M6    M7    M8    M9   M10   M11   M12
──────────────────────────────────────────────────────────────────────────────────────
OPENING CASH    ___   ___   ___   ___   ___   ___   ___   ___   ___   ___   ___   ___

CASH IN
Revenue         ___   ___   ___   ___   ___   ___   ___   ___   ___   ___   ___   ___
Investment      ___   ___   ___   ___   ___   ___   ___   ___   ___   ___   ___   ___
Loans           ___   ___   ___   ___   ___   ___   ___   ___   ___   ___   ___   ___
TOTAL IN        ___   ___   ___   ___   ___   ___   ___   ___   ___   ___   ___   ___

CASH OUT
COGS            ___   ___   ___   ___   ___   ___   ___   ___   ___   ___   ___   ___
Salaries        ___   ___   ___   ___   ___   ___   ___   ___   ___   ___   ___   ___
Rent            ___   ___   ___   ___   ___   ___   ___   ___   ___   ___   ___   ___
Marketing       ___   ___   ___   ___   ___   ___   ___   ___   ___   ___   ___   ___
Other OpEx      ___   ___   ___   ___   ___   ___   ___   ___   ___   ___   ___   ___
Equipment       ___   ___   ___   ___   ___   ___   ___   ___   ___   ___   ___   ___
Loan Payment    ___   ___   ___   ___   ___   ___   ___   ___   ___   ___   ___   ___
Taxes           ___   ___   ___   ___   ___   ___   ___   ___   ___   ___   ___   ___
TOTAL OUT       ___   ___   ___   ___   ___   ___   ___   ___   ___   ___   ___   ___

NET CASH FLOW   ___   ___   ___   ___   ___   ___   ___   ___   ___   ___   ___   ___
CLOSING CASH    ___   ___   ___   ___   ___   ___   ___   ___   ___   ___   ___   ___
──────────────────────────────────────────────────────────────────────────────────────
```

### Annual Cash Flow Summary:

```
CASH FLOW SUMMARY (NPR '000)

                        Y1      Y2      Y3      Y4      Y5
─────────────────────────────────────────────────────────────
Opening Cash            ____    ____    ____    ____    ____

OPERATING ACTIVITIES
Net Income              ____    ____    ____    ____    ____
(+) Depreciation        ____    ____    ____    ____    ____
Changes in Working Cap  ____    ____    ____    ____    ____
Net Operating Cash      ____    ____    ____    ____    ____

INVESTING ACTIVITIES
Equipment Purchase     (____) (____) (____) (____) (____)
Other Investments      (____) (____) (____) (____) (____)
Net Investing Cash     (____) (____) (____) (____) (____)

FINANCING ACTIVITIES
Investment Raised       ____    ____    ____    ____    ____
Loans Received          ____    ____    ____    ____    ____
Loan Repayment        (____) (____) (____) (____) (____)
Net Financing Cash      ____    ____    ____    ____    ____

NET CHANGE IN CASH      ____    ____    ____    ____    ____
Closing Cash            ____    ____    ____    ____    ____
─────────────────────────────────────────────────────────────
```

---

## Step 5: Projected Balance Sheet

```
PROJECTED BALANCE SHEET (NPR '000)

                        Y1      Y2      Y3      Y4      Y5
─────────────────────────────────────────────────────────────
ASSETS

Current Assets
Cash                    ____    ____    ____    ____    ____
Accounts Receivable     ____    ____    ____    ____    ____
Inventory               ____    ____    ____    ____    ____
Prepaid Expenses        ____    ____    ____    ____    ____
Total Current           ____    ____    ____    ____    ____

Fixed Assets
Equipment               ____    ____    ____    ____    ____
Less: Depreciation     (____) (____) (____) (____) (____)
Net Fixed Assets        ____    ____    ____    ____    ____

TOTAL ASSETS            ____    ____    ____    ____    ____

─────────────────────────────────────────────────────────────
LIABILITIES

Current Liabilities
Accounts Payable        ____    ____    ____    ____    ____
Accrued Expenses        ____    ____    ____    ____    ____
Short-term Loans        ____    ____    ____    ____    ____
Total Current           ____    ____    ____    ____    ____

Long-term Liabilities
Long-term Loans         ____    ____    ____    ____    ____
Total Long-term         ____    ____    ____    ____    ____

TOTAL LIABILITIES       ____    ____    ____    ____    ____

─────────────────────────────────────────────────────────────
EQUITY

Paid-in Capital         ____    ____    ____    ____    ____
Retained Earnings       ____    ____    ____    ____    ____
TOTAL EQUITY            ____    ____    ____    ____    ____

TOTAL LIAB + EQUITY     ____    ____    ____    ____    ____
─────────────────────────────────────────────────────────────
```

---

## Step 6: Key Metrics Summary

```
KEY METRICS SUMMARY

                        Y1      Y2      Y3      Y4      Y5
─────────────────────────────────────────────────────────────
GROWTH
Revenue Growth          -       ____%   ____%   ____%   ____%
Customer Growth         -       ____%   ____%   ____%   ____%

PROFITABILITY
Gross Margin            ____%   ____%   ____%   ____%   ____%
Operating Margin        ____%   ____%   ____%   ____%   ____%
Net Margin              ____%   ____%   ____%   ____%   ____%

UNIT ECONOMICS
CAC                     ____    ____    ____    ____    ____
LTV                     ____    ____    ____    ____    ____
LTV:CAC                 ____    ____    ____    ____    ____

CASH
Burn Rate (monthly)     ____    ____    ____    ____    ____
Runway (months)         ____    ____    ____    ____    ____
Break-even Month        M___    -       -       -       -

EFFICIENCY
Revenue per Employee    ____    ____    ____    ____    ____
─────────────────────────────────────────────────────────────
```

---

## Step 7: Scenario Analysis

### Three Scenarios:

```mermaid
flowchart TD
    A[Base Case]
    B[Conservative]
    C[Optimistic]

    A -->|80% of base| B
    A -->|120% of base| C
```

### Scenario Comparison:

```
SCENARIO COMPARISON - YEAR 3 (NPR '000)

Metric          Conservative    Base        Optimistic
─────────────────────────────────────────────────────────
Revenue         ________        ________    ________
Gross Profit    ________        ________    ________
Operating Income ________       ________    ________
Net Income      ________        ________    ________
Cash Position   ________        ________    ________
Headcount       ________        ________    ________
```

### Sensitivity Analysis:

What happens if key variables change?

| Variable | -20% | Base | +20% |
|----------|------|------|------|
| Price | Revenue impact | | |
| Volume | Revenue impact | | |
| COGS | Margin impact | | |
| CAC | Profitability | | |

---

## Step 8: Funding Requirements

```
FUNDING REQUIREMENTS

Total Capital Needed: NPR ________

Use of Funds:
┌─────────────────────────────────────────┐
│ Product Development:    NPR _______ (%_)│
│ Marketing & Sales:      NPR _______ (%_)│
│ Operations:             NPR _______ (%_)│
│ Working Capital:        NPR _______ (%_)│
│ Reserve/Buffer:         NPR _______ (%_)│
└─────────────────────────────────────────┘

Funding Timeline:
- Seed Round: NPR _______ (Month ___)
- Series A: NPR _______ (Month ___)

Key Milestones for Each Round:
Seed:
- [ ] ______________________
- [ ] ______________________

Series A:
- [ ] ______________________
- [ ] ______________________
```

---

## Break-Even Analysis

### Formula:
```
Break-even Units = Fixed Costs / (Price - Variable Cost per Unit)

Break-even Revenue = Fixed Costs / Contribution Margin %
```

### Example:
```
Monthly Fixed Costs: NPR 500,000
Price per unit: NPR 1,000
Variable cost per unit: NPR 400

Contribution per unit: NPR 600
Contribution margin: 60%

Break-even units = 500,000 / 600 = 834 units/month
Break-even revenue = 500,000 / 0.60 = NPR 833,333/month
```

### Break-even Chart:

```
Revenue/Cost
    ^
    |                    /
    |                 /    Revenue
    |              /
    |           /
    |        /    _____________ Total Cost
    |     /   ____/
    |  /  ___/
    | /__/
    |/_________________________ Fixed Cost
    +-------------------------> Units
         ↑
    Break-even point
```

---

## Assumptions Documentation

```
KEY ASSUMPTIONS

REVENUE ASSUMPTIONS:
1. Customer growth rate: ___% Y1-Y2, ___% Y2-Y3...
2. Pricing remains stable / increases by ___% annually
3. Churn rate: ___% monthly
4. Seasonality: ___________________

COST ASSUMPTIONS:
1. Salary increases: ___% annually
2. Rent increases: ___% annually
3. Marketing spend: ___% of revenue
4. Payment processing: ___% of revenue

MARKET ASSUMPTIONS:
1. Market grows at ___% annually
2. No major new competitors
3. Regulatory environment stable

OPERATIONAL ASSUMPTIONS:
1. Headcount per revenue milestone: _______
2. Technology costs scale at: _______
3. Working capital: ___% of revenue
```

---

## Projection Checklist

Before finalizing projections:

- [ ] Revenue model based on realistic assumptions
- [ ] Costs include all categories (easy to miss some)
- [ ] Cash flow timing is realistic (collections, payments)
- [ ] Headcount matches operational needs
- [ ] Working capital accounted for
- [ ] Taxes included
- [ ] Scenarios considered
- [ ] Assumptions clearly documented
- [ ] Sensitivity analysis done
- [ ] Compared to industry benchmarks
- [ ] Reviewed by someone experienced

---

## Nepal-Specific Considerations

### Tax Planning:
- Corporate tax: 25%
- VAT: 13%
- TDS on various payments
- Social security contributions

### Funding Options in Nepal:
- Angel investors
- VC funds (limited but growing)
- Bank loans (collateral usually required)
- Microfinance
- Government grants (sector-specific)
- Friends & family

### Cost Benchmarks (Kathmandu):
- Office rent: NPR 200-500/sq ft
- Developer salary: NPR 50,000-150,000
- Marketing intern: NPR 15,000-25,000
- Senior manager: NPR 100,000-200,000

---

## Next Steps

After creating projections:
1. Validate assumptions with market research
2. Build tracking system for actuals vs. plan
3. Update projections quarterly
4. Use for investor discussions
