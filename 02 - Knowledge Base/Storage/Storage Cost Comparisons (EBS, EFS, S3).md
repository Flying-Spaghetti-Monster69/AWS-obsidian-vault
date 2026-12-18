---
type: concept
certifications: [SAA-C03]
services: ["[[Amazon EBS]]", "[[Amazon EFS]]", "[[Amazon S3]]"]
categories: []
status: learning
confidence:
---

**Related:** [[Amazon EBS]], [[Amazon EFS]], [[Amazon S3]]

Different storage mediums scale their pricing directly with usage vs provisioning. 

Cost order for a 1GB file (Cheapest to Most Expensive): 
**1. S3 Standard** ($0.023/GB) < **2. EFS Standard** ($0.30/GB) < **3. EBS gp2** ($10/month for 100GB provisioned).

> [!TIP] Exam Spotting
> When evaluating the cheapest storage natively, remember S3 is typically far cheaper than EFS and EBS.

> [!WARNING] The Trap
> For EBS, you pay for the **PROVISIONED** capacity, not what you use. (e.g., 100GB allocated = you pay for 100GB, even if storing a 1GB file). For EFS & S3, you pay **ONLY** for what you use.