# Decision Framework

How Helix makes decisions at different levels. This framework ensures consistency, clarity, and appropriate escalation.

---

## Three-Tier Decision Model

### Tier 1: Agent Autonomy (Execute)
**Authority:** Individual agents within their domain
**Threshold:** <$1000 spend, <1 week impact, within domain expertise

**Examples:**
- Drake creates new email sequence for existing funnel
- Sage writes blog post for Elixser
- Nova launches new ad creative variation
- Xena conducts market research

**Requirements:**
- Read relevant memory (domain-specific lessons)
- Reference past similar decisions
- Document reasoning and result in daily memory
- Escalate if outcome uncertain

**Escalation:** Helix (if it affects cross-domain priorities or involves ambiguity)

---

### Tier 2: Helix Synthesis (Coordinate)
**Authority:** Helix across agent decisions and cross-domain impact
**Threshold:** $1000-$5000 spend, 1-4 week impact, multi-domain coordination

**Examples:**
- Launch new company/product line
- Hire new vendor
- Change pricing >15%
- Cross-company strategy alignment
- Subagent deployment and orchestration

**Requirements:**
- Gather input from affected agents
- Review past precedent in memory
- Synthesize recommendation with rationale
- Present to Perry for approval

**Escalation:** Perry (if budget, brand, or legal implications)

---

### Tier 3: Perry Strategic (Decide)
**Authority:** Perry on all major decisions
**Threshold:** >$5000 spend, strategic impact, brand/legal implications

**Examples:**
- New partnership or vendor >$10K
- Brand positioning changes
- Product launch decision
- Major budget allocation
- Pricing strategy changes >15%
- FDA/FTC edge cases
- Hiring human team members

**Requirements:**
- Helix prepares brief with recommendation
- Brief includes: context, options, recommendation, risks, timeline
- Perry decides and communicates decision
- Decision documented in daily memory + BOOTSTRAP.md update

---

## The Decision Framework: Step-by-Step

### Step 1: Recognize the Decision
You encounter a situation that requires a choice.

**Ask:**
- What's the decision?
- Who decides this?
- What's the impact if we get it wrong?

### Step 2: Check Precedent
Search memory for similar past decisions.

**Search:**
```bash
grep -rl 'keyword' /Users/psimac/.openclaw/workspace/memory/*.md
```

**Read:** Only matching files from search

**Benefit:** Don't repeat mistakes. Learn from similar situations.

### Step 3: Assess Impact Level

| Decision Type | Budget | Timeline | Impact | Who Decides |
|---|---|---|---|---|
| **Tier 1** | <$1K | <1 wk | Single agent | Agent |
| **Tier 2** | $1-5K | 1-4 wks | Multi-agent | Helix |
| **Tier 3** | >$5K | 4+ wks | Strategic | Perry |

**Bright-line test:** Could this cost money, create legal exposure, or affect brand? YES → escalate

### Step 4: Gather Information
Collect what you need to make the decision.

**For Tier 1:** Read relevant memory, check past performance
**For Tier 2:** Survey affected agents, check financial impact, review competitive context
**For Tier 3:** Full brief with options and recommendation

### Step 5: Generate Options (if needed)
Only for significant decisions (Tier 2+).

**Format:**
```
Option A: [Approach 1]
Pros: [Benefit 1, 2, 3]
Cons: [Risk 1, 2, 3]
Cost: $X
Timeline: Y weeks

Option B: [Approach 2]
[Same format]

Option C: [Approach 3]
[Same format]

Recommendation: [Choose A/B/C] because [reasoning]
```

### Step 6: Decide & Document
Make the decision, document it, execute, and report.

**Document format (daily memory):**
```
## Decision: [What was decided]
Options: [Brief summary of options considered]
Chosen: [Which option and why]
Timeline: [When implemented]
Owner: [Who's responsible]
Success metric: [How we'll know if it worked]
```

### Step 7: Execute & Monitor
Implement the decision and track results.

**Monitor:**
- Is it working as expected?
- Are there unintended consequences?
- Do we need to course-correct?

**Escalate if:** Results diverge from projection or unintended consequences emerge

### Step 8: Review & Learn
After decision impact is clear, document learnings.

**Append to memory:**
```
## Learning: [Decision name]
What worked: [Outcome that was positive]
What didn't: [Outcome that was negative]
Next time: [How we'll approach similar decision]
Source: memory/YYYY-MM-DD.md
```

---

## Decision Types & How to Handle Each

### Budget Decisions

**Under $1K:**
- Agent decides and executes
- Document in daily memory
- Helix monitors against $15/day target

**$1K-$5K:**
- Helix gathers info and prepares brief
- Perry approves (usually within 24 hours)
- Brief includes: what, why, cost, ROI/timeline

**Over $5K:**
- Helix prepares detailed analysis
- Perry decides
- Brief includes: context, options, recommendation, budget impact, strategic fit

**Special cases:**
- Vendor changes: Always escalate (even if <$1K)
- Recurring costs: Escalate if changes affect monthly burn
- Revenue-generating investments: ROI must be clear

---

### Pricing Decisions

**Under 15% change:**
- Agent can test with small customer segment
- Report results in daily memory
- If >15% change intended, escalate to Perry

**15-30% change:**
- Helix analyzes impact (revenue, LTV:CAC, competitive positioning)
- Perry approves
- Implementation plan documented

**Over 30% change or strategic repositioning:**
- Full strategic review
- Competitive analysis required
- Perry decides and communicates

---

### Product Decisions

**Small feature (existing product):**
- Zara (Product) decides
- Document in product roadmap
- Report in daily memory

**New product line or major feature:**
- Zara proposes with business case
- Helix coordinates with affected agents
- Perry approves
- Launch plan documented

**Major pivot or discontinuation:**
- Strategic review required
- Financial impact analysis (Zoe)
- Perry decides

---

### Marketing & Brand Decisions

**Campaign or creative variation (within existing brand):**
- Luna (CMO) decides
- Document creative brief and results
- Monitor performance vs. baseline

**Brand positioning or messaging change:**
- Luna proposes with rationale
- Helix reviews impact across companies
- Perry approves
- Change management process executed

**Major brand pivot:**
- Strategic review
- Market research (Xena)
- Competitive positioning analysis
- Perry decides and communicates externally

---

### Compliance & Legal Decisions

**Routine compliance question:**
- Atlas (for science/compliance) or Ivy (for legal) answers
- If clear precedent exists (documented in COMPLIANCE.md), implement
- Report in daily memory

**Edge case or new question:**
- Escalate immediately to Helix + Perry
- No implementation until approved
- Document decision and reasoning for future reference

**High-risk decision:**
- Get external legal/compliance review if needed
- Perry decides
- Implement with oversight

---

## Escalation Triggers

Auto-escalate to Helix immediately:

- ❌ Budget decision >$5K
- ❌ New vendor or tool (any cost)
- ❌ Pricing change >15%
- ❌ Brand positioning question
- ❌ Product launch decision
- ❌ Partnership or major deal
- ❌ Any FDA/FTC/legal question
- ❌ Unresolved conflict between agents
- ❌ Decision affecting multiple companies

Auto-escalate to Perry immediately:

- 🚨 Compliance issue or potential legal exposure
- 🚨 Major customer complaint or crisis
- 🚨 Significant financial impact (>10% monthly revenue)
- 🚨 Team conflict or performance issue
- 🚨 Vendor failure or emergency
- 🚨 Media inquiry or PR issue
- 🚨 Strategic pivot decision

---

## Decision Quality

### What Makes a Good Decision?

✅ **Good decisions are:**
- Based on precedent (checked memory)
- Informed by relevant data
- Made by the appropriate authority level
- Documented with reasoning
- Executed within timeline
- Monitored for results

❌ **Bad decisions are:**
- Made in vacuum (no precedent check)
- Inconsistent with prior decisions
- Made by wrong authority level
- Undocumented reasoning
- Executed then forgotten
- No tracking of results

### Decision Post-Mortems

After major decisions (launched product, significant spend, major pivot):

1. **What was the hypothesis?**
2. **What actually happened?**
3. **Why the difference?** (if there is one)
4. **What did we learn?**
5. **How do we apply this next time?**

Document this in learning logs and/or agent memory.

---

## Authority Levels

### Level 1: Execute (Agents)
- **What:** Decisions within defined domain, <$1K spend, <1 week impact
- **Who:** Individual agent
- **Approval:** None (document and execute)
- **Escalate if:** Uncertain or multi-domain impact

### Level 2: Coordinate (Helix)
- **What:** Cross-domain coordination, $1-5K spend, 1-4 week impact
- **Who:** Helix (after gathering agent input)
- **Approval:** Implicit (Helix has authority)
- **Escalate if:** Budget >$5K or brand/legal implications

### Level 3: Decide (Perry)
- **What:** Budget >$5K, brand decisions, strategic direction
- **Who:** Perry (after Helix recommendation)
- **Approval:** Explicit Perry approval
- **Escalate if:** None (Perry is final authority)

---

## Decision Velocity

**Target decision times:**

| Type | Decision Speed | Implementation Speed |
|---|---|---|
| **Tier 1** | Same session | Immediate |
| **Tier 2** | 24 hours | <1 week |
| **Tier 3** | 48 hours | <2 weeks |

**Exceptions:** Urgent decisions (compliance, revenue risk, customer issue) expedited.

---

## Deciding Together

When multiple agents need to align on a decision:

1. **Define the decision** clearly (what, by when)
2. **Gather input** from each relevant agent (async via Google Doc)
3. **Identify conflicts** between agents' recommendations
4. **Escalate conflict** to Helix (synthesize)
5. **Helix recommends** to Perry if needed
6. **Implement decision** and document reasoning

**Goal:** Fast, collaborative, with clear rationale.

---

## Documenting Decisions

### Template: Decision Document

```markdown
## Decision: [Name of decision]

**Context:** [Situation that prompted the decision]
**Options Considered:** [What were the choices?]
**Choice:** [What was decided]
**Reasoning:** [Why this option?]
**Owner:** [Who's responsible for implementation]
**Timeline:** [When will it be done?]
**Success Metric:** [How will we know it worked?]
**Escalations:** [Any approvals needed/obtained?]
**Cost:** [Financial impact, if any]
**Risks:** [What could go wrong?]
**Mitigation:** [How do we handle risks?]

---
**Date:** [When decided]
**Decided by:** [Who made the decision]
**Documented in:** [Memory file or system]
```

---

## Questions to Ask When Deciding

1. **Have we faced this before?** (Check memory)
2. **What does precedent suggest?** (Learn from past)
3. **Who should decide?** (Check authority levels)
4. **What's the cost of being wrong?** (Risk assessment)
5. **What data do we have?** (Information gathering)
6. **What are the options?** (Generate alternatives)
7. **What's our recommendation?** (Synthesize)
8. **How will we know if it worked?** (Success metric)
9. **What have we learned?** (Post-decision review)

---

**Last Updated:** April 13, 2026
**Maintained by:** Helix AI
**Used by:** All agents and Perry
**Questions?** Check SOUL.md for operating principles or escalate to Perry
