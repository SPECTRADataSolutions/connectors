# Company Journal Process for SPECTRA Data Solutions

## Purpose

This document establishes the standard process for recording company-level decisions, milestones, and lessons learned in a journal format.

## Difference from ADRs

- **ADR** = Architectural Decision Record (technical decisions, specific to a domain)
- **Journal** = Company Decision Log (broader decisions, lessons learned, milestones, strategy)

## Directory Structure

```
docs/
  journal/
    README.md (this file)
    2026-12-10-decision-title.md
    2026-12-15-another-decision.md
    ...
```

## Journal Entry Format

Each journal entry follows this structure:

```markdown
# [Date] Title

**Type:** Decision / Milestone / Lesson Learned / Strategy / Other

**Participants:** Who was involved

## Context

What led to this? What was the situation?

## Decision/Event/Lesson

What happened? What was decided? What did we learn?

## Outcome

What was the result? What are the implications?

## References

Links to related ADRs, Linear issues, or documentation.
```

## When to Create a Journal Entry

Create a journal entry when:
- A significant company decision is made (not just technical)
- A milestone is reached
- A lesson is learned that should be remembered
- Strategic direction changes
- A process is established or changed

Don't create a journal entry for:
- Routine technical decisions (use ADR instead)
- Minor day-to-day decisions
- Things that don't have lasting impact

## Journal Entry Types

1. **Decision** — Significant company decision (not technical)
2. **Milestone** — Achievement or completion of major work
3. **Lesson Learned** — What we learned from an experience
4. **Strategy** — Changes to company direction or approach
5. **Other** — Anything else worth recording

## Benefits of Journaling

- **Historical record** — Future you will want to know why decisions were made
- **Institutional memory** — Lessons don't get lost
- **Accountability** — Clear record of what was decided and by whom
- **Pattern recognition** — Spot trends and recurring issues
- **Onboarding** — New team members can understand company history

## How to Journal in Code

**Option 1: Markdown files (recommended)**
- Simple, version controlled
- Easy to read and search
- Can be processed by scripts

**Option 2: Structured data (JSON/YAML)**
- More machine-readable
- Can be queried and filtered
- Requires tooling to read

**Option 3: Integration with Linear**
- Journal entries reference Linear issues
- Linear issues link to journal entries
- Cross-reference between systems

**Recommended: Markdown files with consistent structure**

## Rules

1. **Date the entry** — Include date in filename and title
2. **One event per entry** — Keep entries focused
3. **Be concise** — One page maximum
4. **Link to references** — Connect to ADRs, Linear issues, etc.
5. **Update as needed** — Add outcomes or lessons later
6. **Review periodically** — Ensure entries are still relevant

## Maintenance

- Review journal entries periodically
- Ensure entries are accurate and complete
- Link related entries together
- Keep references updated

---

**This journal process is proposed as of 10 December 2026.**