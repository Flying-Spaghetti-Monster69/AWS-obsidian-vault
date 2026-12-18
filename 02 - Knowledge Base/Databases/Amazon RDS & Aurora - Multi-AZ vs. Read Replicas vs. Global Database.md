---
type: concept
certifications: []
services: ["[[Amazon RDS]]", "[[Amazon Aurora]]"]
categories: ["[[High Performance]]", "[[High Availability]]"]
status: learning
confidence:
---

**Related:** [[Amazon RDS]], [[Amazon Aurora]]
**Categories:** [[High Performance]] [[High Availability]]
## ☁️ Mental Model: 

Multi-AZ is your emergency backup generator for when the power goes out, Read Replicas are extra checkout lanes to handle a rush of customers, and a Global Database is franchising your store worldwide so everyone gets local service.

## 🧠 The Concept

When running relational databases in AWS, you generally face two major problems: keeping the database online during an outage (==High Availability / DR==) and preventing the database from crashing under the weight of too many read requests (==Performance / Scaling==). AWS provides distinct mechanisms to solve these issues:

1. **Multi-AZ**: Solves the _Availability_ problem. It creates a ==Synchronous== standby copy of your database in another Availability Zone. If the primary instance fails, RDS performs an ==Automatic Failover== to the standby.
    
2. **Read Replicas**: Solves the _Performance_ problem. It creates ==Asynchronous== read-only copies of your primary database. You route your heavy reporting queries to these replicas to take the load off your primary instance. ==For replication to operate effectively, each read replica should have the same amount of compute and storage resources as the source database instance. If you scale the source database instance, also scale the read replicas.==
    
3. **Aurora Global Database**: Solves the _Global Scaling & Cross-Region DR_ problem. It spans multiple AWS regions, enabling fast local reads for global users and massive disaster recovery capabilities with minimal data loss.

``` mermaid
graph TD
    App[Application] -->|Writes & Primary Reads| Primary[(Primary DB Instance <br> AZ-A)]

    subgraph "High Availability (Multi-AZ)"
    Primary -->|Synchronous Replication <br> No Data Loss| Standby[(Standby DB <br> AZ-B)]
    Standby -.->|Automatic Failover| Primary
    end

    subgraph "Performance (Read Replicas)"
    Primary -.->|Asynchronous Replication <br> Eventual Consistency| RR1[(Read Replica 1 <br> AZ-A/B)]
    Primary -.->|Asynchronous Replication| RR2[(Read Replica 2 <br> Cross-Region)]
    App -->|Reads Only| RR1
    App -->|Reads Only| RR2
    end
```

### Feature Comparison

| Feature           | Multi-AZ (Standard)                  | Read Replicas                 | Aurora Global Database                  |
| ----------------- | ------------------------------------ | ----------------------------- | --------------------------------------- |
| **Primary Goal**  | High Availability & DR (Same Region) | Read Scaling                  | Cross-Region DR & Global Reads          |
| **Replication**   | ==Synchronous==                      | ==Asynchronous==              | ==Asynchronous== (Sub-second lag)       |
| **Failover**      | ==Automatic==                        | Manual (Must promote replica) | Manual or Managed Planned Failover      |
| **Accessibility** | Standby (Cannot read from it)        | Active (Read-only)            | Active (Read-only in secondary regions) |

## 🚀 When to Use It (Use Cases)

**Use Case 1: Multi-AZ for Production Reliability** Your application is mission-critical. If an AWS Availability Zone goes down, or if the underlying EC2 instance hosting your database requires maintenance, the database must remain online without manual intervention. Multi-AZ ensures the DNS endpoint automatically points to the standby within 1-2 minutes.

**Use Case 2: Read Replicas for Heavy Reporting Workloads** Your e-commerce application is running perfectly, but the marketing team runs massive BI reports every afternoon that consume 90% of the database CPU, causing timeouts for regular shoppers. You create a Read Replica specifically for the BI tool to query, isolating the read traffic.

**Use Case 3: Aurora Global Database for Global Expansion & Sub-Second RPO** You are launching a globally popular mobile game. Users in Europe and users in the US both need single-digit millisecond latency when fetching their profile data. You deploy an Aurora Global Database with the primary region in `us-east-1` and a secondary region in `eu-central-1`. If `us-east-1` goes down entirely, you can promote the European region to primary in under a minute with virtually zero data loss.

> [!TIP] Exam "Trigger" Keywords 🎯 **"Automatic failover"** or **"Synchronous replication"** → ==Multi-AZ==
> 
> **"High availability within a single region"** → ==Multi-AZ==
> 
> **"Reporting workloads"** or **"Offload read traffic"** → ==Read Replicas==
> 
> **"Asynchronous replication"** → ==Read Replicas==
> 
> **"Cross-region disaster recovery with sub-second RPO"** → ==Aurora Global Database==
> 
> **"Single-digit latency for global users"** → ==Aurora Global Database==

> [!WARNING] Spotting The "Trap" / Distractor ⚠️
>  **Don't confuse with:** Multi-AZ vs. Read Replicas
> 
> **The Difference:** Standard Multi-AZ instances _cannot_ be used to serve read traffic; they are strictly a warm standby waiting for a failure. Read Replicas _can_ be used for traffic, but they do _not_ automatically fail over if the primary database dies. (Note: AWS now offers an "Active-Active Multi-AZ DB Cluster" option that blends these, but standard RDS Multi-AZ remains strictly standby).

## 💰 Cost & Performance Note

**Multi-AZ essentially doubles your compute and storage costs** because you are paying for an identical hidden instance. **Read Replicas** also bill as full DB instances. **Aurora Global Database** charges for cross-region replication I/O in addition to the instance costs. To save money in non-production environments (Dev/Test), disable Multi-AZ and rely on automated snapshots for recovery instead.