# Playbook: Validation Strategy

**Status:** Draft  
**Owner:** Poseidon (Data God)  
**Date:** 2026-12-10  

## Purpose

Define how we validate that the generated pipelines work correctly — the testing and validation strategy for the generator.

## Decision Criteria

1. **Comprehensive:** Tests cover all generation steps.
2. **Automated:** Tests run automatically (CI/CD).
3. **Fast:** Tests run quickly (under 5 minutes).
4. **Reliable:** Tests are deterministic (no flaky tests).
5. **Informative:** Test failures clearly indicate the problem.

## Alternatives Considered

### Option 1: Unit tests only
- **Pros:** Fast, simple.
- **Cons:** Doesn't catch integration issues.
- **Verdict:** Rejected — doesn't meet the "comprehensive" criterion.

### Option 2: Integration tests only
- **Pros:** Catches integration issues.
- **Cons:** Slow, hard to debug.
- **Verdict:** Rejected — doesn't meet the "fast" criterion.

### Option 3: Unit + integration + end-to-end tests
- **Pros:** Comprehensive, fast where possible.
- **Cons:** More work to build.
- **Verdict:** **Recommended** — best balance of coverage and speed.

## Decision

**Use a layered testing strategy:** unit tests for individual components, integration tests for the generator, and end-to-end tests for the full installation flow.

## Testing Strategy

### Layer 1: Unit Tests

Test individual components in isolation:
- Manifest reader (parse YAML/JSON).
- Data model inferer (AI + manifest schema).
- Stage generator (seven-stage pipeline).
- Platform adapter (Fabric and Trident).
- Validator (schema checks, dry-run).

### Layer 2: Integration Tests

Test the generator as a whole:
- Read a manifest, generate artifacts, validate.
- Test with different source systems (Linear, Salesforce, etc.).
- Test with different platforms (Fabric, Trident).

### Layer 3: End-to-End Tests

Test the full installation flow:
- Install a workspace, run initial load, verify data flows.
- Test rollback.
- Test update.

### Test Data

- Use sample manifests for common source systems (Linear, Salesforce, Jira, etc.).
- Use mock API responses for testing.
- Use synthetic data for load testing.

### CI/CD Integration

- Run unit tests on every commit.
- Run integration tests on every PR.
- Run end-to-end tests nightly.

## Next Steps

1. Build unit tests for the manifest reader.
2. Build unit tests for the data model inferer.
3. Build integration tests for the generator.
4. Build end-to-end tests for the installation flow.
5. Integrate tests into CI/CD.
6. Iterate and improve.

## References

- Connector manifest schema: `docs/playbooks/connector-manifest-schema.md`
- Generator architecture: `docs/playbooks/generator-architecture.md`
- Operating Model: `docs/canon/canon/PANTHEON-OPERATING-MODEL.md`