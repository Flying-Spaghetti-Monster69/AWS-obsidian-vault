---
type: concept
certifications: [SAA-C03]
services: ["[[AWS WAF]]"]
categories: ["[[Security & Identity]]"]
related_exams: ["[[SAA-C03 - Udemy - Maarek - Practice Exam 05]]"]
status: learning
confidence:
---

**Related:** [[AWS Web Application Firewall (AWS WAF)]]
**Quizzes Related:** [[SAA-C03 - Udemy - Maarek - Practice Exam 05]]
**Categories:** [[Security & Identity]]

☁️ Mental Model: AWS WAF is like a highly trained bouncer checking IDs and filtering out troublemakers either at the front gate of the neighborhood (CloudFront) or at the door of the club itself (ALB/API Gateway), but they never stand directly inside the VIP room (EC2).

🧠 The Concept

AWS WAF protects your web applications from common web exploits (like SQL injection or Cross-Site Scripting) and bots that could affect availability, compromise security, or consume excessive resources.

The critical concept for the exam is understanding WAF's **attachment points**. AWS WAF ==cannot be installed directly onto an Amazon EC2 instance==. Instead, it must be associated with supported AWS resources that act as the "front door" routing HTTP/HTTPS traffic to your compute layer.

By attaching WAF to a service like ==Amazon CloudFront==, an ==Application Load Balancer (ALB)==, or ==Amazon API Gateway==, WAF inspects the incoming requests _before_ they ever reach your underlying EC2 instances.


``` mermaid
graph LR
    User([User / Attacker]) --> |HTTP/HTTPS Request| WAF{AWS WAF Rules}
    
    subgraph Supported Attachment Points
        WAF -.-> CF[Amazon CloudFront]
        WAF -.-> ALB[Application Load Balancer]
        WAF -.-> API[Amazon API Gateway]
    end
    
    CF --> EC2[Amazon EC2 instances]
    ALB --> EC2
    API --> EC2
    
    style WAF fill:#f96,stroke:#333,stroke-width:2px
    style EC2 fill:#ffcccc,stroke:#333,stroke-width:2px,stroke-dasharray: 5 5
```

🚀 When to Use It (Use Cases)

- **Global/Edge Protection:** Attach AWS WAF to ==Amazon CloudFront== to block malicious requests at edge locations globally, keeping malicious traffic entirely out of your AWS region infrastructure.
    
- **Regional Application Protection:** Attach AWS WAF to an ==Application Load Balancer (ALB)== or ==Amazon API Gateway== to protect regional web applications or REST APIs from OWASP Top 10 vulnerabilities.
    
- **Bot Control & IP Blocking:** Use WAF when you need to block traffic from specific countries (Geo-Match) or rate-limit aggressive scraping bots attempting to overwhelm your EC2 instances.


> [!TIP] Exam "Trigger" Keywords 🎯
>  Keyword 1 → **"Protect from SQL injection / Cross-Site Scripting (XSS)"** → Points to AWS WAF, as these are Layer 7 (application layer) attacks that WAF is explicitly designed to inspect and block.
> 
> Keyword 2 → **"Block traffic from specific countries / IP addresses"** → Points to AWS WAF using Geo-Match conditions or IP Set rules.
> 
> Keyword 3 → **"Protect EC2 web application from exploits"** → Points to placing an ALB or CloudFront in _front_ of EC2, and attaching WAF to that intermediary resource.

> [!WARNING] Spotting The "Trap" / Distractor ⚠️ 
> **Don't confuse with:** AWS Shield
> 
> **The Difference:** AWS Shield is for DDoS protection (Layers 3 & 4), whereas WAF is for application-layer exploit protection (Layer 7).
> 
> **The Attachment Trap:** The exam loves to test if you know where WAF can live. **You ==cannot== attach AWS WAF directly to an Amazon EC2 instance.** It must be attached to a supported resource (CloudFront, ALB, API Gateway, AppSync, Cognito, etc.). Furthermore, watch out for the distractor that claims WAF _only_ works on ALB—it works on CloudFront too!

💰 Cost & Performance Note

Deploying AWS WAF on **Amazon CloudFront** is generally the most cost-effective and performant strategy. Because malicious requests are blocked at the AWS Edge network, you don't pay for the compute time on your EC2 instances to process bad traffic, nor do you pay for the regional data transfer of those blocked requests.