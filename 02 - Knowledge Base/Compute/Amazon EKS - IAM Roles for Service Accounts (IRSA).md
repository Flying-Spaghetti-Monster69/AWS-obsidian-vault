---
type: concept
certifications: [SAA-C03]
services: ["[[Amazon EKS]]", "[[AWS IAM]]"]
categories: []
status: learning
confidence:
---

# Amazon EKS: IAM Roles for Service Accounts (IRSA)

**Related:** [[Amazon EKS]], [[AWS IAM]]

Securing specific Kubernetes Pods to enforce fine-grained, least-privilege security controls.

**Concept:** Map specific Kubernetes service accounts to unique IAM roles. This enforces exact least privilege natively (e.g., Frontend Pod A accesses DynamoDB only, Backend Pod B accesses S3 only).

> [!TIP] Exam Spotting
> Look for: "Enforce access controls within EKS cluster", "least privilege for Pods", "frontend pods vs backend pods IAM" ➔ **IRSA (IAM Roles for Service Accounts)**.