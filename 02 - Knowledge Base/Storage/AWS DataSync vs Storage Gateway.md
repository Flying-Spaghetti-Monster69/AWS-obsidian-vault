---
type: concept
certifications: [SAA-C03]
services: ["[[AWS DataSync]]", "[[Amazon S3]]", "[[Amazon EFS]]", "[[Amazon FSx]]", "[[AWS Storage Gateway]]"]
categories: []
status: learning
confidence:
---

# AWS DataSync vs Storage Gateway

**Related:** [[Amazon S3]], [[Amazon EFS]], [[Amazon FSx]], [[AWS Storage Gateway]]

Two distinct ways to manage hybrid data.
- **AWS DataSync:** Used for migrating or continuously replicating large bulk amounts of data between on-premises storage (NFS, SMB) and AWS. 
- **Storage Gateway:** Used for continuous, ongoing hybrid access (keeping data locally while virtually backed by AWS).
    - *S3 File Gateway:* Storing flat files in S3 as objects via NFS/SMB so AWS tools can read them.
    - *Volume Gateway (Cached):* Primary data in S3, recent data locally.
    - *Volume Gateway (Stored):* All data local, asynchronously backed to S3.
    - *FSx File Gateway:* Native Windows file shares with AD.
    - *Tape Gateway:* Replacing physical tape backups via VTL.

> [!TIP] Exam Spotting
> - "NFS migration" to "EFS file system" ➔ Config DataSync Agent + PrivateLink.
> - "NFS/SMB", "store as objects in S3", "run Athena" ➔ S3 File Gateway.
> - "iSCSI", "low latency for recent data" ➔ Volume Gateway (Cached).

> [!WARNING] The Trap
> Storage Gateway provides *continuous architectural access* from on-prem. DataSync is specifically an *automated migration / replication tool*. 