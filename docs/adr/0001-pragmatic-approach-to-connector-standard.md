# ADR0001 Pragmatic approach to connector development standard

**Status:** Accepted (10 December 2026)

## Purpose

Establish a pragmatic approach to the connector development standard for the Connectors project, without formalizing Themis/Diadem governance structure yet.

## Context

We're early stage in Elysia V3 — just starting to build connectors. The question was whether to:
1. Formalize the connector standard under Themis/Diadem governance structure immediately
2. Keep the standard as a working document and formalize later when needed

The Olympus roster shows that Themis (Titan on Diadem) is responsible for canon law and the golden stamp. However, we don't have multiple domains building connectors yet, so formalizing governance now would be premature.

## Decision

Keep the connector development standard as a working document in the connectors repository (`connectors/CONNECTOR_STANDARD.md`). Do not formalize Themis/Diadem governance structure yet.

**Rationale:**
- We're early stage — don't need formal governance until we have multiple domains
- Pragmatic approach: build what we need now, formalize later when the need arises
- The standard will live in the connectors repo as a working document
- Will formalize under Themis/Diadem when we have multiple domains and need formal governance

## Consequences

**Positive:**
- Simple and pragmatic — no overhead of formal governance structure
- Standard is immediately usable by anyone building connectors
- Can iterate and improve the standard as we learn
- Avoids premature formalization

**Negative:**
- Less formal governance structure
- May need to formalize later, which could require migration
- Less clear ownership initially

## Alternatives Considered

1. **Formalize immediately under Themis/Diadem** — Rejected as premature for current stage
2. **No standard at all** — Rejected as we need consistency across connectors
3. **Pragmatic approach (chosen)** — Keep as working document, formalize later when needed

## Ownership

Mark Maconnachie (Founder and CEO) — will review and update as needed.

## References

- Linear issue: [SPE-2234](https://linear.app/spectradatasolutions/issue/SPE-2234)
- Connector standard: `connectors/CONNECTOR_STANDARD.md`
- Olympus roster: `docs/canon/canon/THE-ROSTER.md`

---

**This decision will be reviewed when we have multiple domains building connectors and need formal governance.**