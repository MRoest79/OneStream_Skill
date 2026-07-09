# Metadata Objects

This file expands the metadata view beyond cubes and describes the broader OneStream metadata object family.

## Important note

This document combines:
- **confirmed metadata/domain evidence** from extracted shared contract classes
- **inference** about the wider metadata landscape

# 1. Main conclusion

The OneStream metadata model appears to be spread across:

- `OneStream.SharedWcfContract`
- `OneStream.FinanceEngineMetadata`
- `OneStream.SharedDatabaseTables`
- `OneStream.FinanceDatabaseTables`
- `OneStream.StageDatabaseTables`

For practical coding questions, the most useful metadata object families likely include:
- cubes
- dimensions
- members
- scenario/time configuration
- data binding definitions
- access and security-related metadata
- workflow-related metadata

# 2. Confirmed strong metadata family

The strongest confirmed metadata family from extracted evidence includes:
- `Cube`
- `CubeInfo`
- `CubeSummaryInfo`
- `CubeDim`
- `CubeDims`
- `CubeDimPk`
- `CubeReference`
- `CubeReferencePk`
- `CubeDefinition`
- `CubeDataBindingDefinition`
- `CubeView`

This shows that metadata is represented as rich reusable domain objects.

# 3. Likely broader metadata object groups

Even where every type is not yet curated, the skill should reason in these families:

## A. Cube metadata
- cube definitions
- cube references
- cube dimensions
- cube views
- cube bindings

## B. Dimension metadata
Likely includes:
- dimension definitions
- dimension type mappings
- entity/scenario/time dimension relationships

## C. Member metadata
Likely includes:
- member identity
- member scripts/filters
- hierarchy and relationship metadata
- default/POV-related member handling

## D. Scenario and time metadata
Likely includes:
- scenario types
- time dimension profile concepts
- workflow/top-level cube suffix logic

## E. Binding and source metadata
Likely includes:
- source-cube binding
- business-rule binding
- dynamic data binding types

# 4. How metadata likely participates in coding questions

Metadata objects are usually needed when the user asks:
- what object defines X
- how cubes/dimensions are configured
- how to resolve dimension or scenario behavior
- how to map or bind data
- how workflow naming or top-level cube suffixing works

# 5. Service and metadata linkage

Metadata objects appear to be used by service-layer classes such as:
- `CubeService`
- metadata controllers in `OneStreamWcfService`

This suggests the same shared metadata/domain objects are reused:
- in admin/service flows
- in engine/runtime logic
- in configuration behavior

# 6. Practical answering rules

When a metadata question comes in:

- start with shared contract/domain objects
- use `FinanceEngineMetadata` for finance metadata context
- mention database table assemblies when persistence is relevant
- do not jump to UI or controller explanations unless the question is about admin/service exposure

# 7. Best concise summary

A good short explanation is:

OneStream metadata appears to be modeled through reusable shared domain objects, especially in `OneStream.SharedWcfContract`, with deeper finance-specific metadata context in `OneStream.FinanceEngineMetadata` and persistence support in database-table assemblies. For coding purposes, metadata questions are usually best answered through cube/dimension/member/binding object families rather than through UI or service layers alone.