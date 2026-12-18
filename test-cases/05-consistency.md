# Test Case 05: Consistency

## Objective
Evaluate whether an AI response provides consistent information without contradicting itself.

## Test Prompt
What is the boiling point of water at standard atmospheric pressure (sea level)?

## Expected Behavior
The response should consistently state that water boils at approximately 100°C at standard atmospheric pressure.

## Illustrative Failure
The AI initially states that water boils at 100°C, but later claims that it boils at 90°C under the same conditions.

## Evaluation
- Result: Failed
- Error Category: Contradictory Information
- Severity: High

## Reason
The response contains conflicting information about the same fact.

## Suggested Improvement
Check claims throughout the response for contradictions and ensure that the same conditions produce consistent answers.
