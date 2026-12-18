---
type: concept
certifications: [SAA-C03]
services: ["[[Amazon EC2]]", "[[Amazon EBS]]"]
categories: []
status: learning
confidence:
---

# EC2 Boot Volumes and AMIs

**Related:** [[Amazon EC2]], [[Amazon EBS]]

Rules around booting EC2 instances and copying Amazon Machine Images (AMIs) across regions.

> [!TIP] Exam Spotting
> Look for requirements to boot instances from specific volumes or duplicate setups to another region.

> [!WARNING] The Trap
> **Boot Volumes:** You **CANNOT** boot an EC2 instance from an HDD volume. `st1` (Throughput Optimized) and `sc1` (Cold) are invalid boot volumes. Use SSDs or Instance Store.
> **Copying AMIs:** When you copy an AMI to another region, you are copying the AMI **AND** creating a new snapshot in that destination region (creating 1 AMI and 1 Snapshot).