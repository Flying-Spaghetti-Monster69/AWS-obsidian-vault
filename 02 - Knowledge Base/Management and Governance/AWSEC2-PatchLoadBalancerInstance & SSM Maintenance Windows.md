---
type: concept
certifications: [SAA-C03]
services: ["[[Amazon EC2]]", "[[AWS ELB]]", "[[AWS Systems Manager]]"]
categories: ["[[Operational Excellence]]"]
related_exams: ["[[SAA-C03 - Udemy - Maarek - Practice Exam 05]]"]
status: learning
confidence:
---

**Related:** [[Amazon EC2]], [[AWS ELB]], [[AWS Systems Manager]]
**Quizzes Related:** [[SAA-C03 - Udemy - Maarek - Practice Exam 05]]
**Categories:** [[Operational Excellence]]

## ☁️ Mental Model:

Using `AWSEC2-PatchLoadBalancerInstance` is like a race car making a scheduled pit stop: the crew safely signals the car off the track, does the maintenance without causing a pile-up, and then seamlessly merges it back into the race.

## 🧠 The Concept

When you patch an EC2 instance that is actively serving traffic behind an Application Load Balancer (ALB), the patching process (which often involves restarting services or rebooting the operating system) will abruptly drop active connections, resulting in ==API timeouts== and ==5xx application failures==.

To solve this, AWS provides a native **Systems Manager (SSM) Automation document** called `==AWSEC2-PatchLoadBalancerInstance==`. When triggered, this document orchestrates a safe patching workflow:

1. It safely ==deregisters== the instance from the ALB target group.
    
2. It waits for connection draining (in-flight requests to finish).
    
3. It applies the patches and reboots if necessary.
    
4. It ==re-registers== the instance to the ALB and waits for it to pass health checks before moving on to the next instance.


To scale this across a fleet automatically, you wrap this automation in an **SSM Maintenance Window**, which allows you to define the exact time and cadence (e.g., "Every Saturday at 2 AM") for this workflow to execute.

### 🔄 The Automated Flow


``` mermaid
sequenceDiagram
    participant SSM as Systems Manager
    participant ALB as Application Load Balancer
    participant EC2 as EC2 Instance
    
    SSM->>ALB: Deregister Instance
    Note over ALB,EC2: Connection Draining (Wait for active requests to finish)
    ALB-->>SSM: Deregistration Complete
    SSM->>EC2: Execute Patch Baseline
    Note over EC2: Install Patches & Reboot
    EC2-->>SSM: Patching Successful
    SSM->>ALB: Re-register Instance
    Note over ALB,EC2: Initializing & Health Checks
    ALB-->>SSM: Instance Healthy & Serving Traffic
```

## 🚀 When to Use It (Use Cases)

- **Zero-Downtime Patching:** Applying OS security patches to a web tier or API tier running on EC2 behind an ALB without dropping user requests.
    
- **Automated Compliance:** Meeting strict enterprise compliance requirements that mandate weekly patching cycles without relying on manual operations teams to drain traffic.

> [!TIP] Exam "Trigger" Keywords 🎯 
> **"Safely removed from production traffic" + "patching"** → Points directly to `==AWSEC2-PatchLoadBalancerInstance==`. Standard patch baselines do not understand load balancer state.
> 
> **"Coordinate patching" + "defined window"** → Points to ==SSM Maintenance Windows==. This is the orchestration layer that schedules the automation document.

> [!WARNING] Spotting The "Trap" / Distractor ⚠️ 
> **Don't confuse with:** Modifying ALB target groups from IP-based to Instance ID-based. **The Difference:** The target type (IP vs. Instance ID) dictates _how_ the ALB routes to the target, not _when_. Changing this does absolutely nothing to drain active traffic or coordinate the reboot cycle during a patch window.
> 
> **Don't confuse with:** Disabling the EC2 Network Interface (ENI). **The Difference:** If you disable the ENI, you sever the instance's internet/VPC connection. The ==SSM Agent requires network connectivity== to communicate with the Systems Manager control plane. If you disable the network, the SSM Agent goes offline, and the patching automation will immediately fail.

## 💰 Cost & Performance Note

**Performance:** This is the ultimate best practice for maintaining High Availability (HA) during maintenance. It leverages the ALB's native connection draining (deregistration delay) to ensure no active user connections are severed. **Cost:** Systems Manager is largely a free service. Core capabilities like Maintenance Windows and basic Automation execution are included at no additional charge, making this an extremely cost-effective operational pattern.