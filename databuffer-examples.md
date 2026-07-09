# DataBuffer Examples

This file contains practical example patterns for `DataBuffer`-style OneStream logic.

## Important note

These examples are intentionally conservative.

They are meant to:
- improve answer quality
- teach repeatable buffer patterns
- reduce hallucination
- provide realistic BR-style example structures

They are **not guaranteed to compile exactly as-is** without the exact surrounding OneStream runtime context, helper methods, and object names in your environment.

Use them as:
- pattern templates
- answer scaffolding
- coding guidance examples

---

# 1. Core mental model

Most practical `DataBuffer` logic follows this shape:

1. get a source buffer
2. create a result buffer
3. iterate source cells
4. inspect dimensional identity and value
5. transform, filter, aggregate, or split
6. add result cells to the result buffer
7. write the result buffer back

When possible, prefer **set-based buffer logic** over repeated single-cell operations.

---

# 2. Example: copy source data to a result buffer

## Use case
Copy data from one source intersection to a target intersection.

## Pattern
- read source buffer
- create result buffer
- clone or reconstruct target cells
- write result buffer

## Example

```csharp
// Illustrative pattern only.
// Replace placeholder API calls with the correct OneStream calls in your environment.

var sourceBuffer = /* get source DataBuffer */;
var resultBuffer = /* create empty DataBuffer */;

foreach (var sourceCell in /* sourceBuffer cells */)
{
    decimal value = /* read sourceCell amount */;
    if (value == 0m)
        continue;

    var resultCell = /* copy or create a new destination cell based on sourceCell */;

    // Example: redirect to another account / flow / UD member
    // resultCell.DataBufferCellPk.AccountId = targetAccountId;
    // resultCell.DataBufferCellPk.FlowId = targetFlowId;

    /* assign value to resultCell */
    /* add resultCell to resultBuffer */
}

// write resultBuffer back
Typical use cases
reclassifications
copy forecast seed values
push values from one flow/account to another
3. Example: multiply source values by a factor
Use case

Apply a percentage increase/decrease to a source dataset.

Pattern
read source buffer
multiply each value
write result buffer
Example
var sourceBuffer = /* get source DataBuffer */;
var resultBuffer = /* create empty DataBuffer */;

decimal multiplier = 1.05m;

foreach (var sourceCell in /* sourceBuffer cells */)
{
    decimal sourceValue = /* read value */;
    if (sourceValue == 0m)
        continue;

    var resultCell = /* copy or construct target cell */;
    decimal resultValue = sourceValue * multiplier;

    /* assign resultValue to resultCell */
    /* add resultCell to resultBuffer */
}
Typical use cases
inflation uplift
forecast growth
discount or surcharge adjustments
4. Example: flip sign
Use case

Reverse signs for a target data set.

Pattern
read source value
multiply by -1
write result
Example
var sourceBuffer = /* get source DataBuffer */;
var resultBuffer = /* create empty DataBuffer */;

foreach (var sourceCell in /* sourceBuffer cells */)
{
    decimal sourceValue = /* read value */;
    if (sourceValue == 0m)
        continue;

    var resultCell = /* copy or construct target cell */;
    decimal resultValue = sourceValue * -1m;

    /* assign resultValue */
    /* add to resultBuffer */
}
Typical use cases
reversal postings
sign normalization
source-system sign correction
5. Example: filter by account
Use case

Only process cells for certain accounts.

Pattern
inspect account identity
continue only if matching
emit result cell
Example
var sourceBuffer = /* get source DataBuffer */;
var resultBuffer = /* create empty DataBuffer */;

foreach (var sourceCell in /* sourceBuffer cells */)
{
    int accountId = /* read account id from sourceCell key */;
    bool include = /* check accountId against desired list */;

    if (!include)
        continue;

    decimal value = /* read value */;
    if (value == 0m)
        continue;

    var resultCell = /* copy or construct target cell */;
    /* assign value */
    /* add to resultBuffer */
}
Typical use cases
only revenue accounts
only P&L accounts
only driver-source accounts
6. Example: filter by UD member
Use case

Only process cells for a specific UD combination.

Pattern
inspect UD ids
keep matching cells
skip everything else
Example
var sourceBuffer = /* get source DataBuffer */;
var resultBuffer = /* create empty DataBuffer */;

int targetUd5Id = /* desired UD5 id */;

foreach (var sourceCell in /* sourceBuffer cells */)
{
    int ud5Id = /* read UD5 id from cell key */;

    if (ud5Id != targetUd5Id)
        continue;

    decimal value = /* read value */;
    if (value == 0m)
        continue;

    var resultCell = /* copy or construct target cell */;
    /* assign value */
    /* add to resultBuffer */
}
Typical use cases
renewal-only data
product-line filtering
channel-specific logic
7. Example: skip zero and null-equivalent cells
Use case

Improve performance and avoid writing unnecessary results.

Pattern
skip zero values early
skip invalid targets
skip empty cells
Example
foreach (var sourceCell in /* sourceBuffer cells */)
{
    decimal value = /* read value */;

    if (value == 0m)
        continue;

    bool validTarget = /* check target validity */;
    if (!validTarget)
        continue;

    // continue processing
}
Why this matters

This is one of the easiest performance improvements in buffer-based rules.

8. Example: split fixed vs variable
Use case

Split a source value into fixed and variable portions.

Pattern
one source cell
two result cells
two percentages
Example
var sourceBuffer = /* get source DataBuffer */;
var resultBuffer = /* create empty DataBuffer */;

decimal fixedPct = 0.40m;
decimal variablePct = 0.60m;

foreach (var sourceCell in /* sourceBuffer cells */)
{
    decimal value = /* read value */;
    if (value == 0m)
        continue;

    var fixedCell = /* clone/create target cell for fixed portion */;
    var variableCell = /* clone/create target cell for variable portion */;

    decimal fixedValue = value * fixedPct;
    decimal variableValue = value * variablePct;

    /* assign fixedValue to fixedCell */
    /* assign variableValue to variableCell */

    /* add both cells to resultBuffer */
}
Typical use cases
cost behavior splits
margin decomposition
allocation pre-processing
9. Example: renewal vs new-business split
Use case

Split a source amount between renewal and new business based on percentages or flags.

Pattern
read source
determine renewal component
determine new-business component
emit two targets
Example
var sourceBuffer = /* get source DataBuffer */;
var resultBuffer = /* create empty DataBuffer */;

decimal renewalPct = 0.75m;
decimal newBusinessPct = 0.25m;

foreach (var sourceCell in /* sourceBuffer cells */)
{
    decimal value = /* read value */;
    if (value == 0m)
        continue;

    var renewalCell = /* create destination cell for renewal */;
    var newBusinessCell = /* create destination cell for new business */;

    decimal renewalValue = value * renewalPct;
    decimal newBusinessValue = value * newBusinessPct;

    /* assign values */
    /* add both cells */
}
Typical use cases
sales planning
subscription forecast logic
contract-based scenario modeling
10. Example: historical 12-month accumulation
Use case

Aggregate data from the last 12 periods.

Pattern
loop periods
retrieve one buffer per period
accumulate by logical key
emit final result buffer
Example
var accumulator = /* keyed dictionary-like structure */;
var resultBuffer = /* create empty DataBuffer */;

foreach (var period in /* last 12 periods */)
{
    var monthlyBuffer = /* get DataBuffer for period */;

    foreach (var sourceCell in /* monthlyBuffer cells */)
    {
        decimal value = /* read value */;
        if (value == 0m)
            continue;

        var logicalKey = /* build business key from sourceCell */;
        // accumulator[logicalKey] += value;
    }
}

// convert accumulator entries into result cells
// add to resultBuffer
Typical use cases
rolling averages
trailing revenue
baseline calculations
11. Example: historical 24-month accumulation
Use case

Aggregate data from the last 24 periods.

Pattern

Same as 12-month accumulation, but over a wider horizon.

Example
var accumulator = /* keyed dictionary-like structure */;
var resultBuffer = /* create empty DataBuffer */;

foreach (var period in /* last 24 periods */)
{
    var historyBuffer = /* get DataBuffer for period */;

    foreach (var sourceCell in /* historyBuffer cells */)
    {
        decimal value = /* read value */;
        if (value == 0m)
            continue;

        var logicalKey = /* build business key */;
        // accumulator[logicalKey] += value;
    }
}

// build result buffer from accumulator
Typical use cases
renewal forecast logic
long-horizon trend baselines
historical averaging
12. Example: rolling average
Use case

Calculate a rolling average across a historical window.

Pattern
accumulate total
count valid periods/cells
divide at the end
Example
var totals = /* keyed accumulator */;
var counts = /* keyed count structure */;
var resultBuffer = /* create empty DataBuffer */;

foreach (var period in /* rolling window periods */)
{
    var historyBuffer = /* get DataBuffer */;

    foreach (var sourceCell in /* historyBuffer cells */)
    {
        decimal value = /* read value */;
        if (value == 0m)
            continue;

        var logicalKey = /* build key */;
        // totals[logicalKey] += value;
        // counts[logicalKey] += 1;
    }
}

// average = totals[key] / counts[key]
// emit result cells
Typical use cases
average spend
average volume
average churn/renewal base
13. Example: compare two buffers and calculate variance
Use case

Compare Actual vs Forecast, Forecast vs Budget, or Source vs Destination.

Pattern
retrieve buffer A
retrieve buffer B
align by comparable key
calculate variance
emit result
Example
var bufferA = /* get first DataBuffer */;
var bufferB = /* get second DataBuffer */;
var resultBuffer = /* create empty DataBuffer */;

// pseudo-build a lookup for bufferB by logical key

foreach (var cellA in /* bufferA cells */)
{
    var key = /* build comparable key */;
    decimal valueA = /* read valueA */;
    decimal valueB = /* lookup matching value from bufferB */;

    decimal variance = valueA - valueB;

    var resultCell = /* create result cell */;
    /* assign variance */
    /* add to resultBuffer */
}
Typical use cases
variance analysis
delta checks
reconciliation
14. Example: compare and write only differences
Use case

Write results only where source and target differ.

Pattern
compare source and target
skip if equal
emit only changed cells
Example
var sourceBuffer = /* get source */;
var targetBuffer = /* get target */;
var resultBuffer = /* create empty DataBuffer */;

foreach (var sourceCell in /* sourceBuffer cells */)
{
    var key = /* build key */;
    decimal sourceValue = /* read source */;
    decimal targetValue = /* lookup target */;

    if (sourceValue == targetValue)
        continue;

    var resultCell = /* create result cell */;
    /* assign sourceValue or delta */
    /* add to resultBuffer */
}
Typical use cases
minimize write volume
detect changed planning values
selective updates
15. Example: merge two source buffers
Use case

Combine values from two sources into one result.

Pattern
read buffer A
read buffer B
append or add values by key
emit result
Example
var resultAccumulator = /* keyed structure */;

var bufferA = /* get first source buffer */;
var bufferB = /* get second source buffer */;

// load A
foreach (var cell in /* bufferA cells */)
{
    var key = /* build key */;
    decimal value = /* read value */;
    // resultAccumulator[key] += value;
}

// load B
foreach (var cell in /* bufferB cells */)
{
    var key = /* build key */;
    decimal value = /* read value */;
    // resultAccumulator[key] += value;
}

// emit final resultBuffer
Typical use cases
combine manual + system-driven results
combine multiple sources
add historical + current baseline
16. Example: overwrite target with source
Use case

Use source values as the new official values for the target.

Pattern
read source
reconstruct target cells
do not add old target values
write result
Example
var sourceBuffer = /* get source buffer */;
var resultBuffer = /* create empty DataBuffer */;

foreach (var sourceCell in /* sourceBuffer cells */)
{
    decimal value = /* read value */;
    var resultCell = /* construct target cell */;
    /* assign value */
    /* add resultCell */
}
Typical use cases
reseeding forecast
replacing temporary working values
reset-to-source operations
17. Example: additive merge into target
Use case

Add source values onto an existing target amount.

Pattern
read source
read target
add values
emit merged result
Example
var sourceBuffer = /* get source */;
var targetBuffer = /* get target */;
var resultBuffer = /* create empty DataBuffer */;

foreach (var sourceCell in /* sourceBuffer cells */)
{
    var key = /* build key */;
    decimal sourceValue = /* read source */;
    decimal targetValue = /* lookup target */;

    decimal mergedValue = sourceValue + targetValue;

    var resultCell = /* create result cell */;
    /* assign mergedValue */
    /* add to resultBuffer */
}
Typical use cases
adjustments layered on baseline
allocations added to existing values
incremental planning logic
18. Example: map one account to another
Use case

Reclassify values from one account family to another.

Pattern
inspect source account
decide target account
create target cell
Example
var sourceBuffer = /* get source */;
var resultBuffer = /* create empty DataBuffer */;

foreach (var sourceCell in /* sourceBuffer cells */)
{
    int sourceAccountId = /* read account id */;

    int targetAccountId = /* determine mapped account id */;
    if (targetAccountId == 0)
        continue;

    decimal value = /* read value */;
    if (value == 0m)
        continue;

    var resultCell = /* copy/construct target cell */;
    // resultCell.DataBufferCellPk.AccountId = targetAccountId;

    /* assign value */
    /* add to resultBuffer */
}
Typical use cases
account remapping
reporting reclass
normalization of source data
19. Example: allocate one source cell to multiple targets
Use case

Allocate one amount across several targets by driver percentages.

Pattern
one source cell
multiple target definitions
one result cell per target
Example
var sourceBuffer = /* get source */;
var resultBuffer = /* create empty DataBuffer */;

foreach (var sourceCell in /* sourceBuffer cells */)
{
    decimal sourceValue = /* read value */;
    if (sourceValue == 0m)
        continue;

    foreach (var target in /* target allocation definitions */)
    {
        decimal pct = /* target percentage */;
        decimal allocatedValue = sourceValue * pct;

        var resultCell = /* construct target cell for allocation target */;
        /* assign allocatedValue */
        /* add to resultBuffer */
    }
}
Typical use cases
allocations
spreading logic
driver-based planning
20. Example: remove cells below a threshold
Use case

Ignore very small values.

Pattern
test absolute value
skip if under threshold
Example
decimal threshold = 0.01m;

foreach (var sourceCell in /* sourceBuffer cells */)
{
    decimal value = /* read value */;
    if (System.Math.Abs(value) < threshold)
        continue;

    // process cell
}
Typical use cases
noise reduction
cleanup of minor residuals
performance/clarity improvement
21. Example: write only positive values
Use case

Build a result set containing only positive amounts.

Pattern
inspect value
keep only positives
Example
foreach (var sourceCell in /* sourceBuffer cells */)
{
    decimal value = /* read value */;
    if (value <= 0m)
        continue;

    var resultCell = /* copy/create result cell */;
    /* assign value */
    /* add to resultBuffer */
}
Typical use cases
growth-only logic
positive-variance outputs
selective planning rules
22. Example: write only negative values
Use case

Build a result set containing only negative amounts.

Example
foreach (var sourceCell in /* sourceBuffer cells */)
{
    decimal value = /* read value */;
    if (value >= 0m)
        continue;

    var resultCell = /* copy/create result cell */;
    /* assign value */
    /* add to resultBuffer */
}
Typical use cases
expense-only or reversal-only logic
exception analysis
23. Example: convert accumulated dictionary into result buffer
Use case

After aggregation, convert keyed totals to final cells.

Pattern
iterate accumulator
create result cell from key
assign accumulated value
add to result buffer
Example
var resultBuffer = /* create empty DataBuffer */;

// foreach (var kvp in accumulator)
// {
//     var key = kvp.Key;
//     var value = kvp.Value;
//
//     var resultCell = /* build cell from logical key */;
//     /* assign value */
//     /* add to resultBuffer */
// }
Why this matters

Many real DataBuffer rules use an intermediate keyed structure before emitting the final buffer.

24. Example: baseline + adjustment pattern
Use case

Start with baseline values and add a separate adjustment.

Pattern
retrieve baseline buffer
retrieve adjustment factor or adjustment buffer
build result = baseline + adjustment
Example
var baselineBuffer = /* get baseline buffer */;
var adjustmentBuffer = /* get adjustment buffer */;
var resultBuffer = /* create empty DataBuffer */;

foreach (var baseCell in /* baselineBuffer cells */)
{
    var key = /* build key */;
    decimal baseline = /* read baseline */;
    decimal adjustment = /* lookup adjustment */;

    decimal finalValue = baseline + adjustment;

    var resultCell = /* create result cell */;
    /* assign finalValue */
    /* add to resultBuffer */
}
Typical use cases
forecast baseline plus management overlay
price/volume decomposition
scenario tuning
25. Example: conditional transformation by member
Use case

Apply different logic depending on account, flow, or UD.

Pattern
inspect member identity
branch logic
emit result accordingly
Example
foreach (var sourceCell in /* sourceBuffer cells */)
{
    decimal sourceValue = /* read value */;
    if (sourceValue == 0m)
        continue;

    int accountId = /* read account id */;

    decimal resultValue;
    if (/* account is revenue */)
    {
        resultValue = sourceValue * 1.03m;
    }
    else if (/* account is opex */)
    {
        resultValue = sourceValue * 1.01m;
    }
    else
    {
        resultValue = sourceValue;
    }

    var resultCell = /* create result cell */;
    /* assign resultValue */
    /* add to resultBuffer */
}
Typical use cases
account-family specific growth logic
differentiated treatment by product/channel/type
26. Example: buffer-based result with destination remap
Use case

Source and destination differ in several dimensions.

Pattern
copy source cell
override multiple members
keep remaining members unchanged
Example
foreach (var sourceCell in /* sourceBuffer cells */)
{
    decimal value = /* read value */;
    if (value == 0m)
        continue;

    var resultCell = /* clone source cell */;

    // Override multiple target members
    // resultCell.DataBufferCellPk.AccountId = targetAccountId;
    // resultCell.DataBufferCellPk.FlowId = targetFlowId;
    // resultCell.DataBufferCellPk.UD5Id = targetUd5Id;

    /* assign value */
    /* add to resultBuffer */
}
Typical use cases
map to driver accounts
move source values to planning destinations
create output by alternate classification
27. Example: ratio-based output
Use case

Calculate a ratio from two buffers and write result.

Pattern
numerator buffer
denominator buffer
align keys
divide carefully
Example
var numeratorBuffer = /* get numerator buffer */;
var denominatorBuffer = /* get denominator buffer */;
var resultBuffer = /* create empty DataBuffer */;

foreach (var numeratorCell in /* numeratorBuffer cells */)
{
    var key = /* build key */;
    decimal numerator = /* read numerator */;
    decimal denominator = /* lookup denominator */;

    if (denominator == 0m)
        continue;

    decimal ratio = numerator / denominator;

    var resultCell = /* create result cell */;
    /* assign ratio */
    /* add to resultBuffer */
}
Typical use cases
price per unit
margin ratio
rate calculations
28. Example: one-buffer inspection only
Use case

Inspect data for diagnostics without writing anything.

Pattern
read buffer
iterate cells
log or count conditions
Example
var sourceBuffer = /* get source buffer */;
int nonZeroCount = 0;

foreach (var sourceCell in /* sourceBuffer cells */)
{
    decimal value = /* read value */;
    if (value == 0m)
        continue;

    nonZeroCount += 1;

    // optional: log account/entity/time/UD details
}
Typical use cases
troubleshooting
rule diagnostics
validating filter scope
29. Example: build exception buffer
Use case

Write only cells that fail a rule into an exception result.

Pattern
inspect each source cell
detect exception
emit only exception cells
Example
var sourceBuffer = /* get source */;
var exceptionBuffer = /* create empty DataBuffer */;

foreach (var sourceCell in /* sourceBuffer cells */)
{
    decimal value = /* read value */;

    bool isException = /* evaluate rule */;
    if (!isException)
        continue;

    var exceptionCell = /* create/copy cell */;
    /* assign value or marker */
    /* add to exceptionBuffer */
}
Typical use cases
validation output
audit-style checks
exception reporting
30. How the skill should use these examples

When generating a DataBuffer answer:

identify the closest example category
explain the pattern first
provide a short skeleton second
clearly label placeholders
avoid pretending exact runtime calls are confirmed when they are not
Preferred wording
“A typical pattern is…”
“Illustrative skeleton…”
“Replace the placeholder buffer retrieval/write-back with the exact OneStream API used in your environment.”
“The object family and transformation shape are the important part here.”
31. Best concise summary

A good short explanation is:

Full DataBuffer usage in OneStream is best understood through reusable patterns: copy, multiply, flip sign, filter, split, aggregate, compare, merge, remap, allocate, and write back. Most real solutions are variations of the same overall shape: source buffer → inspect/transform → result buffer → write-back.