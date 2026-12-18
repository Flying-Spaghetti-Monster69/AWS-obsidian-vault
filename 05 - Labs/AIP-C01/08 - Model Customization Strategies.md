---
type: lab
certifications: [AIP-C01]
services: ["[[Amazon Bedrock]]", "[[Amazon S3]]", "[[AWS IAM]]"]
status: pending
estimated_hours: 3
actual_hours:
cost_usd:
---

# 08 - Model Customization Strategies

## Objective

Choose a customization strategy and defend the decision with evaluation evidence.

## Business Scenario

**AI Enterprise Support Assistant** — The desk wants consistent tone while policy facts change weekly. The team must decide whether training is warranted.

## Challenge

Write a decision record comparing prompt changes, retrieval changes and model customization. Separate behavior gaps from stale information. Define a small experiment, data permissions and a rollback rule. This is a design exercise.

## Suggested AWS Services

[[Amazon Bedrock]] · [[Amazon S3]] · [[AWS IAM]]

## Acceptance Criteria

- [ ] Map each proposed change to a failure mode and a test.
- [ ] Check support for the proposed model and Region and identify data ownership constraints.
- [ ] Record a conditional recommendation, cost assumptions and a measurable reversal criterion.

## Architecture

## Prerequisites

[[07 - Generative AI Evaluation and Testing]] evaluation rubric. If measurements are missing, list the evidence still needed.

## Implementation

## Results

## Problems Encountered

## Architectural Decisions

## Cost and Performance

Compare up-front preparation and training, ongoing serving and retrieval, and the recurring cost of updates. No training job is required.

## Questions After Implementation

- Which result would favor a simpler option?
- How would you detect regressions after another policy update?

## Lessons Learned

## Cleanup

- [ ] Confirm no training or hosting resources remain. Remove temporary data copies and check earlier labs for idle capacity.
- [ ] Check for remaining billable resources.
- [ ] Record relevant costs.

## Related Concepts

[[Cost Optimization]] · [[02 - RAG and Knowledge Bases]] · [[07 - Generative AI Evaluation and Testing]] · [[AIP-C01 Cheat Sheet]]

## References

[Amazon Bedrock model customization](https://docs.aws.amazon.com/bedrock/latest/userguide/custom-models.html)
