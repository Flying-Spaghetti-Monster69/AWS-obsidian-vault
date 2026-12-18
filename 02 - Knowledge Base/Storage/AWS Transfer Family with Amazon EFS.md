---
type: concept
certifications: [SAA-C03]
services: ["[[Amazon EFS]]", "[[Amazon S3]]"]
categories: ["[[High Performance]]", "[[Hybrid Cloud]]"]
related: ["[[AWS Transfer Family]]"]
related_exams: ["[[SAA-C03 - Udemy - Maarek - Practice Exam 05]]"]
status: learning
confidence:
---

**Related:** [[Amazon EFS]], [[Amazon S3]]
**Quizzes Related:** [[SAA-C03 - Udemy - Maarek - Practice Exam 05]]
**Categories:** [[AWS Transfer Family]], [[High Performance]], [[Hybrid Cloud]]

## ☁️ Mental Model: 

AWS Transfer Family with EFS is like hiring a fully managed, multilingual concierge (Transfer Family) for a luxury office building where every tenant has their own secure, high-speed, customized filing cabinet (EFS with POSIX).

## 🧠 The Concept

When modernizing legacy, EC2-hosted SFTP servers, the go-to fully managed solution is **AWS Transfer Family**. However, the architectural secret sauce is choosing the right backend storage.

While Amazon S3 is the default backend for many Transfer Family deployments, it is an _object store_. When an architecture specifically requires ==high IOPS== for frequent, interactive reads/writes, and strict ==POSIX-compliant user permissions== (just like native Linux file systems), **Amazon EFS is the necessary backend**.

By deploying the Transfer Family endpoint inside a VPC, you can attach Elastic IPs to make it internet-facing, and use standard VPC Security Groups to enforce strict IP-based access control. AWS Transfer Family then uses POSIX profiles to map IAM roles to native Linux User IDs (UIDs) and Group IDs (GIDs), perfectly mimicking your legacy EC2 environment but in a 100% serverless way.

``` mermaid
flowchart LR
    A[External Partners] -- SFTP (TCP 22) --> B[Elastic IP]
    B -- VPC Endpoint --> C[AWS Transfer Family]
    C -- IAM Role + POSIX ID --> D[(Amazon EFS)]
    
    subgraph VPC
    E[Security Group] -. Enforces IP Allow-list .-> B
    C
    D
    end
```

## 🚀 When to Use It (Use Cases)

- **Replacing Legacy Linux SFTP Servers:** Modernizing "lift-and-shift" architectures where external partners are used to traditional directory structures, Linux file permissions, and fast interactive file access.
    
- **High-IOPS File Exchange Workloads:** Scenarios like biomedical research, media processing, or financial data ingestion where data is constantly being appended, rewritten, or read with low latency.

> [!TIP] Exam "Trigger" Keywords 🎯
> 
> - **"Managed SFTP" + "High IOPS"** → Points directly to Transfer Family with ==EFS== (S3 is for bulk/archival, not high IOPS file semantics).
>     
> - **"POSIX identity mappings" / "Linux user accounts"** → Points to ==EFS==. S3 does not support native POSIX permissions.
>     
> - **"Strict IP-based access" for SFTP** → Points to deploying Transfer Family in a VPC with ==Security Groups==.
>     

> [!WARNING] Spotting The "Trap" / Distractor ⚠️ 
> **Don't confuse with:** AWS Transfer Family with Amazon S3 (Your chosen answer) **The Difference:** S3 is excellent for durability and scale, but lacks high IOPS for interactive file operations and does not natively support POSIX file-level permissions.
> 
> **Don't confuse with:** Amazon FSx for Lustre **The Difference:** FSx for Lustre offers incredible IOPS, but is ==NOT natively supported== as a backend for AWS Transfer Family (only S3 and EFS are).
> 
> **Don't confuse with:** AWS WAF for IP Allow-listing **The Difference:** AWS WAF only inspects Layer 7 traffic (HTTP/HTTPS/GraphQL). SFTP runs over SSH (TCP Layer 4). You ==must use Security Groups== or Network ACLs to restrict IPs for SFTP.

## 💰 Cost & Performance Note

Amazon EFS is significantly more expensive per GB than Amazon S3. You are paying a premium for low-latency, shared file semantics, and high IOPS. To optimize costs, use EFS Lifecycle Management to automatically transition older, infrequently accessed partner data to the EFS Infrequent Access (EFS IA) storage class.