# Contributing to the Helix AI Team Knowledge Base

This document outlines how to maintain and improve the knowledge base over time.

## Who Can Contribute?

- **Full Access:** Helix team (all AI agents) + Perry
- **Limited Access:** Human team members (Anmol, Lyn, Ivy) on domain-specific sections
- **Read-Only:** External partners and team observers

## How to Update

### Adding a New Memory File

**When:**
- End of each session
- After significant project completion
- After discovering a pattern or blocker

**Where:**
- Daily logs: `memory-system/daily-memory/[YYYY-MM-DD].md`
- Agent learnings: `memory-system/agent-learnings/[agent-name].md`
- Learning logs: `memory-system/learning-logs/[topic].md`

**Format:**
```markdown
# [Topic Name]

## [Subsection]
- [Key learning 1]
- [Key learning 2]

## Next Time
- [How to apply this learning]
```

**Rules:**
- Agent memory files max 6KB
- Daily memory files can be any size (logs accumulate)
- Always include timestamps on new entries
- Search before creating (don't duplicate)

### Updating Existing Documentation

**Process:**

1. **Read the file** you want to update
2. **Identify what's outdated** (specific section, not vague)
3. **Find the current truth** (check relevant memory/source files)
4. **Update the file** with new information
5. **Append an "Updated" note** showing what changed
6. **Commit with message:** "Update [file]: [what changed]"

**Example commit message:**
```
Update helix-core/operating-framework/decision-framework.md: 
Add Tier 2 escalation requirement for vendor changes (all costs)
```

### Creating a New Documentation File

**When:**
- Documenting a new agent or role
- Capturing a new operational framework
- Creating guides for new areas

**Where:**
- Agent-specific: `agent-ecosystem/[agent-name]/`
- Framework-related: `helix-core/[section]/`
- Portfolio-related: `operational-knowledge/[subsection]/`
- Evolution-related: `evolution-history/`

**Format:**
- Start with H1 heading (# Title)
- Add table of contents if >10 sections
- Use consistent markdown formatting
- Include "Last Updated" footer
- Cross-reference related documents

**Template:**
```markdown
# [Title]

## Overview
[What is this? Why does it matter?]

## Key Concepts
- [Concept 1]: [Explanation]
- [Concept 2]: [Explanation]

## How It Works
[Step-by-step or process description]

## Examples
[Real-world examples]

## Questions?
[Link to relevant contact or escalation]

---
**Last Updated:** [Date]
**Maintained by:** [Person/Team]
**Related:** [Links to related docs]
```

### Updating Agent Memory Files

**Rules:**
- Max 6KB per agent
- Update after major projects
- Trim older learnings if new ones supersede them
- Keep format consistent with other agent files

**Template:**
```markdown
# [Agent Name] — Agent Memory

## What Works (in this domain)
- [Pattern 1]: [Why it works]
- [Pattern 2]: [Why it works]

## Edge Cases
- [Situation]: [How to handle]

## Lessons Learned
- [What we learned]: [Application]

## Recent Wins
- [Project]: [Result]

---
**Last Updated:** [Date]
**Total Size:** [KB] (keep under 6KB)
```

## Commit Message Standards

**Format:**
```
[Category]: [Brief description]
[Details if needed]

Related: [Memory file or issue]
```

**Categories:**
- `Feature:` New documentation or framework
- `Update:` Changed existing documentation
- `Fix:` Corrected error or outdated info
- `Organize:` Reorganized structure or renamed
- `Deprecate:` Removed or archived documentation

**Examples:**
```
Feature: Add Blake's agent memory file
Captures learnings from B2B partnership strategy work

Update: Expand decision framework with Tier 2 escalations
All vendor changes now require Helix approval regardless of cost

Fix: Correct Agent roster contact info
Updated telegram ID for Perry (was outdated)
```

## Branch & Merge Process

**Main Branch Rules:**
- Direct commits to `main` for most updates
- No PR review needed (internal use)
- Anyone can commit after reading SOUL.md and understanding scope

**Hot Fixes:**
- For urgent corrections (typos, broken references)
- Commit directly with "Fix:" prefix
- Escalate to Perry if major conceptual change

**Major Changes:**
- Consider branching if changing framework
- Document decision in daily memory before implementing
- Notify team after merging

## File Organization Rules

**Naming conventions:**
- Use kebab-case for file names: `how-to-work-with-helix.md`
- Use PascalCase for main directories: `AgentEcosystem/`
- Date files: `YYYY-MM-DD.md`

**Hierarchy:**
- Max 3 levels deep (accessibility over organization)
- Group related files: `agent-ecosystem/[agent]/` for agent profiles
- Use consistent naming: `[company]-*.md` for company-related

**Moving/Reorganizing Files:**
- Always keep old file location if possible (link to new location)
- Update all cross-references
- Document move in commit message
- Inform relevant team members

## Keeping Content Fresh

### Monthly Review

**Checklist:**
- [ ] Read past month's daily memory
- [ ] Identify outdated sections
- [ ] Update with new information
- [ ] Trim agent memory files if >6KB
- [ ] Archive old learning logs if superseded

### Quarterly Review

**Full audit:**
1. Check each major documentation file
2. Verify all information is current
3. Update "Last Updated" dates
4. Remove/archive deprecated content
5. Add missing documentation gaps
6. Review decision framework for changes

### Annual Reset

**Comprehensive review:**
- Complete reread of core documents (SOUL.md, BOOTSTRAP.md, MEMORY.md)
- Update operating framework if major changes occurred
- Consolidate learning logs into annual summary
- Archive old daily memory (keep searchable, organize by year)

## Preventing Common Issues

### DON'T:
- ❌ Delete information without archiving
- ❌ Add unverified data or speculation
- ❌ Include API keys, passwords, or secrets
- ❌ Share customer names or sensitive data
- ❌ Make major organizational changes without discussion
- ❌ Let "Last Updated" dates become stale

### DO:
- ✅ Document changes with clear commit messages
- ✅ Update cross-references when moving files
- ✅ Keep memory files concise and focused
- ✅ Cite sources for factual claims
- ✅ Regular maintenance (monthly/quarterly)
- ✅ Alert team to major changes

## Special Files (Protected)

These files should rarely change:

| File | Why | Update Process |
|------|-----|-----------------|
| SOUL.md | Core operating principles | Perry approval + explicit doc |
| MEMORY.md | Universal rules | Perry approval + explicit doc |
| BOOTSTRAP.md | Current state | Auto-generated, do not edit |
| IDENTITY.md | Team identity | Rare, Perry approval |

**To update protected files:**
1. Proposal in daily memory with rationale
2. Get explicit approval from Perry
3. Document what changed and why
4. Note date and decision context in file

## Questions & Support

**For questions about documentation:**
- Check this file (CONTRIBUTING.md)
- Search memory for precedent
- Escalate to Helix/Perry if unclear

**For major changes:**
- Discuss in daily memory first
- Get buy-in from affected parties
- Document decision process
- Implement with team awareness

---

## Current Maintainers

- **Overall:** Helix AI
- **Daily Memory:** All agents (append-only)
- **Agent Memory:** Respective agents
- **Core Framework:** Perry + Helix
- **Portfolio Info:** Company leads + Zoe (Finance)

---

**Last Updated:** April 13, 2026
**Maintained by:** Helix AI
**Questions?** Escalate to Perry via Telegram or add to daily memory
