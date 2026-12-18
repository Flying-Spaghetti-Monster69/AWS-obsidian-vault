---
type: concept
certifications: [SAA-C03]
services: ["[[AWS Lambda]]", "[[Amazon EFS]]", "[[Amazon S3]]", "[[AWS Direct Connect]]", "[[AWS Site-to-Site VPN]]"]
categories: ["[[Hybrid Cloud]]"]
related_exams: ["[[SAA-C03 - Udemy - Maarek - Practice Exam 03]]", "[[SAA-C03 - Udemy - Maarek - Practice Exam 05]]"]
status: learning
confidence:
---

**Related:** [[AWS Lambda]], [[Amazon EFS]], [[Amazon S3]], [[AWS Direct Connect]], [[AWS Site-to-Site VPN]]
**Quizzes Related:** [[SAA-C03 - Udemy - Maarek - Practice Exam 03]], [[SAA-C03 - Udemy - Maarek - Practice Exam 05]]
**Categories:** [[Hybrid Cloud]]

☁️ **Mental Model:** AWS Transfer Family is like a highly secure, fully managed digital loading dock that safely receives files from delivery trucks (legacy protocols) and automatically triggers warehouse workers to unpack them the exact moment they arrive.

🧠 **The Concept**

Managing your own file transfer servers (like an EC2 instance running an SFTP daemon) requires patching, scaling, and handling high availability. **AWS Transfer Family** solves this by providing a ==fully managed, highly available service== for securely transferring files into and out of AWS using **standard protocols (SFTP, FTPS, and FTP)**.

In enterprise migrations, legacy applications (like on-premises ERPs) often rely on SFTP. Transfer Family acts as the bridge, allowing you to ingest those files directly into **Amazon S3** or **Amazon EFS** without changing the client-side legacy application. By deploying an ==internal endpoint== across ==multiple Availability Zones==, you ensure the service is highly resilient, secure, and utilizes existing private network connectivity (like Direct Connect or VPN). To modernize the processing layer, ==Transfer Family Managed Workflows== can be used to instantly trigger an AWS Lambda function the moment a file upload completes, eliminating the need for slow, cumbersome periodic polling.

🚀 **When to Use It (Use Cases)**

- **B2B File Ingestion:** Safely receiving batch files, invoices, or customer orders from external partners or legacy on-premises systems using SFTP.
    
- **Event-Driven Processing:** Immediately executing tasks—like validating file formats, decrypting data, or moving data to a data lake—right after a file is uploaded using Managed Workflows.
    
- **Private/Internal Transfers:** Securing file transfers purely over a private network without exposing an internet-facing endpoint, fulfilling strict enterprise security compliance.


> [!TIP] Exam "Trigger" Keywords 🎯
> 
> - **"SFTP / FTPS / FTP"** → ==AWS Transfer Family== (the go-to managed service for these protocols).
>     
> - **"Process immediately after upload"** → ==Transfer Family Managed Workflows== (avoids periodic polling or cron jobs).
>     
> - **"Existing secure network / Direct Connect"** → Deploy an ==internal endpoint== (never use an internet-facing endpoint if private connectivity is already established and required).
>     
> - **"Highly available / Resilient"** → Must deploy across ==two or more Availability Zones==.
>     

> [!WARNING] Spotting The "Trap" / Distractor ⚠️
> 
> **Don't confuse with:** S3 Event Notifications for post-upload processing. **The Difference:** While S3 Event Notifications _can_ trigger Lambda when a file lands in S3, ==Transfer Family Managed Workflows== are purpose-built for this exact SFTP ingestion flow, allowing you to orchestrate multiple pre-defined steps (like copying, tagging, and decrypting) directly within the Transfer Family service, reducing event configuration complexity.
> 
> **Don't confuse with:** Amazon EventBridge Scheduler + Step Functions. **The Difference:** EventBridge Scheduler creates a ==polling== mechanism (e.g., checking every 5 minutes). If the scenario demands _immediate_ processing, event-driven triggers (Managed Workflows) are always the correct answer over polling.
> 
> **Don't confuse with:** Single AZ deployments. **The Difference:** Single AZ setups create a single point of failure and violate any requirements asking for resilience or high availability.

``` mermaid
flowchart LR
    A[On-Premises ERP] -- SFTP over VPN/DX --> B(Internal VPC Endpoint)
    B --> C{AWS Transfer Family\nMulti-AZ}
    C -- Saves to --> D[(Amazon S3)]
    C -- Managed Workflow triggers --> E[AWS Lambda]
    E -- Processes --> F[Downstream Services]
    
    classDef aws fill:#FF9900,stroke:#232F3E,stroke-width:2px,color:black;
    class C,E aws;
```