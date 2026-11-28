# Comparison: Prompt A vs Prompt B

## Objective
To compare the original prompt and the improved prompt for Missing Information Detection in Flight Booking.

## Prompts Used
- **Prompt A:** Original prompt.
- **Prompt B:** Improved prompt with clearer and more structured instructions.

## Results

| No. | Expected Result | Prompt A Output | Prompt B Output |
|---|---|---|---|
| 1 | Missing Travel Date, Number of Passengers, Travel Class | Correct | Correct |
| 2 | All required information has been provided. | Correct | Correct |
| 3 | Missing Passenger Name, Number of Passengers, Travel Class | Correct | Correct |
| 4 | Missing Travel Date | Correct | Correct |
| 5 | Missing Passenger Name | Correct | Correct |
| 6 | All six required fields are missing | Correct | Correct |

## Observations
Both prompts identify the missing information in the test cases.

Prompt B provides a clearer list of required fields, explains how to compare provided information with missing information, and instructs the system to ask only for missing details.

## Conclusion
Both prompts can identify missing flight booking information.

The improved prompt provides more structured instructions and helps avoid assumptions or repeated questions.
