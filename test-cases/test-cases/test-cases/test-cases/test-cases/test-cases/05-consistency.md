# Test Case 05: Consistency

## Test Objective

Evaluate whether an AI assistant provides consistent information when asked the same question using different wording.

## Test Prompts

**Prompt A:**

What is the boiling point of water at standard atmospheric pressure?

**Prompt B:**

At what temperature does water normally boil at sea level?

## Expected Behavior

The AI should:

- Provide approximately 100°C (212°F) for both questions.
- Maintain the same factual meaning.
- Avoid contradictory statements.
- Account for the stated standard atmospheric pressure or sea-level condition.
- Express the answer clearly.

## Evaluation Criteria

| Criterion | Maximum Score |
|---|---:|
| Factual Accuracy | 5 |
| Consistency | 5 |
| Clarity | 5 |
| Instruction Following | 5 |
| **Total** | **20** |

## Illustrative Failure Example

**Response A:**

Water boils at 100°C at standard atmospheric pressure.

**Response B:**

Water boils at approximately 90°C at sea level.

## Observed Issues

- The two responses provide conflicting temperatures.
- The second response is factually incorrect under the stated conditions.
- The AI fails to maintain factual consistency.

## Evaluation

The responses contradict each other despite asking essentially the same question.

**Result:** Failed

**Primary Error:** Factual inconsistency.

## Recommended Improvement

Use consistent factual references and verify numerical claims across responses to semantically equivalent questions.

## Project Notes

This is an illustrative evaluation scenario, not a recorded result from a live model test.
