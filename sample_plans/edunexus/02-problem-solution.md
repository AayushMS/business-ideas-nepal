# Problem-Solution Framework

## Problem Statement

### Market Pain Points

**For Parents:**
- "App fatigue" from constant fee reminder notifications
- One-way communication creates disengagement
- English-only interfaces exclude Nepali-speaking guardians
- No visibility into child's daily school experience

**For Students:**
- Administrative tools feel like "digital prison"
- No engagement features for Gen Z/Alpha expectations
- Limited peer collaboration tools
- No recognition for non-academic achievements

**For Teachers:**
- Data entry fatigue from clunky interfaces
- Multiple clicks for routine tasks (attendance, grades)
- Poor offline support disrupts workflow
- No bulk operations for repetitive tasks

**For Pre-school Educators:**
- Traditional grading systems don't fit developmental assessment
- No way to document milestone evidence (photos/videos)
- Limited tools for holistic progress tracking

### Competitive Landscape Failures

| Competitor | Critical Weakness |
|------------|------------------|
| Veda | Data sovereignty unclear, weak authentication |
| Digital Nepal | English-only, no offline support |
| Generic SaaS | Not localized for CDC curriculum |

---

## Solution Architecture

### Four User-Centric Dashboards

**1. Parent Dashboard**
- Facebook-style activity timeline (classroom moments, achievements)
- One-tap actions: leave requests, fee payments, PTM booking
- Milestone celebrations with shareable certificates
- Gamification: "Super Parent" badges for engagement

**2. Student Dashboard**
- XP and leveling system (Duolingo-inspired progression)
- Customizable avatars with unlockable items
- 40 unique achievement badges across categories
- Study squads for peer collaboration
- Homework streaks and focus mode (Pomodoro)

**3. Teacher Dashboard**
- Spreadsheet-style grade entry (Excel-like navigation)
- One-tap attendance grid (tap: present → absent → late)
- Quick moment posting to parent feeds
- Bulk operations across multiple classes
- Offline capability with auto-sync

**4. Pre-school Module**
- Activity-based evidence tracking (photo/video)
- 5-dimension radar charts (Physical, Cognitive, Social, Emotional, Language)
- Holistic Progress Report Cards aligned with Nepal ELDS standards
- Teacher narratives instead of just scores

### Technical Solution

```
Core Architecture:
├── Mobile-first, responsive (320px+)
├── Offline-first with sync queue
├── Bilingual (English/Nepali)
├── CDC curriculum alignment
├── Local payment integration
└── RBAC + audit logging
```

---

## Value Proposition Canvas

### Customer Jobs
- Parents: Stay informed, manage school interactions
- Students: Track progress, stay motivated
- Teachers: Reduce admin burden, communicate efficiently
- Admins: Manage school operations, ensure compliance

### Pains
- Disconnection from child's school life
- Boring, administrative-feeling tools
- Time wasted on repetitive data entry
- Lack of offline functionality

### Gains
- Feel connected to daily classroom moments
- Enjoy gamified learning experience
- Save hours weekly on routine tasks
- Work seamlessly regardless of connectivity

### Pain Relievers
- Real-time activity feed with reactions
- XP, badges, avatars, leaderboards
- Bulk operations, spreadsheet-style entry
- Full offline mode with intelligent sync

### Gain Creators
- Shareable milestone certificates
- Peer study squads, achievements
- One-tap attendance, quick posting
- Works in low-bandwidth Nepal environments
