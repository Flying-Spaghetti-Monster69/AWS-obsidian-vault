---
type: concept
certifications: [SAA-C03]
services: ["[[Amazon EC2]]", "[[Amazon EC2 Auto Scaling]]", "[[AWS ELB]]"]
categories: ["[[High Availability]]", "[[Legacy Applications]]"]
related_exams: ["[[SAA-C03 - Udemy - Maarek - Practice Exam 06]]"]
status: learning
confidence:
---

**Related:** [[Amazon EC2]], [[Amazon EC2 Auto Scaling]], [[AWS ELB]]
**Quizzes Related:** [[SAA-C03 - Udemy - Maarek - Practice Exam 06]]
**Categories:** [[High Availability]], [[Legacy Applications]]
## ☁️ Mental Model: 

A Multi-AZ setup is like having a backup power generator in a completely different city; if a blackout hits one location, your business keeps running without waiting for a mechanic to fix the first one.

## 🧠 The Concept

When migrating legacy applications to the cloud that are ==tightly coupled to their host operating systems== and cannot be containerized, you must achieve High Availability (HA) using core EC2 infrastructure.

The most robust way to ensure fault tolerance is to deploy instances across ==multiple Availability Zones (AZs)== and place a Load Balancer (like an NLB) in front of them. If one AZ experiences an outage, the Load Balancer instantly detects health check failures and routes all traffic to the healthy instance in the surviving AZ.

**The Mistake Explained:** Relying on an Auto Scaling Group (ASG) with a `min=1` and `max=1` capacity provides _self-healing_ (replacing a dead instance), but it ==does not provide fault tolerance or High Availability==. If the underlying AZ goes down, the single instance goes down, and the application is offline until the AZ recovers or the ASG provisions a new instance elsewhere (which involves downtime).

``` mermaid
graph TD
    Client((Client)) --> NLB{Network Load Balancer}
    
    subgraph Multi-AZ HA Architecture
        NLB -->|Traffic| AZ1[EC2 Instance - AZ A]
        NLB -.->|Failover Traffic| AZ2[EC2 Instance - AZ B]
    end

    subgraph Single-AZ Trap ASG Min/Max 1
        TrapASG[ASG: Min=1, Max=1] --> SingleEC2[Single EC2 - AZ A]
        style SingleEC2 fill:#f99,stroke:#333,stroke-width:2px
    end
    
    classDef healthy fill:#d4edda,stroke:#28a745
    class AZ1,AZ2 healthy
```

## 🚀 When to Use It (Use Cases)

- **"Lift and Shift" Migrations:** Moving legacy applications that cannot be re-architected or containerized into Docker/Fargate.
    
- **Active-Active or Active-Passive HA:** Applications requiring seamless failover without manual intervention.
  
> [!TIP] Exam "Trigger" Keywords 🎯 
> **"Cannot be modified" or "software constraints"** → Points to raw EC2 instances (AMIs), ruling out Fargate/ECS or serverless refactoring.
> 
> **"High availability and fault tolerance"** → Points directly to multi-AZ deployments (at least 2 instances in 2 different AZs).
> 
> **"Real-time health checks for automatic traffic redirection"** → Points to using an Application Load Balancer (ALB) or Network Load Balancer (NLB) rather than DNS-based failover alone.

> [!WARNING] Spotting The "Trap" / Distractor ⚠️ 
> **Don't confuse with:** Auto Scaling Group with Min=1, Max=1
> 
> **The Difference:** An ASG of 1 instance only guarantees _one instance is running somewhere_, but it represents a Single Point of Failure (SPOF). During an AZ failure, the app goes down. Multi-AZ with >= 2 instances provides true HA.
> 
> **Don't confuse with:** Amazon ECS with AWS Fargate
> 
> **The Difference:** Fargate requires containerization (Docker). If the exam specifies "cannot be containerized/modified," Fargate is an invalid distractor.

## 💰 Cost & Performance Note

Running two instances continuously in a Multi-AZ setup doubles your compute cost compared to a single instance, but it is the required "insurance premium" for true High Availability. Using an NLB provides ultra-low latency and handles millions of requests per second efficiently compared to ALBs for TCP/UDP traffic.