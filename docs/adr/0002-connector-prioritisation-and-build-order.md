# ADR0002 Connector prioritisation and build order

**Status:** Accepted (10 December 2026)

## Purpose

Establish the prioritisation and build order for connectors based on current needs and value.

## Context

We need to decide which connectors to build first. The options considered were:
- Build all connectors at once
- Prioritise by immediate value and current usage
- Prioritise by technical complexity

## Decision

**Priority 1 (Build first):**
- GitHub — Essential for code management, issues, PRs
- Linear — Essential for project tracking (already connected)
- Hue — Essential for smart home control (already connected)

**Priority 2 (Build next):**
- UniFi — Network management, high value
- Cloudflare — DNS/CDN management, high value
- Tailscale — Network connectivity, high value

**Priority 3 (Build later):**
- Subscriptions — Business-specific, lower priority
- Other business-specific connectors as needed

## Consequences

**Positive:**
- Focus on highest-value connectors first
- Leverage existing connections (Linear, Hue already working)
- Clear prioritisation reduces confusion

**Negative:**
- Some connectors wait longer
- May need to revisit priorities as needs change

## Alternatives Considered

1. **Build all at once** — Rejected as too much work at once
2. **Priority by complexity** — Rejected as we should prioritise by value
3. **Pragmatic prioritisation (chosen)** — Focus on immediate value

## Ownership

Mark Maconnachie — will review priorities as needs change.

## References

- Linear Connectors project: https://linear.app/spectradatasolutions/project/connectors
- Connector standard: `connectors/CONNECTOR_STANDARD.md`

---

**This prioritisation will be reviewed as the project evolves.**