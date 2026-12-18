---
type: concept
certifications: [SAA-C03]
services: ["[[Amazon S3]]", "[[Amazon FSx]]"]
categories: []
status: learning
confidence:
---

# Amazon FSx for Lustre

**Related:** [[Amazon S3]], [[Amazon FSx]]

A high-performance file system designed specifically for compute-intensive workloads. 

**When to use:** It integrates tightly with **S3**. When linked, an FSx for Lustre file system transparently presents S3 objects as local files and writes changed data back to S3. It allows you to process 'hot data' in a parallel and distributed fashion while keeping cold data on S3.

> [!TIP] Exam Spotting
> Look for: "machine learning (ML)", "high-performance computing (HPC)", "video processing", "financial modeling", or "process 'hot data' parallel and distributed linked to S3".