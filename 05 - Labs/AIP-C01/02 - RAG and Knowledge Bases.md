---
type: lab
certifications: [AIP-C01]
services: ["[[Amazon Bedrock]]", "[[Amazon S3]]", "[[AWS IAM]]"]
status: pending
estimated_hours: 6
actual_hours:
cost_usd:
---

# 02 - RAG and Knowledge Bases

## Objective

Ground replies in retrievable policy passages and show the source.

## Business Scenario

**AI Enterprise Support Assistant** — Policies change frequently. A reviewer must be able to check whether a reply reflects the current document.

## Challenge

Build a small corpus with two policy versions and an unrelated file. Compare two chunking choices using the same questions. Decide what to do when the evidence is missing or outdated.

## Suggested AWS Services

[[Amazon Bedrock]] · [[Amazon S3]] · [[AWS IAM]]

## Acceptance Criteria

- [ ] Two answerable requests cite the correct source and version.
- [ ] A question outside the corpus produces an explicit evidence gap.
- [ ] A comparison records retrieved passages, citation quality and latency for both configurations.

## Architecture

## Prerequisites

[[01 - Amazon Bedrock API Integration]] and a synthetic corpus with expected source passages.

## Implementation

## Results

## Problems Encountered

## Architectural Decisions

## Cost and Performance

Budget for embedding work, storage, index capacity and generation. Check idle charges before provisioning a vector store.

## Questions After Implementation

- Which error came from retrieval rather than generation?
- When did extra context make a citation less useful?

## Lessons Learned

## Cleanup

- [ ] Remove temporary indexes, data sources and knowledge bases. Check backing storage separately.
- [ ] Delete test objects and versions. Keep the local corpus for later labs.
- [ ] Check for remaining billable resources.
- [ ] Record relevant costs.

## Related Concepts

[[Amazon S3]] · [[Storage Cost Comparisons (EBS, EFS, S3)]] · [[03 - Intelligent Document Processing]]

## References

[Amazon Bedrock Knowledge Bases](https://docs.aws.amazon.com/bedrock/latest/userguide/knowledge-base.html)
