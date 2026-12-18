---
type: concept
certifications: [SAA-C03]
services: ["[[Amazon ElastiCache]]"]
categories: ["[[Low Latency]]", "[[High Performance]]"]
related_exams: ["[[SAA-C03 - Udemy - Maarek - Practice Exam 05]]"]
status: learning
confidence:
---

**Related:** [[Amazon ElastiCache]]
**Quizzes Related:** [[SAA-C03 - Udemy - Maarek - Practice Exam 05]]
**Categories:** [[Low Latency]], [[High Performance]]

☁️ **Mental Model:** Amazon ElastiCache is like a high-speed, short-term memory desk for your database. **Memcached** is a simple pad of sticky notes (fast, flat, simple key-value), while **Redis** is a smart, organized filing cabinet that understands maps, lists, leaderboards, and relationships.

**tl;dr:** **redis** == more expensive but with more features and for more complex data structures, **memcached** == cheaper and multi-threaded but simpler
### 🧠 The Concept

Relational databases (like RDS or Aurora) store data on disk, which introduces latency when querying the same data repeatedly. ElastiCache solves this by placing a blazing-fast, in-memory caching layer between your application and the database, dropping response times to sub-millisecond levels.

When choosing between ElastiCache engines, the decision comes down to **data complexity**:

- **Memcached** is pure, simple, volatile key-value caching. It is multi-threaded but lacks persistence or advanced data types.
    
- **Redis** (Remote Dictionary Server) is a feature-rich data structure server. It supports Multi-AZ failover, backups, and complex data types like sorted sets (leaderboards) and ==Geospatial indexes== (maps, distances).

### 📊 Engine Comparison

| Feature                | ElastiCache for Redis                                      | ElastiCache for Memcached         |
| ---------------------- | ---------------------------------------------------------- | --------------------------------- |
| **Data Types**         | ==Complex== (Strings, Lists, Sets, Hashes, **Geospatial**) | ==Simple== (Strings/Objects only) |
| **High Availability**  | Yes (Multi-AZ with Auto-Failover, Read Replicas)           | No (Nodes are independent)        |
| **Backup & Restore**   | Yes (Snapshots supported)                                  | No (Volatile memory only)         |
| **Threading**          | Single-threaded                                            | ==Multi-threaded==                |
| **Pub/Sub Capability** | Yes                                                        | No                                |

### 🚀 When to Use It (Use Cases)

- **Use Case 1 (Redis):** Ride-hailing or weather apps needing to calculate distances between coordinates (using ==Geospatial data==).
    
- **Use Case 2 (Redis):** Gaming applications requiring real-time scoring and ==Leaderboards== (using Sorted Sets).
    
- **Use Case 3 (Memcached):** Offloading heavy, identical read queries from an RDS database where data structure is extremely flat (e.g., storing pre-rendered HTML fragments) and you need multi-threaded node performance.

### Exam "Trigger" Keywords 🎯

- **"Geospatial", "Leaderboards", "Pub/Sub"** → Points to ==ElastiCache for Redis==.
    
- **"Multi-AZ", "Failover", "Persistent Cache"** → Points to ==ElastiCache for Redis==.
    
- **"Multi-threaded", "Simple key-value", "Scaling out horizontally easily"** → Points to ==ElastiCache for Memcached==.
    
- **"Relational Database"** → Points directly to the ElastiCache family (eliminates DAX).

### Spotting The "Trap" / Distractor ⚠️

- **Don't confuse with:** Amazon DynamoDB Accelerator (DAX)
    
- **The Difference:** This is a classic AWS trap! DAX is a purpose-built cache **exclusively for DynamoDB** (a NoSQL database). If the scenario mentions a ==Relational Database== (RDS, Aurora, PostgreSQL, MySQL), DAX is physically incompatible. You _must_ use ElastiCache.
    
- **Don't confuse with:** AWS Global Accelerator
    
- **The Difference:** Global Accelerator optimizes network routing via AWS edge locations to reduce global latency; it has absolutely nothing to do with database caching.


### 💰 Cost & Performance Note

Caching saves money by allowing you to downsize your primary relational database instance, as the cache absorbs the read-heavy traffic. However, ==Redis is generally more expensive to run at scale== than Memcached due to its replication, Multi-AZ overhead, and backup storage costs. Only pay for Redis if you need its advanced data structures or High Availability.

### Official AWS table comparison

| Feature                                          | Redis OSS/CE | Memcached |
| ------------------------------------------------ | ------------ | --------- |
| Sub-millisecond latency                          | Yes          | Yes       |
| Developer ease of use                            | Yes          | Yes       |
| Data partitioning                                | Yes          | Yes       |
| Support for a broad set of programming languages | Yes          | Yes       |
| Advanced data structures                         | Yes          | -         |
| Multithreaded architecture                       | -            | Yes       |
| Snapshots                                        | Yes          | -         |
| Replication                                      | Yes          | -         |
| Transactions                                     | Yes          | -         |
| Pub/Sub                                          | Yes          | -         |
| Lua scripting                                    | Yes          | -         |
| Geospatial support                               | Yes          | -         |


### Diagram
``` mermaid
graph TD
    A[Need a Database Cache?] --> B{What kind of Database?}
    B -->|DynamoDB / NoSQL| C[==DAX== DynamoDB Accelerator]
    B -->|Relational / RDS| D{Need Advanced Features?}
    D -->|Geospatial, Leaderboards, HA, Backups| E[==ElastiCache for Redis==]
    D -->|Simple Key-Value, Multi-threaded| F[==ElastiCache for Memcached==]
```
