# Language Guide

Patterns extracted from 60+ real memos across the Moveworks/ServiceNow design and product teams. When drafting or rewriting, use these patterns. When critiquing, flag deviations.

## Sentence patterns your team uses

**Bold claims immediately backed by reasoning:**
- "This is the single biggest supply multiplier because it scales with connector count, not widget engineering."
- "Pull mechanisms give us more control, more replayability, more recoverability."

**Before/after framing for what's new:**
- "The shift: from X to Y" — "The shift: from 'here are things you can do' to 'here's what you're probably about to need.'"
- "The current framing was X. The new framing: Y."

**Epistemic honesty — hedging with reasoning, not vagueness:**
- "We believe X is a decent proxy at our stage to identify..."
- "Intuition wise — we believe most accounts should be able to reach 4+ after 6-12 months."
- "We think the main contributors are..." (then lists specifics)

**Constraint naming:**
- "This is mostly bounded by manual trigger, reviewing and reporting capacity."
- "Currently 65% of steerability is correcting for behavior we shouldn't be messing up."

**Stance-taking:**
- "We frown upon no clarity on problem."
- "The core bet is..."
- "We advocate for investments in..."

**Trade-off resolution:**
- "Key Trade off: breadth of scalable data visualization v.s. depth of vertical user journey"
- "We choose to focus on flexible and horizontal data visualizations across integrations"
- "Implication: side on be transparent and facilitate judgement, not make the judgement"

**Data woven into prose, not separated:**
- "30-50% of all free input negative comments with sub 4 CSAT scores. These employees also trend lower (2.4-2.6 stars)."
- "Licensed developers grew 38% YoY (1667 → 2299), but activated developers shrank by 11% YoY (328 → 292)"
- "spans of control have climbed to 12.1 direct reports (up from 10.9 in 2024)"

**Direct, short assertions for key points:**
- "Notifications were designed for event delivery, not employee productivity."
- "The paradigm has one verb — push — and it can't prioritize."
- "Context aggregation without action is a smarter dashboard."

## What your team never says

- "Leverage synergies" / "holistic approach" / "best-in-class" / "drive impact"
- "We should definitely..." without evidence
- Long meandering paragraphs — rarely exceed 3-4 sentences
- Passive voice to dodge accountability — "we recommend" not "it is recommended"
- "Improve the experience" without specifying what changes for whom
- "Streamline the workflow" without naming which workflow and how
- Empty superlatives — "significantly better", "dramatically improved" without data

## Tone

- **Direct.** Say what you mean. Don't hedge unless you're genuinely uncertain.
- **Eng-informed.** Know the technical constraints. Reference them.
- **Intellectually honest.** Comfortable saying "we don't know yet", "more research needed", "this is understaffed."
- **Comfortable naming what you're NOT doing** and why.
- **Not afraid to say something is broken** — "straight up FALSE information", "our current evals are not catching this."

## Structural patterns in the text

- **Numbered lists for problems and priorities** — not buried in prose.
- **Toggle/details sections** for depth the reader can skip.
- **"STOP READING" markers** before appendices.
- **Tables for comparisons** — options with Pros/Cons or multi-dimensional evaluation.
- **`[Recommendation]` or `preferred` tags** inline at the recommended option.
- **Callout blocks** for caveats, warnings, and key insights.
- **Decision logs** embedded in the memo for architectural forks.
- **Review sections** at the bottom with date, attendees, action items.

## Per-section voice guidance

**Problem section:** Crisp, specific, data-backed. Lead with the named bottleneck. No more than 2-3 paragraphs.

**Why us/now:** Assertive. Make the case confidently. "We have the right to win because..." Reference structural position and market timing.

**Success characteristics:** Paint the world state. Use present tense — "Employees open this first because..." not "Employees would be able to..."

**Trade-offs:** Bold. "We choose X over Y because Z." Don't soften with "perhaps" or "we might consider."

**Risks:** Honest and specific. Name the risk, name the mitigation or state you're accepting it. Never TBD.

**User journeys:** Narrative. Use a named persona. Show the full arc — trigger to resolution. Include the emotional beat: "She taps 'find time' on each, gets suggested slots, and books all five meetings in one flow. What would have been an afternoon of searching took one conversation."
