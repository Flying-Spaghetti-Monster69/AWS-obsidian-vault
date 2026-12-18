---
type: concept
certifications: [SAA-C03]
services: ["[[Amazon SQS]]", "[[AWS Lambda]]", "[[Amazon ElastiCache]]", "[[Amazon Aurora]]", "[[Amazon RDS]]"]
categories: ["[[High Availability]]"]
related_exams: ["[[SAA-C03 - Udemy - Maarek - Practice Exam 01]]"]
status: learning
confidence:
---

**Related:** [[Amazon SQS]], [[AWS Lambda]], [[Amazon ElastiCache]], [[Amazon Aurora]], [[Amazon RDS]]
**Quizzes Related:** [[SAA-C03 - Udemy - Maarek - Practice Exam 01]]
**Categories:** [[High Availability]]

Amazon RDS Proxy is a fully managed, highly available database proxy for Amazon RDS and Amazon Aurora. Its main job is to sit between your application and your database to handle **connection pooling**.

Opening and closing database connections requires a lot of memory and CPU. Under heavy load (like a flash sale or thousands of Lambda functions firing at once), an application can exhaust connection limits and overwhelm the database.

**What it does:**
- **Connection Pooling:** Maintains a pool of established connections to the database and reuses them.
- **Surge Protection:** Safely queues (throttles) incoming connection requests instead of letting them overwhelm the database.
- **Faster Failover:** Reduces database failover times by up to 66%. Automatically routes traffic to the new standby.
- **Aurora timeouts during high-load scenarios.**

> [!TIP] Exam Spotting
> Look for: "connection pooling", "exhausted connections", "database timeouts during spikes", "minimize connection overhead", or "Lambda integrating with RDS/Aurora".
> Solution: Fix database connection issues without reengineering applications.

> [!WARNING] The Trap
> Do not confuse with caching! Use **RDS Proxy** when timing out due to *database connection saturation* (especially transactional writes). Use **ElastiCache** or **Read Replicas** only to offload *read-heavy* traffic. ElastiCache is volatile and not for durable writes.