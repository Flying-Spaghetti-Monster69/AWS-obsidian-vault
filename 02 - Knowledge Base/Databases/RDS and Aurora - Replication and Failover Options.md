---
type: concept
certifications: []
services: ["[[Amazon Aurora]]", "[[Amazon RDS]]"]
categories: []
related: ["[[Amazon RDS & Aurora - Multi-AZ vs. Read Replicas vs. Global Database]]"]
status: learning
confidence:
---

**Related:**
**Quizzes Related:**
**Categories:**

☁️ **Mental Model:**

- **Multi-AZ (Standard):** Your emergency backup generator for when the power goes out.
    
- **Multi-AZ DB Cluster:** Having _two_ backup generators that also run the lights in the store while you wait for an outage.
    
- **Read Replicas:** Extra checkout lanes to handle a rush of customers.
    
- **Aurora Replicas:** Cashiers who all share the exact same cash register drawer, making them incredibly fast and able to instantly take over as the manager.
    
- **Aurora Global Database:** Franchising your store worldwide so everyone gets local service.
    
- **Cross-Region Snapshots:** Mailing a daily photo of your inventory to a secure vault in another state.
    
- **AWS DMS (Change Data Capture):** A live conveyor belt shipping copies of every receipt to a massive offsite warehouse (Redshift/Data Lake) for analysis.

🧠 **The Concept** When running relational databases in AWS, you generally face problems around High Availability (DR), Performance (Scaling), and Data Delivery. AWS provides distinct mechanisms to solve these issues:

- **Multi-AZ (Standard):** Solves the Availability problem. Creates a _Synchronous_ standby copy of your database in another Availability Zone. If the primary fails, RDS performs an _Automatic Failover_ to the standby.
    
- **Multi-AZ DB Cluster:** Solves Availability + Read Scaling. Deploys one primary and _two readable standbys_ across three AZs. Uses synchronous replication, offers much faster failover (<35 seconds), and lets you query the standbys.
    
- **Read Replicas (Standard RDS):** Solves the Performance problem. Creates _Asynchronous_ read-only copies of your primary database. You route heavy reporting queries here to take the load off your primary.
    
- **Cross-Region Read Replicas:** Extends standard replicas to another AWS Region. Provides manual cross-region disaster recovery and lowers read latency for global users.
    
- **Aurora Replicas:** Solves Performance + Availability natively. Compute and storage are decoupled. Replicas (up to 15) point to the _same shared storage volume_ as the primary (single-digit ms lag) and serve as automated failover targets.
    
- **Aurora Global Database:** Solves the Global Scaling & Cross-Region DR problem. Spans multiple AWS regions, enabling fast local reads and massive DR capabilities with minimal data loss.
    
- **Cross-Region Snapshots:** Solves budget-friendly DR. Automates copying database backups to a secondary region.
    
- **AWS DMS / Change Data Capture (CDC):** Solves Data Processing/Delivery. Continuously replicates database changes to separate analytics engines (like Redshift or S3) without bogging down the transactional DB.
    

Fragmento de código

``` mermaid
graph TD
    App[Application] -->|Writes & Primary Reads| Primary[(Primary DB Instance <br> AZ-A)]

    subgraph "High Availability & Standbys"
    Primary -->|Synchronous <br> Standard Multi-AZ| Standby[(Hidden Standby <br> AZ-B)]
    Standby -.->|Automatic Failover| Primary
    
    Primary -->|Synchronous <br> Multi-AZ Cluster| ReadStandby1[(Readable Standby <br> AZ-B)]
    Primary -->|Synchronous <br> Multi-AZ Cluster| ReadStandby2[(Readable Standby <br> AZ-C)]
    end

    subgraph "Performance Read Replicas"
    Primary -.->|Asynchronous <br> Eventual Consistency| RR1[(Read Replica 1 <br> Same Region)]
    Primary -.->|Asynchronous| RR2[(Read Replica 2 <br> Cross-Region)]
    end

    subgraph "Data Processing / Delivery"
    Primary -.->|DMS / CDC Continuous Stream| DW[(Data Warehouse <br> Redshift/S3)]
    Primary -.->|Automated Snapshots| Vault[(Cross-Region Backup Vault)]
    end

    App -->|Reads Only| RR1
    App -->|Reads Only| RR2
    App -->|Reads Only| ReadStandby1
```

📊 **Feature Comparison**

| Feature                       | Primary Goal                         | Replication                   | Failover                      | Accessibility                           |
| ----------------------------- | ------------------------------------ | ----------------------------- | ----------------------------- | --------------------------------------- |
| **Multi-AZ (Standard)**       | High Availability & DR (Same Region) | Synchronous                   | Automatic                     | Standby (Cannot read from it)           |
| **Multi-AZ DB Cluster**       | HA + Read Scaling (Same Region)      | Synchronous                   | Automatic (Faster, <35s)      | Active (Readable standbys)              |
| **Read Replicas (RDS)**       | Read Scaling                         | Asynchronous                  | Manual (Must promote replica) | Active (Read-only)                      |
| **Cross-Region RDS Replicas** | Cross-Region DR & Global Reads       | Asynchronous                  | Manual                        | Active (Read-only)                      |
| **Aurora Replicas**           | Read Scaling + HA                    | Shared Storage (Sub-ms lag)   | Automatic                     | Active (Read-only, up to 15)            |
| **Aurora Global Database**    | Cross-Region DR & Global Reads       | Asynchronous (Sub-second lag) | Manual or Managed Planned     | Active (Read-only in secondary regions) |
| **Cross-Region Snapshots**    | Budget Cross-Region DR               | Snapshot Copy (Batched)       | Manual Restore                | Offline (Must be restored to read)      |



🚀 **When to Use It (Use Cases)**

- **Use Case 1: Multi-AZ for Production Reliability:** Your application is mission-critical. If an AZ goes down, the database must remain online. Multi-AZ ensures the DNS endpoint automatically points to the standby within 1-2 minutes.
    
- **Use Case 2: Read Replicas for Heavy Reporting:** The marketing team runs massive BI reports that consume 90% of the database CPU. You create a Read Replica specifically for the BI tool to query, isolating the read traffic from shoppers.
    
- **Use Case 3: Aurora Global Database for Global Expansion:** You deploy a globally popular app. Users in the EU and US both need millisecond latency. If `us-east-1` fails, you promote `eu-central-1` to primary in under a minute with virtually zero data loss.
    
- **Use Case 4: Multi-AZ DB Cluster for Fast Failover & Optimization:** You need high availability but want to utilize your backup instances to serve read traffic, and you require failover to happen in under 35 seconds.
    
- **Use Case 5: Budget DR via Snapshots:** Your company has a compliance requirement to store backups in a secondary region, but a tight budget and an RTO/RPO tolerance of several hours.
    
- **Use Case 6: DMS for Analytics:** You need to analyze transactional data in real-time using Amazon Redshift without impacting your RDS instance's performance.
    

🎯 **Exam "Trigger" Keywords**

- "Automatic failover" or "Synchronous replication" → **Multi-AZ**
    
- "High availability with faster failover" or "Readable standbys" → **Multi-AZ DB Cluster**
    
- "Reporting workloads" or "Offload read traffic" → **Read Replicas**
    
- "Millisecond replica lag" or "Auto-scaling read replicas that are also failover targets" → **Aurora Replicas**
    
- "Cross-region disaster recovery for standard RDS" → **Cross-Region Read Replica**
    
- "Cross-region disaster recovery with sub-second RPO" → **Aurora Global Database**
    
- "Most cost-effective cross-region disaster recovery" → **Cross-Region Snapshots**
    
- "Continuous replication to Redshift" or "Change Data Capture (CDC)" → **AWS DMS**
    

⚠️ **Spotting The "Trap" / Distractor**

- **Trap 1: Standard Multi-AZ vs. Read Replicas:** Standard Multi-AZ instances _cannot_ be used to serve read traffic; they are strictly warm standbys. Read Replicas serve traffic, but do not automatically failover. _(Exception: Multi-AZ DB Cluster blends both)._
    
- **Trap 2: RDS Replicas vs. Aurora Replicas:** If a question asks for _automatic_ failover to a replica, standard RDS Read Replicas are the wrong answer (they require manual promotion). Aurora Replicas are the correct answer (they automatically promote).
    
- **Trap 3: Cross-Region Replicas vs. Snapshots:** If the scenario mentions strict RTO/RPO (seconds/minutes), choose Replicas or Global DB. If it mentions "most cost-effective" and flexible RTO/RPO, choose Snapshots.
    

💰 **Cost & Performance Note**

- **Multi-AZ (Standard):** Doubles your compute and storage costs.
    
- **Multi-AZ DB Cluster:** Expensive; you pay for 1 primary and 2 standby instances (3 total).
    
- **Read Replicas:** Billed as full DB instances.
    
- **Aurora Global Database:** Charges for cross-region replication I/O in addition to instance costs.
    
- **Snapshots:** The cheapest option. You only pay for S3 storage costs for the backups.
    
- _Tip:_ To save money in non-production environments (Dev/Test), disable Multi-AZ and rely on automated snapshots for recovery instead.