---
type: lab
certifications: [AIP-C01]
services: ["[[Amazon Bedrock]]", "[[Amazon S3]]", "[[Amazon CloudWatch]]"]
status: pending
estimated_hours: 5
actual_hours:
cost_usd:
---

# 07 - Generative AI Evaluation and Testing

## Objective

Build a regression check for answer quality, safety and tool behavior.

## Business Scenario

**AI Enterprise Support Assistant** — A change can improve wording while breaking citations or causing a ticket to change unexpectedly.

## Challenge

Create a versioned evaluation set from earlier labs. Separate retrieval relevance, groundedness, refusal quality and action correctness. Define release criteria before comparing two configurations.

## Suggested AWS Services

[[Amazon Bedrock]] · [[Amazon S3]] · [[Amazon CloudWatch]]

## Acceptance Criteria

- [ ] Each test records expected evidence or allowed action and a scoring rule.
- [ ] A deliberately mismatched citation or simulated unauthorized change fails a check.
- [ ] The comparison isolates at least one failure by stage and identifies cases for human review.

## Architecture

## Prerequisites

[[06 - Performance and Cost Optimization]] comparison traces and the negative tests from [[05 - Guardrails and Generative AI Security]].

## Implementation

## Results

## Problems Encountered

## Architectural Decisions

## Cost and Performance

Start with a small fixed sample. Count additional judge calls and human review time separately.

## Questions After Implementation

- Which failures could an aggregate score hide?
- When would a human disagree with an automated judge?

## Lessons Learned

## Cleanup

- [ ] Stop evaluation jobs and remove temporary datasets, outputs and grants. Keep a sanitized local test set.
- [ ] Check for remaining billable resources.
- [ ] Record relevant costs.

## Related Concepts

[[Operational Excellence]] · [[Security & Identity]] · [[06 - Performance and Cost Optimization]]

## References

[Amazon Bedrock evaluation](https://docs.aws.amazon.com/bedrock/latest/userguide/evaluation.html)
