---
type: concept
certifications: [SAA-C03]
services: ["[[AWS Direct Connect]]", "[[Amazon VPC]]"]
categories: []
status: learning
confidence:
---

# AWS Direct Connect (DX) Resiliency

**Related:** [[AWS Direct Connect]], [[Amazon VPC]]

Designing hybrid network architecture using Direct Connect requires planning for physical hardware interruption. A single DX connection is a critical single point of failure.

- **Maximum Resiliency:** Separate connections terminating on separate devices across *multiple locations*.
- **High Resiliency:** Two single connections spanning across *multiple locations*.
- **Dev/Test Resiliency:** Separate connections terminating on separate devices inside just *one location*.

> [!TIP] Exam Spotting
> Look for: "highly resilient" or "maximum resiliency" for DX. The answer involves multiple connections across multiple locations.

> [!WARNING] The Trap
> Always eliminate answers that suggest using a single DX connection for maximum resiliency.