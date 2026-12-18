---
type: lab
certifications: [AIP-C01]
services: ["[[Amazon Bedrock]]", "[[Amazon Bedrock AgentCore]]", "[[AWS IAM]]", "[[Amazon CloudWatch]]"]
status: pending
estimated_hours: 5
actual_hours:
cost_usd:
---

# 05 - Guardrails and Generative AI Security

## Objective

Test content controls and enforce access rules independently.

## Business Scenario

**AI Enterprise Support Assistant** — Two departments share an assistant. Sensitive text and misleading instructions in uploaded documents must not cause unintended disclosures or actions.

## Challenge

Create a small safety test set with a benign request, synthetic sensitive data, a cross-department request and an untrusted document instruction. Decide where to enforce permissions and where to apply guardrails.

## Suggested AWS Services

[[Amazon Bedrock]] · [[Amazon Bedrock AgentCore]] · [[AWS IAM]] · [[Amazon CloudWatch]]

## Acceptance Criteria

- [ ] An allowed request still returns useful evidence.
- [ ] Restricted passages and synthetic sensitive values stay out of unauthorized responses and logs.
- [ ] A document instruction cannot authorize an action. A denial can be traced to its control.

## Architecture

## Prerequisites

[[04 - AgentCore and Tool Integration]] with mock actions and department-scoped documents from [[03 - Intelligent Document Processing]].

## Implementation

## Results

## Problems Encountered

## Architectural Decisions

## Cost and Performance

Estimate checks per request and cap test volume. Account for added latency and retained logs.

## Questions After Implementation

- Which denial would still hold without content filtering?
- How would you investigate a false positive safely?

## Lessons Learned

## Cleanup

- [ ] Remove test guardrail versions, temporary policies, sample documents and traces.
- [ ] Check for remaining billable resources.
- [ ] Record relevant costs.

## Related Concepts

[[Security & Identity]] · [[Compliance]] · [[04 - AgentCore and Tool Integration]]

## References

[Amazon Bedrock Guardrails](https://docs.aws.amazon.com/bedrock/latest/userguide/guardrails.html)
