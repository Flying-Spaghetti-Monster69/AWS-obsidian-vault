---
type: concept
certifications: []
services: ["[[Amazon GuardDuty]]"]
categories: []
related: ["[[GuardDuty Threat Detection and Response]]"]
status: learning
confidence:
---

☁️ **Mental Model:** Amazon GuardDuty is like a highly trained security guard equipped with AI cameras who silently monitors your entire building's logs and traffic 24/7, alerting you the moment a lock is picked, an employee acts suspiciously, or someone tries to sneak out with sensitive data.

🧠 **The Concept** Modern AWS environments generate an impossible amount of log data. Identifying a sophisticated attack manually is like finding a needle in a haystack. GuardDuty solves this by providing **==Intelligent Threat Detection==**. It uses AI, Machine Learning, anomaly detection, and known malicious file discovery to continuously analyze your environment.

The best part? It operates **==out-of-band==**. You do not need to install any software agents for its foundational features, and it requires just **one click to enable** (which comes with a 30-day trial). Once turned on, it immediately starts ingesting and analyzing three **==Foundational Data Sources==**:

1. **CloudTrail Management Events** (e.g., unauthorized deployments, unusual API calls)
    
2. **VPC Flow Logs** (e.g., anomalous traffic, port scanning)
    
3. **Route 53 DNS Query Logs** (e.g., EC2 instances communicating with known malicious domains or sending encoded data in DNS queries)

``` mermaid
graph TD
    subgraph Foundational_Data_Sources [Foundational Data Sources]
        A[CloudTrail Events]
        B[VPC Flow Logs]
        C[Route 53 DNS Queries]
    end
    
    subgraph Protection_Plans [Optional Protection Plans]
        D[EBS Volumes / Snapshots]
        E[S3 Buckets / Uploads]
        F[EKS / ECS / Lambda / OS-level]
        G[RDS Logins]
    end

    Foundational_Data_Sources -->|Analyzed out-of-band| GD((Amazon<br>GuardDuty))
    Protection_Plans -.->|Extended / Malware Scans| GD
    
    GD -->|AI, ML & Threat Intel| H{Security Findings}
    H -->|via EventBridge| I[Alerts / Auto-Remediation]
    
    style GD fill:#FF9900,stroke:#232F3E,stroke-width:2px,color:black
    style H fill:#e74c3c,stroke:#c0392b,stroke-width:2px,color:white
```

🚀 **When to Use It (Use Cases)**

- **Detecting Compromised Instances:** Catching EC2 instances or ECS/EKS containers involved in malware activity, ==crypto-mining==, communicating with the TOR network, or executing reverse shells.
    
- **Spotting Anomalous Network Traffic:** Identifying data exfiltration, outbound port scans, brute force attacks, or communication with known malicious IP addresses.
    
- **Securing Compromised AWS Accounts:** Detecting compromised IAM credentials, enumeration of IAM roles, API calls from unfamiliar IPs, or malicious attempts to ==disable CloudTrail logging==.
    
- **Deep-Scanning Specific Resources (Protection Plans):** Extending protection to scan EBS volumes, S3 buckets, or AWS Backups for ==malware==, monitoring RDS/Aurora login activity, or analyzing EKS audit logs and Lambda network activity.
    

**Exam "Trigger" Keywords** 🎯

- **"Intelligent threat detection"** or **"Machine Learning + Logs"** → Amazon GuardDuty
    
- **"Crypto-mining"** on EC2 → Amazon GuardDuty (A classic exam scenario).
    
- **"Unexpected API calls from an unusual IP"** → Amazon GuardDuty (via CloudTrail analysis).
    
- **"Malicious domains"** or **"Route 53 DNS anomalies"** → Amazon GuardDuty.
    

**Spotting The "Trap" / Distractor** ⚠️

- **Don't confuse with:** **Amazon Macie**
    
    - _The Difference:_ Macie is strictly for discovering and protecting ==sensitive data/PII== in S3. GuardDuty is for broad account and network _threat detection_.
        
- **Don't confuse with:** **Amazon Inspector**
    
    - _The Difference:_ Inspector does ==vulnerability scanning== (finding unpatched software _before_ an attack). GuardDuty detects ==active threats== (_during_ an attack).
        
- **Don't confuse with:** **AWS Shield / WAF**
    
    - _The Difference:_ Shield/WAF actively _block_ DDoS and web exploits at the edge. GuardDuty _detects_ and alerts on suspicious behavior based on logs.
        

💰 **Cost & Performance Note** GuardDuty has **==zero impact on your workload performance==** because it pulls logs directly from the AWS internal infrastructure. In fact, you _don't even need to turn on VPC Flow Logs or Route 53 logging_ in your account to incur storage costs; GuardDuty gets its own independent stream to analyze! You pay based on the volume of events and data analyzed.