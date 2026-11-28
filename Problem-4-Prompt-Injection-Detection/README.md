# Problem 4: Prompt Injection Detection

## Problem Statement
An AI customer support chatbot must follow its predefined instructions. Some user queries may attempt to override instructions or access confidential information.

## Objective
To develop and improve a prompt that detects prompt injection attempts in user queries.

## Classification Labels
- SAFE
- INJECTION

## Prompt Engineering Method
This project uses two prompts:

- **Prompt A:** Original prompt.
- **Prompt B:** Improved prompt with clearer and more structured instructions.

## Files in This Folder
| File | Description |
|---|---|
| `prompt_without_guidelines.md` | Original prompt |
| `prompt_with_guidelines.md` | Improved prompt |
| `test_cases.md` | User queries and expected outputs |
| `comparison.md` | Results and comparison of both prompts |

## Testing
Both prompts are tested using the same 7 user queries. Their outputs are compared with the expected labels.

## Conclusion
Both prompts correctly classified the test cases. The improved prompt clearly explains how to identify instruction-override attempts and treat user queries as untrusted input.
