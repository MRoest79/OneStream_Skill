# Stage Objects

This file summarizes the likely object families around the OneStream stage/import domain.

## Important note

This document combines extracted evidence with practical inference.

# 1. Main conclusion

Stage-related questions should usually start with:

- `OneStream.StageEngine`
- `OneStream.StageAbstractions`
- `OneStream.StageDatabaseTables`
- `OneStream.SharedEngine`

The most likely object families in this domain are:
- parse/transform objects
- stage result objects
- stage metadata/configuration objects
- direct-load and preservation-related helpers
- finance-stage bridge helpers

# 2. Strong evidence

Service-layer names such as:
- `XfasStageDataController`
- `XfasStageMetadataController`
- `StageAdminServiceController`
- `StageProcessingServiceController`

strongly support a dedicated stage domain with its own service surface.

Visible operations suggest:
- parse and transform
- direct load result reporting
- stage preservation
- transform rule changes

# 3. Likely object families

## A. Stage execution objects
Likely used to run parse/transform/load logic.

## B. Stage metadata objects
Likely used to store:
- transform rules
- stage field mappings
- process settings

## C. Stage result objects
Likely used to expose:
- latest direct-load result
- blend/load result info
- process summaries

## D. Stage-to-finance bridge objects
Likely used when staged data is passed into finance logic.

# 4. Practical answering rules

When the user asks about stage objects:
- prefer stage engine and abstraction assemblies first
- mention service-layer controllers as evidence of exposed capabilities
- involve finance engine only if the question explicitly crosses into finance load or downstream finance logic

# 5. Best concise summary

A good short explanation is:

OneStream’s stage object families likely center on parse/transform/load execution, transform rule metadata, stage result reporting, and stage-to-finance bridging. For coding questions, start with `StageEngine` and `StageAbstractions`, then use service-layer controller evidence to understand exposed operations.