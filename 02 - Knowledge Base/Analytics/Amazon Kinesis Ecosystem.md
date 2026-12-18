---
type: concept
certifications: [SAA-C03]
services: ["[[Amazon Kinesis]]", "[[Amazon S3]]", "[[Amazon Redshift]]"]
categories: []
status: learning
confidence:
---

# Amazon Kinesis Ecosystem

**Related:** [[Amazon Kinesis]], [[Amazon S3]], [[Amazon Redshift]]

Breaking down the streams ecosystem.
- **Kinesis Data Streams:** Ingests and buffers real-time data. Supports custom consumers, data replay (1-365 days retention), manual shard scaling.
- **Kinesis Data Firehose:** Serverless, fully managed data delivery. Buffers data (60s limit) and natively loads it into destinations (S3, Redshift, OpenSearch, Splunk).
- **Kinesis Data Analytics:** Analyze running streams in real-time using SQL or Apache Flink before storing it.

**Enhanced Fan Out:** Solves stream latency by giving multiple registered consumers their own dedicated 2MB/sec pipe per shard automatically.

> [!TIP] Exam Spotting
> - "Custom processing", "sub-second latency", "replay data" ➔ **Data Streams**.
> - "Load into S3/Redshift", "zero admin" ➔ **Data Firehose**.
> - "Multiple consumers reading same stream experiencing latency" ➔ **Enhanced Fan-Out**.