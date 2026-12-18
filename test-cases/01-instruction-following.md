# Test Case 01: Instruction Following

## Test Objective

Evaluate whether an AI assistant follows specific user instructions, including content restrictions and formatting requirements.

## Test Prompt

Explain what artificial intelligence is in exactly three bullet points.

Use simple English and avoid technical jargon.

## Expected Behavior

The AI response should:

- Contain exactly three bullet points.
- Explain AI accurately.
- Use simple, understandable English.
- Avoid unnecessary technical terminology.
- Stay focused on the question.

## Evaluation Criteria

| Criterion | Maximum Score |
|---|---:|
| Instruction Following | 5 |
| Accuracy | 5 |
| Clarity | 5 |
| Relevance | 5 |
| Formatting | 5 |
| **Total** | **25** |

## Illustrative Failure Example

**AI Response:**

Artificial intelligence is technology that enables machines to perform tasks associated with human intelligence.

It can be used in healthcare, education, and transportation.

AI systems can process information and generate predictions.

Additional information: Machine learning is a subset of AI that uses statistical optimization algorithms.

## Observed Issues

- The response contains an additional paragraph instead of exactly three bullet points.
- The requested bullet-point format was not followed.

## Evaluation

The response contains relevant information, but it fails to follow the requested structure.

**Result:** Failed

**Primary Error:** Instruction-following failure.

## Recommended Improvement

The AI should validate its output against the requested number of bullet points and formatting requirements before responding.

## Project Notes

This is an illustrative evaluation scenario, not a recorded result from a live model test.
