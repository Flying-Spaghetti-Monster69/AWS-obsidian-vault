---
type: concept
certifications: [SAA-C03]
services: ["[[Amazon EBS]]"]
categories: ["[[Cost Optimization]]", "[[High Performance]]"]
related_exams: ["[[SAA-C03 - Udemy - Maarek - Practice Exam 03]]"]
status: learning
confidence:
---

**Related:** [[Amazon EBS]]
**Quizzes Related:** [[SAA-C03 - Udemy - Maarek - Practice Exam 03]]
**Categories:** [[Cost Optimization]], [[High Performance]]
## ☁️ Mental Model:

Choosing an EBS volume is like renting a vehicle for your data: **==io1/io2==** are Formula 1 cars for high-speed, constant racing (high IOPS), **==gp2/gp3==** are reliable daily commuter sedans, **==st1==** is a massive freight train for heavy cargo (high throughput), and **==sc1==** is a slow-moving moving van for long-term storage.

## 🧠 The Concept

When running databases on EC2, you are fundamentally constrained by either **IOPS** (Input/Output Operations Per Second) or **Throughput** (Megabytes per second).

- **The Problem:** Transactional databases (like NoSQL for real-time tracking) perform thousands of tiny, rapid read/write operations per second. If your storage can't handle the sheer _volume_ of these operations, the database queues them, causing massive latency.
    
- **The Solution:** Solid State Drives (SSDs) are built for rapid, random I/O. However, even standard General Purpose SSDs (`gp2` or `gp3`) hit a hard ceiling at ==16,000 IOPS== per volume. When a workload demands 25,000 IOPS—like your real-time vehicle tracking NoSQL database—you must upgrade to **Provisioned IOPS SSDs (`io1` or `io2`)**, which allow you to dial in exact, guaranteed performance up to 64,000 IOPS per volume.

### Decision Flow

``` mermaid
graph TD
    A[EC2 Database Workload] --> B{Requires > 16,000 IOPS?}
    B -- Yes --> C[==Provisioned IOPS SSD io1 / io2==]
    B -- No --> D{Is it a transactional DB?}
    D -- Yes --> E[==General Purpose SSD gp2 / gp3==]
    D -- No --> F{Large, sequential streaming data?}
    F -- Yes --> G{Frequently accessed?}
    G -- Yes --> H[==Throughput Optimized HDD st1==]
    G -- No --> I[==Cold HDD sc1==]
```

## 🚀 When to Use It (Use Cases)

- **Provisioned IOPS SSD (io1/io2):** Mission-critical transactional databases (NoSQL, Oracle, SQL Server) requiring sustained IOPS performance, specifically when exceeding 16,000 IOPS or needing up to 1,000 MB/s of throughput.
    
- **General Purpose SSD (gp2/gp3):** System boot volumes, virtual desktops, low-latency interactive apps, and dev/test environments. (Max 16,000 IOPS).
    
- **Throughput Optimized HDD (st1):** Big data streaming, data warehouses, log processing, MapReduce, and Kafka. Focused on MB/s rather than IOPS. (Max 500 IOPS).
    
- **Cold HDD (sc1):** Archival data, file servers where data is rarely accessed but needs to be kept cheap. (Max 250 IOPS).

### Quick Comparison Table

|Volume Type|Backing Storage|Use Case Focus|Max IOPS / Volume|
|---|---|---|---|
|**io1 / io2**|SSD|Critical DBs, Highest IOPS|==64,000==|
|**gp2 / gp3**|SSD|Balance of price/performance|==16,000==|
|**st1**|HDD|High throughput (MB/s), Big Data|==500==|
|**sc1**|HDD|Cold data, lowest cost|==250==|

Exportar a Hojas de cálculo

> [!TIP] Exam "Trigger" Keywords 🎯 
> **"Greater than 16,000 IOPS" or "25,000 IOPS"** → Points directly to **io1/io2**. `gp2` physically cannot go this high.
> 
> **"Mission-critical NoSQL/Relational DB requiring consistent baseline performance"** → Points to **io1/io2** because you _provision_ and guarantee the exact speed you need.
> 
> **"MapReduce, Kafka, or Data Warehouse"** → Points to **st1** because these workloads care about moving massive blocks of data sequentially (Throughput), not tiny rapid transactions (IOPS).

> [!WARNING] Spotting The "Trap" / Distractor ⚠️
>  **Don't confuse with:** General Purpose SSD (`gp2`)
> 
> **The Difference:** The exam loves to test if you know the exact IOPS limits. `gp2` is the default go-to for most DBs, so it feels like a safe answer. But the moment the prompt mentions a number higher than **16,000 IOPS**, `gp2` becomes a distractor.
> 
> **Don't confuse with:** Throughput Optimized HDD (`st1`)
> 
> **The Difference:** The prompt mentioned "throughput-intensive", which might trick you into picking `st1`. However, the prompt _also_ explicitly stated a requirement of 25,000 IOPS. HDDs (`st1`, `sc1`) cap out at 500 IOPS and 250 IOPS respectively.

## 💰 Cost & Performance Note

**Provisioned IOPS (`io1`/`io2`) is the most expensive EBS volume type.** You are billed not just for the storage capacity (GBs), but also for the provisioned IOPS you configure, regardless of whether you actually use them. Always use `gp3` to save money unless your metrics strictly prove you need more than 16,000 IOPS or require a latency guarantee under 1 millisecond.