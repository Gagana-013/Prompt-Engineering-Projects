# Problem 9: Intelligent Meeting Scheduler

## Problem Statement

A company needs to schedule meetings based on available time slots, participant availability, and scheduling constraints.

## Objective

Design a prompt that selects a suitable meeting time from the given available slots.

## Input

The system receives:
- Available meeting slots
- Participant availability
- Manager's availability
- Meeting duration
- Scheduling constraints

## Output

Return only the selected meeting time or `NO_AVAILABLE_SLOT`.

## Scheduling Constraints

- Meeting duration: 1 hour
- Available slots: 10:00 AM–11:00 AM, 11:00 AM–12:00 PM, and 2:00 PM–3:00 PM
- The manager is unavailable from 10:00 AM to 12:00 PM.
- All participants must be available.
- The meeting must be scheduled before 4:00 PM.
- Use only the provided available slots.

## Project Files

- `prompt_without_guidelines.md` – Original prompt.
- `prompt_with_guidelines.md` – Improved prompt with clearer and more structured instructions.
- `test_cases.md` – Test inputs and expected outputs.
- `comparison.md` – Comparison of both prompts.
