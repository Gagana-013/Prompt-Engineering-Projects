# Comparison: Prompt A vs Prompt B

## Objective
To compare the original prompt and the improved prompt for Scholarship Eligibility Classification.

## Prompts Used
- **Prompt A:** Original prompt.
- **Prompt B:** Improved prompt with clearer and more structured instructions.

## Results

| No. | Expected Output | Prompt A Output | Prompt B Output |
|---|---|---|---|
| 1 | ELIGIBLE | ELIGIBLE | ELIGIBLE |
| 2 | NOT_ELIGIBLE | NOT_ELIGIBLE | NOT_ELIGIBLE |
| 3 | NOT_ELIGIBLE | NOT_ELIGIBLE | NOT_ELIGIBLE |
| 4 | ELIGIBLE | ELIGIBLE | ELIGIBLE |
| 5 | INSUFFICIENT_DATA | INSUFFICIENT_DATA | INSUFFICIENT_DATA |
| 6 | INSUFFICIENT_DATA | INSUFFICIENT_DATA | INSUFFICIENT_DATA |
| 7 | NOT_ELIGIBLE | NOT_ELIGIBLE | NOT_ELIGIBLE |

## Observations
Both prompts classify the test cases according to the scholarship criteria.

Prompt B explains how to handle missing information and cases where a known value already proves that the student is not eligible.

## Conclusion
Both prompts produce the expected classifications for these test cases.

The improved prompt provides clearer decision rules and handles missing information more precisely.
