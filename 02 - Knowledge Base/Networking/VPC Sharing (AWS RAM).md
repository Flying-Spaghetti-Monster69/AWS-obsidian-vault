---
type: concept
certifications: [SAA-C03]
services: ["[[Amazon VPC]]", "[[AWS RAM]]"]
categories: []
status: learning
confidence:
---

# VPC Sharing (AWS RAM)

**Related:** [[Amazon VPC]], [[AWS RAM]]

VPC Sharing allows multiple AWS accounts to launch resources into the same central VPC using AWS Resource Access Manager (RAM).

**How it works:** The VPC Owner creates the network and shares specific subnets. Participants launch EC2s/RDS into shared subnets. They manage their own resources but cannot modify network configuration. 
**When to use:** Simplifies networking by keeping everyone in one local network, avoiding transit gateways/peering overhead.

> [!TIP] Exam Spotting
> Look for: "multiple accounts in an Organization", "low overhead", "complexity of managing many VPC peerings", "share subnets", "centralized network management with decentralized resource creation".