# Design Thinking Framework

## Overview
Design Thinking is a human-centered approach to innovation that integrates the needs of people, the possibilities of technology, and the requirements for business success. It's ideal for creating solutions people actually want.

---

## The Five Stages

```mermaid
flowchart LR
    A[Empathize] --> B[Define]
    B --> C[Ideate]
    C --> D[Prototype]
    D --> E[Test]
    E -.->|Iterate| A

    style A fill:#e1f5fe
    style B fill:#b3e5fc
    style C fill:#81d4fa
    style D fill:#4fc3f7
    style E fill:#29b6f6
```

---

## Stage 1: Empathize

**Goal**: Understand your users deeply through observation and engagement.

### Methods:

#### 1. User Interviews
```
Interview Guide Template:

Opening (5 min):
- Build rapport
- Explain purpose
- Get permission to record

Context (10 min):
- "Walk me through your typical day..."
- "Tell me about the last time you..."

Deep Dive (20 min):
- "How do you currently handle..."
- "What's frustrating about..."
- "What would ideal look like..."

Closing (5 min):
- "Anything else to share?"
- "Can I follow up?"
```

#### 2. Observation
Watch people in their natural environment:
- What do they do vs. what they say?
- What workarounds do they use?
- What emotions do you notice?
- What tools/products do they use?

#### 3. Immersion
Experience the problem yourself:
- Live a day in their life
- Use existing solutions
- Feel the pain points firsthand

### Nepal-Specific Empathy Tips:
- Respect hierarchies when interviewing
- Use local language when possible
- Consider gender dynamics in households
- Account for rural vs. urban differences
- Understand family decision-making patterns

### Empathy Map:

```mermaid
graph TD
    subgraph Empathy Map
        A[SAYS<br>Quotes, words used]
        B[THINKS<br>Beliefs, concerns]
        C[DOES<br>Actions, behaviors]
        D[FEELS<br>Emotions, frustrations]
    end

    E[USER] --> A
    E --> B
    E --> C
    E --> D
```

---

## Stage 2: Define

**Goal**: Synthesize findings into a clear problem statement.

### Point of View (POV) Statement

Format:
```
[USER] needs [NEED] because [INSIGHT]
```

Examples for Nepal:
- "Young professionals in Kathmandu need convenient healthy meal options because they work long hours and don't have time to cook."
- "Small shop owners need simple inventory tracking because manual methods lead to stockouts and lost sales."
- "Parents need trustworthy childcare options because nuclear families have no extended family support."

### How Might We (HMW) Questions

Transform problems into opportunities:

| Problem | HMW Question |
|---------|--------------|
| Traffic wastes commute time | HMW make commute time productive? |
| Fresh produce spoils quickly | HMW extend freshness or speed delivery? |
| Skilled workers leave Nepal | HMW create opportunities locally? |
| Rural areas lack services | HMW bring services digitally? |

### Persona Creation

```
PERSONA TEMPLATE:

Name: ________________
Photo: [Representative image]

Demographics:
- Age:
- Location:
- Occupation:
- Income:
- Family:

Behaviors:
-
-
-

Goals:
-
-
-

Pain Points:
-
-
-

Quote: "________________"
```

---

## Stage 3: Ideate

**Goal**: Generate a wide range of creative solutions.

### Brainstorming Rules:
1. **Defer judgment** - No criticism
2. **Encourage wild ideas** - Think big
3. **Build on others** - "Yes, and..."
4. **Stay focused** - One conversation
5. **Be visual** - Draw ideas
6. **Go for quantity** - 100+ ideas

### Ideation Techniques:

#### Brainwriting (6-3-5)
- 6 people write 3 ideas in 5 minutes
- Pass paper, build on others' ideas
- Repeat 6 rounds

#### Worst Possible Idea
- Generate terrible solutions intentionally
- Reverse them into good ideas
- Breaks creative blocks

#### Analogous Inspiration
- How do other industries solve this?
- What would [company] do?
- What does nature do?

### Idea Selection Matrix:

```mermaid
quadrantChart
    title Idea Prioritization
    x-axis Low Impact --> High Impact
    y-axis Low Feasibility --> High Feasibility
    quadrant-1 Quick Wins
    quadrant-2 Big Bets
    quadrant-3 Time Sinks
    quadrant-4 Strategic Projects
```

| Category | Action |
|----------|--------|
| Quick Wins | Do immediately |
| Big Bets | Prioritize carefully |
| Strategic | Plan for later |
| Time Sinks | Avoid |

---

## Stage 4: Prototype

**Goal**: Create quick, cheap representations of solutions to learn from.

### Prototype Types:

```mermaid
flowchart TD
    A[Prototype Fidelity]
    A --> B[Low Fidelity]
    A --> C[Medium Fidelity]
    A --> D[High Fidelity]

    B --> B1[Paper sketches]
    B --> B2[Storyboards]
    B --> B3[Role playing]

    C --> C1[Clickable mockups]
    C --> C2[Physical models]
    C --> C3[Landing pages]

    D --> D1[Working code]
    D --> D2[Functional product]
    D --> D3[Pilot service]
```

### Prototyping Principles:
1. **Start low-fidelity** - Paper before pixels
2. **Fail fast** - Learn quickly
3. **Build to think** - Clarifies ideas
4. **Don't fall in love** - Be ready to change
5. **Focus on questions** - What are you testing?

### Low-Cost Prototype Ideas:

| Business Type | Prototype |
|---------------|-----------|
| App | Paper screens, Figma mockup |
| Physical product | Cardboard model |
| Service | Role-play the experience |
| Platform | WhatsApp group test |
| Food | Pop-up stand |
| Content | Sample content pieces |

### Nepal-Specific Prototyping:
- Use WhatsApp/Viber for digital testing
- Leverage local markets for physical tests
- Partner with existing shops for pilots
- Use paper-based systems before digital
- Test in multiple neighborhoods (economic diversity)

---

## Stage 5: Test

**Goal**: Get feedback on prototypes to refine solutions.

### Testing Process:

```mermaid
flowchart LR
    A[Prepare] --> B[Test]
    B --> C[Capture]
    C --> D[Synthesize]
    D --> E[Iterate]
    E --> B
```

### Testing Best Practices:

1. **Create a test scenario** - Realistic context
2. **Let users lead** - Minimal instruction
3. **Observe behavior** - Watch, don't just listen
4. **Ask follow-up questions** - "What were you thinking?"
5. **Test with strangers** - Friends are too nice

### Feedback Capture Grid:

| What worked | What didn't |
|-------------|-------------|
|             |             |

| Questions raised | Ideas generated |
|------------------|-----------------|
|                  |                 |

### Key Questions to Ask:
- "What did you expect to happen?"
- "What was confusing?"
- "Would you use this? Why/why not?"
- "What would you change?"
- "How does this compare to current solutions?"

---

## Iteration Cycles

```mermaid
graph LR
    A[Build] --> B[Measure]
    B --> C[Learn]
    C --> A
```

### When to Pivot vs. Persevere:

| Signal | Action |
|--------|--------|
| Core problem wrong | Major pivot |
| Solution doesn't resonate | Solution pivot |
| Channel issues | Channel pivot |
| Price resistance | Business model pivot |
| Good engagement | Persevere, optimize |

---

## Design Thinking for Nepal Businesses

### Cultural Considerations:

1. **Relationship-First Culture**
   - Build trust before testing
   - Use warm introductions
   - Respect hierarchy

2. **Indirect Communication**
   - People may not say "no" directly
   - Watch for non-verbal cues
   - Create safe space for honesty

3. **Family Decision Making**
   - Test with decision-makers
   - Consider family dynamics
   - Respect elder opinions

4. **Technology Comfort**
   - Don't assume smartphone literacy
   - Prototype in native language
   - Consider offline scenarios

---

## Case Study: Design Thinking for Local Service

**Problem**: Busy families need reliable home cleaning

### Empathize:
- Interviewed 15 households
- Shadowed 5 existing cleaners
- Lived experience: tried finding cleaners

### Define:
POV: "Working parents need trustworthy cleaning help because they can't verify skills or reliability of strangers."

### Ideate:
- Vetted cleaner marketplace
- Subscription cleaning service
- Cleaning quality rating system
- Video verification of work

### Prototype:
- WhatsApp group connecting vetted cleaners
- Manual matching by coordinator
- Rating system via simple form

### Test:
- 10 families tried service for 2 weeks
- Learned: scheduling flexibility crucial
- Learned: upfront pricing essential
- Iterated: Added booking calendar

---

## Tools & Templates

### Journey Map Template:

```
Stage: [Awareness] → [Consideration] → [Purchase] → [Use] → [Loyalty]

Actions:
-        →        →        →        →

Thoughts:
-        →        →        →        →

Emotions:
-        →        →        →        →

Pain Points:
-        →        →        →        →

Opportunities:
-        →        →        →        →
```

### Service Blueprint:

```
Customer Actions:     [    ]  [    ]  [    ]  [    ]
                        ↓       ↓       ↓       ↓
Frontstage:           [    ]  [    ]  [    ]  [    ]
- - - - - - - - - - - - - - - - - - - - - - - - - -
Backstage:            [    ]  [    ]  [    ]  [    ]
                        ↓       ↓       ↓       ↓
Support:              [    ]  [    ]  [    ]  [    ]
```

---

## Next Steps

After designing your solution:
1. Size the market with [TAM/SAM/SOM](market-sizing.md)
2. Build the [Business Model Canvas](business-model-canvas.md)
3. Plan [Financial Projections](../02-financial/financial-projections-template.md)
