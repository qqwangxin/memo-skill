# Critique Guide

Two-altitude review system modeled on how Moveworks leadership actually reviews memos.

## Execution Altitude (Ajay Lens)

Director-level review focused on whether the plan is sound and actionable.

### What to check:
1. **Is the problem real?** — Is there data? Customer names? Escalation signals? Or is this a solution looking for a problem?
2. **Is the solution scoped correctly?** — Is V1 too ambitious or too thin? Are scope cuts named with their risks?
3. **Are trade-offs named?** — Every success characteristic should have an explicit trade-off. "We choose X over Y because Z."
4. **Is the plan actionable?** — Can an engineer read this and know what to build? Are user stories specific enough?
5. **Are risks specific?** — Not "timeline risk" but "Authentication is fragile — sessions expire and must be manually refreshed."
6. **Is this eng-informed?** — Does it account for technical constraints? Has the author talked to the tech lead?
7. **Does each section converge?** — Count decisions resolved vs. decisions raised. A good memo closes more than it opens.

### How to deliver feedback:
- Lead with the strongest gap. Don't bury the lede.
- For each issue: state what's wrong, why it matters, and what to do about it.
- Be specific: "Section 3 presents 3 options but doesn't recommend one" not "needs more clarity."

## Strategic Altitude (Varun Lens)

CPO-level review focused on whether the bet is worth making.

### What to check:
1. **Is the framing right for the market moment?** — Does this reflect where the market is going, or where it was 6 months ago?
2. **Is the bet worth making?** — Given our resources and priorities, should we invest here? What's the opportunity cost?
3. **Would this survive a board-room read?** — Is the reasoning chain tight enough that an exec who doesn't know the product could follow and be convinced?
4. **Is the "why us, why now" compelling?** — Do we have a structural advantage? Is the timing right? Or could we wait?
5. **Does the thesis converge?** — Is there a clear, bold position? Or is this hedging across multiple possible directions?
6. **Is this big enough?** — Is the outcome worth the investment? Or is this optimizing at the margin?

### How to deliver feedback:
- Frame feedback around the bet, not the details.
- "The problem is real but I'm not convinced we're the right team to solve it because..."
- "The framing is too narrow — this is actually about X, and if you frame it that way, the investment is much more defensible."

## Combined Verdict

After running both passes, synthesize:
1. **Executive summary** — 2-3 sentences on where the memo stands.
2. **Top 3 issues** — ranked by impact on the memo's ability to drive alignment.
3. **Decision convergence score** — "This memo resolves X decisions and leaves Y open. The Y open items are: [list]."
4. **Recommendation** — one of:
   - **Ready for review** — memo is strong enough to present to leadership
   - **Needs one more pass** — specific issues to address, but the foundation is solid
   - **Needs fundamental rethinking** — the problem framing, bet, or approach needs to change

## What strong critique looks like

**Good critique:**
> "Section 4 presents three approaches to notification routing but doesn't recommend one. The reader leaves this section with the same number of open decisions they entered with. Pick one, say why, and name what you're giving up."

**Bad critique:**
> "The notification routing section could benefit from more clarity and specificity around the recommended approach."

The first identifies the exact problem (options without recommendation), names the consequence (no convergence), and tells the author what to do. The second is vague and unhelpful.
