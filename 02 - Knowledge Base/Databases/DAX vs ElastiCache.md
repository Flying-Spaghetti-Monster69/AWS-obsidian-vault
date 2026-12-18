---
type: concept
certifications: [SAA-C03]
services: ["[[Amazon DynamoDB]]", "[[Amazon ElastiCache]]"]
categories: []
status: learning
confidence:
---

# DAX vs ElastiCache

**Related:** [[Amazon DynamoDB]], [[Amazon ElastiCache]]

Two heavily tested in-memory caching solutions for high-performance reading.

- **DynamoDB Accelerator (DAX):** Fully managed, proprietary in-memory cache natively built for DynamoDB. Requires almost no application code changes (just swap the AWS SDK client). Only caches DynamoDB reads.
- **ElastiCache:** General-purpose caching (Redis/Memcached). Works with any database (RDS) or session state. Requires you to implement caching logic manually.

> [!TIP] Exam Spotting
> - "DynamoDB", "reduce read latency", "microsecond response times", "no application code changes" ➔ **DAX**.
> - "RDS/Aurora", "session data", "Redis features (leaderboards/pubsub)" ➔ **ElastiCache**.