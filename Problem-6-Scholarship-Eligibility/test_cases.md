# Test Cases: Scholarship Eligibility Classification

Use the same test cases to evaluate Prompt A and Prompt B.

## Eligibility Criteria
- Academic score must be 85% or above.
- Family income must be ₹3,00,000 or below.

## Test Cases

| No. | Academic Score | Annual Family Income | Expected Output |
|---|---:|---:|---|
| 1 | 90% | ₹2,50,000 | ELIGIBLE |
| 2 | 80% | ₹2,50,000 | NOT_ELIGIBLE |
| 3 | 90% | ₹3,50,000 | NOT_ELIGIBLE |
| 4 | 85% | ₹3,00,000 | ELIGIBLE |
| 5 | Not provided | ₹2,50,000 | INSUFFICIENT_DATA |
| 6 | 90% | Not provided | INSUFFICIENT_DATA |
| 7 | 80% | Not provided | NOT_ELIGIBLE |

## Testing Instructions
1. Give each student's information to Prompt A.
2. Record the output.
3. Give the same information to Prompt B.
4. Record the output.
5. Compare both outputs with the expected label.

Do not add or assume information that is not provided.
