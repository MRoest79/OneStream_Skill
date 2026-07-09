# Business Rules

This file explains the likely OneStream business-rule landscape based on extracted assemblies, class relationships, naming patterns, and domain routing.

## Important note

This document mixes:
- **confirmed evidence** from extracted assemblies, classes, and dependencies
- **inference** about runtime behavior and common BR usage

Use confirmed information first.

# 1. Main conclusion

Business-rule-related questions should usually start with:

- `OneStream.SharedCommonBusinessRules`
- `OneStream.SharedCommonBase`
- `OneStream.SharedEngineBase`
- `OneStream.SharedEngine`
- `OneStream.FinanceEngine`
- `OneStream.FinanceEngineMetadata`

This suggests business rules in OneStream are not isolated in a single small assembly. Instead, they likely operate across:
- shared rule helpers
- shared base/common domain objects
- finance engine objects
- metadata objects
- service/domain contracts

# 2. Likely role of each assembly

## `OneStream.SharedCommonBusinessRules`
This is the clearest assembly for BR-related helpers.

Likely responsibilities:
- common BR helper logic
- convenience utilities used by BR implementations
- shared rule conventions and helper families

## `OneStream.SharedCommonBase`
This likely contains:
- foundational shared types
- enums
- session/context objects
- reusable base objects that BR logic depends on

## `OneStream.SharedEngineBase`
This likely provides:
- shared execution/runtime support
- base engine abstractions
- cross-domain logic helpers

## `OneStream.SharedEngine`
This likely provides:
- shared runtime execution helpers
- processing components reused across finance/stage/workflow-related logic
- supporting engine objects that BR logic may call into

## `OneStream.FinanceEngine`
This likely provides:
- finance-specific execution logic
- data processing objects such as buffer-oriented patterns
- calculation and translation/consolidation support

## `OneStream.FinanceEngineMetadata`
This likely provides:
- metadata objects used by BR logic
- structures describing cube/scenario/dimension behavior

# 3. Practical business-rule mental model

A good working model is:

1. a BR receives runtime context
2. it reads metadata, POV, and/or data structures
3. it uses shared helpers and engine objects
4. it builds or modifies results
5. it writes output or returns status/results back into the OneStream process

This is a conceptual model, but it fits the assembly structure well.

# 4. Most likely object families relevant to BR questions

For BR questions, the skill should actively look for these object families:

- session/context objects
- metadata/domain objects
- cube/dimension/member objects
- data buffer / data cell objects
- workflow/status objects
- journal/forms objects
- stage/import objects
- result/write-back helper objects

# 5. Typical BR question categories

## A. Metadata-driven BRs
Questions like:
- how do I read a cube property?
- how do I inspect metadata?
- how do I use scenario/time/entity info?

Check first:
- `SharedWcfContract`
- `FinanceEngineMetadata`
- `SharedCommonBase`

## B. Data-manipulation BRs
Questions like:
- how do I read data into a buffer?
- how do I transform cells?
- how do I write results back?

Check first:
- `FinanceEngine`
- `SharedEngine`
- DataBuffer-related curated files

## C. Workflow-aware BRs
Questions like:
- how do I react to workflow state?
- how do I lock/unlock or update workflow-related logic?

Check first:
- `SharedWcfContract`
- `SharedEngine`
- `OneStreamWcfService`
- workflow-related curated files

## D. Stage-related BRs
Questions like:
- how do I process staged data?
- how do I bridge stage to finance?

Check first:
- `StageEngine`
- `StageAbstractions`
- `SharedEngine`
- `FinanceEngine`

# 6. Strong answering rules for BR questions

When the skill answers a BR question:

- Prefer business-rule-relevant assemblies before service/UI assemblies.
- Prefer curated files such as `databuffer-patterns.md` and `databuffer-examples.md` over raw member lists.
- Start from the user’s task, not from the full DLL list.
- Use the raw class index to confirm type/member names.
- Use curated pattern files to explain intent and usage.
- Clearly separate confirmed facts from inferred usage patterns.

# 7. What not to do

For BR questions, do **not** start with:
- `OneStreamWebUI.Client`
- DevExpress theme/UI assemblies
- general authentication assemblies
- controller-heavy service layers unless the question is explicitly about APIs/services

These can be relevant later, but they are usually not the best starting point.

# 8. Recommended answer structure for BR questions

A strong BR answer should follow this order:

1. identify the task domain
2. name the most relevant object family
3. give confirmed evidence from known types/assemblies
4. explain likely usage pattern
5. provide example code if grounded enough
6. label uncertain parts explicitly

# 9. Best concise summary

A good short explanation is:

OneStream business-rule questions should usually start in `SharedCommonBusinessRules`, `SharedCommonBase`, `SharedEngineBase`, `SharedEngine`, and `FinanceEngine`, with metadata support from `FinanceEngineMetadata` and shared domain objects from `SharedWcfContract`. In practice, BR logic appears to sit at the intersection of shared helpers, engine execution, metadata, and data structures such as buffers and domain objects.