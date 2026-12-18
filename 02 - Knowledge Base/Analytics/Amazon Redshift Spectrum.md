---
type: concept
certifications: [SAA-C03]
services: ["[[Amazon Redshift]]", "[[Amazon S3]]", "[[Amazon Athena]]"]
categories: []
status: learning
confidence:
---

# Amazon Redshift Spectrum

**Related:** [[Amazon Redshift]], [[Amazon S3]], [[Amazon Athena]]

**Concept:** Runs SQL queries directly against historical data stored in S3 without moving or loading it into Redshift first. You can perform JOIN operations on native hot Redshift tables alongside cold S3 files in the same query.

> [!TIP] Exam Spotting
> Look for: "query large amounts of data in S3 using SQL" **while already using Redshift**, or "analyze data in S3 without loading it" into a data warehouse.

> [!WARNING] The Trap
> Do not confuse with Athena. Athena is completely serverless. Spectrum specifically requires an *existing* Redshift cluster to run the queries.