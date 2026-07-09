# Finance Engine Objects

This file summarizes the likely object families around the OneStream finance engine.

## Important note

This document is partly inferred from assembly structure and service/controller evidence.

# 1. Main conclusion

Finance-side coding questions should primarily route to:

- `OneStream.FinanceEngine`
- `OneStream.SharedEngine`
- `OneStream.SharedEngineBase`
- `OneStream.FinanceEngineMetadata`

The most likely object families in this space are:
- buffer/data-cell families
- finance execution helpers
- calculation/consolidation/translation helpers
- metadata-driven finance objects
- context/session-driven runtime helpers

# 2. Key finance object families

## A. Buffer/data families
These are likely the most important for custom finance rule development.

Examples:
- `DataBuffer`
- cell and key families
- result/write-back patterns

## B. Calculation families
Likely responsible for:
- calculations
- aggregation
- rule-driven finance logic
- intermediate transformations

## C. Consolidation/translation families
Strongly suggested by service/controller evidence.

Likely responsible for:
- consolidation execution
- translation logic
- FX-related behavior
- no-data handling behavior

## D. Metadata-linked finance families
Likely combine:
- cube config
- scenario/time settings
- FX rule and rate structures
- dimension mapping behavior

# 3. Strong structural evidence

`XfasCalculateController` exposes service-side operations such as:
- calculate
- translate
- consolidate
- start consolidation

This strongly suggests that finance engine objects support those capabilities underneath.

# 4. Practical answering rules

When the user asks about finance engine objects:
- prefer `FinanceEngine` first
- use `SharedEngine` and `SharedEngineBase` for supporting structure
- use `FinanceEngineMetadata` when the object seems configuration-driven
- consult `databuffer` files when the question is really data transformation logic

# 5. Best concise summary

A good short explanation is:

The most important finance-engine object families appear to revolve around data buffers, calculation logic, consolidation/translation behavior, and metadata-driven finance context. For most practical coding questions, start with `OneStream.FinanceEngine` and then pull in `SharedEngine`, `SharedEngineBase`, and `FinanceEngineMetadata` as needed.