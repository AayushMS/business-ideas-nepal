# Risk Analysis & Mitigation

## Risk Matrix

```
IMPACT
  High │  [1]     [4]     [7]
       │
Medium │  [2]     [5]     [8]
       │
  Low  │  [3]     [6]     [9]
       └─────────────────────
           Low   Medium   High
                LIKELIHOOD
```

---

## Critical Risks (High Impact)

### 1. Market Adoption Resistance
**Risk**: Schools resist switching from existing systems or paper-based processes

| Factor | Assessment |
|--------|------------|
| Likelihood | Medium |
| Impact | High |
| Priority | Critical |

**Mitigation**:
- Free pilot program (zero risk for schools)
- Data migration tools (reduce switching cost)
- Focus on pain points competitors don't solve (offline, Nepali)
- Target tech-progressive schools first

### 2. Competitive Response
**Risk**: Veda or new entrant copies features, undercuts pricing

| Factor | Assessment |
|--------|------------|
| Likelihood | Medium |
| Impact | High |
| Priority | High |

**Mitigation**:
- Speed to market with differentiated features
- Build switching costs through data lock-in
- Focus on user experience (hard to copy)
- Build relationships, not just software

### 3. Team/Talent Risk
**Risk**: Key developers leave, difficult to hire in Nepal market

| Factor | Assessment |
|--------|------------|
| Likelihood | Medium |
| Impact | High |
| Priority | High |

**Mitigation**:
- Competitive equity packages (ESOP)
- Remote-friendly culture
- Document everything (reduce bus factor)
- Build junior pipeline through internships

---

## Moderate Risks

### 4. Long Sales Cycles
**Risk**: School decision-making is slow, budget cycles annual

| Factor | Assessment |
|--------|------------|
| Likelihood | High |
| Impact | Medium |
| Priority | High |

**Mitigation**:
- Align sales with school budget cycles (Baisakh)
- Offer annual contracts with monthly payment option
- Build relationships during off-season
- Target decision-makers directly (principals, trustees)

### 5. Payment Collection
**Risk**: Schools delay or default on payments

| Factor | Assessment |
|--------|------------|
| Likelihood | Medium |
| Impact | Medium |
| Priority | Medium |

**Mitigation**:
- Annual upfront payment with discount
- Automatic payment reminders
- Feature degradation for overdue accounts
- Credit check before Enterprise deals

### 6. Technology Risk
**Risk**: Backend delays, security vulnerabilities, scalability issues

| Factor | Assessment |
|--------|------------|
| Likelihood | Medium |
| Impact | Medium |
| Priority | Medium |

**Mitigation**:
- Use proven tech stack (Node.js, PostgreSQL)
- Security audit before pilot launch
- Load testing with realistic data volumes
- Experienced tech lead hire

---

## Lower Priority Risks

### 7. Regulatory Changes
**Risk**: Government mandates specific platforms or changes data laws

| Factor | Assessment |
|--------|------------|
| Likelihood | Low |
| Impact | High |
| Priority | Medium |

**Mitigation**:
- Monitor policy developments
- Build relationships with Ministry of Education
- Design for compliance flexibility
- Local data hosting option

### 8. Internet Infrastructure
**Risk**: Poor connectivity in target markets limits adoption

| Factor | Assessment |
|--------|------------|
| Likelihood | Medium |
| Impact | Medium |
| Priority | Medium |

**Mitigation**:
- Offline-first architecture (core differentiator)
- PWA with aggressive caching
- SMS fallback for critical notifications
- Optimize for low-bandwidth (image compression)

### 9. Parent Digital Literacy
**Risk**: Parents can't use the app, leading to school complaints

| Factor | Assessment |
|--------|------------|
| Likelihood | Medium |
| Impact | Low |
| Priority | Low |

**Mitigation**:
- Nepali language UI (no English barrier)
- Icon-driven, minimal text interfaces
- Video tutorials in Nepali
- SMS notifications as backup channel

---

## Contingency Plans

### Scenario A: Pilot Failure
**Trigger**: <30% adoption after 2 months

**Response**:
1. Deep dive user interviews
2. Identify top 3 blockers
3. Pivot features based on feedback
4. Extend pilot with fixes
5. If still failing, pivot to different segment (Plus 2)

### Scenario B: Funding Gap
**Trigger**: Unable to close seed round in 3 months

**Response**:
1. Bootstrap mode: reduce team to 3
2. Focus on 10 paying schools for cash flow
3. Seek strategic investment from school network
4. Consider revenue-based financing

### Scenario C: Key Person Departure
**Trigger**: Tech lead or PM leaves

**Response**:
1. 30-day notice period (enforce)
2. Knowledge transfer documentation
3. Interim promotion from team
4. Accelerated hiring with recruiter

### Scenario D: Security Breach
**Trigger**: Data leak or system compromise

**Response**:
1. Immediate system lockdown
2. Incident response team activation
3. Affected school notification (<24 hours)
4. Third-party security audit
5. Transparent communication + remediation

---

## Risk Monitoring Dashboard

### Weekly Check

| Metric | Green | Yellow | Red |
|--------|-------|--------|-----|
| Pilot DAU | >60% | 40-60% | <40% |
| Sales pipeline | >10 leads | 5-10 | <5 |
| Support tickets | <20/week | 20-40 | >40 |
| Burn rate | On budget | +10% | +20% |

### Monthly Review

| Area | Review Items |
|------|--------------|
| Product | Feature adoption, bug trends |
| Sales | Conversion rates, cycle time |
| Finance | Cash runway, revenue vs forecast |
| Team | Hiring progress, satisfaction |
| Market | Competitor moves, policy changes |
