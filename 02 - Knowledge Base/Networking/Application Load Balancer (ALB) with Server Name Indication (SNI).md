---
type: concept
certifications: [SAA-C03]
services: ["[[AWS ELB]]", "[[AWS ACM]]"]
categories: []
related_exams: ["[[SAA-C03 - Udemy - Maarek - Practice Exam 04]]"]
status: learning
confidence:
---

**Related:** [[AWS ELB]], [[AWS ACM]]
**Quizzes Related:** [[SAA-C03 - Udemy - Maarek - Practice Exam 04]]
**Category:** 

☁️ **Mental Model:** ==SNI== is like a receptionist in a shared office building who asks for the specific company you are visiting _before_ handing you a visitor badge, ensuring you get the right company's security clearance even though everyone enters through the same front door.

### 🧠 The Concept

Historically, an HTTPS server could only present **one** SSL/TLS certificate per IP address because the secure handshake happens _before_ the server knows which website the client is asking for. If you hosted multiple domains, you needed multiple IP addresses (and multiple Load Balancers).

==Server Name Indication (SNI)== is an extension to the TLS protocol that solves this problem. It forces the client to state the hostname it's trying to connect to at the very beginning of the secure handshake.

By binding multiple certificates to a single secure listener on an ==Application Load Balancer (ALB)==, the ALB reads this SNI header and automatically serves the exact right SSL/TLS certificate to the client. This allows you to securely host completely different root domains (e.g., `mycorp.com` and `yourcorp.com`) from the exact same ALB without architectural overhead.

``` mermaid
graph LR
    Client1[Client requesting<br>mycorp.com] -- TLS Hello + SNI: mycorp.com --> ALB[Application Load Balancer<br>Listener: HTTPS 443]
    Client2[Client requesting<br>yourcorp.com] -- TLS Hello + SNI: yourcorp.com --> ALB
    
    ALB -- Returns mycorp.com Cert --> Client1
    ALB -- Returns yourcorp.com Cert --> Client2
    
    ALB --> TG1[Target Group A<br>mycorp microservices]
    ALB --> TG2[Target Group B<br>yourcorp microservices]
```

### 🚀 When to Use It (Use Cases)

- **Hosting Multiple Distinct Domains:** When consolidating different corporate websites (e.g., `brand-a.com` and `brand-b.com`) behind a single ALB to simplify architecture.
    
- **Microservices Routing via Hostname:** When routing traffic to various microservices using completely different base URLs while maintaining strict, individual HTTPS certificates for each.
    
- **SaaS Multi-Tenancy:** Providing secure custom vanity domains for different tenants routing through your primary application load balancer.


> [!TIP] Exam "Trigger" Keywords 🎯
> 
> ==Multiple domains behind one load balancer== → Immediately think SNI.
> 
> ==Different root URLs== (e.g., `mycorp.com` and `yourcorp.com`) → Requires SNI, not a wildcard.
> 
> ==Single listener, multiple certificates== → Points to ALB's SNI capabilities via ACM (AWS Certificate Manager).

> [!WARNING] Spotting The "Trap" / Distractor ⚠️
>  **Don't confuse with:** ==Wildcard SSL Certificates== (`*.mycorp.com`)
> 
> **The Difference:** A Wildcard certificate _only_ works for subdomains of a single root domain (e.g., `checkout.mycorp.com` and `www.mycorp.com`). If the scenario introduces a totally different root domain (like `yourcorp.com`), a Wildcard cert is mathematically useless.
> 
> **Don't confuse with:** Subject Alternate Name (SAN) Certificates
> 
> **The Difference:** While SAN certs _can_ hold multiple distinct domains, you have to re-authenticate and reprovision the entire certificate every single time you add a new domain, which requires maximum configuration effort. SNI allows you to just attach independent certs to the ALB painlessly.

### 💰 Cost & Performance Note

**Massive Cost Savings!** Without SNI, you would have to provision a separate Application Load Balancer (and pay the hourly base rate + LCU charges) for _every single secure domain_ you wanted to host. With SNI, you pay for just ==one ALB== and bind dozens of free ACM certificates to it.