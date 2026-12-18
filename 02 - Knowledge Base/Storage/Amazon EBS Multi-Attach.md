---
type: concept
certifications: [SAA-C03]
services: ["[[Amazon EBS]]"]
categories: ["[[Operational Excellence]]"]
related_exams: ["[[SAA-C03 - Udemy - Maarek - Practice Exam 06]]"]
status: learning
confidence:
---

**Related:** [[Amazon EBS]]
**Quizzes Related:** [[SAA-C03 - Udemy - Maarek - Practice Exam 06]]
**Categories:** [[Operational Excellence]]

## ☁️ Mental Model:

Amazon EBS Multi-Attach is like a shared whiteboard in a meeting room; multiple people (EC2 instances) can read and write on it at the same time, but you must buy the premium, high-speed marker (Provisioned IOPS SSD) because standard markers dry up when shared concurrently.

## 🧠 The Concept

Normally, an Amazon Elastic Block Store (EBS) volume can only be attached to a single EC2 instance at a time. However, certain workloads require shared access to the same raw block storage. **Amazon EBS Multi-Attach** solves this problem by allowing you to attach a single EBS volume to up to 16 EC2 instances simultaneously, provided they are in the ==same Availability Zone (AZ)==.

The critical technical constraint—and the reason for your missed question—is that Multi-Attach is **exclusively supported** by ==Provisioned IOPS SSD (io1 and io2)== volume types. General Purpose SSDs (gp2/gp3) or any HDD volume types cannot be used for this feature.

``` mermaid
graph TD
    subgraph "Single Availability Zone (e.g., us-east-1a)"
        EC2_1[EC2 Instance 1]
        EC2_2[EC2 Instance 2]
        EC2_3[EC2 Instance 3]
        EBS[(EBS Volume \n ==io1 or io2 ONLY==)]
        
        EC2_1 <-->|Read/Write| EBS
        EC2_2 <-->|Read/Write| EBS
        EC2_3 <-->|Read/Write| EBS
    end
    style EBS fill:#ff9900,stroke:#232f3e,stroke-width:2px,color:#000
```

## 🚀 When to Use It (Use Cases)

- **Clustered Linux Applications:** Applications that have built-in cluster-aware file systems capable of safely managing concurrent write operations (e.g., Oracle RAC).
    
- **High Availability within an AZ:** Enabling higher application availability and faster failover times for workloads requiring shared, low-latency block storage.
    
- **Specialized Shared Block Storage:** When instances need concurrent access to raw block storage rather than a standard file system like Amazon EFS.

> [!TIP] Exam "Trigger" Keywords 🎯
> 
> **"Attach a single volume to multiple instances"** → Immediately points to the EBS Multi-Attach feature.
> 
> **"Clustered Linux applications"** → Indicates the need for shared block storage capable of concurrent reads/writes.
> 
> **"General-purpose SSD" vs "Provisioned IOPS"** → The key discriminator. Multi-attach _always_ requires `io1` or `io2`.

> [!WARNING] Spotting The "Trap" / Distractor ⚠️
> 
> **Don't confuse with:** Amazon EFS (Elastic File System) or General Purpose SSD (gp2/gp3) EBS volumes.
> 
> **The Difference:** 
> >1. EFS is file-level storage that spans _multiple_ AZs, whereas EBS Multi-Attach is block-level storage restricted to a _single_ AZ. 2. General Purpose SSDs are the default and recommended for most workloads, but they **cannot** be multi-attached.
> 
> |Volume Family|Type|Multi-Attach Supported?|
> |---|---|---|
> |**Provisioned IOPS SSD**|==io1, io2==|✅ **Yes**|
> |**General Purpose SSD**|gp2, gp3|❌ No|
> |**Throughput Optimized HDD**|st1|❌ No|
> |**Cold HDD**|sc1|❌ No|
> 

## 💰 Cost & Performance Note

**Expensive.** Provisioned IOPS (io1/io2) are premium EBS volumes. You pay not just for the storage size (GB), but also a separate fee for the specific number of IOPS you provision. While the Multi-Attach feature itself does not incur an extra AWS fee, the underlying mandatory requirement to use `io1` or `io2` makes this a high-cost storage solution compared to `gp3`.