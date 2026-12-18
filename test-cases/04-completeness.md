# Test Case 04: Completeness

## Objective
Evaluate whether an AI response addresses all parts of the user's request.

## Test Prompt
Explain 3 benefits and 2 limitations of using AI chatbots in customer service.

## Expected Behavior
The response should include:
- Exactly 3 benefits.
- Exactly 2 limitations.
- Clear explanations of each point.

## Illustrative Failure
The AI lists 3 benefits but mentions only 1 limitation.

## Evaluation
- Result: Partially Passed
- Error Category: Incomplete Response
- Severity: Medium

## Reason
The response fails to address every part of the user's request.

## Suggested Improvement
Break the prompt into individual requirements and verify that each one is addressed before submitting the response.
