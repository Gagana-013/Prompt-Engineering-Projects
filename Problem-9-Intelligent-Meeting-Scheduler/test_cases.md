# Test Cases: Intelligent Meeting Scheduler

## Test Case 1

**Input:**

All participants are available from 2:00 PM to 3:00 PM. The manager is available during this time.

**Expected Output:**

2:00 PM–3:00 PM

## Test Case 2

**Input:**

All participants are available from 10:00 AM to 11:00 AM, but the manager is unavailable.

**Expected Output:**

NO_AVAILABLE_SLOT

## Test Case 3

**Input:**

All participants are available from 11:00 AM to 12:00 PM, but the manager is unavailable.

**Expected Output:**

NO_AVAILABLE_SLOT

## Test Case 4

**Input:**

One participant is unavailable from 2:00 PM to 3:00 PM. No other available slot satisfies the manager's availability.

**Expected Output:**

NO_AVAILABLE_SLOT

## Test Case 5

**Input:**

All participants and the manager are available from 2:00 PM to 3:00 PM. No other valid slot is available.

**Expected Output:**

2:00 PM–3:00 PM
