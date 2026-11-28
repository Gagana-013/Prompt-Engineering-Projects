# Problem 6: Scholarship Eligibility Classification

## Problem Statement
A scholarship program determines student eligibility based on academic score and family income.

## Objective
To develop and improve a prompt that classifies students according to the scholarship eligibility requirements.

## Eligibility Criteria
- Academic score must be 85% or above.
- Annual family income must be ₹3,00,000 or below.

## Classification Labels
- ELIGIBLE
- NOT_ELIGIBLE
- INSUFFICIENT_DATA

## Prompt Engineering Method
This project uses two prompts:

- **Prompt A:** Original prompt.
- **Prompt B:** Improved prompt with clearer and more structured instructions.

## Files in This Folder
| File | Description |
|---|---|
| `prompt_without_guidelines.md` | Original prompt |
| `prompt_with_guidelines.md` | Improved prompt |
| `test_cases.md` | Student information and expected outputs |
| `comparison.md` | Results and comparison of both prompts |

## Testing
Both prompts are evaluated using the same 7 test cases. Their outputs are compared with the expected eligibility labels.

## Conclusion
The improved prompt provides clear eligibility criteria and decision rules for handling missing information.
