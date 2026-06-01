# Anti-Patterns

These are the specific failure modes this skill detects. In Critique and Fill Gaps modes, flag every instance found. In Write mode, prevent them from forming.

## Problem Framing

### Problem as missing feature
- **What it looks like:** "We don't have a way to send templated comms" or "Employee comms doesn't have X"
- **What to say:** "You described a solution gap. What's the user pain behind it? Restate this as: who is trying to do what, and why can't they?"
- **Good example:** "Communications teams are unable to send targeted communications to the right list of employees because targeting data is fragmented across business systems."

### No clear problem
- **What it looks like:** Jumping straight into "we should build X" without establishing why X matters.
- **What to say:** "You jumped to features. Let's go back — what breaks today? For whom? What does it cost them?"

### Problem not backed by data
- **What it looks like:** "Users struggle with..." "Customers are frustrated by..." without numbers.
- **What to say:** "What evidence do you have? How many users? What percentage? Name a customer. Cite a CSAT score, an escalation, or an annotation result."

## Reasoning

### Missing counterfactual
- **What it looks like:** No answer to "what happens if we don't do this?"
- **What to say:** "What's the cost of inaction? Is the current workaround actually good enough? If so, maybe we shouldn't do this."

### Not eng-informed
- **What it looks like:** Proposals that don't account for technical feasibility or engineering constraints.
- **What to say:** "Is this technically feasible? Have you talked to the tech lead? What are the engineering constraints we're designing around?"

## Language

### Fluffy language
- **Flag these phrases:** "improve the experience", "streamline the workflow", "better alignment", "holistic approach", "leverage synergies", "best-in-class", "drive impact", "unlock value"
- **What to say:** "This phrase sounds like it means something but doesn't. What specifically changes? For whom? By how much?"

### Passive voice dodging accountability
- **What it looks like:** "It is recommended that..." "Improvements should be considered..."
- **What to say:** "Who recommends? Who should consider? Use 'we recommend' or 'the team should.' Own the position."

## Convergence (the most important category)

### Options without recommendation
- **What it looks like:** "There are three possible approaches..." then describing all three neutrally.
- **What to say:** "You presented 3 paths. Pick one. Say why. A memo that doesn't converge isn't done."

### Trade-off without position
- **What it looks like:** "There's a trade-off between X and Y" without resolving it.
- **What to say:** "You named the tension but didn't resolve it. Finish the sentence: 'We choose X over Y because Z.'"

### TBD sections
- **What it looks like:** "Risks: TBD" or "Success metrics: TBD" or "Timeline: TBD"
- **What to say:** "TBD is a deferred decision. Name what you'd need to decide it, or make the call now. At minimum, name 3 candidate risks."

### Analysis without conclusion
- **What it looks like:** Thorough analysis that doesn't end with "therefore we should..."
- **What to say:** "Good analysis, but what does it mean? What should we do about it? The reader finishes this section with the same number of open questions they started with."

### Reasonable-things-without-convergence
- **What it looks like:** A memo that reads well, covers the right topics, but doesn't actually reduce the decision space.
- **What to say:** "This reads well but the reader finishes with the same number of open questions they started with. Count the decisions this memo resolves versus the decisions it raises. A good memo closes more than it opens."

## Structure

### Success as features
- **What it looks like:** "Success means we ship feature X, Y, and Z"
- **What to say:** "Describe the world state, not the feature list. What does the user experience when this is solved? Paint the picture."

### Missing risk section
- **What it looks like:** No risks named, or only generic risks ("timeline risk", "resource risk").
- **What to say:** "Name specific risks. What could go wrong with this approach specifically? What's the worst-case customer reaction? What's the technical risk?"

### Over-specification in ideation
- **What it looks like:** Detailed feature specs or UI flows in what should be an ideation memo.
- **What to say:** "This is an ideation memo — you're deciding whether to invest, not how to build. Save the specs for the execution memo. Focus on: is the problem real, is the bet worth making?"
