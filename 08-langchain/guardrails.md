## Guardrails

Guardrails help build safe, compliant AI applications by validating and filtering content at key points in your agent’s execution. 

They can detect sensitive information, enforce content policies, validate outputs, and prevent unsafe behaviors before they cause problems.

Common use cases include:
- Preventing PII leakage
- Detecting and blocking prompt injection attacks
- Blocking inappropriate or harmful content
- Enforcing business rules and compliance requirements
- Validating output quality and accuracy

You can implement guardrails using middleware to intercept execution at strategic points - before the agent starts, after it completes, or around model and tool calls

Guardrails can be implemented using 2 complementary approaches:

**Deterministic guardrails**
Use rule-based logic like regex patterns, keyword matching, or explicit checks. Fast, predictable, and cost-effective, but may miss nuanced violations.

**Model-based guardrails**
Use LLMs or classifiers to evaluate content with semantic understanding. Catch subtle issues that rules miss, but are slower and more expensive.

LangChain provides both **built-in guardrails (e.g., PII detection, human-in-the-loop**) and a flexible middleware system for building custom guardrails using either approach.
