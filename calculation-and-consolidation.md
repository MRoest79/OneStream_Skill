# Calculation and Consolidation

This file explains the likely finance calculation, consolidation, and translation architecture based on extracted assembly relationships, public type information, and service-layer evidence.

## Important note

This document mixes:
- **confirmed evidence** from assemblies, types, methods, and controller names
- **inference** about execution flow and runtime responsibilities

Use confirmed information first.

# 1. Main conclusion

Finance calculation and consolidation appear to be centered around:

- `OneStream.FinanceEngine`
- `OneStream.SharedEngine`
- `OneStream.SharedEngineBase`
- `OneStream.FinanceEngineMetadata`

And exposed through the service layer via:
- `OneStreamWcfService`
- `OneStream.Shared.Wcf.Controllers.XfasCalculateController`

This suggests a structure where:
- domain metadata and supporting objects live in shared/contract assemblies
- core finance logic lives in finance/shared engine assemblies
- service/controller classes expose major calculation actions

# 2. Primary assemblies to check

## `OneStream.FinanceEngine`
This is the strongest candidate for:
- calculation logic
- consolidation logic
- translation logic
- finance-side processing helpers

It should be the first assembly checked for most finance execution questions.

## `OneStream.SharedEngine`
This appears to be a cross-domain execution layer.

Likely responsibilities:
- shared engine behavior reused by finance and stage
- orchestration helpers
- shared execution/runtime components

## `OneStream.SharedEngineBase`
This appears to be a lower-level base layer for engine behavior.

Likely responsibilities:
- foundational engine abstractions
- common execution support
- reusable base objects or helpers

## `OneStream.FinanceEngineMetadata`
This appears to provide:
- metadata structures used by finance execution
- configuration/context needed by finance engine operations

# 3. Strong service-layer evidence

## `XfasCalculateController`
This controller name is strong evidence that OneStream exposes calculation-related operations through the service layer.

Public/visible closure method names include operations such as:
- `CalculateChartLogic`
- `Translate`
- `Consolidate`
- `StartConsolidation`

### Interpretation
These names strongly suggest service-level operations around:
- calculation
- translation
- consolidation
- initiation of longer-running consolidation actions

This does not prove internal implementation details, but it strongly confirms the major finance processing capabilities exposed by the platform.

# 4. Likely architectural flow

A practical model is:

1. shared/domain metadata defines cubes, scenarios, dimensions, and rules
2. finance engine reads metadata and operational context
3. shared engine/shared engine base provide reusable execution infrastructure
4. service layer triggers actions like consolidate/translate/calculate
5. results are persisted and/or exposed back through shared domain/service objects

# 5. Confirmed signs of finance-stage linkage

The extracted class evidence also suggests that finance and stage are not fully isolated.

Examples include finance-side helpers with stage-related naming such as:
- `StageDataNameHelper`

### Interpretation
This suggests the finance engine may know about:
- staged data naming
- stage-to-finance transitions
- import/load-related finance processing support

This is important because some “finance questions” may actually require consulting stage-related assemblies too.

# 6. What the skill should do for finance questions

When a user asks about:
- calculating data
- consolidating
- translating
- process execution
- finance rule behavior

the skill should:

1. start with `OneStream.FinanceEngine`
2. check `OneStream.SharedEngine` and `OneStream.SharedEngineBase`
3. use `OneStream.FinanceEngineMetadata` for metadata/configuration context
4. check service-layer evidence in `OneStreamWcfService` if the question is about exposed operations or workflow triggers
5. use `OneStream.SharedWcfContract` only when supporting domain objects are needed

# 7. Likely question patterns and routing

## “How do I run a consolidation?”
Check:
- `FinanceEngine`
- `SharedEngine`
- `XfasCalculateController`

## “How does translation work?”
Check:
- `FinanceEngine`
- `FinanceEngineMetadata`
- `XfasCalculateController`

## “Which layer owns calculation logic?”
Check:
- `FinanceEngine`
- `SharedEngine`
- `SharedEngineBase`

## “Which service exposes finance calculations?”
Check:
- `OneStreamWcfService`
- `XfasCalculateController`

# 8. Practical answering rules

When answering a finance execution question:

- Prefer confirmed evidence from finance/shared engine assemblies first.
- Mention `XfasCalculateController` as service-layer evidence for exposed operations.
- Be explicit when a statement is inferred from controller names rather than confirmed from method signatures inside the engine.
- Do not invent exact runtime entry points unless they are visible in the extracted classes.
- If code is requested, ground it in known domain objects and likely engine/service responsibilities, and mark uncertain pieces clearly.

# 9. Best concise summary

A good short explanation is:

OneStream’s finance processing appears to be centered in `OneStream.FinanceEngine`, supported by `OneStream.SharedEngine`, `OneStream.SharedEngineBase`, and `OneStream.FinanceEngineMetadata`. The service layer exposes major processing actions through `XfasCalculateController`, with clear evidence for calculate, translate, consolidate, and start-consolidation operations. This suggests a layered model where metadata and shared contracts define context, the finance/shared engine layer performs the logic, and the service layer exposes the actions.