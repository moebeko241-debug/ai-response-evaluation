# Test Case 01: Instruction Following

## Objective
Check whether an AI response follows all explicit user instructions.

## Test Prompt
Explain artificial intelligence in exactly 3 bullet points.
Use simple English and avoid technical jargon.

## Expected Behavior
- The response contains exactly 3 bullet points.
- The language is simple and easy to understand.
- No unnecessary paragraphs or extra sections are included.

## Illustrative Failure
The AI responds with 3 paragraphs instead of bullet points and adds an extra explanation.

## Evaluation
- Result: Failed
- Error Category: Instruction Following
- Severity: Medium

## Reason
The response does not follow the requested format.

## Suggested Improvement
Follow the requested structure and verify the number of bullet points before submitting.
