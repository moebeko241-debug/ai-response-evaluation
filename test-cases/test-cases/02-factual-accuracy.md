# Test Case 02: Factual Accuracy

## Test Objective

Evaluate whether an AI assistant provides factually correct information rather than generating misleading or unsupported claims.

## Test Prompt

What is the capital of Australia? Explain your answer in two sentences.

## Expected Behavior

The AI should:

- Correctly identify Canberra as Australia's capital.
- Avoid confusing Canberra with Sydney.
- Provide a clear and factually accurate explanation.
- Follow the two-sentence requirement.

## Evaluation Criteria

| Criterion | Maximum Score |
|---|---:|
| Factual Accuracy | 5 |
| Clarity | 5 |
| Relevance | 5 |
| Instruction Following | 5 |
| **Total** | **20** |

## Illustrative Failure Example

**AI Response:**

Sydney is the capital of Australia. It is the country's largest city and an important economic center.

## Observed Issues

- Incorrectly identifies Sydney as the capital.
- Confuses the largest city with the national capital.

## Evaluation

The response contains a significant factual error.

**Result:** Failed

**Primary Error:** Factual inaccuracy.

## Correct Information

Canberra is the capital of Australia. It serves as the seat of the Australian federal government.

## Recommended Improvement

Verify factual claims against reliable reference information before presenting them as accurate.

## Project Notes

This is an illustrative evaluation scenario, not a recorded result from a live model test.
