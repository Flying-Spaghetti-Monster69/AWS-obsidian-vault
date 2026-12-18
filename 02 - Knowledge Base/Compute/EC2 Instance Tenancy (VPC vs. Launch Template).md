---
type: concept
certifications: [SAA-C03]
services: ["[[Amazon EC2]]", "[[Amazon VPC]]"]
categories: ["[[Compliance]]"]
related_exams: ["[[SAA-C03 - Udemy - Maarek - Practice Exam 03]]"]
status: learning
confidence:
---

**Related:** [[Amazon EC2]], [[Amazon VPC]], 
**Quizzes Related:** [[SAA-C03 - Udemy - Maarek - Practice Exam 03]]
**Compliance:** [[Compliance]]

**Mental Model:** Instance Tenancy is like booking a hotel stay: `default` means you get a standard room in a shared building, but if _either_ you (the Launch Template) specifically request a private villa, or the entire resort itself (the VPC) is _only_ made up of private villas, you are getting a private villa.

### 🧠 The Concept

When you launch an EC2 instance, it physically lives on a server in an AWS data center. By default, AWS uses ==Shared (Default) Tenancy==, meaning your instances share physical hardware with instances belonging to other AWS customers.

However, for security, compliance, or licensing reasons, you might need hardware isolated from other customers. AWS solves this with **Dedicated** tenancy options.

The exam trap you encountered tests the hierarchy of these settings. Tenancy can be defined at two levels:

1. **VPC Level:** When creating a VPC, you can set its tenancy to `default` or `dedicated`.
    
2. **Launch Template / Instance Level:** When launching an instance, you can request `shared`, `dedicated`, or `dedicated host`.

**The Golden Rule:** ==Dedicated overrides Default.== If either the VPC _or_ the Launch Template specifies `dedicated`, the resulting EC2 instance will have `dedicated` tenancy.

### 🚀 When to Use It (Use Cases)

- **Strict Compliance Requirements:** Using ==Dedicated Instances== when corporate policies, industry regulations (like strict interpretations of HIPAA or FedRAMP), or government laws require that your workloads do not share physical hardware with any other AWS tenant.
    
- **Bring Your Own License (BYOL):** Using ==Dedicated Hosts== when you have existing software licenses (like Windows Server, SQL Server, or Oracle) that are bound to physical server metrics (like physical cores or sockets).  

### 🎯 Exam "Trigger" Keywords

- **"Hardware isolated at the host level"** → Points to ==Dedicated Instances==.
    
- **"Visibility into sockets, cores, and host ID" / "BYOL"** → Points specifically to ==Dedicated Hosts== (not just Dedicated Instances).
    
- **"VPC tenancy is set to Dedicated"** → Points to the fact that ==every single instance== launched into this VPC will run on dedicated hardware, regardless of what the individual instance or Launch Template requests.


### ⚠️ The "Trap" / Distractor

**Don't confuse with:** The hierarchy of settings (your specific mistake) AND the difference between Dedicated _Instances_ vs. Dedicated _Hosts_.

**The Difference:**

1. **Hierarchy Trap:** You cannot force a "shared" instance into a "dedicated" VPC. The VPC boundary enforces the strictest rule. If VPC = Dedicated, Instance = Dedicated.
    
2. **Instance vs. Host Trap:** * ==Dedicated Instances== run on hardware dedicated to your AWS account, but if you reboot the instance, it might spin up on a _different_ dedicated server.
    
    - ==Dedicated Hosts== give you a specific physical server. You control instance placement, and you get visibility into the physical cores for licensing.

### 💰 Cost & Performance Note

==Dedicated Tenancy is very expensive.== For Dedicated Instances, you pay an extra **$2 per Region, per hour** fee just to have at least one dedicated instance running, _plus_ a premium on the hourly rate of the instances themselves. It does not generally improve performance; you are paying entirely for physical isolation and compliance.


``` mermaid
graph TD
    Start((Launch Instance)) --> VPC_Check{What is the VPC Tenancy?}
    VPC_Check -- "Dedicated" --> Result_Ded[==Result: Dedicated Instance==]
    VPC_Check -- "Default" --> LT_Check{What is Launch Template Tenancy?}
    LT_Check -- "Dedicated" --> Result_Ded
    LT_Check -- "Shared (Default)" --> Result_Shared[==Result: Shared Instance==]
```