# DataBuffer

This file explains the likely role of `DataBuffer` and related patterns in OneStream.

## Important note

This file contains:
- **confirmed structure** from DLL-derived naming, class families, and extracted references
- **inference** about typical usage patterns based on OneStream development behavior

Use confirmed type/member evidence first.

# 1. Main conclusion

`DataBuffer` appears to be one of the most important object families for finance-side data manipulation in OneStream.

For practical coding purposes, treat `DataBuffer` as a structure used to:
- hold multiple data cells in memory
- transform or calculate over groups of cells
- support read/modify/write patterns
- move data between source and destination contexts
- aggregate, filter, compare, and build result sets

# 2. Why `DataBuffer` matters

When a developer asks questions like:
- how do I copy data?
- how do I apply logic to many cells?
- how do I create a result buffer?
- how do I loop over finance data?
- how do I split or aggregate data?

`DataBuffer` is often the best conceptual starting point.

# 3. Likely role in OneStream

A practical interpretation is:

- a `DataBuffer` represents a collection of data cells
- each cell likely has:
  - dimensional identity
  - value/status
  - key/PK-like context
- logic can iterate, filter, transform, and rebuild buffers
- result buffers can then be written back or used for further processing

# 4. Typical neighboring object family

The `DataBuffer` family likely includes objects similar to:

- `DataBuffer`
- `DataBufferCell`
- `DataBufferCellPk`
- destination/write-back helper objects
- formula/expression helper objects
- context/session/POV helper objects

Not every one of these is guaranteed only from this file, but this is the practical object family the skill should reason with.

# 5. Typical tasks solved with `DataBuffer`

## A. Read many cells at once
Instead of working cell-by-cell from scratch, a rule may read a set of cells into a buffer.

## B. Transform values
Examples:
- apply a multiplier
- flip signs
- map source to destination
- split fixed vs variable
- reclassify members

## C. Aggregate or compare
Examples:
- sum prior months
- compare two buffers
- accumulate into a result buffer
- merge source buffers

## D. Write results
After building a result buffer, the rule likely writes the new data back using a destination-specific API or helper pattern.

# 6. Practical mental model

A useful conceptual model is:

1. get source data into a buffer
2. loop or query the cells
3. inspect each cell’s dimensional identity and value
4. decide whether to keep, change, or skip the cell
5. add changed/new cells to a result buffer
6. write the result buffer back

# 7. Why this improves the skill

Without a curated `DataBuffer` file, the model only knows:
- class names
- member names
- assembly relationships

With this file, the skill learns:
- what `DataBuffer` is conceptually for
- when to choose buffer-based logic
- how to structure explanations
- how to generate more realistic BR examples

# 8. Strong answering rules

When the user asks about `DataBuffer`:

- Treat it as a central finance data-manipulation structure.
- Prefer buffer-based explanations over cell-by-cell abstractions when the task is set-based.
- Explain the likely workflow:
  - source buffer
  - transform
  - result buffer
  - write-back
- Consult `databuffer-patterns.md` and `databuffer-examples.md` before generating code.
- Use `class-index.json` only to confirm names, not as the only source of intent.

# 9. Best concise summary

A good short explanation is:

`DataBuffer` is best treated as OneStream’s in-memory working structure for groups of finance data cells. It is especially useful for set-based rule logic such as copying, filtering, aggregating, splitting, transforming, and writing result data. In practice, it is one of the most important concepts for realistic OneStream BR coding.