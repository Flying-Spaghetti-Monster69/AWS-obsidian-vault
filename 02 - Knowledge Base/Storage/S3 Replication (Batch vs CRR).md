---
type: concept
certifications: [SAA-C03]
services: ["[[Amazon S3]]"]
categories: []
status: learning
confidence:
---

# S3 Replication (Batch vs CRR)

**Related:** [[Amazon S3]]

When transferring objects across buckets in different regions, matching the proper tool handles differing object lifespans. 

- **S3 Cross-Region Replication (CRR):** Automatic, asynchronous. Only copies objects uploaded *after* the rule is created.
- **S3 Batch Replication:** The native way to replicate objects that existed *before* replication rules were enabled.
- **AWS CLI S3 Sync:** Ad-hoc manual sync. Only copies the *current version* of objects, not the full version history.

> [!TIP] Exam Spotting
> "replicate existing objects" or "historical data" to a new region ➔ **S3 Batch Replication**.

> [!WARNING] The Trap
> The most common SAA trap: Standard S3 Replication (CRR) **DOES NOT** copy existing files, only new ones!