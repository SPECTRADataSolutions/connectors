# Playbook: Platform Adapter Pattern

**Status:** Draft  
**Owner:** Poseidon (Data God)  
**Date:** 2026-12-10  

## Purpose

Define how the generator adapts the platform-agnostic pipeline definition to platform-specific artifacts for Fabric and Trident.

## Decision Criteria

1. **Platform-agnostic core:** The pipeline definition is platform-agnostic.
2. **Platform-specific adapters:** Each platform has an adapter that converts the definition to platform-specific artifacts.
3. **Extensible:** New platforms can be added without changing the core.
4. **Consistent:** Both platforms produce equivalent artifacts.
5. **Testable:** Each adapter can be tested independently.

## Alternatives Considered

### Option 1: Single adapter with conditional logic
- **Pros:** Simpler codebase.
- **Cons:** Hard to maintain, conditional logic everywhere.
- **Verdict:** Rejected — doesn't meet the "extensible" criterion.

### Option 2: Separate adapters per platform
- **Pros:** Clean separation, easy to extend.
- **Cons:** More code, potential duplication.
- **Verdict:** **Recommended** — best balance of simplicity and extensibility.

## Decision

**Use separate adapters per platform.** Each adapter converts the platform-agnostic pipeline definition to platform-specific artifacts.

## Adapter Pattern

### Core (Platform-Agnostic)

```python
class PipelineDefinition:
    """Platform-agnostic pipeline definition."""
    stages: List[Stage]
    outputs: List[Output]
    # ... other fields
```

### Fabric Adapter

```python
class FabricAdapter:
    """Converts PipelineDefinition to Fabric artifacts."""
    
    def to_fabric(self, definition: PipelineDefinition) -> FabricArtifacts:
        """Convert to Fabric notebooks, pipelines, semantic model, etc."""
        notebooks = self.generate_notebooks(definition.stages)
        pipeline = self.generate_pipeline(definition.stages)
        semantic_model = self.generate_semantic_model(definition.outputs)
        return FabricArtifacts(notebooks, pipeline, semantic_model)
```

### Trident Adapter

```python
class TridentAdapter:
    """Converts PipelineDefinition to Trident artifacts."""
    
    def to_trident(self, definition: PipelineDefinition) -> TridentArtifacts:
        """Convert to Trident Python scripts, Spark jobs, etc."""
        scripts = self.generate_scripts(definition.stages)
        jobs = self.generate_jobs(definition.stages)
        return TridentArtifacts(scripts, jobs)
```

### Adding a New Platform

To add a new platform (e.g., Databricks):

1. Create a new adapter class (e.g., `DatabricksAdapter`).
2. Implement the `to_databricks()` method.
3. Register the adapter in the generator.
4. Test the adapter.

## Next Steps

1. Build the core `PipelineDefinition` class.
2. Build the Fabric adapter.
3. Build the Trident adapter.
4. Test both adapters with a simple source (e.g., Linear).
5. Iterate and improve.

## References

- Connector manifest schema: `docs/playbooks/connector-manifest-schema.md`
- Generator architecture: `docs/playbooks/generator-architecture.md`
- Seven-stage methodology: Skill `spectra-pipeline-methodology`