---
type: concept
certifications: [SAA-C03]
services: ["[[Amazon VPC]]", "[[Amazon S3]]", "[[Amazon DynamoDB]]", "[[AWS PrivateLink]]"]
categories: []
status: learning
confidence:
---

# VPC Endpoints (Gateway vs Interface)

**Related:** [[Amazon VPC]], [[Amazon S3]], [[Amazon DynamoDB]], [[AWS PrivateLink]]

Both allow private access to AWS services without traversing the public internet.

|                             | **Gateway Endpoint** | **Interface Endpoint (PrivateLink)**           |
| --------------------------- | -------------------- | ---------------------------------------------- |
| **Supported services**      | S3 and DynamoDB only | Almost all other AWS services                  |
| **How it works**            | Route table entry    | Elastic Network Interface (ENI) in your subnet |
| **Cost**                    | Free                 | Hourly charge + data processing fee            |
| **Access from on-premises** | ❌ Not directly       | ✅ Yes (via VPN/Direct Connect)                 |
- **Gateway Endpoint:** Free. Managed via a Route Table entry. **ONLY supports S3 and DynamoDB**. Cannot be accessed from on-premises directly.
- **Interface Endpoint:** Powered by AWS PrivateLink. Costs money (hourly + data). Deploys an ENI in your subnet with a private IP. Supports almost all services. Can be accessed directly from on-premises via VPN/Direct Connect.

> [!TIP] Exam Spotting
> - "Access S3 or DynamoDB privately" from VPC with "no extra cost" ➔ **Gateway Endpoint**.
> - "Access AWS services from on-premises over Direct Connect/VPN" ➔ **Interface Endpoint**.