# Playbook: Installation Mechanism

**Status:** Draft  
**Owner:** Poseidon (Data God)  
**Date:** 2026-12-10  

## Purpose

Define how the generated workspace is installed — the mechanism that deploys the pipeline to Fabric or Trident.

## Decision Criteria

1. **Simple:** One command to install (e.g., `trident-cli install --workspace linear`).
2. **Platform-agnostic:** Works for both Fabric and Trident.
3. **Repeatable:** Can be run multiple times without breaking.
4. **Rollback-able:** Can undo an installation if needed.
5. **Documented:** Clear instructions for users.

## Alternatives Considered

### Option 1: CLI tool (trident-cli, fab-cli)
- **Pros:** Simple, familiar, works locally.
- **Cons:** Requires CLI installation, platform-specific commands.
- **Verdict:** **Recommended** — simple and familiar.

### Option 2: GitHub Action / CI/CD
- **Pros:** Automated, version-controlled.
- **Cons:** More complex, requires CI setup.
- **Verdict:** Deferred — start with CLI, add CI later.

### Option 3: One-click deploy (web UI)
- **Pros:** Easiest for users.
- **Cons:** Requires web UI, more work to build.
- **Verdict:** Deferred — start with CLI, add web UI later.

## Decision

**Use a CLI tool** as the primary installation mechanism. The CLI reads the manifest, generates the artifacts, and installs them to the target platform.

## Installation Mechanism

### CLI Commands

```bash
# Install a workspace
trident-cli install --workspace linear --manifest manifests/linear.yaml

# Install to Fabric
fab-cli install --workspace linear --manifest manifests/linear.yaml

# Update a workspace
trident-cli update --workspace linear

# Rollback a workspace
trident-cli rollback --workspace linear --version v1
```

### Installation Flow

1. Read the manifest (YAML/JSON).
2. Generate the pipeline (using the generator).
3. Validate the generated artifacts.
4. Install to target platform (Fabric or Trident).
5. Run initial load (if requested).
6. Report success or failure.

### Rollback Strategy

- Each installation is versioned (e.g., `linear-v1`, `linear-v2`).
- Rollback restores the previous version.
- Old versions are kept for a configurable period (e.g., 30 days).

## Next Steps

1. Build the CLI tool (or extend existing CLI).
2. Test installation for Linear (or another simple source).
3. Test rollback.
4. Document the installation process.
5. Iterate and improve.

## References

- Connector manifest schema: `docs/playbooks/connector-manifest-schema.md`
- Generator architecture: `docs/playbooks/generator-architecture.md`
- Operating Model: `docs/canon/canon/PANTHEON-OPERATING-MODEL.md`