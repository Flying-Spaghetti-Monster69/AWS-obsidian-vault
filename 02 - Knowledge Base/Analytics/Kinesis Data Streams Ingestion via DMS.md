---
type: concept
certifications: [SAA-C03]
services: ["[[AWS DMS]]", "[[Amazon Kinesis]]", "[[Amazon S3]]"]
categories: []
status: learning
confidence:
---

# Kinesis Data Streams Ingestion via DMS

**Related:** [[AWS DMS]], [[Amazon Kinesis]], [[Amazon S3]]

You don't always need a Lambda function to push items from storage into Kinesis.

**Concept:** AWS Database Migration Service (DMS) natively treats an S3 bucket as a source endpoint and Kinesis Data Streams as a target endpoint, automatically bridging the gap to stream files.

> [!TIP] Exam Spotting
> Look for: "stream S3 data to Kinesis" with "least development effort" or "fastest implementation" ➔ **AWS DMS**. Don't be fooled by "Database" in the DMS name.