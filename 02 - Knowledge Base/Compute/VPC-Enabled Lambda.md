---
type: concept
certifications: [SAA-C03]
services: ["[[AWS Lambda]]", "[[Amazon VPC]]", "[[NAT Gateway]]"]
categories: []
status: learning
confidence:
---

# VPC-Enabled Lambda

**Related:** [[AWS Lambda]], [[Amazon VPC]], [[NAT Gateway]]

By default, Lambdas run in a managed environment with direct internet access. When connected to a VPC (required to query private RDS/subnets), it drops its default internet path.

**To restore internet access:** If a VPC-enabled Lambda needs to reach public resources/APIs, place the Lambda in a Private Subnet and route it strictly through a **NAT Gateway** located in a Public Subnet.

> [!TIP] Exam Spotting
> Look for: Lambda needs to query a private RDS database (needs VPC) **AND** a third-party payment API (needs Internet) ➔ Use a **NAT Gateway**.

> [!WARNING] The Trap
> Simply attaching an Internet Gateway (IGW) is not enough. VPC-enabled Lambdas do not get public IP addresses, so they *must* traverse a NAT instance or NAT Gateway.