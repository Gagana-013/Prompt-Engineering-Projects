# Prompt Comparison: Intelligent Meeting Scheduler

## Objective

Compare the original prompt with the improved prompt using the same meeting scheduling test cases.

## Prompts

- **Prompt A:** prompt_without_guidelines.md
- **Prompt B:** prompt_with_guidelines.md

## Comparison Table

| No. | Expected Output | Prompt A Output | Prompt B Output |
|---|---|---|---|
| 1 | 2:00 PM–3:00 PM | To be recorded | To be recorded |
| 2 | NO_AVAILABLE_SLOT | To be recorded | To be recorded |
| 3 | NO_AVAILABLE_SLOT | To be recorded | To be recorded |
| 4 | NO_AVAILABLE_SLOT | To be recorded | To be recorded |
| 5 | 2:00 PM–3:00 PM | To be recorded | To be recorded |

## Evaluation Criteria

- Selects only from the available slots.
- Checks the manager's availability.
- Checks the availability of all participants.
- Follows the meeting duration and time constraints.
- Returns the required output format.

## Conclusion

The improved prompt provides clearer context, scope, and step-by-step scheduling instructions. The actual outputs from both prompts should be recorded and compared to evaluate their performance.

**Note:** Record the actual results after testing both prompts.
