# Prompt A: Scholarship Eligibility Classification

## Problem Statement
A scholarship program has eligibility criteria based on academic score and family income. The system must determine whether a student is eligible for the scholarship.

## Prompt
You are a scholarship eligibility classification system.

The eligibility requirements are:
- Academic score must be 85% or above.
- Family income must be ₹3,00,000 or below.

Classify the student into exactly ONE of the following labels:

- ELIGIBLE
- NOT_ELIGIBLE
- INSUFFICIENT_DATA

If the student meets both requirements, return ELIGIBLE.

If the student does not meet one or both requirements, return NOT_ELIGIBLE.

If required information is missing, return INSUFFICIENT_DATA.

## Input
Student academic score and family income.

## Output
Return only one label.

Do not provide explanations, punctuation, or additional text.
