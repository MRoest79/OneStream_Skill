# Domain Routing

Use this file to decide which OneStream assemblies and references to consult first based on the user's question.

## 1. Cube and metadata questions

### Typical questions
- How do cubes work in OneStream?
- Which objects define a cube?
- How are cube dimensions represented?
- How are cube views stored or modeled?
- How do bindings, access rules, or dimension assignments work?

### Check first
- `OneStream.SharedWcfContract`
- `OneStream.FinanceEngineMetadata`
- `OneStream.SharedDatabaseTables`
- `OneStream.FinanceDatabaseTables`

### Why
The class index shows rich domain types in `OneStream.SharedWcfContract`, including:
- `Cube`
- `CubeInfo`
- `CubeDims`
- `CubeDim`
- `CubeView`
- `CubeDataBindingDefinition`
- related access and reference types

### Secondary sources
- `OneStreamWcfService` for service-layer operations such as saving or retrieving cube information
- `OneStream.SharedEngine` if logic behavior is involved

## 2. Finance calculation, consolidation, and translation

### Typical questions
- How do I calculate or consolidate?
- Which APIs are involved in finance processing?
- How does translation work?
- Which layer likely owns finance logic?

### Check first
- `OneStream.FinanceEngine`
- `OneStream.SharedEngine`
- `OneStream.SharedEngineBase`
- `OneStream.FinanceEngineMetadata`

### Why
These assemblies appear to hold the operational finance logic and shared engine logic.

### Secondary sources
- `OneStreamWcfService` for service/controller exposure such as `XfasCalculateController`
- `OneStream.SharedWcfContract` for supporting domain objects passed into or returned from services

## 3. Stage, import, parse, transform, and load

### Typical questions
- How does stage processing work?
- Which assemblies handle parse and transform?
- How do stage and finance connect?
- Where should I look for direct load or stage data operations?

### Check first
- `OneStream.StageEngine`
- `OneStream.StageAbstractions`
- `OneStream.StageDatabaseTables`
- `OneStream.SharedEngine`

### Why
These assemblies appear to represent the stage model, stage execution logic, and shared processing helpers.

### Secondary sources
- `OneStream.FinanceEngine` for stage-to-finance bridge helpers
- `OneStreamWcfService` for controller-level operations such as stage data actions
- `OneStream.SharedWcfContract` for shared domain objects

## 4. Workflow, journals, forms, and data quality

### Typical questions
- How does workflow status or locking work?
- How are journals handled?
- How are forms processed?
- What service surface supports data quality actions?

### Check first
- `OneStream.SharedWcfContract`
- `OneStream.SharedEngine`
- `OneStream.SharedCommonBase`

### Also check
- `OneStreamWcfService`

### Why
The service layer exposes clear functional controller groups such as:
- `XfasWorkflowController`
- `XfasJournalsController`
- `XfasFormsController`
- `XfasDataQualityController`

The shared contract layer likely contains the main domain objects these operations use.

## 5. Business rules

### Typical questions
- Which helper classes are likely relevant in BR logic?
- How does OneStream expose shared BR helpers?
- Where do common rule-related types live?

### Check first
- `OneStream.SharedCommonBusinessRules`
- `OneStream.SharedCommonBase`
- `OneStream.SharedEngineBase`
- `OneStream.FinanceEngine`

### Why
Business-rule-related helper logic is most likely to live in shared common and engine-adjacent assemblies.

### Secondary sources
- `OneStream.SharedWcfContract` for domain objects
- `OneStream.FinanceEngineMetadata` for metadata structures
- `OneStream.StageEngine` if the BR question is stage-related

## 6. Service layer, APIs, and controllers

### Typical questions
- Which controller handles journals?
- What service endpoint area owns workflow or stage?
- Which DTOs are used by a service?
- How do service operations map to OneStream domains?

### Check first
- `OneStreamWcfService`
- `OneStream.SharedCoreWcf`
- `OneStream.SharedWeb`

### Why
These assemblies expose controller/service structures, DTOs, and web/WCF hosting concerns.

### Secondary sources
- `OneStream.SharedWcfContract` for domain and request/response object definitions

## 7. Authentication and SSO

### Typical questions
- How does authentication work?
- Which provider abstractions are present?
- How are SSO settings represented?

### Check first
- `OneStream.Authentication.Abstractions`
- `OneStream.Authentication`
- `OneStream.IAM.Authentication`
- `OneStream.IAM.Authentication.Abstractions`

### Why
These assemblies contain provider and configuration types such as:
- SSO settings interfaces
- provider types
- client authentication request types
- certificate mapping helpers

## 8. UI, dashboards, web components, and client behavior

### Typical questions
- How does the web UI render components?
- Which assembly likely contains dashboard UI code?
- What handles client-side grid/chart/web behavior?

### Check first
- `OneStreamWebUI.Client`
- `OneStream.ClientSharedUI`
- `OneStream.SharedWeb`

### Why
These assemblies contain web/client component and shared web DTO logic.

### Warning
Do not start here for general finance, workflow, metadata, or business-rule questions unless the question is specifically about UI or web behavior.

## 9. DataFrames and tabular data

### Typical questions
- How does OneStream represent in-memory tabular data?
- Is there a dataframe abstraction?
- How does tabular transport or parquet-like handling appear?

### Check first
- `OneStream.Data.DataFrame`
- `OneStream.Data.DataFrame.Abstractions`

### Why
These assemblies appear to represent a dedicated dataframe-style abstraction and related helpers.

## 10. DataBuffer and finance data-manipulation questions

### Typical questions
- How do I use DataBuffer?
- How do I loop through cells?
- How do I create a result buffer?
- How do I copy or transform data in OneStream?
- How do I aggregate historical values?

### Check first
- `references/databuffer.md`
- `references/databuffer-patterns.md`
- `references/databuffer-examples.md`
- `references/databuffer-relationships.md`

### Then check
- `OneStream.FinanceEngine`
- `OneStream.SharedEngine`
- `class-index.json`

## 11. Object-family classification questions

### Typical questions
- Which class family should I look at?
- What object likely handles this concept?
- Is this a metadata, workflow, stage, or finance object?

### Check first
- `references/known-object-families.md`
- `references/business-rules.md`
- `references/uncertainty-rules.md`

## Routing rule summary

### Start here by question type

- cube / dimension / cube view / metadata  
  → `SharedWcfContract`, `FinanceEngineMetadata`

- calculate / consolidate / translate  
  → `FinanceEngine`, `SharedEngine`, `SharedEngineBase`

- stage / parse / transform / load  
  → `StageEngine`, `StageAbstractions`, `SharedEngine`

- workflow / journals / forms / data quality  
  → `SharedWcfContract`, `OneStreamWcfService`, `SharedEngine`

- BR helper / runtime rule patterns  
  → `SharedCommonBusinessRules`, `SharedCommonBase`, `FinanceEngine`

- service/controller/API question  
  → `OneStreamWcfService`, `SharedCoreWcf`, `SharedWeb`

- SSO / auth  
  → `Authentication.*`, `IAM.Authentication.*`

- web / dashboards / client  
  → `OneStreamWebUI.Client`, `ClientSharedUI`, `SharedWeb`