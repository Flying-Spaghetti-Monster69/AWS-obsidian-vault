---
type: concept
certifications: [SAA-C03]
services: ["[[AWS Direct Connect]]"]
categories: ["[[Hybrid Cloud]]"]
related_exams: ["[[SAA-C03 - Udemy - Maarek - Practice Exam 06]]"]
status: learning
confidence:
---

**Related:** [[AWS Direct Connect]]
**Quizzes Related:** [[SAA-C03 - Udemy - Maarek - Practice Exam 06]]
**Categories:** [[Hybrid Cloud]]

## ☁️ Mental Model:

A ==Virtual Interface (VIF)== is like a dedicated express lane on a highway—a **Private VIF** is a lane that leads straight to your private company garage (VPC), while a **Public VIF** leads to the public mall parking lot (AWS public services), but both completely bypass regular city traffic (the public internet).

## 🧠 The Concept

When you provision an AWS Direct Connect (DX) connection, you are paying for a physical fiber-optic link between your on-premises data center and an AWS Direct Connect location. However, physical wires alone don't route traffic. To tell your data where to go within the AWS cloud, you need logical networking pathways called ==Virtual Interfaces (VIFs)==.

The problem VIFs solve is providing isolated, BGP-routed pathways over that single physical connection to distinctly different types of AWS environments (publicly routable vs. privately routable).

### The Two Core VIF Types

1. **Private Virtual Interface (Private VIF)**
    
    - **Purpose:** Connects your on-premises network to an Amazon VPC using ==private IP addresses==.
        
    - **Destination:** It terminates at a Virtual Private Gateway (VGW) or a Direct Connect Gateway (DXGW).
        
    - **Visibility:** Traffic remains entirely on private IP space. You cannot reach public AWS services (like S3) using a Private VIF alone.
        
2. **Public Virtual Interface (Public VIF)**
    
    - **Purpose:** Connects your on-premises network to all AWS ==public IP prefixes== over your dedicated physical connection instead of the public internet.
        
    - **Destination:** Routes to AWS public service endpoints globally (like Amazon S3, DynamoDB, or AWS API endpoints).
        
    - **Visibility:** Uses public IP addresses (yours and AWS's). AWS advertises its entire global public IP routing table to your customer gateway via BGP.n

### Comparison Table

|Feature|Private VIF|Public VIF|
|---|---|---|
|**Target AWS Resources**|EC2 instances, internal ALBs, RDS in private subnets|Amazon S3, DynamoDB, Kinesis, AWS APIs|
|**IP Addressing**|==Private IPs== (RFC 1918)|==Public IPs== (Provided by you or AWS)|
|**AWS Termination Point**|Virtual Private Gateway (VGW) or DXGW|AWS Edge routing infrastructure|
|**Routing Protocol**|BGP (Border Gateway Protocol)|BGP (Border Gateway Protocol)|
|**BGP Advertisement**|Your VPC CIDR blocks|All AWS public IP prefixes globally|

### Architecture Flow

![[Direct Connect Virtual Interfaces.png]]

``` mermaid
graph TD
    OnPrem[On-Premises Data Center] -->|Physical Fiber| DXRouter[AWS Direct Connect Router]
    
    subgraph AWS Cloud
    DXRouter -->|==Private VIF== VLAN| VGW[Virtual Private Gateway]
    DXRouter -->|==Public VIF== VLAN| AWSEdge[AWS Edge Network]
    
    VGW --> VPC[Amazon VPC <br> Private IP Space]
    AWSEdge --> S3[Amazon S3 <br> Public IP Space]
    AWSEdge --> DDB[Amazon DynamoDB <br> Public IP Space]
    end
```

## 🚀 When to Use It (Use Cases)

**Use Case 1: Securely Extending the Data Center (Private VIF)** You are migrating an internal legacy database to AWS. The application on-premises needs to query an EC2-hosted database in a private subnet with sub-millisecond latency. You use a ==Private VIF== to route traffic directly to the VPC.

**Use Case 2: High-Volume Data Backups to S3 (Public VIF)** Your enterprise backs up 50 TB of data daily to Amazon S3. Sending this over your standard corporate internet connection saturates the bandwidth and impacts employee browsing. You configure a ==Public VIF== so the S3 traffic rides the dedicated Direct Connect line, bypassing the public internet completely.

**Use Case 3: Connecting to Multiple VPCs Globally (Private VIF + DXGW)** You need to connect your on-premises network to multiple VPCs across different AWS Regions. You create a single ==Private VIF== connecting to a Direct Connect Gateway (DXGW), which then routes privately to VGWs in multiple regions.

> [!TIP] Exam "Trigger" Keywords 🎯 
> **"Access S3 or DynamoDB over Direct Connect"** → ==Public VIF==. You cannot natively access public services using a Private VIF.
> 
> **"Connect to a VPC via VGW"** → ==Private VIF==. It is designed for private IP-to-private IP communication.
> 
> **"AWS advertises its entire global route table to your router"** → ==Public VIF==. This is how your on-prem router knows to send traffic for AWS public services over the DX line.

> [!WARNING] Spotting The "Trap" / Distractor ⚠️ **Don't confuse with:** ==Transit VIF==
> 
> **The Difference:** While Private VIFs connect to VGWs or Direct Connect Gateways, a **Transit VIF** is specifically required if you want to connect your Direct Connect to an ==AWS Transit Gateway==. An exam question might offer "Private VIF" as a trap when connecting to a Transit Gateway.
> 
> **Don't confuse with:** AWS Site-to-Site VPN
> 
> **The Difference:** VPNs traverse the unpredictable _public internet_. Direct Connect VIFs traverse a _dedicated physical connection_. (Note: You _can_ run a VPN over a Public VIF for end-to-end IPsec encryption, which is a common advanced exam scenario).

## 💰 Cost & Performance Note

VIFs themselves are logical constructs and do not carry an hourly provisioning cost; you pay for the Direct Connect port hours and Outbound Data Transfer. However, using a ==Public VIF== can massively **save money** on egress costs. Data transferred out of AWS via a Direct Connect Public VIF is billed at the heavily discounted Direct Connect data transfer rate, rather than the standard (and much more expensive) Internet Data Transfer Out rate.