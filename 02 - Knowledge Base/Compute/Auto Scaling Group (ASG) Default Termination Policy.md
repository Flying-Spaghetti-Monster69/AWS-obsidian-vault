---
type: concept
certifications: [SAA-C03]
services: ["[[Amazon EC2]]"]
categories: ["[[Operational Excellence]]", "[[High Availability]]"]
related_exams: ["[[SAA-C03 - Skill Builder - Official Practice Exam]]"]
status: learning
confidence:
---

**Related:** [[Amazon EC2]]
**Quizzes Related:** [[SAA-C03 - Skill Builder - Official Practice Exam]]
**Categories:** [[Operational Excellence]], [[High Availability]]

## ☁️ Mental Model: 

The default termination policy is like balancing cargo on a two-hulled catamaran—when you need to throw weight overboard, you always take it from the heavier side first so the boat doesn't capsize.

## 🧠 The Concept

When an ASG scales in (removes instances), it needs a strict rulebook to decide _which_ specific instance to terminate. It doesn't just guess or pick at random; it prioritizes **==High Availability (HA)==**.

The #1 goal of the default policy is to ensure your instances remain evenly distributed across your Availability Zones to protect against data center outages.

Here is the exact **Order of Operations** AWS uses to choose the instance to terminate:

1. **==Balance Availability Zones== (The primary filter):** It first identifies the AZ with the _most_ instances and targets it.
    
2. **Oldest Launch Template/Configuration:** Within that targeted AZ, it looks for instances launched with older configurations to help phase them out.
    
3. **Closest to Next Billing Hour:** If instances are tied, it selects the one closest to its next billing hour (to maximize what you've already paid for).
    
4. **Random:** If still tied, it terminates at random.


``` mermaid
flowchart TD
    Start[Scale-In Triggered] --> Step1{1 . Are AZs unbalanced?}
    Step1 -- Yes --> TargetAZ[Target AZ with the MOST instances]
    Step1 -- No --> TargetAll[Evaluate all AZs equally]
    
    TargetAZ --> Step2
    TargetAll --> Step2
    
    Step2{2 . Oldest Launch Template?}
    Step2 -- Yes --> TargetLaunch[Target oldest template/config]
    Step2 -- No --> Step3
    TargetLaunch --> Step3
    
    Step3{3 . Multiple instances tie?}
    Step3 -- Yes --> TargetBilling[Target closest to next billing hour]
    Step3 -- No --> Kill[Terminate Instance]
    TargetBilling --> Step4
    
    Step4{4 . Still tied?}
    Step4 -- Yes --> Random[Terminate Randomly]
    Step4 -- No --> Kill
    
    Random --> Kill
```

## 🚀 When to Use It (Use Cases)

- **Maintaining High Availability:** By default, it ensures a scale-in event doesn't accidentally wipe out all of your instances in `us-east-1a` while leaving `us-east-1b` fully populated.
    
- **Passive Infrastructure Refresh:** By prioritizing older launch templates as its second criteria, the ASG naturally cycles out older AMIs and instance configurations during normal scale-in/scale-out events.

> [!TIP] Exam "Trigger" Keywords 🎯 
> `AZ-a has 4 instances, AZ-b has 3 instances` → **==Always points to AZ balancing==**. The ASG will target the heavier AZ-a first to bring the ratio back to an even 3:3. 
> `Default termination policy` → **Points to the specific sequence:** AZ Balance → Oldest Config → Next Billing Hour → Random.

> [!WARNING] Spotting The "Trap" / Distractor ⚠️ 
> **Don't confuse with:** The "Oldest Instance" custom termination policy or purely random termination.
> 
> **The Difference:** Exam distractors will try to trick you into thinking AWS _immediately_ kills the oldest instance first or just picks blindly. It doesn't! The first step is **==ALWAYS balancing the Availability Zones==**. Even if the absolute oldest instance alive is in AZ-b (which has 3 instances), AWS will still kill a newer instance in AZ-a (which has 4 instances) just to balance the network! Random selection is the _absolute last_ tie-breaker, not the first step.

## 💰 Cost & Performance Note

The "Closest to next billing hour" step was originally designed to save you money by maximizing your server uptime before getting billed for another full hour. While modern Linux EC2 instances use per-second billing (making this step less impactful for modern Linux workloads), it is still highly relevant for cost-savings on OSs with hourly billing minimums (like older Windows/RHEL licenses) and remains a staple sequence in AWS Certification logic!