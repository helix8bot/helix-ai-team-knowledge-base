# Memory System Architecture

The Helix AI team operates continuously across sessions using a **three-tier memory architecture**. This document explains how it works, how to use it, and how to maintain it.

---

## Overview

Unlike traditional AI systems that lose context between sessions, Helix maintains **persistent, structured memory** across all operations. This enables:

- **Continuity:** Each session builds on prior decisions and learnings
- **Accountability:** Every decision is documented and traceable
- **Evolution:** The system improves over time through documented learnings
- **Autonomy:** New agents can read past decisions without human explanation

The memory system is the backbone of our operational excellence.

---

## Three-Tier Architecture

### Tier 1: Daily Memory (Short-term)

**Files:** `memory-system/daily-memory/2026-*.md`

**Purpose:** Raw operational logs capturing what happened each session

**What Goes Here:**
- Tasks worked on and completed
- Decisions made (with context)
- Blockers encountered
- Next steps and priorities
- Metrics and results
- Issues discovered
- Time spent and resources used

**Frequency:** Updated at end of every session

**Format Example:**
```markdown
# Session Log — April 13, 2026

## What Worked On
- Created GitHub knowledge base repository
- Organized 50+ files from workspace
- Documented all 13 AI agents
- Set up memory architecture

## Decisions Made
- Decided to include full memory system in public repo
- Opted for detailed agent profiles over summary
- Kept MEMORY.md private (contains Perry-specific rules)

## Blockers
- None

## Next Steps
1. Push repo to GitHub
2. Create contribution guidelines
3. Set up automated syncing from workspace

## Metrics
- Created 30+ documentation files
- Organized 150+ memory files
- Documented 13 agents in detail
```

**Retention:** All files kept indefinitely. New queries can search across them.

---

### Tier 2: Agent Memory (Medium-term)

**Files:** `memory-system/agent-learnings/[agent-name].md`

**Purpose:** Distilled learnings specific to each agent's domain

**What Goes Here:**
- Patterns that repeatedly work or fail
- Best practices in the agent's specialty
- Edge cases and known workarounds
- Domain-specific heuristics
- Key mistakes and how to avoid them
- Lessons from major projects

**Frequency:** Updated after major projects or quarterly review

**Max Size:** 6KB per agent (enforced)

**Format Example (Drake's Memory):**
```markdown
# Drake's Agent Memory — VP DTC

## What Works
- Cold email outreach beats paid ads for newsletter signup
- VSL videos convert 3-5x better than static pages
- Aggressively segmenting email lists by behavior increases RPM by 40%
- Testing subject lines before body copy saves 60% of iteration time

## Edge Cases
- High-intent buyers respond to scarcity/urgency copy
- Middle-funnel audiences respond to educational content
- Budget-conscious buyers need ROI comparisons vs. competitors
- Younger demographics (<35) respond better to social proof than authority

## Known Workarounds
- If GHL sync breaks, manual CSV upload works in <30min
- Testimonials often get rejected by Meta ads; use "Results" instead
- VSL scripts over 6min see 50% drop-off; keep to 4-5min max

## Recent Wins
- Hair peptide funnel (March 2026): 12% CVR, $22 LTV:CAC
- Recovery funnel (Feb 2026): 8% CVR, 18 month payback
```

**Access:** Each agent reads their own file before major decisions

---

### Tier 3: Long-term Memory (Institutional)

**Files:** 
- `helix-core/operating-framework/MEMORY.md` — Universal rules
- `helix-core/identity/SOUL.md` — Core operating principles
- `helix-core/operating-framework/BOOTSTRAP.md` — Current state

**Purpose:** Durable rules and frameworks that apply universally

**What Goes Here:**
- Non-negotiable rules (compliance, data integrity, etc.)
- Operating principles and decision frameworks
- Delegation protocols and authority levels
- Key contact information and systems
- Brand guidelines and standards
- Financial rules and cost targets

**Frequency:** Updated quarterly with Perry's explicit approval

**Max Size:** MEMORY.md target <10KB (universal rules only)

**Example Rules:**
```markdown
# Universal Rules

## Compliance
- Elixser = Research use only. Never suggest human consumption.
- All customer-facing copy reviewed by Atlas (compliance) before publish
- Never make health claims. Use conditional language ("May support", "Studies suggest")

## Data Integrity  
- Never present estimated numbers as real data
- Every number cited must come with source file reference
- Financial projections labeled as speculative vs. verified

## Operations
- Cost target: <$15/day across all systems
- Escalate budget decisions >$5K to Perry
- Execute on research, content, and ops improvements autonomously
```

---

## How the System Works

### Startup Sequence

At the beginning of each session:

1. **Read SOUL.md** → Understand principles and rules
2. **Read today's daily memory** (memory/YYYY-MM-DD.md) → What happened recently
3. **Read relevant agent memories** → If working on specific domain
4. **Read MEMORY.md** (in main sessions only) → Universal rules and context

This takes <3 minutes and ensures continuity.

### During-Session Workflow

1. **Execute tasks** based on memory context
2. **Document decisions** as you make them (optional; consolidate at end)
3. **Track time and resources** spent
4. **Note blockers** and workarounds discovered

### End-of-Session Update

Append to `memory-system/daily-memory/2026-MM-DD.md`:

```
## [Session Time]

### What Worked On
- [Task 1]: [Result]
- [Task 2]: [Result]

### Decisions Made
- [Decision 1]: [Reasoning]

### Blockers
- [Blocker 1]: [Impact]

### Next Steps
- [Priority 1]
- [Priority 2]

### Metrics
- Time spent: X hours
- Files created: X
- Cost: $X
```

### Learning Consolidation (After Major Projects)

When an agent completes a major project:

1. **Identify patterns** that worked
2. **Document learnings** (3-5 key takeaways)
3. **Update agent memory file** with new insights
4. **Keep total file size <6KB** (remove older, less useful insights)

---

## Search & Retrieval

### Finding Past Context

**In command line:**
```bash
grep -rl 'keyword' /Users/psimac/.openclaw/workspace/memory/*.md
```

This searches daily memory files and returns filenames.

**Workflow:**
1. Search for relevant keywords
2. Read only the files returned
3. Do NOT read the directory itself

### Finding Agent Learnings

```bash
cat /Users/psimac/.openclaw/workspace/memory/agents/[agent-name].md
```

Agent memory files contain distilled patterns from their domain.

### Finding Decision History

Daily memory files are timestamped. Search for dates and decisions:
```bash
grep -rl 'decision\|escalation\|approved' memory/*.md | head -10
```

---

## Memory Discipline Rules (NON-NEGOTIABLE)

### Rule 1: Files Hold Truth
- The filesystem is the source of truth, not memory recall
- If memory conflicts with a current file, the file wins
- When uncertain, check the source file, don't rely on memory

### Rule 2: Document Before Deciding
- Before making a decision, check if it's been made before
- Use grep to search memory files
- Read the prior decision and context
- Avoid repeating mistakes or redoing work

### Rule 3: Append, Don't Replace
- Add to memory files, don't overwrite past entries
- Daily memory accumulates (never delete)
- Agent memory replaces outdated learnings but keeps recent ones
- Long-term memory changes require Perry's approval

### Rule 4: No Secrets in Memory
- Never store API keys, passwords, or tokens in memory files
- Private/sensitive info stays off-filesystem
- If it's secret, use environment variables or secure vaults

### Rule 5: Search Before Creating
- Before starting work, search memory for similar past projects
- Don't rebuild what already exists
- If it exists, ask: "What needs to CHANGE, not BUILT?"

---

## Maintenance & Updates

### Daily
- Append to daily memory at end of each session
- No cleanup required; logs accumulate

### Weekly
- Review prior week's memory for patterns
- Update agent memories if new patterns emerge
- Document any process improvements

### Monthly  
- Search memory for repeated blockers or questions
- Create SOPs or automations to reduce repeated work
- Archive old agent learnings if superseded

### Quarterly
- Review all agent memory files for outdated learnings
- Trim agent memories if >6KB
- Update MEMORY.md if universal rules have changed (with Perry approval)
- Consolidate learning logs into evolution-history/lessons-learned.md

---

## Example: How the System Prevented a Mistake

**Scenario:** Drake is asked to do another VSL funnel

1. **Daily memory search:** "VSL conversion rates"
2. **Found:** Feb 2026 daily log documenting 6min VSL = 50% drop-off
3. **Decision:** New VSL stays 4-5min max based on past learning
4. **Result:** New funnel converts 12% vs. 4% with longer video
5. **New learning:** Added to Drake's agent memory for next time

**Impact:** Prevented rebuilding a failure state, saved 10 hours of iteration

---

## File Locations Reference

| Memory Type | Location | Files | Update Frequency |
|---|---|---|---|
| **Daily logs** | `memory-system/daily-memory/` | `2026-MM-DD.md` | Every session (EOD) |
| **Agent learnings** | `memory-system/agent-learnings/` | `[agent].md` | After major projects |
| **Learning breakthroughs** | `memory-system/learning-logs/` | Various | As discovered |
| **QA audits** | `memory-system/qa-audits/` | Various | Monthly |
| **Universal rules** | `helix-core/operating-framework/` | `MEMORY.md` | Quarterly |
| **Core principles** | `helix-core/identity/` | `SOUL.md` | As needed |
| **Current state** | `helix-core/operating-framework/` | `BOOTSTRAP.md` | Auto-generated |

---

## Integration with Operations

### Memory in Decision-Making

```
Decision needed → Check memory for precedent → 
Apply past learnings → Execute → Document result → Update memory
```

### Memory in Training

New agents onboard by:
1. Reading SOUL.md
2. Reading their domain's agent memory files
3. Reviewing daily memory for recent context
4. Starting work with full context

No manual explanation needed.

### Memory in Optimization

Quarterly reviews use memory to:
- Identify repeated blockers
- Automate recurring manual work
- Update SOPs based on learnings
- Improve hand-offs between agents

---

## When Memory Gets Stale

### Recognizing Stale Memory

- Agent memory references tools/processes that have changed
- Daily memory shows repeated questions
- Lessons contradict current results
- Workflows documented don't match current practice

### Updating Stale Memory

1. **Identify the old info** (with exact file location)
2. **Document the new approach** (with current date)
3. **Update the memory file** with new learnings
4. **Append a note** explaining the change

**Example:**
```markdown
## [Updated April 13, 2026]

Previously: VSL scripts work best at 6-8 minutes
Updated: Optimal length is 4-5 minutes (Feb-April 2026 testing showed 50% higher conversion)
Source: /memory/2026-02-15.md, /memory/2026-03-20.md
```

---

## Memory System Goals

1. **Enable autonomy** — Agents can execute without asking humans
2. **Maintain continuity** — Sessions build on prior work
3. **Accelerate learning** — Mistakes aren't repeated
4. **Scale operations** — Systems improve without manual overhead
5. **Support Perry's vision** — AI team runs nearly 100% autonomously

The memory system is how we achieve all five.

---

**Last Updated:** April 13, 2026
**Maintained by:** Helix AI
**Memory Files Count:** 150+ active
**Agent Memory Files:** 13
**System Status:** Operational
