---
type: concept
certifications: [SAA-C03]
services: ["[[Amazon S3]]", "[[Amazon CloudFront]]"]
categories: []
status: learning
confidence:
---

# S3 Lifecycle Transitions & Transfer Acceleration 

**Related:** [[Amazon S3]], [[Amazon CloudFront]]

S3 Object Lifecycle lets you automatically transition objects to cheaper storage tiers based on rules. S3 Transfer Acceleration (S3TA) speeds up long-distance uploads using CloudFront edge networks.

**Minimum transition periods:** Minimum storage duration is 30 days before transitioning objects from S3 Standard to S3 One Zone-IA or Standard-IA.

> [!TIP] Exam Spotting
> Look for: "Waterfall model", "S3TA did not accelerate transfer".

> [!WARNING] The Trap
> **Invalid Transitions:** S3 strictly follows a "waterfall" down to colder storage. You **cannot** transition "up" to hotter storage or sideways improperly based on days (e.g., Intelligent-Tiering ➔ Standard, or One Zone-IA ➔ Standard-IA are invalid).
> **S3TA Charges:** If Amazon determines that S3TA did **not** actually accelerate your transfer, **you are not charged** the S3TA fee.