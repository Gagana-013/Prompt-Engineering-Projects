# Problem 7: Medical Triage

## Problem Statement

A healthcare support system receives messages from people describing their symptoms. The AI system must classify each message into a predefined medical triage category based on the severity of the symptoms.

## Objective

Design a prompt that identifies the appropriate triage category from a user's message.

## Input

A user describes their symptoms or health concern in natural language.

## Output

The system must return exactly one category.

## Allowed Categories

- `EMERGENCY`
- `URGENT`
- `ROUTINE`
- `INSUFFICIENT_DATA`

## Classification Rules

- **EMERGENCY:** Symptoms that may indicate a life-threatening condition, such as severe chest pain, difficulty breathing, or a sudden severe headache.
- **URGENT:** Serious symptoms requiring prompt medical attention, such as high fever with persistent vomiting.
- **ROUTINE:** Mild symptoms or general health questions, such as mild congestion or asking about vitamins.
- **INSUFFICIENT_DATA:** The message does not provide enough information to determine the appropriate category.

## Project Files

- `prompt_without_guidelines.md` – Original prompt.
- `prompt_with_guidelines.md` – Improved prompt with clearer and more structured instructions.
- `test_cases.md` – Test inputs and expected outputs.
- `comparison.md` – Comparison of the results from both prompts.

## Note

This project is an educational prompt-engineering exercise. It does not replace professional medical advice or diagnosis.
