---
type: concept
certifications: []
services: ["[[AWS Storage Gateway]]"]
categories: ["[[Hybrid Cloud]]"]
status: learning
confidence:
---

**Related:** [[AWS Storage Gateway|AWS Storage Gateway]]
**Categories:** [[Hybrid Cloud]]

## ☁️ Mental Model: 

AWS Storage Gateway is like a ==magic adapter cord== that lets your existing on-premises servers plug directly into infinite AWS cloud storage using the languages (protocols) they already know.

## 🧠 The Concept

Many companies want the limitless capacity of AWS storage but still have on-premises applications that require low-latency local access and standard storage protocols. The problem is that traditional apps don't speak API (like S3).

AWS Storage Gateway solves this by deploying a software appliance (VM or hardware) on-premises. This gateway acts as a bridge: it speaks standard storage protocols (==NFS, SMB, iSCSI==) to your local apps, and translates that data into API calls to securely store it in AWS (S3, FSx, or Glacier). It also maintains a ==local cache== for low-latency access to frequently used data.

### Traffic & Protocol Flow

``` mermaid
graph LR
    subgraph On-Premises Data Center
        App[File Applications] -- "==NFS / SMB==" --> FG[File Gateway]
        DB[Database / OS] -- "==iSCSI==" --> VG[Volume Gateway]
        Backup[Backup Software] -- "==iSCSI (VTL)==" --> TG[Tape Gateway]
    end
    subgraph AWS Cloud
        FG -- HTTPS --> S3[(Amazon S3)]
        VG -- HTTPS --> EBS[(EBS Snapshots)]
        TG -- HTTPS --> Glacier[(S3 Glacier / Deep Archive)]
    end
```

### Storage Gateway Types & Protocols

|**Gateway Type**|**Protocol**|**Backing AWS Storage**|**Primary Purpose**|
|---|---|---|---|
|**S3 File Gateway**|==NFS, SMB==|Amazon S3|Store flat files in S3 as objects while retaining local file-based access.|
|**FSx File Gateway**|==SMB==|Amazon FSx for Windows|Low-latency local access to fully managed Windows file shares in AWS.|
|**Volume Gateway (Cached)**|==iSCSI==|S3 / EBS Snapshots|**Cloud-backed:** All data stored in AWS; only frequently accessed data is cached locally.|
|**Volume Gateway (Stored)**|==iSCSI==|S3 / EBS Snapshots|**Local-backed:** All data kept locally for lowest latency; asynchronous backups to AWS.|
|**Tape Gateway**|==iSCSI (VTL)==|S3 Glacier / Deep Archive|Drop-in replacement for physical tape libraries (Virtual Tape Library).|

## 🚀 When to Use It (Use Cases)

**Use Case 1: Migrating from Physical Tape Backups**

Your company uses NetBackup or Veeam and wants to stop managing physical tape drives offsite. You deploy a ==Tape Gateway==. The backup software sees a standard iSCSI Virtual Tape Library (VTL), but the "tapes" are actually sent offsite to highly durable S3 Glacier Deep Archive.

**Use Case 2: Unlimited File Share with Local Caching**

Users on-premises need to access a massive repository of images and PDFs via standard Windows/Linux file shares. You deploy an ==S3 File Gateway==. Users access files via SMB/NFS with low local latency (via the cache), but the actual files are stored as infinitely scalable objects in an S3 bucket.

**Use Case 3: Disaster Recovery for On-Premises Block Storage**

An on-premises application requires direct block-level storage. You use a ==Volume Gateway (Stored)==. The application gets native SAN-like performance because all data is on local disks, but the Gateway automatically takes asynchronous EBS snapshots and stores them in S3 for disaster recovery.

> [!TIP] Exam "Trigger" Keywords 🎯
> 
> **"SMB or NFS to S3"** → Points to ==S3 File Gateway==.
> 
> **"iSCSI block storage" + "local cache"** → Points to ==Volume Gateway (Cached)==.
> 
> **"Existing backup software" + "VTL"** → Points to ==Tape Gateway==.
> 
> **"Low-latency access to AWS storage on-premises"** → Points to the local caching feature of all Storage Gateways.

> [!WARNING] Spotting The "Trap" / Distractor ⚠️
> 
> **Don't confuse with:** AWS DataSync
> 
> **The Difference:** While both connect on-premises to AWS, ==DataSync== is a migration tool used to _move/transfer_ large amounts of data into AWS. ==Storage Gateway== is a hybrid cloud tool designed to provide _continuous, ongoing access_ to cloud storage from on-premises applications. If the scenario requires keeping the on-premises app running long-term with cloud backing, pick Storage Gateway.

## 💰 Cost & Performance Note

Storage Gateway drastically reduces capital expenditures (CapEx) because it eliminates the need to buy physical SANs or tape libraries—you only pay for the underlying S3/Glacier storage and a small gateway fee. However, watch out for ==Data Transfer Out (DTO)== costs; reading data that isn't in your local cache pulls it from AWS, which incurs standard AWS outbound bandwidth charges. Maximize your local cache size to optimize performance and minimize costs.