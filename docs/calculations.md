# Deterministic calculations

Voice is the input and output interface, not the arithmetic engine. Interpret the spoken operation and selected batch, then execute exact rational arithmetic in an available runtime (Python's standard-library Fraction or JavaScript BigInt numerator/denominator arithmetic). If execution is unavailable, or a dimension is ambiguous, say so rather than improvise. No separate calculator service is bundled.

## Commands

- “Add these measurements” — total the selected compatible values.
- “Subtract three-sixteenths of an inch from each” — derive a separate list; originals stay unchanged.
- “Divide measurement three in half” — select its original ID and divide exactly.
- “What is the difference between left and right?” — resolve the two labels first.
- “Convert that to feet and inches” — exact conversion using 12 inches per foot.
- “Save as cut list” / “Replay cut list” — retain or recall the separately identified derived set, only when explicitly requested.

Preserve source IDs, operation, operands, unit, exact result and requested display rounding. No guessed units, mixing incompatible dimensions, zero division, silent rounding or negative/impossible cut lengths. Clarify the allowance, kerf and clearance only when requested. Compare original inputs and computed output, then verify on site before fabrication or ordering.

## Tested fraction arithmetic

Synthetic examples from the working prototype: 27 1/2 − 3/16 = 27 5/16; 85 1/2 − 3/16 = 85 5/16; 45 5/8 − 3/16 = 45 7/16, with a common stated unit. Exact fraction operations, totals, differences and inch/foot conversion are the reference scope. Example using executable arithmetic:

```python
from fractions import Fraction as F
values = [F(55, 2), F(171, 2), F(365, 8)]
results = [v - F(3, 16) for v in values]
assert results == [F(437, 16), F(1365, 16), F(727, 16)]
```

More advanced construction calculations (pitch, rafter length, stair layout, diagonals/squareness, material quantities or spacing) are possible integration tracks, but each formula, assumptions, units, rounding, edge cases and acceptance tests must be validated independently before relying on results. No engineering or code-compliance approval is implied.
