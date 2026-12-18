---
type: concept
certifications: [SAA-C03]
services: ["[[Amazon CloudFront]]", "[[Amazon Route 53]]", "[[Amazon S3]]"]
categories: []
status: learning
confidence:
---

**Related:** [[Amazon CloudFront]], [[Amazon Route 53]], [[Amazon S3]]

Choosing the right global delivery strategy for caching and low latency.

**Preventing direct linking (OAC):** When designing a website hosted on Amazon S3, you can prevent users from bypassing the CDN. Create a CloudFront distribution with an Origin Access Control (OAC), and update the S3 bucket policy to grant access strictly to the OAC.

> [!TIP] Exam Spotting
> - "Dynamic website", "on-premises backend", "low latency globally", "immediate solution" ➔ **CloudFront with Custom Origin**.
> - "Prevent users from linking directly to the assets in an S3 bucket" ➔ **CloudFront with OAC**.

> [!WARNING] The Trap
> Route 53 alone won't cache or reduce latency for assets globally. Likewise, AWS WAF on its own does not securely restrict direct access to an S3 origin. 