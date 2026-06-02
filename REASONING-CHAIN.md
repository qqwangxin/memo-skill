# Reasoning Chain

The memo skill enforces different reasoning chains depending on document type. The author picks the type upfront; the skill grills through the chain section by section.

## Ideation Memo / Design Brief

The upstream "should we do this?" document. Spend 60-70% of the space on problem and context.

### 1. What's the problem?
- Name the bottleneck or mismatch. Not a missing feature.
- State it in business terms, not product terms.
- Grilling questions:
  - "What breaks today? For whom?"
  - "Can you describe the problem without mentioning your solution?"
  - "Is this a real problem or a disguised feature request?"

### 2. Who suffers?
- Rich persona with data woven in. Not a job title.
- Example: "60-70% of their time goes to tactical work, they swivel between 10+ disconnected systems, and 48% react to crises instead of preventing them"
- Grilling questions:
  - "Name a real customer or user who has this problem."
  - "How many people? What does it cost them?"
  - "What's their workaround today? Why is it inadequate?"

### 3. What evidence proves this is real?
- Customer names, data points, escalation signals, annotation results, CSAT scores.
- Types of evidence (from the ideation template):
  - **Anecdotes** — Gong calls, product escalations, Slack threads
  - **Annotation** — "Based on annotation of 250 conversation logs, 84% suffer from X"
  - **Data** — "46% of developers drop off after opening Creator Studio for the first time"
- Grilling questions:
  - "What data do you have? Numbers, not vibes."
  - "Have customers said this explicitly, or are you inferring?"
  - "What percentage of users/orgs are affected?"

### 4. Why is it a problem?
- How are businesses/users solving it today?
- What are the inadequacies of today's approach?
- What's the cost of inaction? What happens if we don't solve it?
- Grilling questions:
  - "What's the counterfactual — what happens if we do nothing?"
  - "Is the current workaround actually good enough?"
  - "Does this directly cause churn, adoption issues, or revenue risk?"

### 5. Why us, why now?
- Structural position — why are we uniquely positioned to solve this?
- Market timing — what changed that makes this urgent now?
- Grilling questions:
  - "Why couldn't a competitor solve this just as well?"
  - "What changed in the last 6 months that makes this urgent?"
  - "If we wait a quarter, what do we lose?"

### 6. What does success look like?
- Describe the world state, not features.
- "Characteristics of success" not "requirements."
- Example: "Employees open this first because it's the fastest way to know what needs attention"
- Grilling questions:
  - "Describe what users experience when this is solved — without naming a feature."
  - "How would a customer describe this to their boss?"

### 7. What are the key trade-offs?
- **Every success characteristic gets an explicit trade-off paired with it.**
- End with: "We choose X over Y because Z."
- Then: **Scope Proposal** — what's in, what's NOT, and why.
- This is the signature move. Success → Trade-off → Scope decision. Three beats.
- Grilling questions:
  - "What are you giving up to get this? Name it."
  - "You listed the trade-off but didn't resolve it. What do you choose?"
  - "What's the scope cut, and what risk does the cut carry?"

### 8. High-level approach
- Directional, not detailed. Options analysis when relevant.
- When presenting options: recommend one. Say why.
- Include decision logs when key architectural forks exist.
- Grilling questions:
  - "You presented 3 options. Which one and why?"
  - "Is this eng-informed? Have you talked to the tech lead?"

### 9. User needs + critical user journeys
- User needs are NOT user stories. They describe a specific pain, not a solution.
- Critical user journeys are narrative scenarios — full arc from trigger to resolution.
- Example: "Sam gets pulled into a customer meeting with 30 minutes to prepare..."
- Grilling questions:
  - "Walk me through the user's day. Where does this pain hit?"
  - "Is this need something users told you, or something you assumed?"

### 10. Key decisions
- Named forks with reasoning.
- Use the invariants-vs-open-questions split: lock what you know, explicitly flag what needs deciding.
- Grilling questions:
  - "What decisions are already made? What's still open?"
  - "For each open decision — what would you need to decide it?"

### 11. Risks
- Specific, named, with mitigation or acceptance rationale.
- Never TBD. Name at least 3 risks now.
- Grilling questions:
  - "What could go wrong? Be specific."
  - "What's the worst-case customer reaction?"
  - "You said TBD — that's a deferred decision. Name what you'd need to decide it, or make the call now."

### 12. How do we measure?
- Concrete metrics tied back to the problem, not the solution.
- Grilling questions:
  - "If this ships and works perfectly, what number changes?"
  - "How would you know in 3 months whether this was worth it?"

---

## Investment Thesis / Planning Memo

The "where should we invest this half?" document.

### Chain:
1. **Background** — what we shipped last period, where we are now (with data)
2. **Challenges** — numbered, data-backed, specific. Not vibes.
3. **Thesis** — ranked priorities in explicit order. "Our investment thesis considers the following objectives in rank order..."
4. **Investment areas** — each tied to a challenge. Candidate projects under each. Priority tiers (t0/t1/t2).
5. **STOP READING marker** — everything below is detail for those who want it.

---

## Execution / Shipping Memo

The downstream "how do we ship this?" document.

### Chain:
1. **Problem recap** — 2-3 sentences. Link to the ideation memo.
2. **User journeys** — narrative walkthrough of 2-3 key scenarios.
3. **Design walkthrough** — comparison tables with options, `[Recommendation]` tags, mockups/prototypes.
4. **Key decisions** — cascading decisions where each builds on the previous. Invariants locked, open questions named.
5. **Scope / scope cuts** — what's in V1, what's deferred, and what risk each cut carries.
6. **Specs** — user stories, acceptance criteria, interaction patterns.
7. **Risks** — named, with severity and mitigation.
8. **Rollout plan** — phased, with success criteria per phase.

---

## Rollout Memo

The "how do we launch this safely?" document. There are three distinct rollout phases, each with its own Notion template — see [LIFECYCLE-TEMPLATES.md](./LIFECYCLE-TEMPLATES.md) for full section-by-section structure and Notion links.

### Which rollout template?
- **Employee Rollout** — internal validation, PM + ENG approvals only
- **Limited Preview (Controlled Availability)** — external customers, includes enrollment FAQs, CS leadership approvals, demo env readiness
- **GA Rollout** — handoff to GTM, includes academy/customer journey, internal education, documentation, demo assets

### Chain (common to all rollout types):
1. **Product FAQ** — what is it, why are we rolling it out, what capabilities are available at this phase
2. **Known limitations** — what hasn't been implemented yet, sharp corners
3. **Rollout FAQs** — goal, who gets access, what they'll do, success criteria, exit criteria, timeline, feedback collection, metrics
4. **Compliance & ops checklist** — security, analytics, roadmap published, documentation updated
5. **Stakeholder approvals** — who needs to review/approve (varies by phase: ENG leadership for ER, + CS/FDE for LP, + GTM go/no-go for GA)

### Additional for Limited Preview:
6. **Enrollment FAQs** — customer request process, selection criteria, access notification, success tactics
7. **Demo environment** — SA leadership sign-off on demo availability

### Additional for GA:
6. **GTM enablement assets** — academy, internal education, documentation, demo
7. **GA Go/No-Go** — review with AE, SE, CSE, CSM teams

### For API rollouts, also apply:
- API versioning guidance (alpha → beta → base) from [LIFECYCLE-TEMPLATES.md](./LIFECYCLE-TEMPLATES.md)
- OAS spec, rate limits, load testing, status page requirements per phase
