# ADR Process for SPECTRA Data Solutions

## Purpose

This document establishes the standard process for recording architectural decisions across all SPECTRA Data Solutions repositories.

## Directory Structure

Every repository should have:
```
docs/
  adr/
    README.md (this file)
    0001-title.md
    0002-title.md
    ...
```

## ADR Format

Each ADR follows this structure:

```markdown
# ADRXXXX Title

**Status:** Draft / Proposed / Accepted / Superseded

## Purpose

What problem are we solving? Why is this decision needed?

## Context

What are the constraints, assumptions, and background?

## Decision

What did we decide?

## Consequences

What are the positive and negative consequences? What becomes easier or harder?

## Alternatives Considered

What other options were evaluated? Why were they rejected?

## Ownership

Who owns this decision? Who maintains it?

## References

Links to related ADRs, issues, or documentation.
```

## Rules

1. **Number sequentially** — 0001, 0002, 0003, etc.
2. **One decision per file** — keep ADRs focused
3. **Date when created** — include in the title or as metadata
4. **Status matters** — track whether it's Draft, Proposed, Accepted, or Superseded
5. **Link to Linear** — reference the issue that tracks this decision
6. **Keep it concise** — one page maximum
7. **Update when superseded** — don't delete, mark as Superseded and link to the new ADR

## When to Create an ADR

Create an ADR when:
- A significant architectural decision is made
- The decision will affect future work
- The decision involves trade-offs that someone will question later
- The decision needs context for future developers

Don't create an ADR for:
- Minor implementation details
- Temporary decisions that will be reversed quickly
- Decisions that don't affect future work

## Repository Coverage

All repositories should have this structure:
- **Olympus** — ✅ Already has ADRs (0001-0010)
- **Elysia** — To be created
- **Connectors** — To be created
- **All future repos** — Follow this pattern

## Maintenance

- Review ADRs periodically to ensure they're still relevant
- Mark superseded ADRs clearly
- Keep cross-references updated
- Ensure Linear issues link to ADRs

---

**This process is canonised as of 10 December 2026.**