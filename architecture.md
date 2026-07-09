# OneStream Architecture Overview

This document summarizes the likely architecture of OneStream based on extracted DLL metadata, assembly dependencies, and public type information.

## Important note

This architecture is based on:
- assembly names
- dependency relationships
- namespaces
- public classes, enums, interfaces, properties, and methods

It is therefore a mix of:
- **confirmed evidence** from assembly/type metadata
- **inference** from structure and naming

Use confirmed type information first. Treat deeper behavioral conclusions as informed inference unless directly supported by known members.

# 1. High-level architecture

OneStream appears to be organized in layers.

## A. Shared base and common layer
This is the foundation layer.

Important assemblies:
- `OneStream.SharedCommonBase`
- `OneStream.SharedCommonBusinessRules`
- `OneStream.SharedCommonNetStd`

This layer likely contains:
- core shared enums and utility types
- shared framework abstractions
- common business-rule-related helpers
- foundational objects used across the platform

## B. Shared contract / domain model layer
This is one of the most important layers for understanding the OneStream object model.

Important assembly:
- `OneStream.SharedWcfContract`

This layer contains rich business/domain objects such as:
- cubes
- cube dimensions
- cube bindings
- cube views
- metadata-related structures
- access definitions
- workflow-related and other shared service objects

Even though the assembly name includes `WcfContract`, it should not be treated as transport-only. It appears to contain a major part of the platform's reusable domain model.

## C. Persistence and database layer
This layer appears to represent persisted structures and database-backed models.

Important assemblies:
- `OneStream.SharedDatabaseTables`
- `OneStream.FinanceDatabaseTables`
- `OneStream.StageDatabaseTables`

This layer is useful for understanding:
- what kinds of entities are stored
- how finance/stage/shared structures are separated
- how persistence likely supports engine and service behavior

## D. Engine and execution layer
This appears to be where major runtime logic lives.

Important assemblies:
- `OneStream.SharedEngineBase`
- `OneStream.SharedEngine`
- `OneStream.FinanceEngine`
- `OneStream.FinanceEngineMetadata`
- `OneStream.StageEngine`
- `OneStream.StageAbstractions`

This layer likely handles:
- finance logic
- consolidation and translation
- stage processing
- shared engine behavior
- metadata-driven execution

This is the main layer to consult for coding questions about how OneStream works operationally.

## E. Service and application layer
This layer exposes functionality through services and controllers.

Important assemblies:
- `OneStreamWcfService`
- `OneStream.SharedCoreWcf`
- `OneStream.SharedWeb`

The service layer includes controller areas such as:
- calculate
- workflow
- journals
- stage data
- forms
- data quality
- metadata
- attachments
- environment
- file system

This suggests that OneStream exposes much of its application behavior through organized service/controller endpoints.

## F. UI and client layer
This layer is specific to web and client-facing behavior.

Important assemblies:
- `OneStreamWebUI.Client`
- `OneStream.ClientSharedUI`
- `OneStream.ClientStrings`
- `OneStream.ClientImages`
- `OneStream.SharedCommonWpf`
- `OneStream.SharedWpfServer`

This layer is relevant when the question is specifically about:
- dashboards
- web components
- forms rendering
- client behavior
- WPF or web UI concerns

It is usually not the best starting point for general business-rule or engine questions.

# 2. Core domain areas

## Finance
Important assemblies:
- `OneStream.FinanceEngine`
- `OneStream.FinanceEngineMetadata`
- `OneStream.FinanceDatabaseTables`

This appears to be the main area for:
- calculations
- consolidation
- translation
- finance metadata and runtime behavior

Finance also seems to interact with shared engine and shared contracts rather than acting in isolation.

## Stage
Important assemblies:
- `OneStream.StageEngine`
- `OneStream.StageAbstractions`
- `OneStream.StageDatabaseTables`

This appears to handle:
- parse and transform flows
- stage data operations
- stage metadata
- stage-to-finance bridge behavior

The class evidence also suggests that finance and stage are connected rather than entirely separate.

## Cube and metadata model
Important assembly:
- `OneStream.SharedWcfContract`

Known public types such as:
- `Cube`
- `CubeInfo`
- `CubeDims`
- `CubeView`
- `CubeDataBindingDefinition`

show that cube and metadata concepts are strongly represented in the shared contract layer.

This is a key clue:
OneStream’s object model appears to be centralized in shared business/domain classes that are reused by engine and service layers.

## Workflow, journals, forms, and data quality
Strong evidence exists in the service layer through controller names such as:
- `XfasWorkflowController`
- `XfasJournalsController`
- `XfasFormsController`
- `XfasDataQualityController`

This suggests functional areas are clearly separated at the service layer, even if underlying logic is spread across engine and shared layers.

# 3. How the layers likely interact

A practical mental model is:

## Shared base/common
provides foundational types and helpers

↓

## Shared contract/domain model
defines reusable business objects

↓

## Database tables and metadata
represent persisted structures and metadata backing

↓

## Engine layer
executes business logic using shared domain objects and metadata

↓

## Service layer
exposes operations and use cases through controllers/services

↓

## UI/client layer
renders workflows, dashboards, forms, grids, and interaction surfaces

# 4. What to prioritize for coding help

For most OneStream development questions, the best starting point is:

1. `OneStream.SharedWcfContract`
2. `OneStream.FinanceEngine`
3. `OneStream.SharedEngine`
4. `OneStream.SharedEngineBase`
5. `OneStream.FinanceEngineMetadata`
6. `OneStream.StageEngine`
7. `OneStream.StageAbstractions`
8. `OneStream.SharedCommonBusinessRules`
9. `OneStream.SharedCommonBase`
10. relevant database table assemblies

Use `OneStreamWcfService` when the question is specifically about:
- exposed operations
- service/controller boundaries
- DTOs and API-level flow

Use UI assemblies only for UI questions.

# 5. Working interpretation rules

## Rule 1
Treat `SharedWcfContract` as business-domain-rich, not just transport-only.

## Rule 2
Treat `FinanceEngine` and `SharedEngine` as core runtime logic layers.

## Rule 3
Treat `StageEngine` and `StageAbstractions` as the primary stage/import domain.

## Rule 4
Treat `OneStreamWcfService` as the service/application surface across major product capabilities.

## Rule 5
Treat UI assemblies as specialized sources, not default sources.

# 6. Confirmed examples from class evidence

Examples of confirmed public domain objects include:
- `OneStream.Shared.Wcf.Cube`
- `OneStream.Shared.Wcf.CubeInfo`
- `OneStream.Shared.Wcf.CubeDims`
- `OneStream.Shared.Wcf.CubeView`
- `OneStream.Shared.Wcf.CubeDataBindingDefinition`

Examples of confirmed service/application objects include:
- `OneStream.Shared.Wcf.CubeService`
- service DTOs under `OneStream.Shared.Wcf.CubeServiceDto`

Examples of confirmed service/controller areas include:
- calculate
- workflow
- journals
- forms
- stage data
- metadata
- attachments

These provide strong evidence that the extracted model is already useful for a coding assistant, even before all class index parts are available.

# 7. Practical use for the skill

When answering a question, the assistant should:

1. classify the question into a domain
2. choose the most relevant layer
3. prefer confirmed classes and members from the references
4. explain architecture only after establishing the confirmed evidence
5. clearly label inference when exact runtime behavior is not directly confirmed

# 8. Curated knowledge layer

The raw DLL extraction provides structure, but high-quality coding assistance should also rely on curated concept files.

Important curated layers include:
- `business-rules.md`
- `databuffer.md`
- `databuffer-patterns.md`
- `databuffer-examples.md`
- `databuffer-relationships.md`
- `metadata-objects.md`
- `finance-engine-objects.md`
- `stage-objects.md`
- `workflow-objects.md`
- `service-and-dto-patterns.md`
- `known-object-families.md`
- `uncertainty-rules.md`

These files help explain:
- intent
- practical usage
- object relationships
- answer style
- uncertainty handling

They should be preferred over raw index-only reasoning when available.