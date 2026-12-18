---
type: concept
certifications: [SAA-C03]
services: ["[[AWS Config]]", "[[AWS Security Hub]]", "[[AWS CloudTrail]]"]
categories: []
status: learning
confidence:
---

# AWS Config Conformance Packs

**Related:** [[AWS Config]], [[AWS Security Hub]], [[AWS CloudTrail]]

A pre-packaged bundle of governance rules (collections of Config rules and remediation actions).

**When to use:** Deploy as a single entity across an entire AWS Organization to easily enforce compliance and automatically fix violations at scale.

> [!TIP] Exam Spotting
> Look for: "standardize resource remediation" or deploy "standard set of governance evaluations" to "all member accounts in an organization" with the "least operational effort".

> [!WARNING] The Trap
> If the exam prompt requires taking action to actually **remediate** non-compliant resources, immediately eliminate AWS CloudTrail and AWS Trusted Advisor, as neither provides internal remediation.