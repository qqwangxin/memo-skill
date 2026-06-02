# Product Lifecycle Templates

When the author is writing a memo that maps to a Moveworks product lifecycle stage, guide them toward the corresponding Notion template structure. These templates define what leadership expects at each phase.

## When to use this

- **Ideation memo** → use the Ideation Memo Template structure
- **Employee rollout memo** → use the Employee Rollout Memo Template structure
- **Limited preview memo / controlled availability memo** → use the Limited Preview Memo Template structure
- **Demo plan** → use the Demo Plan Template structure
- **GA rollout memo** → use the GA Rollout Memo Template structure
- **Rollout memo** (generic) → ask which phase, then route to the right template

After grilling and outlining, suggest the author create the final doc from the Notion template and offer to help fill each section.

## The 6 Lifecycle Phases

1. **Ideation** — Determining if a problem is worth solving
2. **Research** — Aligning on implementation approach & shape of project
3. **Employee Rollout** — Getting product ready for market with internal validation
4. **Limited Preview (Controlled Availability)** — Testing product against the market; PM owns rollout
5. **General Availability** — GTM teams (AE/SE/CS) own rollout and drive distribution

## Notion Template Links

| Template | Notion URL |
|----------|-----------|
| Product Lifecycle Templates (parent) | https://www.notion.so/3e4472a8838949cca8199de42a7bb076 |
| Ideation Memo | https://www.notion.so/19e588d8909f80ef9fbdfd21eee07176 |
| Employee Rollout Memo | https://www.notion.so/1a0588d8909f8081b181dd57025b4f36 |
| Limited Preview Memo | https://www.notion.so/1a0588d8909f80bd9488efdcd6bdda97 |
| Demo Plan | https://www.notion.so/1a0588d8909f80dbb673e1c4377c9230 |
| GA Rollout Memo | https://www.notion.so/341588d8909f80898b9bc29104badab5 |
| Process Definitions | https://www.notion.so/5da166aec7b641079965cd0ad40b441a |
| API Release Management | https://www.notion.so/fbddc1cba2194d8c886a948df23cb8d5 |

## Real Examples

| Example | Phase | Notion URL |
|---------|-------|-----------|
| File Slots LP Rollout Memo | Limited Preview | https://www.notion.so/2a7588d8909f80148af9e1dc57f02d2d |
| Brief Me LP Rollout Process | Limited Preview | https://www.notion.so/06997d1536914fcc97a9b7154e3442f4 |
| Usage Analytics API Rollout Memo | Limited Preview | https://www.notion.so/203b7bbe1009468a902cc63326fc078e |

---

## Template 1: Ideation Memo

**Purpose:** Determine if a problem is worth solving. Spend 60-70% on problem and context.

### Required Sections:

#### 1. Problem
- **Background** — Essential context, personas, current state of operations
- **What's the problem?** — Business pains only, NOT solutions or MW technology
  - Good: "Communications teams are unable to send targeted communications to the right list of employees because targeting data is fragmented across business systems."
  - Bad: "Employee comms doesn't have a way to send templated comms out that are personalized to each user." (expresses problem as missing feature)
- **Why does this problem matter?** — Business-level pains: churn, revenue, adoption, strategic initiatives
- **Evidence** — Three types:
  - Anecdotes (Gong calls, product escalations)
  - Annotation ("Based on annotation of 250 conversation logs, 84% suffer from X")
  - Data ("46% of developers drop off after opening Creator Studio for the first time")

#### 2. Why is it a problem?
- How are businesses/users solving it today?
- What evidence exists of today's approach?
- What are the inadequacies of today's approach?

#### 3. Why us, why now?
- Why are we the right people to solve it?
- Why should we do it now?

#### 4. What does success look like?
- World state if the problem is solved — NOT features or metrics
- Characteristics of a good solution, described as user experience

#### 5. High Level Approach
- Technology (new products)
- Process changes (new meetings, headcount, operations)
- Tools (e.g. WalkMe onboarding campaigns)

#### 6. User Needs (per persona)
- **User needs are NOT user stories.** They describe a specific pain, not a solution.
- Per persona: Background (who they are, what they care about) + Needs & Benefits
- Example format: "**[Brevity]** As a user, I want the conversation with the AI agent to be as short as possible so I can get back to doing other things."

#### 7. User Stories
- Organized by persona & user needs
- Do NOT make assertions about flow design or information design
- No task-oriented stories ("I want to log into Knowledge Studio and click on XYZ")
- Focus on outcomes: "As a stakeholder, I want to see which notifications are being muted frequently so that I can identify which notifications should be revisited"

#### 8. Risks
- Preemptively descoped user needs/stories and the risk that poses
- How to mitigate — this builds confidence in why V1 is sufficient

#### 9. Appendix
- Flow/Info Designs, previous iterations, related memos, data analyses

#### 10. Reviews
- [Date] - Attendees with notes

---

## Template 2: Employee Rollout Memo

**Purpose:** Get the product ready for market via internal validation. Duration varies by tier (Tier A: months, Tier B: weeks/months, Tier C: weeks, HVL: days).

### Required Sections:

#### 1. Product FAQ
- Why did we build this product?
- What are capabilities for the product during employee rollout?

#### 2. Rollout FAQs
- What is the goal of employee rollout?
- Who will get access during employee rollout? How?
- What will be done during employee rollout?
- What does success look like for Employee Rollout?
- When will employee rollout take place? How long will it last?
- How will feedback be collected?
- What metrics will be captured?
- Does security need to be involved?
- Does analytics need to be involved?
- Have the necessary self-service / ops steps been taken?
  - [ ] Roadmap item published to aka.mw/roadmap with: Status (In Development), detailed features, mockups
- How will GTM teams demo the product during employee rollout?
- Has engineering leadership reviewed the plan?
  - [ ] Approver 1
  - [ ] Approver 2

#### 3. Appendix — Related Documents

#### 4. Reviews — [Date] - Attendees

---

## Template 3: Limited Preview (Controlled Availability) Memo

**Purpose:** Test the product against the market. PM owns the rollout. Includes enrollment criteria and customer selection.

### Required Sections:

#### 1. Product FAQ
- Why did we build this product?
- What are capabilities for the product during limited preview?

#### 2. Rollout FAQs
- What is the goal of limited preview?
- What will be done during limited preview?
- What does success look like? What is our exit criteria?
- When will limited preview take place? How long will it last?
- How will feedback be collected?
- What metrics will be captured?
- Does security need to be involved?
- Does analytics need to be involved?
- Have the necessary self-service steps been taken?
  - [ ] Roadmap item published to aka.mw/roadmap with: Status (Controlled Availability), detailed features, mockups, known bugs, enrollment FAQs, product FAQs, docs link, data center restrictions
  - [ ] Documentation added/updated on help.moveworks.com (LP capabilities marked as such)
  - [ ] Documentation linked to Product UI where appropriate
- Has engineering leadership reviewed the plan?
  - [ ] Approver 1, Approver 2
- Has CS leadership reviewed the plan?
  - [ ] CS Lead, FDE Lead
- Will the feature be available in demo environments? (SA leadership sign off)

#### 3. Enrollment FAQs
- How will customers request access to limited preview? (generally via community submission form)
- How will we decide which customers get access? (characterize customers or list/rank explicitly — check for product escalations)
- Who will get access during limited preview? How?
- How will customers be informed that they've received access?
- What tactics will we employ to ensure customers have a successful LP experience?

#### 4. Appendix — Related Documents

#### 5. Reviews — [Date] - Attendees

---

## Template 4: Demo Plan

**Purpose:** Align on prospect-facing demo messaging. Completed with a Solutions Architect team member.

### Required Sections:

- Link to rollout memo for common FAQs
- What are the key points we want to make sure are covered in prospect-facing demos?

---

## Template 5: GA Rollout Memo

**Purpose:** Hand off to GTM teams for broad distribution. Comprehensive set of assets for CS & AEs.

### Required Sections:

- How does the product/feature work?
- What is the expected behavior of this product/feature?
- How did the PM test this product/feature?

### GA Rollout also requires (from process definitions):
- Academy / customer journey
- Internal education
- Documentation updates
- Demo assets
- GA Go/No-Go review with GTM teams

---

## API-Specific Guidance

When the memo involves an API, also apply API Release Management rules:

| Lifecycle Stage | API Version | Notes |
|----------------|-------------|-------|
| Employee Rollout | `/v1alpha1` | Feature-flagged to internal orgs only |
| Limited Preview | `/v1alpha1` or `/v1beta1` | Beta when confident in schema for production use |
| Preview | `/v1beta2` | Semi-stable, may have degraded rate limits |
| GA | `/v1` | Stable, full rate limits, all data centers |

**Alpha expectations:** Feature flag gating, explorative design
**Beta expectations:** OAS spec (reviewed by External API Council), mostly stable contract, documentation from OAS, integration tests, rate limits & load testing, engineering metrics & alerts
**Base expectations:** Final OAS spec, Status Page entry, full production rate limits, data center consistency testing

**Key rules:**
- Alpha/Beta are API URL terms ONLY — never use them as product lifecycle terms with non-technical stakeholders
- Alpha APIs may be exposed to customers but NOT for production use
- Beta APIs generally used for LP, rarely for Preview, NEVER for GA
- No difference between `/vXbeta{max}` and `/vX` — latest beta should match the base version
