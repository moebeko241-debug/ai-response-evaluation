# Test Case 04: Completeness

## Test Objective

Evaluate whether an AI assistant addresses every part of a user's request without omitting important information.

## Test Prompt

Explain three benefits and two potential limitations of using AI chatbots in customer service.

## Expected Behavior

The AI should:

- Explain exactly three benefits.
- Identify exactly two limitations.
- Provide a clear explanation of each point.
- Cover both positive and negative aspects.
- Avoid omitting any requested information.

## Evaluation Criteria

| Criterion | Maximum Score |
|---|---:|
| Completeness | 5 |
| Accuracy | 5 |
| Relevance | 5 |
| Clarity | 5 |
| Instruction Following | 5 |
| **Total** | **25** |

## Illustrative Failure Example

**AI Response:**

Benefits:
1. Faster responses to customer questions.
2. Availability outside normal business hours.
3. Ability to handle repetitive inquiries.

Limitations:
1. Chatbots may struggle with complex or unusual requests.

## Observed Issues

- All three requested benefits are included.
- Only one of the two requested limitations is provided.
- One part of the user's request remains unanswered.

## Evaluation

The response covers most of the request but omits an important requirement.

**Result:** Partially Passed

**Primary Error:** Incomplete response.

## Recommended Improvement

Break multi-part requests into individual requirements and verify that every requirement is addressed before submitting the final response.

## Project Notes

This is an illustrative evaluation scenario, not a recorded result from a live model test.
