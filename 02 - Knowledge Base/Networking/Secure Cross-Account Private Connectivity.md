---
type: concept
certifications: [SAA-C03]
services: ["[[AWS PrivateLink]]", "[[AWS ELB]]", "[[Amazon VPC]]"]
categories: []
status: learning
confidence:
---

# Secure Cross-Account Private Connectivity

**Related:** [[AWS PrivateLink]], [[AWS ELB]] , [[Amazon VPC]]

Connecting privately to a another account's (or partner's) resources without using the internet, VPNs, or VPC peering. 

**Concept:** The partner creates a **Network Load Balancer (NLB)** in front of their resources and shares it via a **VPC Endpoint Service**. The consumer account connects to it using an **Interface VPC Endpoint (AWS PrivateLink)**.

> [!TIP] Exam Spotting
> Look for: "Partner's VPC", "no internet access", "cannot use VPC Peering or Transit Gateway", "secure private connectivity" ➔ **NLB + AWS PrivateLink**.