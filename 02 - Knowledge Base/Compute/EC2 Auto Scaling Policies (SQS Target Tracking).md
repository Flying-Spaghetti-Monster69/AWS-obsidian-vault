---
type: concept
certifications: [SAA-C03]
services: ["[[Amazon SQS]]", "[[Amazon EC2]]", "[[Amazon EC2 Auto Scaling]]"]
categories: ["[[Operational Excellence]]", "[[High Availability]]", "[[Decoupling Systems]]", "[[Unpredictable Traffic]]"]
related_exams: ["[[SAA-C03 - Udemy - Maarek - Practice Exam 03]]"]
status: learning
confidence:
---

**Related:** [[Amazon SQS]], [[Amazon EC2]] [[Amazon EC2 Auto Scaling]]
**Quizzes Related:** [[SAA-C03 - Udemy - Maarek - Practice Exam 03]]
**Categories:** [[Operational Excellence]], [[High Availability]], [[Decoupling Systems]], [[Unpredictable Traffic]]
## ☁️ Mental Model:

Target Tracking with SQS is like a ==restaurant manager== who constantly calculates exactly how many tickets are waiting per chef, instantly calling in the precise number of backup cooks needed to keep the wait time under five minutes, rather than just blindly hiring one cook every time the ticket machine beeps.

## 🧠 The Concept

When processing messages from an Amazon SQS queue using an EC2 Auto Scaling Group (ASG), sudden spikes in traffic can easily overwhelm your instances. The problem is that scaling based _only_ on the total number of SQS messages (`ApproximateNumberOfMessagesVisible`) doesn't accurately reflect your fleet's actual workload capacity.

The ideal solution is a ==Target Tracking Scaling Policy== using a custom metric called ==Backlog Per Instance==.

**How it works:**

1. Calculate the backlog: `ApproximateNumberOfMessages` / `InService instances`.
    
2. Define an "acceptable backlog" based on processing time and max latency. (e.g., If a message takes 0.1s to process and max acceptable latency is 10s, your target backlog is 100).
    
3. The Target Tracking policy dynamically calculates and provisions the ==exact number of instances== required to maintain that proportion.

``` mermaid
flowchart TD
    A[Sudden Spike in Orders] --> B[(SQS Queue)]
    B -->|ApproximateNumberOfMessages| C{CloudWatch Metric Math}
    D[EC2 ASG InService Instances] -->|Current Fleet Size| C
    C -->|Calculates: Backlog Per Instance| E[Target Tracking Policy]
    E -->|Maintains Target Proportion| F[Dynamically Scales Out Exact EC2s Needed]
    F --> D
```

| **Scaling Policy**        | **How it Works**                                                                                                                               | **Best For / Use Case**                                                                                                     | **Why it Failed in this Scenario ⚠️**                                                                                                                   |
| ------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **==Target Tracking==**   | Dynamically calculates and adds the exact number of instances needed to maintain a specific target metric (e.g., backlog per instance).        | **Unpredictable, sudden spikes.** Applications where capacity needs to scale proportionally to the workload.                | **(Correct Answer)** It calculates the exact capacity needed instantly, handling the sudden surge efficiently.                                          |
| **==Step Scaling==**      | Adds/removes capacity in predefined "chunks" or steps based on the size of the alarm breach (e.g., +2 instances if queue > 100, +5 if > 1000). | **Workloads with variable but somewhat tiered traffic changes** where you want more aggressive scaling for larger breaches. | It only ==approximates== the needed capacity based on your rigid steps, making it less efficient than Target Tracking's exact math.                     |
| **==Simple Scaling==**    | Increases/decreases capacity based on a single alarm, then ==locks down during a Cooldown Period== before it can scale again.                  | Legacy applications, or workloads where it takes a very long time for new instances to boot up and stabilize.               | The ==cooldown period== prevents it from reacting quickly. It would pause after the first alarm, causing the application to crash under a sudden spike. |
| **==Scheduled Scaling==** | Scales capacity up or down based on a predefined date and time schedule.                                                                       | **Predictable traffic patterns.** (e.g., Scaling up every Friday at 5 PM for weekend traffic).                              | It is strictly time-based and ==cannot react to dynamic or unexpected traffic spikes== at all.                                                          |
## 🚀 When to Use It (Use Cases)

- **Decoupled Application Processing:** Worker-tier EC2 instances reading asynchronous tasks (like video processing or order fulfillment) from SQS.
    
- **Unpredictable Spiky Traffic:** Environments where order volume can surge instantly and you need immediate, mathematically proportional fleet scaling.
    
- **Strict Latency SLA Management:** When you have a strict requirement that no SQS message sits in the queue longer than _X_ seconds.

> [!TIP] Exam "Trigger" Keywords 🎯 
> **"Sudden spike" + SQS** → Target Tracking with a custom metric (Backlog per instance).
> 
> **"Maintain a specific metric level"** → Target Tracking (it tracks a target!).
> 
> **"Predictable traffic patterns" (e.g., every Wednesday)** → Scheduled Scaling.

> [!WARNING] Spotting The "Trap" / Distractor ⚠️
>  **Your Mistake:** You chose **Simple Scaling**. **The Problem with Simple Scaling:** Simple scaling initiates a scaling activity and then ==locks down during a Cooldown Period==. It waits for the new instance to spin up, pass health checks, and cool down before it can react to the alarm again. It is utterly incapable of handling _sudden, massive spikes_ because it pauses between scaling actions.
> 
> **Don't confuse with:** **Step Scaling**. **The Difference:** Step Scaling works in predefined chunks or "steps" (e.g., "if queue > 1000, add 2 instances; if > 5000, add 5"). It is a rigid approximation. Target Tracking is mathematically dynamic and will add the exact number of instances needed (e.g., adds exactly 17 instances) to return to your target backlog.

## 💰 Cost & Performance Note

**Target Tracking is highly cost-optimized.** Because it scales _exactly_ proportionally to the backlog per instance, it prevents the over-provisioning that often happens with Step Scaling's rigid tiers, and prevents the under-provisioning (and resulting performance bottlenecks) that happens during Simple Scaling's cooldown periods.