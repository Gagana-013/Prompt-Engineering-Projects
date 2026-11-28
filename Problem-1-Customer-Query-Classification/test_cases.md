# Test Cases: Customer Query Classification

Use the same test cases to evaluate both Prompt A and Prompt B.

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

## Testing Instructions
1. Give each customer query to Prompt A.
2. Record the output.
3. Give the same query to Prompt B.
4. Record the output.
5. Compare both outputs with the expected output.

Both prompts should be tested using the same queries for a fair comparison.
