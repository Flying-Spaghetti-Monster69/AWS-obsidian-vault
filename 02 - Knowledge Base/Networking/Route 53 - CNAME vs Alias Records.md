---
type: concept
certifications: [SAA-C03]
services: ["[[Amazon Route 53]]"]
categories: ["[[Operational Excellence]]"]
related_exams: ["[[SAA-C03 - Udemy - Maarek - Practice Exam 03]]"]
status: learning
confidence:
---

**Related:** [[Amazon Route 53]]
**Quizzes Related:** [[SAA-C03 - Udemy - Maarek - Practice Exam 03]]
**Categories:** [[Operational Excellence]]
## ☁️ Mental Model:

A ==CNAME== is like leaving a standard forwarding address at the post office to a completely different state, while an ==Alias== is an AWS-exclusive VIP shortcut that routes you directly to a specific department inside your own AWS building.

## 🧠 The Concept

When you want your domain (`www.your-domain.com`) to point to another domain name (`yourapp.provider.com`) instead of a direct IP address, you need a DNS record that maps a name to a name. Standard DNS uses a **CNAME (Canonical Name)** for this.

**The Problem CNAME solves:** It lets you map a subdomain (like `www.your-domain.com`) to any other domain name, even ones hosted outside your control. **The limitations of CNAME:** 1. The standard DNS protocol ==strictly forbids creating a CNAME at the "zone apex"== (the root domain, e.g., `your-domain.com` without the `www`). 2. You pay for CNAME lookups.

**Enter Route 53 Alias Records (The AWS Solution):** Alias records are an AWS-specific extension to DNS. They let you route traffic to specific AWS resources (like CloudFront, Application Load Balancers, or S3 website buckets). Because Route 53 natively understands AWS resources, it can map the ==zone apex== to an AWS resource—bypassing the standard DNS CNAME limitation! However, ==Alias records cannot be used for 3rd-party/external domains==.

``` mermaid
flowchart TD
    A[Need to map a domain to a hostname] --> B{Is the target an<br>AWS Resource?}
    B -- No <br> External / 3rd Party --> C(fa:fa-globe <b>CNAME Record</b><br>Cannot be Zone Apex)
    B -- Yes <br> ELB, CloudFront, S3 --> D{Is the source a<br>Zone Apex? <br>e.g., domain.com}
    D -- Yes --> E(fa:fa-cloud <b>Alias Record</b><br>AWS Specific)
    D -- No <br>e.g., www .domain.com --> F(<b>Alias Record</b><br>Best Practice / Free)
```

## 🚀 When to Use It (Use Cases)

- **Use Case 1 (CNAME):** Mapping a subdomain you own (e.g., `app.your-domain.com`) to a ==3rd-party SaaS provider== or external target (e.g., `yourapp.provider.com`, Shopify, Zendesk).
    
- **Use Case 2 (Alias):** Pointing your root "naked" domain (`your-domain.com`) to an ==Application Load Balancer== or ==CloudFront Distribution==.
    
- **Use Case 3 (Alias):** Pointing a subdomain (`www.your-domain.com`) to an S3 bucket configured for static website hosting.


> [!TIP] Exam "Trigger" Keywords 🎯 
> **"Zone Apex" or "Root Domain"** → ==Alias Record== (DNS protocol blocks CNAMEs at the root. If you see "example.com" without a prefix, it _must_ be an Alias or an A record).
> 
> **"3rd-Party Provider", "External SaaS", "Outside AWS"** → ==CNAME Record== (Alias records only work for specific AWS services. You cannot use an Alias for a random external URL).
> 
> **"CloudFront", "ALB", "API Gateway"** → ==Alias Record== (Even if a CNAME technically works for a subdomain pointing to an ALB, AWS always considers Alias the "correct" architectural best practice due to cost and performance).

> [!WARNING] Spotting The "Trap" / Distractor ⚠️ 
> **Don't confuse with:** `A Records` or `PTR Records`
> 
> **The Difference:** An ==A Record== maps a domain name directly to an **IPv4 Address** (e.g., `192.168.1.1`). It cannot map a name to a name. A ==PTR Record== does the exact opposite: it maps an IP address back to a domain name (Reverse DNS). Neither of these can solve a domain-to-domain mapping requirement.

## 💰 Cost & Performance Note

Always choose an ==Alias== record over a CNAME when pointing to an AWS resource. Route 53 queries to Alias records that map to AWS resources are ==100% free==. Furthermore, they resolve faster because Route 53 internally tracks the IP changes of your AWS resources (like ELB node scaling) and resolves them immediately without requiring multiple DNS hops. CNAME queries, on the other hand, incur standard Route 53 DNS query charges.