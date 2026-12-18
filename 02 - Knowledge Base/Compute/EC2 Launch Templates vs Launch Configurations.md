---
type: concept
certifications: [SAA-C03]
services: ["[[Amazon EC2 Auto Scaling]]"]
categories: []
status: learning
confidence:
---

# EC2 Launch Templates vs Launch Configurations

**Related:** [[Amazon EC2 Auto Scaling]]

Methods for configuring Autoscaling instance parameters.

- **Launch Templates:** The modern best practice. Supports versioning (they are mutable) and advanced features like Spot Fleets and mixing instance types seamlessly.
- **Launch Configurations:** Legacy. Entirely immutable (cannot be edited once created), only holds basic features.

> [!TIP] Exam Spotting
> Look for: "update parameters for ASG", "new version", "Spot Fleets".

> [!WARNING] The Trap
> Unless specifically maintaining a legacy architecture, always choose Launch Templates. Do not pick Launch Configurations for new setups.