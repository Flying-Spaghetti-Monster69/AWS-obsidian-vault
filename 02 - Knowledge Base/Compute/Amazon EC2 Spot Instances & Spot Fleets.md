---
type: concept
certifications: [SAA-C03]
services: ["[[Amazon EC2]]"]
categories: ["[[Cost Optimization]]", "[[Operational Excellence]]"]
related_exams: ["[[SAA-C03 - Udemy - Maarek - Practice Exam 03]]"]
status: learning
confidence:
---

**Related:** [[Amazon EC2]]
**Quizzes Related:** [[SAA-C03 - Udemy - Maarek - Practice Exam 03]]
**Categories:** [[Cost Optimization]], [[Operational Excellence]]
## ☁️ Mental Model:

EC2 Spot Instances are like ==flying standby on an airplane==: you get a massive discount for taking an empty seat, but if a full-paying customer suddenly needs it, you will be bumped (interrupted) with very little warning.

## 🧠 The Concept

Amazon has massive amounts of unused compute capacity sitting idle in their data centers. To recoup costs, they offer this spare capacity as **Spot Instances** at steep discounts (up to 90% off On-Demand prices). The "catch" is that AWS can reclaim this capacity at any time with a 2-minute warning. Therefore, this is the perfect solution for the **Problem** of running expensive, fault-tolerant, or stateless workloads (like nightly batch processing) on a budget.

There are two primary ways to request Spot capacity:

1. **One-time Request:** AWS provisions the instance. If it gets interrupted, the request is finished.
    
2. **Persistent Request:** AWS provisions the instance. If the instance is interrupted, the ==request opens again== and AWS tries to provision a new instance when capacity is available.   

To manage at scale, you use a **Spot Fleet**. A Spot Fleet is a collection of instances that automatically attempts to ==maintain your target capacity==. If a Spot Instance in your fleet is terminated by AWS, the fleet automatically launches a replacement **with a spot or on-demand instance**.

``` mermaid
graph TD
    A[Create Persistent Spot Request] --> B(Spot Instance Running)
    B -- AWS reclaims capacity --> C[Instance Interrupted]
    C --> D{Is Request Persistent?}
    D -- Yes --> E[Request Opens Again]
    E --> F(New Instance Launched when capacity allows)
    D -- No --> G[Request Ends]
    
    B -- User Cancels Request --> H[Request Cancelled]
    H --> I[Instance REMAINS RUNNING]
    I -. User must manually terminate .-> J(Instance Terminated)
```

## 🚀 When to Use It (Use Cases)

- **Nightly Batch Jobs / Data Processing:** Jobs that can be paused and resumed without data corruption.
    
- **Stateless Web Servers:** Web tiers placed behind an Elastic Load Balancer (ELB) that can scale in and out gracefully.
    
- **CI/CD Pipelines:** Running automated tests where a sudden termination just means the test runs again later.
    
- **High Performance Computing (HPC) & Big Data:** Running Hadoop or Spark clusters where worker nodes can easily be replaced.

> [!TIP] Exam "Trigger" Keywords 🎯 
> **"Cost optimization for batch jobs"** → Points to Spot Instances because batch jobs are typically fault-tolerant and flexible on completion time.
> 
> **"Maintain target capacity across multiple instance types at lowest cost"** → Points to Spot Fleet, as it automatically replaces terminated instances and can span multiple capacity pools.
> 
> **"Workload can survive interruptions"** → Always points to Spot Instances over On-Demand or Reserved Instances.

> [!WARNING] Spotting The "Trap" / Distractor ⚠️
>  **Don't confuse:** Canceling a Spot Request vs. Terminating a Spot Instance.
> 
> **The Difference:** Canceling an active Spot request ==does not terminate the associated instance==. The instance will keep running (and billing you!) until you manually terminate it. Furthermore, if you want to completely shut down a persistent request, you must ==cancel the request first==, and _then_ terminate the instances. If you terminate the instance first, the persistent request will just automatically spin up a new one!
> 
> **Secondary Trap:** If your request is persistent and _you_ manually stop the instance, the request does _not_ immediately open to replace it. It waits patiently until you start that specific instance again.

## 💰 Cost & Performance Note

Spot Instances are the ultimate cost-saving tool in AWS (offering up to 90% savings compared to On-Demand). However, they guarantee **zero performance stability** regarding uptime. Never put a database or a single-point-of-failure critical application on a Spot Instance.