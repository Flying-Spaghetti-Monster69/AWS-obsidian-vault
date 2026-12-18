---
type: concept
certifications: [SAA-C03]
services: ["[[AWS Directory Services]]"]
categories: ["[[Operational Excellence]]", "[[Hybrid Cloud]]"]
related_exams: ["[[SAA-C03 - Udemy - Maarek - Practice Exam 03]]"]
status: learning
confidence:
---

**Related:** [[AWS Directory Services]]
**Quizzes Related:** [[SAA-C03 - Udemy - Maarek - Practice Exam 03]]
**Categories:** [[Operational Excellence]], [[Hybrid Cloud]]
## ☁️ Mental Model:

AWS Managed Microsoft AD is like opening a **fully staffed branch office** that can make its own decisions but cooperates with headquarters, whereas AD Connector is just a **secure phone line** routing all questions back to headquarters.

## 🧠 The Concept

When extending your on-premises infrastructure into a hybrid AWS cloud, you need a way to manage user identities and resource access. The core problem is deciding **where the directory data actually lives** and **how complex your AWS-hosted applications are**.

If your AWS applications need to query the directory, rely on native Windows features, or support complex multi-domain access, you need a full, standalone directory in AWS that can talk to your on-premises directory (==AWS Managed Microsoft AD==).

If you just have AWS services (like WorkSpaces or QuickSight) that need to verify a user's password and you don't want to store any directory data in the cloud, you just need a proxy (==AD Connector==).

``` mermaid
graph TD
    subgraph On-Premises
        OnPremAD[On-Premises Microsoft AD]
    end
    
    subgraph AWS Cloud
        subgraph AWS Managed Microsoft AD
            ManagedAD[AWS Managed Microsoft AD]
            Workload[Directory-Aware Workloads<br>e.g., RDS SQL Server]
            ManagedAD <-->|==Forest Trust Relationship==| OnPremAD
            Workload --> ManagedAD
        end
        
        subgraph AD Connector Scenario
            ADConn[AD Connector]
            AWSApps[AWS Services<br>WorkSpaces, QuickSight]
            ADConn -.->|==Proxy Auth Requests Only==| OnPremAD
            AWSApps --> ADConn
        end
    end
    
    classDef highlight fill:#f9f,stroke:#333,stroke-width:2px;
    class ManagedAD,ADConn highlight;
```

## 🚀 When to Use It (Use Cases)

- **AWS Managed Microsoft AD**:
    
    - Running ==directory-aware workloads== in AWS (e.g., RDS for SQL Server, SharePoint, .NET applications).
        
    - Setting up a ==trust relationship== (1-way or 2-way) with an on-premises AD to enable Single Sign-On (SSO) across both environments.
        
    - Supporting more than 5,000 users with full Microsoft Active Directory features (Group Policy Objects, etc.).
        
- **AD Connector**:
    
    - You only need to allow on-premises users to ==log into AWS applications== (like Amazon WorkSpaces, Amazon Connect, or AWS Management Console) using their existing AD credentials.
        
    - You strictly ==cannot store directory data in the cloud== due to compliance reasons (it acts purely as a gateway/proxy).
        
- **Simple AD**:
    
    - You need an inexpensive, standalone directory in the cloud for ==under 5,000 users==.
        
    - You need basic Samba 4 compatibility but do _not_ require complex Microsoft features or on-premises trust relationships.

> [!TIP] Exam "Trigger" Keywords 🎯 
> **"Directory-aware workloads" (e.g., SQL Server)** → ==AWS Managed Microsoft AD== (Requires an actual Windows Server AD running in AWS).
> 
> **"Trust relationship" or "SSO across domains"** → ==AWS Managed Microsoft AD== (Simple AD and AD Connector do _not_ support forest trusts).
> 
> **"Proxy", "Only need to log in to AWS apps"** → ==AD Connector== (Redirects requests, holds no data).
> 
> **"Inexpensive", "Basic AD features", "Samba 4"** → ==Simple AD== (Cost-effective standalone alternative).

> [!WARNING] Spotting The "Trap" / Distractor ⚠️ 
> **Don't confuse with:** Amazon Cloud Directory or Amazon Cognito.
> 
> **The Difference:** **Amazon Cloud Directory** is for building highly scalable, cloud-native hierarchical data stores (like org charts or device registries), not for Microsoft AD integration. **Amazon Cognito** is for authenticating external web/mobile application users (Customer Identity and Access Management), not internal corporate IT infrastructure.

## 💰 Cost & Performance Note

==Simple AD== is your cheapest option for basic needs. ==AWS Managed Microsoft AD== is the most expensive but unlocks native Windows features and enterprise scale. Because ==AD Connector== proxies all authentication requests back to your on-premises AD, its performance heavily relies on the latency and reliability of your VPN or AWS Direct Connect connection. If that network link goes down, users cannot log in!