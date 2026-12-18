---
type: concept
certifications: [SAA-C03]
services: ["[[Amazon EC2 Auto Scaling]]"]
categories: []
status: learning
confidence:
---

# Auto Scaling Scheduled Actions

**Related:** [[Amazon EC2 Auto Scaling]]

Handling extreme but expected temporal load shifts.

**Concept:** For workloads that experience predictable spikes (e.g., a designated time, date, or end-of-month processing). Set an **ASG Scheduled Action** changing the `desired capacity` to the exact number of instances needed at that specific time to proactively scale out before the traffic hits.

> [!TIP] Exam Spotting
> Look for: "Predictable traffic patterns", "designated hour", "last day of the month" ➔ **Scheduled Scaling / Scheduled Action**.