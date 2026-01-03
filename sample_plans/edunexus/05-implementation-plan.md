# Implementation Plan

## Phase Overview

```
┌─────────────────────────────────────────────────────────────────┐
│ Phase 1: Foundation (Done)  │ Phase 2: Backend  │ Phase 3: Pilot │
│ Frontend demo complete      │ API + Database    │ 5 schools      │
│ ████████████████████████████│                   │                │
└─────────────────────────────────────────────────────────────────┘
     CURRENT STATUS                NEXT                VALIDATION
```

---

## Phase 1: Foundation (COMPLETED)

### Deliverables
- [x] Next.js 14 frontend with TypeScript
- [x] 4 user dashboards (Parent, Student, Teacher, Pre-school)
- [x] Mock data: 180 students, 300+ activities
- [x] Bilingual support (English/Nepali)
- [x] Mobile-responsive design
- [x] Interactive demo tours

### Tech Stack
```
Frontend: Next.js 14, React 19, TypeScript
Styling: Tailwind CSS, shadcn/ui
State: Zustand
i18n: next-intl
Charts: Recharts
```

---

## Phase 2: Backend Development

### 2.1 Core Infrastructure

**Database Design**
```
PostgreSQL Schema:
├── users (parents, students, teachers, admins)
├── schools (multi-tenant)
├── classes, sections
├── attendance, grades
├── activities (feed items)
├── payments, invoices
└── audit_logs
```

**API Architecture**
- REST API with Node.js/Express or NestJS
- JWT authentication with refresh tokens
- Role-based access control (RBAC)
- Rate limiting, input validation

**Key Endpoints**
```
/auth     - login, register, refresh, logout
/schools  - CRUD, settings
/students - profiles, attendance, grades
/teachers - dashboard, assignments
/parents  - feed, payments, requests
/admin    - reports, analytics, audit
```

### 2.2 Security Implementation

| Requirement | Implementation |
|-------------|----------------|
| Authentication | JWT + refresh tokens |
| Authorization | RBAC with permissions matrix |
| Data encryption | AES-256 at rest, TLS in transit |
| Audit logging | All sensitive operations logged |
| Input validation | Zod schemas, SQL injection prevention |

### 2.3 Integrations

**Payment Gateways**
- eSewa API integration
- Khalti API integration
- Fonepay (optional)

**Notifications**
- SMS: Sparrow SMS or Aakash SMS
- Push: Firebase Cloud Messaging
- Email: SendGrid or local SMTP

---

## Phase 3: Pilot Program

### Pilot School Selection Criteria
1. 200-500 students (manageable size)
2. Located in Kathmandu Valley or Pokhara
3. Existing digital tool usage (tech-ready)
4. Engaged school management

### Pilot Timeline

**Week 1-2: Onboarding**
- Data migration from existing systems
- Teacher and admin training (2 sessions)
- Parent app installation drive

**Week 3-8: Active Usage**
- Daily support via WhatsApp group
- Weekly check-in calls with principal
- Bug tracking and rapid fixes

**Week 9-12: Evaluation**
- Usage analytics review
- NPS survey (parents, teachers)
- Case study documentation

### Success Metrics

| Metric | Target |
|--------|--------|
| Daily active users | 60%+ of enrolled |
| Teacher adoption | 80%+ using daily |
| Parent engagement | 50%+ weekly active |
| NPS score | 40+ |
| Support tickets | <10/week by month 3 |

---

## Phase 4: Scale

### Go-to-Market Strategy

**Tier 2 City Expansion**
1. Pokhara (education hub)
2. Chitwan (growing market)
3. Butwal/Bhairahawa (western region)
4. Dharan/Biratnagar (eastern region)

**Sales Process**
```
Lead → Demo (1 hour) → Proposal → Trial (2 weeks) → Contract
                                         ↓
                              Onboarding (1 week)
```

### Team Scaling

| Role | Phase 2 | Phase 3 | Phase 4 |
|------|---------|---------|---------|
| Backend Dev | 2 | 2 | 3 |
| Frontend Dev | 1 | 1 | 2 |
| DevOps | 0 | 1 | 1 |
| Product/Design | 1 | 1 | 2 |
| Sales | 0 | 1 | 3 |
| Support | 0 | 1 | 2 |
| **Total** | **4** | **7** | **13** |

---

## Technical Roadmap

### Immediate (Phase 2)
- [ ] PostgreSQL database setup
- [ ] User authentication API
- [ ] Core CRUD endpoints
- [ ] Payment gateway integration
- [ ] Admin dashboard backend

### Short-term (Phase 3)
- [ ] Real-time notifications
- [ ] Offline sync engine
- [ ] Report generation (PDF)
- [ ] Data import tools
- [ ] Mobile PWA optimization

### Medium-term (Phase 4)
- [ ] Native mobile apps (React Native)
- [ ] Advanced analytics dashboard
- [ ] API for third-party integrations
- [ ] Multi-language curriculum support
- [ ] AI-powered insights (attendance patterns, risk students)

---

## Risk Mitigation

| Risk | Likelihood | Impact | Mitigation |
|------|------------|--------|------------|
| Pilot school drops out | Medium | High | Backup schools identified |
| Backend delays | Medium | High | Experienced dev hire |
| Low parent adoption | Medium | Medium | Incentive program, training |
| Competitor response | Low | Medium | Speed to market, differentiation |
| Funding gap | Medium | High | Bootstrap-friendly roadmap |

---

## Budget Allocation

### Phase 2: Backend (3 months)
| Item | NPR |
|------|-----|
| Developer salaries | 12 lakh |
| Infrastructure | 1 lakh |
| Tools & licenses | 50,000 |
| Contingency | 1.5 lakh |
| **Total** | **15 lakh** |

### Phase 3: Pilot (3 months)
| Item | NPR |
|------|-----|
| Team expansion | 18 lakh |
| School onboarding | 2 lakh |
| Marketing/materials | 1 lakh |
| Travel (Tier 2) | 1.5 lakh |
| **Total** | **22.5 lakh** |

### Total Seed Requirement
**NPR 1-1.5 Crore** for 6-month runway through pilot validation
