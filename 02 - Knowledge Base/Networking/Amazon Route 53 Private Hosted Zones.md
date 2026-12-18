---
type: concept
certifications: [SAA-C03]
services: ["[[Amazon Route 53]]"]
categories: ["[[Decoupling Systems]]"]
related_exams: ["[[SAA-C03 - Udemy - Maarek - Practice Exam 06]]"]
status: learning
confidence:
---

**Related:** [[Amazon Route 53]]
**Quizzes Related:** [[SAA-C03 - Udemy - Maarek - Practice Exam 06]]
**Categories:** [[Decoupling Systems]]
## ☁️ Mental Model: 

Route 53 Private Hosted Zones are like a secret, internal company phonebook that only resources inside the office building (VPC) can read, keeping your private server addresses completely hidden from the outside world.

## 🧠 The Concept

A **Private Hosted Zone (PHZ)** is a container that holds DNS records for a domain you want to resolve _only_ within one or more Amazon Virtual Private Clouds (VPCs). Instead of exposing your internal database or microservice IPs to the public internet, you can use friendly custom domains (like `internaldomainexample.com` or `db.app.local`) that securely route traffic within your AWS environment.

The crucial concept to remember for the exam is that simply creating the zone is not enough. The VPC itself must be configured to support internal DNS resolution.

### ==CRITICAL VPC SETTINGS REQUIRED==

To associate a VPC with a Private Hosted Zone, **both** of the following VPC attributes must be set to `true`:

1. ==**`enableDnsSupport`**==: This enables the Amazon Route 53 Resolver (the DNS server at the VPC network's base IP + 2).
    
2. ==**`enableDnsHostnames`**==: This ensures that instances launched in the VPC automatically receive DNS hostnames.

``` mermaid
flowchart TD
    A[EC2 Instance in VPC] -->|Queries 'api.internal.com'| B(Route 53 Resolver)
    B --> C{Are VPC DNS Settings Enabled?}
    C -->|YES: \nenableDnsSupport=true \nenableDnsHostnames=true| D[Route 53 Private Hosted Zone]
    C -->|NO| E[DNS Resolution Fails]
    D --> F[Returns Private IP to Instance]
```

## 🚀 When to Use It (Use Cases)

- **Internal Custom Domains**: Creating human-readable namespaces for backend services (e.g., routing internal web servers to databases using `db.production.internal`).
    
- **Split-Horizon DNS**: Using the exact same domain name (e.g., `example.com`) for both public and private zones. External users are routed to a public endpoint (like a CloudFront distribution), while internal resources querying the _same name_ are routed directly to private internal IPs.
    
- **Multi-VPC Architecture**: Sharing a single internal DNS namespace across multiple VPCs (even across different AWS accounts) by associating the PHZ with all relevant VPCs.
    

> [!TIP] Exam "Trigger" Keywords 🎯 **"Custom domain for internal usage"** → Route 53 Private Hosted Zone
> 
> **"Resolve domain within and among your VPCs"** → Route 53 Private Hosted Zone
> 
> **"Private hosted zone is not resolving"** → Check VPC settings: must have both ==`enableDnsSupport`== and ==`enableDnsHostnames`== enabled.

> [!WARNING] Spotting The "Trap" / Distractor ⚠️ 
> **Don't confuse with:** Fake AWS VPC configuration attributes. Exam questions will frequently invent terminology that sounds plausible.
> 
> **The Difference:** Look closely at the exact wording. AWS uses the word "Dns", not "Vpc" or "Domain" in these specific attributes.
> 
> |Attribute Name|Status|Why it's here|
> |---|---|---|
> |==**enableDnsSupport**==|**CORRECT**|Enables the Route 53 Resolver for the VPC.|
> |==**enableDnsHostnames**==|**CORRECT**|Allows instances to get DNS hostnames.|
> |`enableVpcSupport`|❌ TRAP|Made-up distractor.|
> |`enableVpcHostnames`|❌ TRAP|Made-up distractor.|
> |`enableDnsDomain`|❌ TRAP|Made-up distractor.|
> 
> Exportar a Hojas de cálculo

## 💰 Cost & Performance Note

Private Hosted Zones are highly cost-effective and improve performance. By keeping traffic internal, you reduce latency and save money on NAT Gateway or public data transfer out charges, as the traffic between resources using private DNS never leaves the AWS network backbone. Hosted zones generally cost $0.50 per zone/month plus a minimal fee for DNS queries.