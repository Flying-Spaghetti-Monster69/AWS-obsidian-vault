---
type: concept
certifications: [SAA-C03]
services: ["[[Amazon RDS]]", "[[Amazon Aurora]]"]
categories: []
status: learning
confidence:
---

# Amazon RDS: High Availability vs Scalability

**Related:** [[Amazon RDS]], [[Amazon Aurora]]

Understanding how to properly scale RDS features for Failover versus query Performance.

- **Multi-AZ:** Uses Synchronous replication. Used for High Availability (HA) & Disaster Recovery. Usually spans at least 2 AZs within a single region.
- **Read Replicas:** Uses Asynchronous replication. Used to scale out read-heavy workloads. Can be Cross-AZ or Cross-Region.

> [!TIP] Exam Spotting
> - "Synchronous replication", "automated failover", "disaster recovery" ➔ **Multi-AZ**.
> - "Asynchronous replication", "read-heavy", "offload reads" ➔ **Read Replicas**.

> [!WARNING] The Trap
> Do not use Read Replicas as your primary HA/DR strategy, and do not use Multi-AZ to improve your query performance!