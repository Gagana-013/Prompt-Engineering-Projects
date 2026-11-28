# Problem 5: Missing Information Detection in Flight Booking

## Problem Statement
A flight booking system requires specific passenger and travel details before a booking can proceed. The system must identify missing information from a customer's request.

## Objective
To develop and improve a prompt that detects missing flight booking information and asks the customer to provide it.

## Required Information
- Passenger Name
- Departure City
- Destination City
- Travel Date
- Number of Passengers
- Travel Class

## Prompt Engineering Method
This project uses two prompts:

- **Prompt A:** Original prompt.
- **Prompt B:** Improved prompt with clearer and more structured instructions.

## Files in This Folder
| File | Description |
|---|---|
| `prompt_without_guidelines.md` | Original prompt |
| `prompt_with_guidelines.md` | Improved prompt |
| `test_cases.md` | Customer requests and expected results |
| `comparison.md` | Results and comparison of both prompts |

## Testing
Both prompts are tested using the same 6 customer requests. Their outputs are compared with the expected results.

## Conclusion
The improved prompt provides clearer instructions for identifying missing information, avoiding assumptions, and asking only for the details required to complete a flight booking request.
