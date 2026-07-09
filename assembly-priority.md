# Assembly Priority

This file ranks OneStream assemblies by how useful they are for answering coding and architecture questions.

## Tier 1 — Highest priority

These assemblies should be checked first for most OneStream development questions.

### Core engine and domain assemblies
- `OneStream.FinanceEngine`
- `OneStream.FinanceEngineMetadata`
- `OneStream.SharedEngine`
- `OneStream.SharedEngineBase`
- `OneStream.StageEngine`
- `OneStream.StageAbstractions`

### Shared contract and business model assemblies
- `OneStream.SharedWcfContract`
- `OneStream.SharedCommonBase`
- `OneStream.SharedCommonBusinessRules`

### Data and metadata persistence assemblies
- `OneStream.SharedDatabaseTables`
- `OneStream.FinanceDatabaseTables`
- `OneStream.StageDatabaseTables`

## Why Tier 1 matters

These assemblies appear to define the main OneStream object model and runtime behavior:

- finance calculation and consolidation
- metadata and cube structures
- stage processing
- workflow-related contracts
- shared engine behavior
- business-rule-relevant shared types

`OneStream.SharedWcfContract` is especially important because it contains many real business/domain objects such as cube, cube view, cube dimensions, access definitions, and related metadata models.

## Tier 1.5 — Curated concept files

When a curated concept file exists, prefer it over the raw class index for explanation and code-generation support.

Examples:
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

Use the raw class index primarily to confirm exact class/member names.

## Tier 2 — Important supporting assemblies

These assemblies are useful, but usually secondary to Tier 1.

- `OneStream.Data.DataFrame`
- `OneStream.Data.DataFrame.Abstractions`
- `OneStream.CodeServices`
- `OneStream.CodeServices.Abstractions`
- `OneStream.DependencyInjection`
- `OneStream.DependencyInjection.Abstractions`
- `OneStream.DependencyInjection.AspNetCore`
- `OneStream.SharedCoreWcf`
- `OneStream.SharedWeb`
- `OneStream.Instrumentation`
- `OneStream.Instrumentation.Abstractions`

## Why Tier 2 matters

These assemblies help explain:

- infrastructure and application wiring
- service registration and composition
- tabular/dataframe data handling
- service hosting and web transport
- logging and instrumentation

Use these when the question is about plumbing, hosting, integration, or data transport rather than business logic itself.

## Tier 3 — Specialized or situational assemblies

These should usually be checked only when the question is specifically about the relevant area.

### Authentication and IAM
- `OneStream.Authentication`
- `OneStream.Authentication.Abstractions`
- `OneStream.IAM.Authentication`
- `OneStream.IAM.Authentication.Abstractions`
- `OneStream.IAM.Authentication.Client.Abstractions`
- `OneStream.IAM.Authentication.KeyResolvers`

### Management and service hosts
- `OneStreamMgmtService`
- `OneStreamWcfService`

### UI and client assemblies
- `OneStreamWebUI.Client`
- `OneStream.ClientSharedUI`
- `OneStream.ClientStrings`
- `OneStream.ClientImages`
- `OneStream.SharedCommonWpf`
- `OneStream.SharedWpfServer`
- `OneStream.SharedCommonDevExpress`
- `DevExpress.Xpf.Themes.OneStreamBlue.v24.2`

## Why Tier 3 matters

These assemblies are still useful, but they are usually not the best starting point for general OneStream coding questions.

Examples:
- use authentication assemblies for SSO, token, provider, or login questions
- use UI assemblies for dashboards, web components, or client rendering questions
- use service hosts when the question is about controllers, endpoints, request DTOs, or transport flow

## Working rule

When answering a OneStream coding question:

1. Start with Tier 1.
2. Use Tier 2 only when the question needs infrastructure or integration detail.
3. Use Tier 3 only when the question is explicitly about authentication, hosting, UI, or web/service controllers.

## Special notes

### `OneStream.SharedWcfContract`
Treat this as a major domain model assembly, not just a transport contract library.

### `OneStreamWcfService`
Treat this as an application/service surface. It is useful for understanding exposed operations and controller/service organization, but it is not always the best first source for domain meaning.

### `OneStreamWebUI.Client`
Treat this as UI-specific. Do not use it as the default source for business-rule or engine questions.

### `OneStream.SharedCommonBusinessRules`
Treat this as highly relevant when the question is about business-rule helper patterns or shared BR concepts.