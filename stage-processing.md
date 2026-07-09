# Stage Processing

This file explains the likely OneStream stage/import/transform/load architecture based on extracted assemblies, dependencies, class names, and service-layer evidence.

## Important note

This document includes:
- **confirmed evidence** from assembly names, public types, methods, and controller names
- **inference** about end-to-end stage processing flow

Use confirmed information first.

# 1. Main conclusion

Stage processing appears to be centered around:

- `OneStream.StageEngine`
- `OneStream.StageAbstractions`
- `OneStream.StageDatabaseTables`
- `OneStream.SharedEngine`

And exposed or coordinated through service-layer classes in:
- `OneStreamWcfService`
- `OneStream.Shared.Wcf.Controllers.XfasStageDataController`
- `OneStream.Shared.Wcf.Controllers.StageAdminServiceController`
- `OneStream.Shared.Wcf.Controllers.StageProcessingServiceController`
- `OneStream.Shared.Wcf.Controllers.XfasStageMetadataController`

This suggests a clear stage domain with:
- explicit stage execution logic
- separate stage abstractions
- stage persistence/storage structures
- service-side endpoints for stage operations

# 2. Primary assemblies to check

## `OneStream.StageEngine`
This is the most likely location for:
- stage execution logic
- parse/transform/load orchestration
- stage processing helpers
- stage result handling

It should be the first assembly checked for most stage-processing questions.

## `OneStream.StageAbstractions`
This likely defines:
- stage domain abstractions
- interfaces or shared contracts specific to stage logic
- cleaner separation between stage behavior and implementation

## `OneStream.StageDatabaseTables`
This likely represents:
- persisted stage structures
- stage-related table models
- stage metadata backing

## `OneStream.SharedEngine`
This appears to participate in stage processing where logic is shared across domains.

# 3. Strong service-layer evidence

## `XfasStageDataController`
This controller name strongly suggests stage-data-related operations are exposed through the web/service layer.

Visible closure method names include operations like:
- `StartParseAndTransform`
- `GetLastBiBlendResultInfoCompressed`
- `GetLastDirectLoadResultInfo`
- `GetLastDirectLoadResultInfoCompressed`
- `PreserveStageData`

### Interpretation
These names strongly support the existence of:
- parse and transform flows
- direct load flows
- result retrieval/reporting
- preservation/retention operations for staged data

## `XfasStageMetadataController`
This likely supports stage metadata operations.

Visible closure method names include:
- `SaveTransformRuleChanges`

### Interpretation
This suggests transform rules are configurable and stage metadata has its own service surface.

## Other stage-related service controllers
Names like:
- `StageAdminServiceController`
- `StageProcessingServiceController`

indicate that stage functionality is important enough to have dedicated service areas.

# 4. Shared engine and cross-domain linkage

Stage does not appear to be isolated.

Evidence suggests it interacts with:
- `SharedEngine`
- `FinanceEngine`
- service/shared contract layers

Examples include finance-side helpers with stage-related naming, which implies that stage processing can feed finance processing or share naming/lookup conventions.

This matches a likely real-world flow:
- parse source data
- transform into stage structures
- validate or preserve
- load/bridge into finance-oriented processes

# 5. Likely architectural flow

A practical model is:

1. stage metadata and rules define parse/transform behavior
2. stage engine performs parsing, transform, and load operations
3. shared engine provides reusable execution helpers
4. stage database structures persist data and results
5. service layer exposes actions and result retrieval
6. finance-side processes may consume or bridge from staged outputs

# 6. What the skill should do for stage questions

When the user asks about:
- imports
- stage processing
- parse/transform
- direct load
- stage data results
- transform rules

the skill should:

1. start with `OneStream.StageEngine`
2. check `OneStream.StageAbstractions`
3. consult `OneStream.StageDatabaseTables` for persistence-related understanding
4. check `OneStream.SharedEngine` for shared processing helpers
5. use `OneStreamWcfService` for controller/service exposure
6. only involve `FinanceEngine` when the question includes finance load or finance-stage linkage

# 7. Likely question patterns and routing

## “How does parse and transform work?”
Check:
- `StageEngine`
- `StageAbstractions`
- `XfasStageDataController`

## “How do I save transform rule changes?”
Check:
- `XfasStageMetadataController`
- `StageEngine`
- `StageDatabaseTables`

## “Where do direct load results appear?”
Check:
- `XfasStageDataController`
- `StageEngine`
- `StageDatabaseTables`

## “How does stage connect to finance?”
Check:
- `StageEngine`
- `SharedEngine`
- `FinanceEngine`
- service-layer controllers for stage and calculate/load behavior

# 8. Practical answering rules

When answering a stage-processing question:

- Treat `StageEngine` as the primary logic source.
- Treat `StageAbstractions` as the primary stage abstraction source.
- Use controller names as evidence of exposed capabilities, not as proof of exact internal implementation.
- Mention finance-stage linkage when supported by names or dependencies, but label deeper behavior as inferred.
- Avoid inventing exact processing pipelines beyond what controller names and known types support.

# 9. Best concise summary

A good short explanation is:

OneStream’s stage domain appears to be centered in `OneStream.StageEngine`, with supporting abstractions in `OneStream.StageAbstractions` and persistence structures in `OneStream.StageDatabaseTables`. The service layer clearly exposes stage functionality through controllers such as `XfasStageDataController` and `XfasStageMetadataController`, with strong evidence for parse/transform, direct load result handling, transform rule changes, and stage data preservation. This suggests a dedicated stage pipeline that can also connect into finance processing when needed.