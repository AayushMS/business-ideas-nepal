# Financial Statements Guide

## Overview
Understanding financial statements is essential for running a business. This guide covers the three main statements: Income Statement, Balance Sheet, and Cash Flow Statement.

---

## The Three Financial Statements

```mermaid
flowchart TD
    subgraph Financial Statements
        A[Income Statement<br>Profitability]
        B[Balance Sheet<br>Financial Position]
        C[Cash Flow Statement<br>Cash Movement]
    end

    A -->|Net Income| B
    B -->|Beginning Cash| C
    C -->|Ending Cash| B
```

---

## 1. Income Statement (Profit & Loss)

**Purpose**: Shows profitability over a period of time.

### Structure:

```
INCOME STATEMENT
For the period: _____________

┌─────────────────────────────────────────┐
│ REVENUE                                 │
│   Sales Revenue              XXX        │
│   Service Revenue            XXX        │
│   Other Revenue              XXX        │
│   ─────────────────────────────         │
│   TOTAL REVENUE              XXX        │
├─────────────────────────────────────────┤
│ COST OF GOODS SOLD (COGS)               │
│   Direct Materials           XXX        │
│   Direct Labor               XXX        │
│   Manufacturing Overhead     XXX        │
│   ─────────────────────────────         │
│   TOTAL COGS                 XXX        │
├─────────────────────────────────────────┤
│ GROSS PROFIT                 XXX        │
│ (Revenue - COGS)                        │
├─────────────────────────────────────────┤
│ OPERATING EXPENSES                      │
│   Salaries & Wages           XXX        │
│   Rent                       XXX        │
│   Utilities                  XXX        │
│   Marketing                  XXX        │
│   Depreciation               XXX        │
│   Other Operating            XXX        │
│   ─────────────────────────────         │
│   TOTAL OPERATING EXPENSES   XXX        │
├─────────────────────────────────────────┤
│ OPERATING INCOME (EBIT)      XXX        │
├─────────────────────────────────────────┤
│ OTHER INCOME/EXPENSES                   │
│   Interest Expense           (XXX)      │
│   Interest Income            XXX        │
│   ─────────────────────────────         │
│   TOTAL OTHER                XXX        │
├─────────────────────────────────────────┤
│ INCOME BEFORE TAX            XXX        │
│   Income Tax                 (XXX)      │
├─────────────────────────────────────────┤
│ NET INCOME                   XXX        │
└─────────────────────────────────────────┘
```

### Key Metrics:

| Metric | Formula | Good Range |
|--------|---------|------------|
| Gross Margin | Gross Profit / Revenue | 30-70% |
| Operating Margin | Operating Income / Revenue | 10-25% |
| Net Margin | Net Income / Revenue | 5-20% |

### Nepal Tax Considerations:
- Corporate Tax Rate: 25% (general)
- Small business rates may apply
- VAT: 13%
- Withholding taxes on various payments

---

## 2. Balance Sheet

**Purpose**: Shows financial position at a specific point in time.

### The Accounting Equation:
```
ASSETS = LIABILITIES + EQUITY
```

### Structure:

```
BALANCE SHEET
As of: _____________

┌─────────────────────────────────────────┐
│ ASSETS                                  │
├─────────────────────────────────────────┤
│ Current Assets                          │
│   Cash & Cash Equivalents    XXX        │
│   Accounts Receivable        XXX        │
│   Inventory                  XXX        │
│   Prepaid Expenses           XXX        │
│   ─────────────────────────────         │
│   Total Current Assets       XXX        │
│                                         │
│ Non-Current Assets                      │
│   Property & Equipment       XXX        │
│   Less: Depreciation        (XXX)       │
│   Intangible Assets          XXX        │
│   Long-term Investments      XXX        │
│   ─────────────────────────────         │
│   Total Non-Current Assets   XXX        │
│                                         │
│ TOTAL ASSETS                 XXX        │
├─────────────────────────────────────────┤
│ LIABILITIES                             │
├─────────────────────────────────────────┤
│ Current Liabilities                     │
│   Accounts Payable           XXX        │
│   Short-term Loans           XXX        │
│   Accrued Expenses           XXX        │
│   Current Portion of LT Debt XXX        │
│   ─────────────────────────────         │
│   Total Current Liabilities  XXX        │
│                                         │
│ Non-Current Liabilities                 │
│   Long-term Loans            XXX        │
│   Bonds Payable              XXX        │
│   ─────────────────────────────         │
│   Total Non-Current Liab.    XXX        │
│                                         │
│ TOTAL LIABILITIES            XXX        │
├─────────────────────────────────────────┤
│ EQUITY                                  │
├─────────────────────────────────────────┤
│   Paid-in Capital            XXX        │
│   Retained Earnings          XXX        │
│   ─────────────────────────────         │
│   TOTAL EQUITY               XXX        │
│                                         │
│ TOTAL LIAB. + EQUITY         XXX        │
└─────────────────────────────────────────┘
```

### Key Ratios:

| Ratio | Formula | Meaning |
|-------|---------|---------|
| Current Ratio | Current Assets / Current Liab. | Liquidity (>1.5 good) |
| Quick Ratio | (Current Assets - Inventory) / Current Liab. | Immediate liquidity (>1 good) |
| Debt-to-Equity | Total Liabilities / Total Equity | Leverage (<2 typically) |
| Working Capital | Current Assets - Current Liab. | Operating liquidity |

---

## 3. Cash Flow Statement

**Purpose**: Shows how cash moves in and out of the business.

### The Golden Rule:
```
Profit ≠ Cash
```

### Three Sections:

```mermaid
flowchart TD
    A[Cash Flow Statement]
    A --> B[Operating Activities<br>Day-to-day business]
    A --> C[Investing Activities<br>Long-term assets]
    A --> D[Financing Activities<br>Debt and equity]

    B --> E[Net Cash from Operations]
    C --> F[Net Cash from Investing]
    D --> G[Net Cash from Financing]

    E --> H[Net Change in Cash]
    F --> H
    G --> H
```

### Structure:

```
CASH FLOW STATEMENT
For the period: _____________

┌─────────────────────────────────────────┐
│ OPERATING ACTIVITIES                    │
├─────────────────────────────────────────┤
│ Net Income                   XXX        │
│ Adjustments:                            │
│   + Depreciation             XXX        │
│   + Amortization             XXX        │
│ Changes in Working Capital:             │
│   - Increase in Receivables  (XXX)      │
│   - Increase in Inventory    (XXX)      │
│   + Increase in Payables     XXX        │
│   ─────────────────────────────         │
│ Net Cash from Operations     XXX        │
├─────────────────────────────────────────┤
│ INVESTING ACTIVITIES                    │
├─────────────────────────────────────────┤
│   Purchase of Equipment      (XXX)      │
│   Sale of Assets             XXX        │
│   Investments Made           (XXX)      │
│   ─────────────────────────────         │
│ Net Cash from Investing      (XXX)      │
├─────────────────────────────────────────┤
│ FINANCING ACTIVITIES                    │
├─────────────────────────────────────────┤
│   Proceeds from Loans        XXX        │
│   Loan Repayments           (XXX)       │
│   Owner Investment           XXX        │
│   Dividends Paid            (XXX)       │
│   ─────────────────────────────         │
│ Net Cash from Financing      XXX        │
├─────────────────────────────────────────┤
│ NET CHANGE IN CASH           XXX        │
│ Beginning Cash               XXX        │
│ ENDING CASH                  XXX        │
└─────────────────────────────────────────┘
```

### Understanding Cash Flow:

| Pattern | Operating | Investing | Financing | Stage |
|---------|-----------|-----------|-----------|-------|
| Growth | + | - | + | Startup/Expansion |
| Mature | + | - | - | Profitable, paying debt |
| Declining | - | + | - | Selling assets, paying debt |
| Crisis | - | + | + | Selling assets, borrowing |

---

## How They Connect

```mermaid
flowchart LR
    subgraph Income Statement
        A[Revenue]
        B[Expenses]
        C[Net Income]
        A --> C
        B --> C
    end

    subgraph Balance Sheet
        D[Assets]
        E[Liabilities]
        F[Equity]
        G[Retained Earnings]
    end

    subgraph Cash Flow
        H[Operating]
        I[Investing]
        J[Financing]
        K[Ending Cash]
    end

    C -->|Adds to| G
    G --> F
    C -->|Starts with| H
    K -->|Updates| D
```

---

## Financial Analysis for Startups

### Key Metrics to Track:

| Metric | Formula | What It Tells You |
|--------|---------|-------------------|
| Burn Rate | Monthly Cash Outflow | How fast you spend |
| Runway | Cash / Burn Rate | Months until cash runs out |
| Break-even Point | Fixed Costs / (Price - Variable Cost) | Units to break even |
| Customer Acquisition Cost | Marketing Spend / New Customers | Cost to get a customer |
| Lifetime Value | Avg Revenue × Lifespan | Value of a customer |
| LTV:CAC Ratio | LTV / CAC | Should be > 3:1 |

### Startup Financial Stages:

```mermaid
flowchart LR
    A[Pre-revenue] --> B[Early Revenue]
    B --> C[Growth]
    C --> D[Profitability]

    A -->|Focus| A1[Burn rate, Runway]
    B -->|Focus| B1[Unit economics, CAC]
    C -->|Focus| C1[Margins, Retention]
    D -->|Focus| D1[Cash flow, ROI]
```

---

## Nepal-Specific Financial Considerations

### Accounting Standards:
- Nepal follows Nepal Financial Reporting Standards (NFRS)
- Based on IFRS for SMEs
- Audit required for larger companies

### Common Practices:
- Fiscal year: Mid-July to Mid-July (Shrawan to Ashad)
- Monthly VAT filing
- Annual income tax filing
- TDS (Tax Deducted at Source) on payments

### Typical Startup Costs in Nepal:

| Category | Range (NPR) |
|----------|-------------|
| Company Registration | 15,000 - 50,000 |
| Office Rent (monthly) | 20,000 - 200,000 |
| Basic Equipment | 100,000 - 500,000 |
| Initial Marketing | 50,000 - 200,000 |
| Working Capital | 200,000 - 2,000,000 |

---

## Templates for Quick Reference

### Monthly P&L Tracking:

```
Month: _______

Revenue:          _______
COGS:            (_______)
Gross Profit:     _______
Operating Exp:   (_______)
Net Profit:       _______

Gross Margin:     _______%
Net Margin:       _______%
```

### Weekly Cash Position:

```
Week of: _______

Opening Cash:     _______
Cash In:          _______
Cash Out:        (_______)
Closing Cash:     _______

Runway:           _______ weeks
```

---

## Next Steps

After understanding statements:
1. Learn [Valuation Methods](valuation-methods.md)
2. Study [Startup Metrics](startup-metrics.md)
3. Build [Financial Projections](financial-projections-template.md)
