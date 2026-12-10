# Playbook: Connector Manifest Schema

**Status:** Draft  
**Owner:** Poseidon (Data God)  
**Date:** 2026-12-10  

## Purpose

Define the connector manifest schema — the single source of truth for each source system. The manifest describes how to connect to the source, what data to pull, and how to configure the seven-stage pipeline.

## Decision Criteria

1. **Platform-agnostic:** The manifest format must work in both Fabric and Trident.
2. **Comprehensive:** Must capture auth, endpoints, data model, and pipeline config.
3. **Simple:** Minimal fields, clear semantics, easy to extend.
4. **Validatable:** Schema can be validated (JSON Schema, YAML validation).
5. **Extensible:** Supports future source systems without breaking changes.

## Alternatives Considered

### Option 1: Python notebooks
- **Pros:** Fabric-native, familiar.
- **Cons:** Not platform-agnostic, hard to generate programmatically.
- **Verdict:** Rejected — doesn't meet the "platform-agnostic" criterion.

### Option 2: Declarative YAML/JSON
- **Pros:** Platform-agnostic, easy to generate, easy to validate.
- **Cons:** Requires a compiler/interpreter to produce platform-specific artifacts.
- **Verdict:** **Recommended** — meets all criteria.

### Option 3: Custom DSL
- **Pros:** Tailored to the problem.
- **Cons:** More work to build, less familiar.
- **Verdict:** Deferred — start with YAML/JSON, evolve to DSL if needed.

## Decision

**Use declarative YAML/JSON** for the connector manifest. The manifest is the single source of truth; the generator reads it and produces platform-specific artifacts.

## Manifest Schema (Draft)

```yaml
# Connector Manifest Schema v0.1
source:
  name: string          # e.g., "linear", "servicenow", "salesforce"
  type: string          # e.g., "api", "database", "webhook"
  description: string    # Human-readable description

authentication:
  method: string        # e.g., "oauth2", "api_key", "basic"
  config:               # Method-specific config
    # e.g., for oauth2: client_id, client_secret, token_url
    # e.g., for api_key: key_name, key_value

endpoints:
  - name: string        # e.g., "issues", "users", "projects"
    method: string       # HTTP method (GET, POST, etc.)
    path: string          # API endpoint path
    params: []           # Query parameters
    pagination: object   # Pagination config (if needed)
    rate_limit: object   # Rate limit config (if needed)

data_model:
  schema: object         # Schema definition (fields, types, constraints)
  incremental_key: string # Field used for incremental extraction (e.g., "updated_at")
  partitioning: object    # Partitioning strategy (if needed)

pipeline:
  stages:               # Seven-stage config
    source: object        # Source stage config
    prepare: object        # Prepare stage config
    extract: object        # Extract stage config
    clean: object          # Clean stage config
    transform: object        # Transform stage config
    refine: object           # Refine stage config
    analyse: object           # Analyse stage config
  outputs:
    - type: string        # e.g., "powerbi", "semantic_model", "eventhouse"
      config: object       # Output-specific config

platform:
  target: string        # "fabric" or "trident" (or "both")
  version: string        # Platform version (if needed)
```

## Next Steps

1. Refine the schema based on feedback.
2. Create JSON Schema for validation.
3. Build a prototype generator for Linear.
4. Test installation in Fabric and Trident.
5. Iterate and scale.

## References

- Operating Model: `docs/canon/canon/PANTHEON-OPERATING-MODEL.md`
- Seven-stage methodology: Skill `spectra-pipeline-methodology`
- Connector standard: `CONNECTOR_STANDARD.md`