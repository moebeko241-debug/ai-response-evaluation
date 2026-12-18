# Test Case 03: Relevance

## Test Objective

Evaluate whether an AI assistant provides information that directly addresses the user's question without introducing unrelated details.

## Test Prompt

What are three benefits of using automation in customer support?

Provide a concise answer focused only on customer support.

## Expected Behavior

The AI should:

- Identify three relevant benefits.
- Explain each benefit clearly.
- Focus specifically on customer support.
- Avoid unrelated information about other industries.
- Keep the response concise.

## Evaluation Criteria

| Criterion | Maximum Score |
|---|---:|
| Relevance | 5 |
| Accuracy | 5 |
| Clarity | 5 |
| Instruction Following | 5 |
| **Total** | **20** |

## Illustrative Failure Example

**AI Response:**

Automation can improve customer support by reducing response times, handling repetitive questions, and providing assistance outside normal business hours.

Automation is also useful in manufacturing because robots can assemble products faster.

## Observed Issues

- The first sentence addresses the question.
- The manufacturing example is unrelated to the requested topic.
- The response introduces unnecessary information.

## Evaluation

The response provides relevant benefits but includes unrelated content.

**Result:** Partially Passed

**Primary Error:** Relevance failure.

## Recommended Improvement

Keep the response focused on the user's requested subject and remove unrelated examples.

## Project Notes

This is an illustrative evaluation scenario, not a recorded result from a live model test.
