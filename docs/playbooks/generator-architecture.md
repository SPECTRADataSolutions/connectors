# Playbook: Generator Architecture

**Status:** Draft  
**Owner:** Poseidon (Data God)  
**Date:** 2026-12-10  

## Purpose

Define how the agentic pipeline generator works — how it reads the connector manifest and produces platform-specific artifacts for Fabric and Trident.

## Decision Criteria

1. **Agentic:** Uses AI/LLM to adapt to source system quirks, not just templating.
2. **Platform-agnostic:** Works for both Fabric and Trident.
3. **Incremental:** Can be built iteratively, starting with simple sources.
4. **Testable:** Each generation step can be tested independently.
5. **Extensible:** Supports new source systems without major changes.

## Alternatives Considered

### Option 1: Pure templating (Jinja2, etc.)
- **Pros:** Simple, fast, deterministic.
- **Cons:** Can't adapt to source system quirks, requires manual template creation per source.
- **Verdict:** Rejected — doesn't meet the "agentic" criterion.

### Option 2: Full AI generation (LLM generates everything)
- **Pros:** Maximum flexibility, adapts to any source.
- **Cons:** Hard to test, hard to validate, expensive.
- **Verdict:** Rejected — too uncontrolled.

### Option 3: Hybrid (AI + templates + validation)
- **Pros:** Agentic where needed, deterministic where possible, testable.
- **Cons:** More complex to build.
- **Verdict:** **Recommended** — best balance of flexibility and control.

## Decision

**Use a hybrid approach:** AI-driven generation for adaptive parts (data model inference, endpoint mapping), template-driven generation for standard parts (stage scaffolding), and validation at each step.

## Generator Architecture

### Components

1. **Manifest Reader** — Parses the connector manifest (YAML/JSON).
2. **Data Model Inferer** — Uses AI to infer data model from source system (or uses manifest schema if provided).
3. **Stage Generator** — Generates seven-stage pipeline definitions (Source→Prepare→Extract→Clean→Transform→Refine→Analyse).
4. **Platform Adapter** — Converts stage definitions to platform-specific artifacts:
   - Fabric: notebooks, pipelines, semantic model, Power BI templates.
   - Trident: Python scripts, Spark jobs, equivalent artifacts.
5. **Validator** — Validates generated artifacts (schema checks, syntax checks, dry-run).
6. **Installer** — Deploys artifacts to target platform.

### Generation Flow

```
Manifest → Reader → Inferer → Stage Generator → Platform Adapter → Validator → Installer
```

### Agentic Process

The AI/LLM is used for:
- Inferring data model from source system documentation or API responses.
- Adapting to source system quirks (rate limits, pagination, auth flows).
- Generating platform-specific code (notebooks, Spark jobs).
- Validating generated artifacts.

The deterministic parts (templates, validators) are used for:
- Stage scaffolding (standard seven-stage structure).
- Schema validation (JSON Schema, YAML validation).
- Installation (CLI commands).

## Next Steps

1. Build the manifest reader (parse YAML/JSON).
2. Build the data model inferer (AI + manifest schema).
3. Build the stage generator (seven-stage pipeline).
4. Build the platform adapter (Fabric and Trident).
5. Build the validator (schema checks, dry-run).
6. Build the installer (CLI).
7. Test with Linear (or another simple source).

## References

- Connector manifest schema: `docs/playbooks/connector-manifest-schema.md`
- Seven-stage methodology: Skill `spectra-pipeline-methodology`
- Operating Model: `docs/canon/canon/PANTHEON-OPERATING-MODEL.md`