# DataBuffer Patterns

This file captures practical usage patterns for `DataBuffer`-style logic in OneStream.

## Important note

These patterns are partly inferred from common OneStream development practice and the extracted object model. They are intended to guide explanations and code generation safely.

# 1. Core pattern: source buffer to result buffer

The most important pattern is:

1. read source data into a source buffer
2. create an empty result buffer
3. iterate source cells
4. decide what to do with each cell
5. add modified/new cells to the result buffer
6. write the result buffer back

This should be the default mental model for most `DataBuffer` questions.

# 2. Read pattern

Use a read pattern when the user wants to:
- inspect existing data
- calculate from existing cells
- compare actual vs forecast
- gather historical months

Typical structure:
- resolve POV/filter
- request buffer
- iterate cells
- inspect values and keys

# 3. Filter pattern

Use a filter pattern when the user wants to:
- include only certain accounts
- restrict to a flow or UD member
- skip zero cells
- ignore invalid or empty values

Typical logic:
- for each source cell
- inspect key/member identity
- continue only if matching conditions are true

# 4. Transform pattern

Use a transform pattern when the user wants to:
- multiply values
- flip signs
- map one member to another
- reclassify data
- move values from source to destination members

Typical logic:
- read source cell
- determine new target key/POV/member combination
- calculate new value
- add transformed cell to result buffer

# 5. Aggregate pattern

Use an aggregate pattern when the user wants to:
- sum historical periods
- accumulate multiple cells
- roll values into a summary target
- create totals by category

Typical logic:
- maintain a result structure keyed by target identity
- add source values into accumulator
- create final output cells in result buffer

# 6. Compare pattern

Use a compare pattern when the user wants to:
- compare two scenarios
- compare actual vs forecast
- compare source and destination data
- detect changes

Typical logic:
- retrieve two buffers
- align keys or comparable identities
- compare values
- create delta or variance results

# 7. Split pattern

Use a split pattern when the user wants to:
- split fixed vs variable
- allocate by percentages
- divide a base amount into components
- create multiple target records from one source record

Typical logic:
- read one source cell
- calculate multiple result values
- emit multiple target cells into result buffer

# 8. Merge pattern

Use a merge pattern when the user wants to:
- combine multiple source buffers
- layer manual + calculated results
- add results from multiple time windows
- union intermediate calculations

Typical logic:
- maintain one result buffer
- append/add cells from each source
- handle duplicate keys carefully
- define overwrite or additive behavior explicitly

# 9. Historical-window pattern

Use this pattern when the user wants to:
- sum prior 12/24 months
- use rolling averages
- inspect past behavior for forecasting
- build renewal or trend logic

Typical logic:
- iterate over time periods
- retrieve one or more buffers per period
- accumulate values into one result structure
- emit final output buffer

# 10. Write-back pattern

Use this pattern when the user wants to:
- save results
- push calculated data to destination
- update forecast values
- write rule output

Typical logic:
- finish constructing result buffer
- call the appropriate write/save API
- use destination info or expression context if required
- avoid writing empty/invalid results

# 11. Performance-aware pattern

When the logic may touch many cells:
- prefer buffer-level work over repeated single-cell retrieval
- filter early
- skip zeros/null-equivalent cells where appropriate
- minimize repeated metadata lookups inside loops
- build the result buffer once rather than writing cell-by-cell if possible

# 12. When to prefer `DataBuffer`

Prefer `DataBuffer` when:
- the task is set-based
- many cells are processed together
- transformations are repeated across many combinations
- performance matters
- source and result must be built in memory first

Do not force `DataBuffer` when:
- the question is purely about metadata
- only a single simple lookup is needed
- the real task is workflow or service/controller behavior

# 13. Best answer pattern for `DataBuffer` questions

When the user asks how to do something with `DataBuffer`:
1. identify which pattern best matches the task
2. explain the pattern in plain language
3. provide a safe example skeleton
4. say which parts are confirmed and which are inferred
5. mention alternatives if appropriate

# 14. Best concise summary

A good short explanation is:

Most practical `DataBuffer` logic in OneStream follows one of a few reusable patterns: read, filter, transform, aggregate, compare, split, merge, historical-window, and write-back. The most common overall shape is source buffer → iteration/transformation → result buffer → write-back.