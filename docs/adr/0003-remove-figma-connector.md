# ADR0003 Remove Figma connector from scope

**Status:** Accepted (10 December 2026)

## Purpose

Document the decision to remove the Figma connector from the connectors repository.

## Context

The connectors repository initially included a Figma connector. However, the team decided they are no longer using Figma in their workflow.

## Decision

Remove the Figma connector from the connectors repository. Update the README to reflect that Figma is no longer in use.

## Consequences

**Positive:**
- Removes unused connector from scope
- Clarifies what connectors are actually needed
- Reduces maintenance burden

**Negative:**
- If Figma usage resumes, connector would need to be rebuilt
- Minor loss of potential future capability

## Alternatives Considered

1. **Keep Figma connector** — Rejected as team no longer uses Figma
2. **Remove Figma connector (chosen)** — Align with actual usage

## Ownership

Mark Maconnachie — confirmed Figma is no longer in use.

## References

- Connectors repo: `SPECTRADataSolutions/connectors`
- Commit: "Remove Figma connector (no longer in use)"

---

**If Figma usage resumes, this decision should be revisited.**