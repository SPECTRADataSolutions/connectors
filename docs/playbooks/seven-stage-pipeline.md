# SPECTRA 7-Stage Pipeline Methodology (Refined)

**The seven stages spell S-P-E-C-T-R-A.**

## The Seven Stages

### 1. Source (S)
**Connect + authenticate.** Universal, source-agnostic framework. The connector declares what it needs; the framework handles discovery, secret input, validation, and storage.

- Connector writes `connect.yaml`: discovery strategy (mDNS, manual, API), credentials needed (key, OAuth, token), validation probe, storage backend.
- Framework provides: discovery strategies, secret input patterns (button press, masked typing, OAuth flow), validation probes, storage backends (`.env`, Bitwarden, 1Password, keychain).
- **Source-agnostic**: same mechanism for every connector.

### 2. Prepare (P)
**Build the data dictionary.** Metadata-driven config that drives every stage. Introspect the source to understand its shape, available fields, change patterns (CDC support).

### 3. Extract (E)
**Pull the data.** Raw form, JSON, lakehouse files area. Incremental — change-data-capture (CDC) so only changed data is pulled. Runs on schedule (hourly default).

### 4. Clean (C)
**Normalise, deduplicate, fix.** JSON → Delta. Type casting, de-duplication, null handling. Produces the **Silver** layer of the medallion architecture.

### 5. Transform (T)
**Model into the target shape.** Star schema, snowflake, wide table, Data Vault — whatever serves the use case. Slowly changing dimensions (type 2), fact tables, conformed dimensions. **The methodology picks the model; the connector doesn't hardcode it.**

### 6. Refine (R)
**Optimise, aggregate, enrich.** Calculated columns, aggregations, further Python transformations. Enrichment for downstream consumers.

### 7. Analyse (A)
**Insight, decision, action.** Machine-learning workloads, ontology building, semantic model. **Kosmos plugs in here** — the semantic/ontology layer that makes the model AI-ready.

## Key Design Principles

- **Source-agnostic**: one methodology handles any API type. Source stage is declarative (`connect.yaml`).
- **Metadata-driven**: Prepare stage's data dictionary is the single config that drives every stage.
- **Incremental / CDC**: extract only what changed since last run.
- **Medallion mapping**: Extract → Bronze (raw JSON), Clean → Silver (Delta), Transform/Refine → Gold (dimensional + enriched).
- **Transform is adaptive**: pipeline picks the model (star, snowflake, wide, Data Vault) based on use case, not hardcoded.
- **Analyse = semantic/AI layer**: ontology and semantic model live here. Kosmos plugs in.

## Relationship to Wider Olympus System

- **Trident** (seat #11, Mnemosyne/Poseidon): data-domain harness — natural home for this data platform.
- **Kosmos**: semantic model / ontology (the "gold" semantic layer, analogous to Fabric IQ).
- **Goal**: open-source, sovereign equivalent of Microsoft Fabric — Delta tables, lakehouses, pipelines in code on Spark (no Fabric licence costs), Kosmos providing the semantic/ontology layer.

## Open Items

- Legacy code and full methodology docs on Mark's PC (D drive) — not yet shared/imported.
- Decide concrete open-source stack (Spark + Delta Lake + metadata/contract layer).
- Lock in Transform stage: how does the pipeline choose between star/snowflake/wide/Data Vault? Declarative in `prepare.yaml`?