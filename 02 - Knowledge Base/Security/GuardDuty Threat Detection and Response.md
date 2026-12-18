---
type: concept
certifications: []
services: ["[[Amazon GuardDuty]]"]
categories: []
related: ["[[GuardDuty Data Sources and Protection Plans]]"]
status: learning
confidence:
---

## ☁️ Mental Model:

Amazon GuardDuty is like a highly trained, silent security team for your AWS environment that constantly monitors all building blueprints, door logs, and internal communications to catch bad actors, without requiring you to install any new security cameras yourself.

## 🧠 The Concept

Amazon GuardDuty is an ==Intelligent Threat detection service== that detects malicious activity within your AWS accounts. It uses AI, Machine Learning, anomaly detection, and malicious file discovery to secure your environment. It requires exactly one click to enable, and there is no need to install software.

Once active, GuardDuty automatically starts analyzing foundational data sources:

- ==CloudTrail Management Events== to spot unusual API calls and unauthorized deployments.
    
- ==VPC Flow Logs== to find anomalous traffic and unusual IP addresses.
    
- ==Route 53 DNS Query Logs== to identify compromised EC2 instances sending encoded data within DNS queries.
    
- ==Extended Threat Protection== automatically detects multi-stage attacks that span multiple data sources and AWS resources.


``` mermaid
graph LR
    A[Foundational Sources: VPC, CloudTrail, Route 53] --> C(Amazon GuardDuty)
    B[Optional Features: S3, EBS, Lambda, RDS, EKS] --> C
    C -->|findings| D[EventBridge]
    D -->|trigger| E[SNS]
    D -->|invoke| F[Lambda]
```

## 🚀 When to Use It (Use Cases)

- **Compromised Instances:** GuardDuty can detect compromised EC2 instances and ECS/EKS containers. It monitors for malware activity, crypto-mining, communication with malicious domains or the TOR network, and processes creating a reverse shell.
    
- **Anomalous Network Traffic:** GuardDuty detects unusual or suspicious network behavior. It flags communication with malicious IP addresses, data exfiltration, port scanning, outbound port scans, and brute force attacks.
    
- **Compromised AWS Account:** GuardDuty detects suspicious use of AWS account resources. This includes API calls from unfamiliar IP addresses, compromised IAM credentials, enumeration of IAM roles, and attempts to disable CloudTrail logging.
    
- **Extended Protection Plans:** You can optionally extend threat detection to specific AWS services. This includes scanning EBS volumes and newly uploaded S3 objects for malware. It also includes monitoring EKS audit logs, Lambda network activity (using VPC Flow Logs), RDS and Aurora login activity, and scanning AWS Backup resources like EBS Snapshots and AMIs.
    

> [!TIP] Exam "Trigger" Keywords 🎯
> 
> - **"Intelligent Threat detection"** → Points directly to GuardDuty's core definition.
>     
> - **"crypto-mining activity" or "data exfiltration"** → These are explicit examples of the malicious activities GuardDuty detects.
>     
> - **"analyze Route 53 DNS Query Logs"** → Points to one of the foundational data sources GuardDuty uses for threat detection.
>     

> [!WARNING] Spotting The "Trap" / Distractor ⚠️
>  **Don't confuse with:** A service that actively blocks or prevents threats out-of-the-box on its own.
> 
> **The Difference:** GuardDuty is a detection service that outputs ==findings==. To take automated action, GuardDuty must send these findings to ==EventBridge==, which can then trigger SNS for alerts or invoke a Lambda function to remediate the issue.

## 💰 Cost & Performance Note

GuardDuty offers a 30-day trial and is extremely easy to test. Because it analyzes existing logs and requires no software installation, it provides robust security monitoring without impacting the performance of your running workloads.