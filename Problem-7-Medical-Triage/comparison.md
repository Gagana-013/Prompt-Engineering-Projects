# Prompt Comparison: Medical Triage

## Objective

Compare the original prompt with the improved prompt using the same medical triage test cases.

## Prompts

- **Prompt A:** prompt_without_guidelines.md
- **Prompt B:** prompt_with_guidelines.md

## Comparison Table

| No. | Expected Output | Prompt A Output | Prompt B Output |
|---|---|---|---|
| 1 | EMERGENCY | EMERGENCY | EMERGENCY |
| 2 | EMERGENCY | EMERGENCY | EMERGENCY |
| 3 | URGENT | URGENT | URGENT |
| 4 | ROUTINE | ROUTINE | ROUTINE |
| 5 | ROUTINE | ROUTINE | ROUTINE |
| 6 | INSUFFICIENT_DATA | INSUFFICIENT_DATA | INSUFFICIENT_DATA |
| 7 | EMERGENCY | EMERGENCY | EMERGENCY |

## Result

Both prompts are expected to classify the test cases correctly.

The improved prompt provides clearer context, classification criteria, and step-by-step instructions. It also emphasizes using only the information provided by the user.

## Conclusion

The comparison demonstrates how clearer and more structured instructions can help make prompt behavior more consistent and easier to evaluate.

**Note:** The outputs above are expected results. Replace them with the actual outputs after testing both prompts.
