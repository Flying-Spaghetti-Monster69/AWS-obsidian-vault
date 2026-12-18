---
type: concept
certifications: []
services: ["[[Amazon EFS]]", "[[Amazon FSx]]"]
categories: ["[[High Availability]]", "[[Hybrid Cloud]]"]
status: learning
confidence:
---

**Related:** [[Amazon EFS]] [[Amazon FSx]]
**Categories:** [[High Availability]], [[Hybrid Cloud]]
## ☁️ Mental Model: 

Amazon EFS is like a ==universal cloud flash drive== that thousands of Linux computers can plug into at once, while Amazon FSx acts as a set of ==specialized adapters== that let you plug in specific operating systems (Windows, NetApp, HPC) with their native speeds and features.

## 🧠 The Concept

Object storage (Amazon S3) is great for massive, flat data storage, and block storage (Amazon EBS) provides ultra-fast drives for a single server. However, when multiple EC2 instances need to read and write to the same standard file hierarchy simultaneously, you need ==Network Attached Storage (NAS)==.

AWS splits managed NAS into two main branches:

1. **Amazon EFS (Elastic File System):** The serverless, elastic, default choice for Linux workloads.
    
2. **Amazon FSx:** A family of fully managed third-party file systems designed for specific performance, protocol, or ecosystem requirements.

### Feature & Protocol Comparison

| **Service**              | **Protocol**        | **Target OS / Environment** | **Primary Strength**                                 |
| ------------------------ | ------------------- | --------------------------- | ---------------------------------------------------- |
| **Amazon EFS**           | ==NFSv4==           | Linux                       | Serverless, elastic, multi-AZ default                |
| **FSx for Windows**      | ==SMB==             | Windows                     | Active Directory integration, NTFS                   |
| **FSx for Lustre**       | ==POSIX==           | Linux / HPC                 | Sub-millisecond latency, massive parallel throughput |
| **FSx for NetApp ONTAP** | ==NFS, SMB, iSCSI== | Multi-OS                    | Hybrid cloud, SnapMirror, deduplication              |
| **FSx for OpenZFS**      | ==NFS== (v3, v4)    | Linux / Unix                | ZFS features (snapshots/clones), ultra-low latency   |


``` mermaid
graph TD
    A[Need Shared File Storage?] --> B{What is the OS/Workload?}
    B -->|General Linux / Web Servers| C[Amazon EFS]
    B -->|Windows Apps / SMB / AD| D[FSx for Windows File Server]
    B -->|High Performance / ML / Video| E[FSx for Lustre]
    B -->|On-prem NetApp / Multi-Protocol| F[FSx for NetApp ONTAP]
    B -->|Custom ZFS / Low Latency| G[FSx for OpenZFS]
```

## 🚀 When to Use It (Use Cases)

**Amazon EFS**

- **Web Serving & CMS:** Storing shared media files for a fleet of WordPress servers behind an Auto Scaling Group.
    
- **Container Storage:** Providing persistent, shared storage for Amazon ECS or EKS containers.

**Amazon FSx for Windows File Server**

- **Lift-and-Shift Windows:** Migrating on-premises corporate shared drives (e.g., `Z:\` drives) that rely on ==Microsoft Active Directory== permissions.
    
- **High Availability SQL:** Providing shared storage for SQL Server Failover Cluster Instances (FCI).

**Amazon FSx for Lustre**

- **High Performance Computing (HPC):** Machine learning training, video rendering, and financial modeling.
    
- **S3 Integration:** Using Lustre as an ultra-fast caching layer connected directly to an Amazon S3 bucket (reads from S3, writes back to S3).

**Amazon FSx for NetApp ONTAP**

- **Hybrid Cloud Migrations:** Extending existing on-premises NetApp storage to AWS using ==SnapMirror==.
    
- **Multi-Protocol Access:** Allowing Linux (NFS) and Windows (SMB) machines to access the exact same dataset concurrently.

> [!TIP] Exam "Trigger" Keywords 🎯
> 
> **"Linux instances across multiple AZs"** → Points to ==Amazon EFS== (Standard tier is Multi-AZ out of the box).
> 
> **"SMB protocol" or "Native Windows compatibility"** → Points to ==FSx for Windows File Server==.
> 
> **"Machine Learning", "HPC", or "S3 data repository"** → Points to ==FSx for Lustre== (Remember: Lustre = Linux + Cluster).
> 
> **"iSCSI", "Deduplication", or "SnapVault"** → Points to ==FSx for NetApp ONTAP==.

> [!WARNING] Spotting The "Trap" / Distractor ⚠️
> 
> **Don't confuse with:** Amazon EFS vs. EBS Multi-Attach
> 
> **The Difference:** EBS Multi-Attach provides block storage limited to a ==single AZ== and requires a specialized cluster-aware file system. EFS provides standard file storage, natively spans ==multiple AZs==, and works out-of-the-box with standard Linux OS.
> 
> **Don't confuse with:** Amazon EFS vs. FSx for Lustre
> 
> **The Difference:** Both serve Linux instances, but EFS is for general-purpose, persistent, unpredictable workloads. Lustre is specifically for compute-intensive, temporary, parallel workloads where data is often flushed to S3 after processing.

## 💰 Cost & Performance Note

**Amazon EFS** is serverless; you pay only for the storage you use, making it highly cost-effective for unpredictable workloads. To slash costs, utilize ==EFS Lifecycle Management== to automatically move files to **EFS Infrequent Access (IA)** or **EFS Archive** storage classes.

**Amazon FSx** is provisioned (you pay for the allocated storage and throughput capacity). However, **FSx for NetApp ONTAP** offers powerful native ==deduplication and compression==, which can drastically reduce the actual storage footprint and save money on large, redundant datasets.