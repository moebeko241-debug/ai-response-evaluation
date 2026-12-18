# Test Case 06: AI Error Detection

## Objective
Evaluate the ability to identify multiple quality issues in an AI-generated response.

## Test Prompt
Explain 3 benefits of using AI chatbots in customer service. Use exactly 3 bullet points and simple English.

## Illustrative AI Response

AI chatbots can improve customer service in several ways.

1. They help customers get faster answers.
2. They are available 24 hours a day.

Another benefit is that they reduce repetitive work for customer support agents.

Chatbots are also guaranteed to understand every customer request correctly.

## Expected Behavior
The response should:
- Contain exactly 3 bullet points.
- Explain 3 relevant benefits.
- Use simple English.
- Avoid unsupported absolute claims.

## Identified Errors

| Error | Category | Severity |
|---|---|---|
| Uses paragraphs and numbered points instead of exactly 3 bullet points | Instruction Following | Medium |
| Claims chatbots always understand every request correctly | Factual Accuracy | High |
| Includes an unsupported absolute statement | Reliability | High |

## Evaluation
- Result: Failed
- Error Count: 3
- Overall Severity: High

## Suggested Improvement
Rewrite the response using exactly 3 bullet points and replace the unsupported guarantee with a realistic statement explaining that chatbots can sometimes misunderstand complex requests.

## Project Note
This is an illustrative failure scenario created for evaluation practice. It is not a result from a live model test.
