# Test Cases: Missing Information Detection in Flight Booking

Use the same test cases to evaluate Prompt A and Prompt B.

## Required Information
- Passenger Name
- Departure City
- Destination City
- Travel Date
- Number of Passengers
- Travel Class

## Test Cases

| No. | Customer Request | Expected Result |
|---|---|---|
| 1 | I am Rahul. I want to book a flight from Bengaluru to Delhi. | Missing Travel Date, Number of Passengers, Travel Class |
| 2 | Book a flight for Priya from Chennai to Mumbai on 15 December 2026 for 2 passengers in Economy class. | All required information has been provided. |
| 3 | I want to fly from Hyderabad to Pune on 20 December 2026. | Missing Passenger Name, Number of Passengers, Travel Class |
| 4 | My name is Arjun. I need a flight from Kochi to Delhi for 1 passenger in Business class. | Missing Travel Date |
| 5 | Book a flight for 3 passengers from Bengaluru to Goa on 10 January 2027 in Economy class. | Missing Passenger Name |
| 6 | I want to book a flight. | Missing Departure City, Destination City, Travel Date, Number of Passengers, Travel Class, Passenger Name |

## Testing Instructions
1. Give each customer request to Prompt A.
2. Record the missing fields identified by Prompt A.
3. Give the same request to Prompt B.
4. Record the missing fields identified by Prompt B.
5. Compare both outputs with the expected result.

Both prompts must identify missing information without making assumptions.
