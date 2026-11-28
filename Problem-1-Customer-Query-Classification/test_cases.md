# Test Cases – Customer Query Classification

## Objective
Test whether the prompt correctly classifies customer queries into the predefined categories.

## Test Cases

| No. | Customer Query | Expected Output |
|---|---|---|
| 1 | My order has not arrived yet. | Delivery |
| 2 | My package is stuck in transit. | Shipping |
| 3 | I haven't received my money back. | Refund |
| 4 | Money was deducted twice from my account. | Payment |
| 5 | I want to cancel my order. | Cancellation |
| 6 | The product I received is broken. | Defect |
| 7 | I want to send this product back. | Return |
| 8 | I cannot log in to my account. | Account |
| 9 | What is the capital of India? | Unknown |

## Evaluation
Compare the output of the original prompt and the improved prompt with the expected output.

A result is correct if it matches the expected category exactly.
