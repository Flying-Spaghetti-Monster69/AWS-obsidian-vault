---
type: concept
certifications: [SAA-C03]
services: ["[[AWS WAF]]"]
categories: ["[[High Availability]]", "[[Security & Identity]]"]
related: ["[[AWS Web Application Firewall (AWS WAF)]]"]
related_exams: ["[[SAA-C03 - Udemy - Maarek - Practice Exam 06]]"]
status: learning
confidence:
---

**Related:** [[AWS Web Application Firewall (AWS WAF)]]
**Quizzes Related:** [[SAA-C03 - Udemy - Maarek - Practice Exam 06]]
**Categories:** [[High Availability]] [[Security & Identity]]
## ☁️ Mental Model: 

AWS WAF Rate-Based Rules are like a club bouncer with a stopwatch—if a guest tries to re-enter the club 100 times in a minute, they get blocked, but regular guests walking in normally are let through.

## 🧠 The Concept

When your web application (like an ==Application Load Balancer== fronting EC2 instances) is suddenly hit by an unusually high volume of requests from specific IP addresses, you are likely experiencing an HTTP flood attack. The goal is to efficiently filter out the malicious traffic (e.g., 100+ requests/sec) without impacting normal users (e.g., 5 requests/sec).

**AWS WAF (Web Application Firewall)** operates at Layer 7 and lets you monitor the HTTP/HTTPS requests forwarded to an Amazon API Gateway API, Amazon CloudFront distribution, or an Application Load Balancer. By setting up a ==rate-based rule==, WAF automatically tracks the rate of requests for each originating IP address and triggers an action (like blocking) once the IP exceeds your defined threshold. Once the IP's request rate falls back below the threshold, WAF automatically unblocks it.

``` mermaid
graph LR
    A[Attacker IP] -- "100+ req/sec" --> WAF{AWS WAF<br>Rate-Based Rule}
    U[Normal User] -- "5 req/sec" --> WAF
    WAF -- "Rate Exceeded" --> B((Blocked ❌))
    WAF -- "Rate OK" --> ALB[Application Load Balancer]
    ALB --> EC2[EC2 Instances]
```

## 🚀 When to Use It (Use Cases)

- **Mitigating HTTP Floods:** Blocking aggressive scrapers, bots, or attackers trying to overwhelm your application layer.
    
- **Brute-Force Protection:** Limiting the number of login attempts from a single IP address to an authentication endpoint.
    
- **API Throttling at the Edge/ALB:** Preventing noisy neighbors or misconfigured clients from exhausting your backend resources.

> [!TIP] Exam "Trigger" Keywords 🎯 
> **"Overwhelming application" + "Specific request rate"** → Points directly to an ==AWS WAF rate-based rule==.
> 
> **"Block common web exploits (SQLi, XSS)"** → Points to AWS WAF.
> 
> **"Operates on Application Load Balancer"** → Points to WAF (NACLs operate on subnets, not ALBs).

> [!WARNING] Spotting The "Trap" / Distractor ⚠️ 
> **Don't confuse with:** AWS Shield Advanced
> 
> **The Difference:** While AWS Shield Advanced provides comprehensive DDoS protection and actually _includes_ WAF at no extra cost, ==you cannot set up rate-based rules in Shield itself==. The specific mechanism that handles rate-limiting is WAF. If the question asks _how_ to set up the rule, WAF is the correct technical service.
> 
> **Don't confuse with:** Network ACLs (NACLs)
> 
> **The Difference:** NACLs operate at Layer 4 and are attached to the ==Subnet level==, not directly to an ALB. Furthermore, NACLs require you to explicitly allow/deny specific, static CIDR blocks; they cannot dynamically block traffic based on a _rate_ of requests.
> 
> **Don't confuse with:** Sticky Sessions
> 
> **The Difference:** Sticky sessions are purely for routing traffic (keeping a user attached to the same EC2 instance using a cookie). It provides exactly zero security or rate-limiting benefits.

### Security Mechanisms Comparison

|Feature|Where it operates|Primary Use Case|Supports Rate-Limiting?|
|---|---|---|---|
|**AWS WAF**|Layer 7 (ALB, CloudFront, API Gateway)|SQLi, XSS, HTTP Floods, Bot Control|==Yes (Rate-based rules)==|
|**AWS Shield Standard**|Layer 3 & 4 (Network/Transport)|SYN/UDP Floods, Reflection attacks|No|
|**Network ACLs**|Layer 4 (Subnet level)|Stateless subnet boundaries|No (Static IP blocking only)|
|**Security Groups**|Layer 4 (ENI/Instance level)|Stateful instance boundaries|No (Allow rules only)|

## 💰 Cost & Performance Note

AWS WAF is charged based on the number of Web ACLs you create, the number of rules you add, and the number of web requests it inspects ($0.60 per 1 million requests). Using rate-based rules is a ==highly cost-effective== way to drop malicious traffic at the load balancer _before_ it reaches your EC2 compute resources, saving you from paying for auto-scaled EC2 instances trying to serve malicious traffic.