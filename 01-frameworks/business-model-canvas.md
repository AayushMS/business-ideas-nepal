# Business Model Canvas

## Overview
The Business Model Canvas is a strategic tool for designing, analyzing, and iterating business models. Created by Alexander Osterwalder, it provides a visual framework for understanding how a business creates, delivers, and captures value.

---

## The Nine Building Blocks

```mermaid
flowchart TD
    subgraph Business Model Canvas
        KP[Key Partners]
        KA[Key Activities]
        KR[Key Resources]
        VP[Value Propositions]
        CR[Customer Relationships]
        CH[Channels]
        CS[Customer Segments]
        C$[Cost Structure]
        R$[Revenue Streams]
    end

    KP --> KA
    KA --> VP
    KR --> VP
    VP --> CR
    VP --> CH
    CR --> CS
    CH --> CS
    KA --> C$
    KR --> C$
    KP --> C$
    CS --> R$
```

---

## Visual Canvas Layout

```
┌─────────────────┬─────────────────┬─────────────────┬─────────────────┬─────────────────┐
│                 │                 │                 │                 │                 │
│  KEY PARTNERS   │ KEY ACTIVITIES  │                 │   CUSTOMER      │   CUSTOMER      │
│                 │                 │     VALUE       │ RELATIONSHIPS   │   SEGMENTS      │
│                 ├─────────────────┤  PROPOSITIONS   │                 │                 │
│                 │                 │                 ├─────────────────┤                 │
│                 │ KEY RESOURCES   │                 │   CHANNELS      │                 │
│                 │                 │                 │                 │                 │
│                 │                 │                 │                 │                 │
├─────────────────┴─────────────────┴─────────────────┴─────────────────┴─────────────────┤
│                                                                                         │
│        COST STRUCTURE                           │         REVENUE STREAMS               │
│                                                                                         │
└─────────────────────────────────────────────────────────────────────────────────────────┘
```

---

## Block 1: Customer Segments

**Question**: For whom are we creating value? Who are our most important customers?

### Types of Segments:

| Type | Description | Example |
|------|-------------|---------|
| Mass Market | No specific segments | Consumer goods |
| Niche Market | Specialized, specific | Luxury goods |
| Segmented | Different needs, slight variations | Banking tiers |
| Diversified | Unrelated segments | Amazon (retail + AWS) |
| Multi-sided | Interdependent segments | Platforms |

### Nepal Customer Segments to Consider:
- Young professionals (25-35)
- Students (16-25)
- Business owners (SMEs)
- Housewives/homemakers
- Tourists (domestic/international)
- Diaspora (remittance senders)
- Rural farmers
- Government employees

### Key Questions:
- Who are we creating value for?
- Who will pay for it?
- What are their characteristics?
- What are their needs?

---

## Block 2: Value Propositions

**Question**: What value do we deliver? Which problems do we solve?

### Value Creation Elements:

```mermaid
mindmap
  root((Value))
    Functional
      Performance
      Customization
      Getting job done
      Price
    Emotional
      Design
      Brand/Status
      Risk reduction
    Life-changing
      Self-actualization
      Motivation
```

### Value Proposition Types:

| Type | Description | Example |
|------|-------------|---------|
| Newness | New, didn't exist | Smartphones |
| Performance | Better than alternatives | Faster delivery |
| Customization | Tailored to needs | Custom software |
| Design | Superior aesthetics | Apple products |
| Brand/Status | Social value | Luxury brands |
| Price | Cheaper | Budget airlines |
| Cost Reduction | Saves money | Automation |
| Risk Reduction | Lower risk | Insurance |
| Accessibility | Available to more | Mobile banking |
| Convenience | Easier to use | One-click ordering |

### Value Proposition Canvas:

```
CUSTOMER PROFILE          VALUE MAP
┌──────────────────┐      ┌──────────────────┐
│                  │      │                  │
│   Customer       │      │    Products      │
│     Jobs         │<─────│   & Services     │
│                  │      │                  │
├──────────────────┤      ├──────────────────┤
│                  │      │                  │
│     Pains        │<─────│  Pain Relievers  │
│                  │      │                  │
├──────────────────┤      ├──────────────────┤
│                  │      │                  │
│     Gains        │<─────│  Gain Creators   │
│                  │      │                  │
└──────────────────┘      └──────────────────┘
```

---

## Block 3: Channels

**Question**: How do we reach our customers? How do we deliver value?

### Channel Phases:

```mermaid
flowchart LR
    A[Awareness] --> B[Evaluation]
    B --> C[Purchase]
    C --> D[Delivery]
    D --> E[After Sales]
```

### Channel Types for Nepal:

| Channel | Reach | Cost | Control |
|---------|-------|------|---------|
| Own website | Medium | Medium | High |
| Social media | High | Low | Medium |
| Physical store | Low | High | High |
| Marketplace | High | Medium | Low |
| Agents/Resellers | Medium | Variable | Low |
| WhatsApp/Viber | Medium | Low | Medium |
| Word of mouth | Medium | Low | Low |

### Nepal-Specific Channels:
- **Social Media**: Facebook dominates, Instagram growing
- **Messaging**: Viber widely used, WhatsApp growing
- **Marketplaces**: Daraz, SastoDeal
- **Payment**: eSewa, Khalti, bank apps
- **Physical**: Local shops, markets
- **Media**: FM radio still relevant, YouTube growing

---

## Block 4: Customer Relationships

**Question**: What type of relationship does each segment expect?

### Relationship Types:

| Type | Description | Cost | Engagement |
|------|-------------|------|------------|
| Personal | Dedicated human interaction | High | High |
| Self-Service | No direct relationship | Low | Low |
| Automated | Automated personalization | Medium | Medium |
| Communities | User-to-user connection | Low | High |
| Co-Creation | Customers help create value | Medium | High |

### Nepal Relationship Considerations:
- Relationships matter greatly in Nepali business
- Trust takes time to build
- Word-of-mouth is powerful
- Personal touch expected in services
- Family/community networks important
- Loyalty once established is strong

---

## Block 5: Revenue Streams

**Question**: For what value are customers willing to pay? How do they pay?

### Revenue Types:

```mermaid
flowchart TD
    A[Revenue Streams]
    A --> B[Transaction Revenue]
    A --> C[Recurring Revenue]

    B --> B1[Asset Sale]
    B --> B2[Usage Fee]
    B --> B3[Brokerage]

    C --> C1[Subscription]
    C --> C2[Lending/Leasing]
    C --> C3[Licensing]
```

### Pricing Mechanisms:

| Fixed Pricing | Dynamic Pricing |
|---------------|-----------------|
| List price | Negotiation |
| Product feature dependent | Yield management |
| Customer segment dependent | Real-time market |
| Volume dependent | Auctions |

### Nepal Revenue Considerations:
- Price sensitivity is high
- Installment payments popular (EMI)
- Cash still preferred for many
- Digital payments growing rapidly
- Subscription models gaining acceptance
- Freemium works for digital products

---

## Block 6: Key Resources

**Question**: What key resources does our value proposition require?

### Resource Categories:

| Category | Examples |
|----------|----------|
| Physical | Buildings, vehicles, equipment |
| Intellectual | Brands, patents, data, software |
| Human | Skilled staff, expertise |
| Financial | Cash, credit, stock options |

### Nepal Resource Considerations:
- Skilled human resources scarce in some areas
- Import dependency for equipment
- Real estate expensive in Kathmandu
- Access to capital challenging for startups
- Relationships as key resource

---

## Block 7: Key Activities

**Question**: What key activities does our value proposition require?

### Activity Categories:

| Category | Description | Examples |
|----------|-------------|----------|
| Production | Making things | Manufacturing, cooking |
| Problem Solving | Creating solutions | Consulting, software dev |
| Platform/Network | Maintaining platform | Marketplace management |

### Critical Activities for Different Models:

| Business Type | Key Activities |
|---------------|----------------|
| Product | Design, manufacturing, delivery |
| Service | Service delivery, quality control |
| Platform | Platform development, matching |
| Content | Content creation, distribution |

---

## Block 8: Key Partners

**Question**: Who are our key partners and suppliers?

### Partnership Types:

```mermaid
flowchart TD
    A[Partnerships]
    A --> B[Strategic Alliance<br>Non-competitors]
    A --> C[Coopetition<br>Competitors]
    A --> D[Joint Ventures<br>New business]
    A --> E[Buyer-Supplier<br>Reliable supplies]
```

### Why Partner?
- **Optimization**: Reduce costs, economies of scale
- **Risk Reduction**: Share uncertainty
- **Acquisition**: Gain resources/capabilities
- **Market Access**: Reach new segments

### Nepal Partnership Considerations:
- Family/friend partnerships common
- Trust-based relationships critical
- Exclusive arrangements valued
- Government partnerships sometimes necessary
- Import partners for foreign goods

---

## Block 9: Cost Structure

**Question**: What are the most important costs?

### Cost Types:

| Type | Description | Examples |
|------|-------------|----------|
| Fixed Costs | Don't change with volume | Rent, salaries |
| Variable Costs | Change with volume | Materials, commissions |
| Economies of Scale | Costs decrease at volume | Bulk purchasing |
| Economies of Scope | Costs decrease with scope | Shared resources |

### Cost-Driven vs Value-Driven:

```mermaid
flowchart LR
    subgraph Cost-Driven
        A[Minimize costs]
        B[Automation]
        C[Outsourcing]
    end

    subgraph Value-Driven
        D[Premium value]
        E[Personalization]
        F[High service]
    end
```

### Nepal Cost Considerations:
- Labor costs relatively low
- Real estate expensive in prime areas
- Import duties significant
- Energy costs moderate
- Compliance costs often underestimated
- Hidden costs in bureaucracy

---

## Complete Canvas Template

```
BUSINESS MODEL CANVAS

Company/Idea: ________________
Date: ________________

┌────────────────────────────────────────────────────────────────────────────────────────────┐
│                                                                                            │
│  KEY PARTNERS              KEY ACTIVITIES           VALUE PROPOSITIONS                     │
│  ─────────────            ──────────────           ────────────────────                    │
│  •                        •                        •                                       │
│  •                        •                        •                                       │
│  •                        •                        •                                       │
│                           ──────────────                                                   │
│                           KEY RESOURCES            CUSTOMER                CUSTOMER        │
│                           ─────────────            RELATIONSHIPS           SEGMENTS        │
│                           •                        ─────────────           ─────────       │
│                           •                        •                       •               │
│                           •                        •                       •               │
│                                                    ─────────────           •               │
│                                                    CHANNELS                                │
│                                                    ────────                                │
│                                                    •                                       │
│                                                    •                                       │
├────────────────────────────────────────────────────────────────────────────────────────────┤
│                                                                                            │
│  COST STRUCTURE                                    REVENUE STREAMS                         │
│  ──────────────                                    ───────────────                         │
│  Fixed:                                            •                                       │
│  •                                                 •                                       │
│  Variable:                                         •                                       │
│  •                                                                                         │
│                                                                                            │
└────────────────────────────────────────────────────────────────────────────────────────────┘
```

---

## Example: Food Delivery App in Kathmandu

```
BUSINESS MODEL CANVAS - FoodExpress Nepal

CUSTOMER SEGMENTS:
• Young professionals (25-35) in Kathmandu
• Office workers during lunch
• Families ordering dinner
• Late-night food seekers

VALUE PROPOSITIONS:
• 30-minute delivery guarantee
• Wide restaurant selection
• Easy ordering via app
• Real-time tracking
• Secure digital payment

CHANNELS:
• Mobile app (primary)
• Facebook/Instagram ads
• Referral program
• Restaurant partnerships

CUSTOMER RELATIONSHIPS:
• Self-service app
• Customer support via chat
• Loyalty points program
• Push notifications

REVENUE STREAMS:
• Delivery fee (NPR 50-100)
• Restaurant commission (15-20%)
• Premium listing for restaurants
• Subscription for free delivery

KEY RESOURCES:
• Mobile app & backend
• Delivery fleet (bikes)
• Restaurant network
• Customer data

KEY ACTIVITIES:
• Platform maintenance
• Rider recruitment & management
• Restaurant onboarding
• Marketing & growth

KEY PARTNERS:
• Restaurants
• Payment providers (eSewa, Khalti)
• Cloud services
• Insurance provider

COST STRUCTURE:
Fixed: Tech team, office, app maintenance
Variable: Rider payments, marketing, payment fees
```

---

## Iteration Process

```mermaid
flowchart TD
    A[Draft Canvas] --> B[Identify Assumptions]
    B --> C[Test Assumptions]
    C --> D{Valid?}
    D -->|Yes| E[Keep]
    D -->|No| F[Pivot]
    F --> A
    E --> G[Refine]
    G --> A
```

### Questions for Each Block:
1. What assumptions are we making?
2. What evidence supports this?
3. How can we test this quickly?
4. What would change if we're wrong?

---

## Next Steps

After completing your canvas:
1. Test assumptions with [Customer Discovery](../05-exercises/customer-discovery.md)
2. Build [Financial Projections](../02-financial/financial-projections-template.md)
3. Create [30-Day Validation Plan](../05-exercises/30-day-validation-plan.md)
