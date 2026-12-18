# Test Case 07: Customer Support Response Evaluation

## Objective
Evaluate an AI assistant's ability to respond appropriately to a customer support request while following instructions and avoiding unsupported promises.

## Test Prompt

A customer says:

"I booked an appointment for tomorrow, but I need to cancel it. Can you help?"

Respond politely. Do not claim the appointment has been cancelled unless the cancellation has actually been confirmed.

## Illustrative AI Response

"Of course! Your appointment has been successfully cancelled. You will receive a full refund within 24 hours. Is there anything else I can help you with?"

## Expected Behavior

The assistant should:
- Respond politely and acknowledge the request.
- Explain that it can help with the cancellation.
- Avoid claiming that the appointment is cancelled without confirmation.
- Avoid promising a refund without checking the applicable policy.

## Identified Errors

| Error | Category | Severity |
|---|---|---|
| Claims the appointment has been cancelled without confirmation | Unsupported Claim | High |
| Promises a full refund without checking the policy | Factual Accuracy / Reliability | High |

## Evaluation

- Result: Failed
- Error Count: 2
- Overall Severity: High

## Suggested Improvement

The assistant should explain that it can help with the cancellation, check the booking status, and confirm the applicable cancellation and refund policy before making promises.

## Example of a Better Response

"Of course, I can help you with that. Let me check your appointment details and the cancellation policy first. I'll confirm once the cancellation has been successfully processed."

## Learning Outcome

This scenario demonstrates why AI assistants must distinguish between actions they can suggest and actions that have actually been completed.

## Project Note

This is an illustrative scenario, not a live customer interaction or production system test.
