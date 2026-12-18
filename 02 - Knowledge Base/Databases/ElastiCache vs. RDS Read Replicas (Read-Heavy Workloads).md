---
type: concept
certifications: [SAA-C03]
services: ["[[Amazon RDS]]", "[[Amazon ElastiCache]]"]
categories: []
related_exams: ["[[SAA-C03 - Udemy - Maarek - Practice Exam 04]]"]
status: learning
confidence:
---

**Related:** [[Amazon RDS]], [[Amazon ElastiCache]]
**Quizzes Related:** [[SAA-C03 - Udemy - Maarek - Practice Exam 04]]

☁️ **Mental Model:** ==ElastiCache== is like keeping the answers to frequently asked questions on a sticky note on your monitor for instant replies, while an ==RDS Read Replica== is like hiring an assistant to help you read through the full encyclopedia every time someone asks a complex question.

### 🧠 The Concept

When an Amazon RDS database is overwhelmed by read traffic, you generally have two ways to scale: **Caching** or **Replicas**.

The problem with just adding a Read Replica for a high-volume, repetitive workload (like gaming scores or leaderboards) is that the database engine still has to process every single query from disk/memory, compute the result, and send it back. This takes time (millisecond latency) and requires a large, expensive instance type to handle high throughput.

By placing **==Amazon ElastiCache== (Memcached or Redis)** in front of your RDS database, you store the results of those frequent queries in memory. The application checks the cache first. If the data is there (a "cache hit"), it returns it instantly with **sub-millisecond latency**. Because the cache intercepts 90%+ of the read traffic, the underlying RDS instance does a fraction of the work, allowing you to safely **==downsize the RDS instance==** and save money.

``` mermaid
graph TD
    App[Mobile App / Game Servers] -->|1 . Request Score| Cache{ElastiCache}
    Cache -->|2a. Cache Hit! <br/> Sub-millisecond return| App
    Cache -->|2b. Cache Miss | DB[(RDS Primary)]
    DB -->|3 . Return Data | Cache
    Cache -->|4 . Update Cache | Cache
    
    App -.->|Complex BI/Analytics Queries| RR[(RDS Read Replica)]
    DB -.->|Async Replication| RR
```

| **Feature / Criteria**             | **Amazon ElastiCache (Redis / Memcached)**                                                                                                                                                                                                                                                              | **Amazon RDS Read Replicas**                                                                                                                                                                                                                                                                                  |
| ---------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Core Architecture**              | In-memory, non-relational key-value store acting as a caching layer in front of the database.                                                                                                                                                                                                           | Disk-based (SSD), asynchronous replication of the primary relational database.                                                                                                                                                                                                                                |
| **Performance / Latency**          | Sub-millisecond (microseconds) response times.                                                                                                                                                                                                                                                          | Single-digit to double-digit milliseconds (disk/network bound).                                                                                                                                                                                                                                               |
| **Supported Query Types**          | Simple key lookups; no SQL support. Redis supports advanced data structures (Sets, Hashes, Sorted Sets).                                                                                                                                                                                                | Complex SQL queries, aggregations, JOINs, and full table scans.                                                                                                                                                                                                                                               |
| **Application Refactoring**        | **High:** Requires application code changes to implement caching strategies (e.g., Cache-Aside, Write-Through) and handle cache misses.                                                                                                                                                                 | **Low:** Application only needs to route read queries to the Read Replica's endpoint. No changes to SQL logic.                                                                                                                                                                                                |
| **Data Consistency**               | Cache invalidation can be complex. High risk of serving stale data if TTL or eviction policies are not perfectly tuned.                                                                                                                                                                                 | Eventual consistency. Subject to replication lag (usually milliseconds/seconds), but highly reliable structure.                                                                                                                                                                                               |
| **Ideal Use Case ("When to Use")** | - Repeated, identical queries with static or slowly changing results.<br><br>  <br><br>- Storing session state or temporary tokens.<br><br>  <br><br>- Real-time leaderboards, pub/sub, or geospatial data (Redis).<br><br>  <br><br>- Protecting the DB from extreme traffic spikes (thundering herd). | - Offloading heavy, long-running read queries from the primary DB.<br><br>  <br><br>- Running BI (Business Intelligence) or reporting tools.<br><br>  <br><br>- Complex analytical SQL queries.<br><br>  <br><br>- Read-scaling a monolithic relational database.                                             |
| **Pros**                           | - Unmatched read performance (sub-millisecond).<br><br>  <br><br>- Drastically reduces CPU/Memory load on the primary database.<br><br>  <br><br>- Highly scalable (sharding in Redis Cluster).<br><br>  <br><br>- Useful for non-DB tasks (session management).                                        | - No need to write custom caching logic.<br><br>  <br><br>- Supports full ACID relational semantics and complex SQL.<br><br>  <br><br>- **Disaster Recovery:** Replicas can be promoted to standalone primary instances if the main DB fails.<br><br>  <br><br>- Cross-Region replication available natively. |
| **Cons**                           | - "Cache Invalidation is hard" – synchronization with the source DB requires careful application-level management.<br><br>  <br><br>- "Cold Cache" problem upon restart or failover requires a warm-up period.<br><br>  <br><br>- Data loss is possible (especially Memcached) if nodes fail.           | - Still fundamentally bound by disk I/O limits compared to memory.<br><br>  <br><br>- Replication lag can cause users to read slightly outdated data right after a write.<br><br>  <br><br>- Provisioning full replica instances can be more expensive than spinning up a small cache layer.                  |
### 🚀 When to Use It (Use Cases)

- **ElastiCache (In-Memory Caching):**
    
    - **Gaming Leaderboards & Player Stats:** Data that is read constantly and needs ultra-low (sub-millisecond) latency.
        
    - **Session Store:** Keeping track of user login states or shopping carts across a fleet of stateless EC2 instances.
        
    - **Downsizing DBs:** When a primary database is over-provisioned purely to handle a flood of repetitive, identical read queries.
        
- **RDS Read Replicas (Database Replication):**
    
    - **BI & Analytics Reporting:** Running complex `JOIN` queries, aggregations, or heavy reports that would lock up or slow down the primary database.
        
    - **Cross-Region Read Scaling:** Serving global users static data from a database closer to their geographical location.
        
    - **Disaster Recovery (with promotion):** A Read Replica can be promoted to a standalone primary database if needed.
        

> [!TIP] Exam "Trigger" Keywords 🎯
> 
> - **"Sub-millisecond latency"** → Points directly to ==ElastiCache==. Relational databases generally operate in single-digit milliseconds, not sub-milliseconds.
>     
> - **"Downsize instance size" / "Not cost-effective"** → Points to ==ElastiCache==. Offloading simple reads to a cache removes the CPU/RAM burden from RDS, allowing you to shrink the expensive DB instance.
>     
> - **"Complex queries / Heavy reporting"** → Points to ==Read Replicas==. Caches store key-value pairs; they cannot compute SQL aggregations or complex joins.
>     

> [!WARNING] Spotting The "Trap" / Distractor ⚠️
> 
> **Don't confuse with:** RDS Read Replicas.
> 
> **The Difference:** Look at the _type_ of data being read. If the application is asking the same simple question millions of times ("What is Player A's score?"), use **ElastiCache**. If the application is asking different, complex questions ("What is the average score of all players grouped by region over the last 3 months?"), use a **Read Replica**.

### 💰 Cost & Performance Note

While spinning up an ElastiCache node does add a new line item to your AWS bill, it often leads to a massive net ==cost savings==. In-memory caches handle millions of operations per second at a fraction of the cost of a massive, heavily provisioned relational database instance. By implementing ElastiCache, you can drastically shrink your RDS footprint while simultaneously turbocharging your application's speed.