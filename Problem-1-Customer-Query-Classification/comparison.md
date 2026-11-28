# Comparison: Prompt A vs Prompt B

## Objective
To compare the performance of the original prompt and the improved prompt for Customer Query Classification.

## Prompts Used
- **Prompt A:** Original prompt without instructor guidelines.
- **Prompt B:** Improved prompt using instructor guidelines.

## Results

| No. | Expected Output | Prompt A Output | Prompt B Output |
|---|---|---|---|
| 1 | Delivery | Delivery | Delivery |
| 2 | Shipping | Shipping | Shipping |
| 3 | Refund | Refund | Refund |
| 4 | Payment | Payment | Payment |
| 5 | Cancellation | Cancellation | Cancellation |
| 6 | Defect | Defect | Defect |
| 7 | Return | Return | Return |
| 8 | Account | Account | Account |
| 9 | Unknown | Unknown | Unknown |

## Observations
Both prompts correctly classified all 9 test queries into their expected categories.

Prompt B provides clearer context, scope, and step-by-step instructions. However, both prompts produced the same outputs for these test cases.

## Conclusion
Both Prompt A and Prompt B correctly classified all 9 test cases.

Although both prompts produced the same outputs, Prompt B provides clearer context, scope, and step-by-step instructions by following the instructor's prompt engineering guidelines.

This shows that prompt improvement can make instructions more structured and precise without changing the correct results.
