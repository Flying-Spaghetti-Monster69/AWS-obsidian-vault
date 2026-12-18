---
type: lab
certifications: [AIP-C01]
services: ["[[Amazon Bedrock AgentCore]]", "[[AWS Lambda]]", "[[AWS IAM]]", "[[Amazon CloudWatch]]"]
status: pending
estimated_hours: 5
actual_hours:
cost_usd:
---

# 04 - AgentCore and Tool Integration

## Objective

Let the assistant inspect a case and request a controlled action.

## Business Scenario

**AI Enterprise Support Assistant** — Agents need case status and sometimes want to escalate a ticket. Reading and changing a case require different authority.

## Challenge

Design tools for a fake ticket store behind AgentCore Gateway. Define caller scope, confirmation and replay behavior. Handle a policy question without changing any record.

## Suggested AWS Services

[[Amazon Bedrock AgentCore]] · [[AWS Lambda]] · [[AWS IAM]] · [[Amazon CloudWatch]]

## Acceptance Criteria

- [ ] An authorized read returns only the permitted case.
- [ ] A forbidden or unconfirmed escalation makes no change.
- [ ] A confirmed request sent twice causes one change with a redacted audit trail.

## Architecture

## Prerequisites

[[01 - Amazon Bedrock API Integration]] and the policy evidence from [[02 - RAG and Knowledge Bases]]. Use two synthetic identities and a mock ticket store.

## Implementation

## Results

## Problems Encountered

## Architectural Decisions

## Cost and Performance

Bound tool calls per interaction. Include gateway, compute and trace volume in your estimate.

## Questions After Implementation

- Where was caller identity checked?
- Which evidence lets you reconcile an uncertain tool result?

## Lessons Learned

## Cleanup

- [ ] Remove gateway targets, temporary credentials and test functions. Delete mock records and logs.
- [ ] Check for remaining billable resources.
- [ ] Record relevant costs.

## Related Concepts

[[Security & Identity]] · [[Auditing API Calls in Near-Real-Time]] · [[05 - Guardrails and Generative AI Security]]

## References

[Amazon Bedrock AgentCore Gateway](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/gateway.html)
