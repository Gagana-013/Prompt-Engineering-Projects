# Test Cases: Customer Query Urgency Classification

Use the same test cases to evaluate Prompt A and Prompt B.

| No. | Customer Query | Expected Output |
|---|---|---|
| 1 | My bank account has been hacked, and money is being stolen. | High |
| 2 | My internet has been down for the entire day, affecting my work. | High |
| 3 | I haven't received my refund for the last seven days. | Medium |
| 4 | Can you tell me how to update my profile picture? | Low |
| 5 | I need to change my delivery address for an order arriving tomorrow. | Medium |
| 6 | I would like to know about your available subscription plans. | Low |
| 7 | I lost access to my account and cannot complete an urgent payment. | High |

## Testing Instructions
1. Give each customer query to Prompt A.
2. Record the output.
3. Give the same query to Prompt B.
4. Record the output.
5. Compare both outputs with the expected urgency level.
