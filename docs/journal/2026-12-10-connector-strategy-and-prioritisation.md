# 2026-12-10 Connector strategy and prioritisation

**Type:** Decision

**Participants:** Mark Maconnachie (Founder and CEO), Alana (AI Assistant)

## Context

We're building connectors for the Elysia V3 project. We need to decide which connectors to prioritise and how to structure the connector development process.

Key questions:
- Which connectors should we build first?
- Should we formalise governance structure (Themis/Diadem) now?
- How should we document decisions and lessons learned?

## Decision

**Connector Prioritisation:**
- Priority 1: GitHub, Linear, Hue (immediate value, already connected)
- Priority 2: UniFi, Cloudflare, Tailscale (high value)
- Priority 3: Subscriptions and other business-specific connectors

**Governance Approach:**
- Keep connector standard as a working document for now
- Don't formalise Themis/Diadem governance yet
- Will formalise when we have multiple domains and need it

**Documentation Process:**
- Establish ADR process for architectural decisions
- Establish journal process for company decisions and lessons
- Both processes will be canonised across all repos

## Outcome

- Connectors repository created with standard and prioritisation
- ADR process established in all repos
- Journal process proposed for company-level decisions
- Clear path forward for connector development

## References

- ADR0001: Pragmatic approach to connector standard
- ADR0002: Connector prioritisation and build order
- ADR0003: Remove Figma connector from scope
- Linear Connectors project: https://linear.app/spectradatasolutions/project/connectors

## Lessons Learned

- Pragmatic approach works better than premature formalisation
- Clear documentation prevents confusion later
- Journaling helps capture institutional memory

---

**This decision will be reviewed as the project evolves.**