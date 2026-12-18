---
type: concept
certifications: [SAA-C03]
services: ["[[AWS Systems Manager]]", "[[AWS IAM]]"]
categories: ["[[Operational Excellence]]", "[[Security & Identity]]"]
related_exams: ["[[SAA-C03 - Udemy - Maarek - Practice Exam 03]]"]
status: learning
confidence:
---

**Related:** [[AWS Systems Manager]], [[AWS IAM]]
**Quizzes Related:** [[SAA-C03 - Udemy - Maarek - Practice Exam 03]]
**Categories:** [[Operational Excellence]], [[Security & Identity]]

☁️ **Mental Model:** Default Host Management Configuration is like an ==automatic building maintenance pass==—instead of stopping every employee to check their ID and hand them a special maintenance badge (modifying individual IAM roles), the building automatically recognizes everyone in the building and allows the maintenance crew to work in the background without interrupting anyone's daily tasks.

### 🧠 The Concept

Historically, to manage an Amazon EC2 instance using AWS Systems Manager (SSM) for things like patching, Session Manager, or Inventory, you had to attach an IAM instance profile containing the `AmazonSSMManagedInstanceCore` policy to ==every single instance==.

The problem? Many instances already run complex applications with their own carefully scoped IAM roles (e.g., accessing RDS or Secrets Manager). EC2 instances can only have ==one IAM role attached at a time==. Swapping or heavily modifying these roles is risky, administratively heavy, and can cause application downtime.

**Default Host Management Configuration (DHMC)**, part of Systems Manager Quick Setup, solves this by managing EC2 instances at the account level. It automatically provisions a central IAM role that gives SSM the permission to manage the instances without you needing to touch the existing, application-specific IAM Instance Profiles on the EC2 instances.

``` mermaid
graph TD
    subgraph "Without DHMC (High Overhead)"
        A[EC2 Instance] -->|Needs App Access| B(App IAM Role)
        A -->|Needs SSM Access| C(SSM IAM Role)
        B -.->|Conflict! Max 1 Role| C
    end

    subgraph "With DHMC (Zero Disruption)"
        D[EC2 Instance] -->|Keeps App Access| E(App IAM Role)
        F[SSM Default Host Config] -->|Account-Level Automation| D
        F -->|Auto-Manages| G[Patching, Inventory, Session Mgr]
    end
```

### 🚀 When to Use It (Use Cases)

- **Zero-Disruption Onboarding:** When you need to enable fleet-wide patching or management but cannot risk modifying or detaching existing application IAM roles.
    
- **Simplifying Administrative Overhead:** When a company wants newly launched EC2 instances to be automatically managed by SSM from day one without manual configuration.
    
- **Centralized Compliance:** Enforcing baseline inventory collection and patch management across an entire AWS account or Organization automatically.

> [!TIP] Exam "Trigger" Keywords 🎯
> 
> - ==Least administrative overhead== + Patching/Management → Points to DHMC or Quick Setup (avoiding manual role configuration or cron jobs).
>     
> - ==Without disrupting running applications== → Points to DHMC. Detaching/replacing an active IAM role will break application access to resources like RDS or Secrets Manager.
>     
> - ==Automate OS patching across instances== → Points to Systems Manager Patch Manager (often enabled via Quick Setup).
>     

> [!WARNING] Spotting The "Trap" / Distractor ⚠️ **Don't confuse with:** Systems Manager Hybrid Activation
> 
> **The Difference:** Hybrid Activations are strictly for ==on-premises servers==, Edge devices, or virtual machines in other cloud providers (like Azure/GCP). You **never** use Hybrid Activation for standard EC2 instances inside an AWS account.
> 
> **The IAM Trap:** Another common distractor is suggesting you attach multiple IAM roles to an EC2 instance. **An EC2 instance can only have ONE IAM instance profile attached at a time.** Any option suggesting you attach a "second role" is a trap.

### 💰 Cost & Performance Note

Enabling Default Host Management Configuration is ==completely free==. The core SSM capabilities it enables, like Patch Manager, Session Manager, and Inventory, are also free for standard EC2 instances. You only pay for the underlying infrastructure you might use to store logs (like Amazon S3 or CloudWatch Logs).