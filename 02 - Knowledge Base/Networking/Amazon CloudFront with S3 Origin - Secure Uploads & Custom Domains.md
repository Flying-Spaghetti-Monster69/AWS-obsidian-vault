---
type: concept
certifications: [SAA-C03]
services: ["[[Amazon CloudFront]]", "[[Amazon S3]]", "[[AWS ACM]]"]
categories: ["[[Security & Identity]]"]
related_exams: ["[[SAA-C03 - Udemy - Maarek - Practice Exam 05]]"]
status: learning
confidence:
---

**Related:** [[Amazon CloudFront]], [[Amazon S3]], [[AWS ACM]]
**Quizzes Related:** [[SAA-C03 - Udemy - Maarek - Practice Exam 05]]
**Categories:** [[Security & Identity]]

## ☁️ Mental Model:

Origin Access Control (OAC) is like an exclusive VIP bouncer for your S3 bucket, ensuring only guests coming through the main entrance (CloudFront) can drop off their coats (uploads); meanwhile, the VIP global ID badges (ACM certificates) can ==only be printed at the headquarters in us-east-1==, no matter where the club is located.

## 🧠 The Concept

When using CloudFront to accelerate and secure access to an Amazon S3 bucket, we often think of it purely for _downloading_ (caching) static assets. However, CloudFront is also excellent for accelerating _uploads_ (PUT/POST requests) because it routes user traffic over the highly optimized AWS global backbone from the edge location nearest to the user.

To make this architecture secure and professional, two major problems must be solved:

1. **Custom Domain & HTTPS:** You want users to upload via `https://uploads.yourdomain.com`. Because CloudFront is a global service, it ==requires public TLS/SSL certificates to reside in the `us-east-1` (N. Virginia) region==, completely regardless of where your actual S3 bucket lives as this is the only region where you can upload certificates to **ACM**.
    
2. **Securing the S3 Origin:** You must prevent users from bypassing CloudFront and uploading directly to the S3 bucket's public URL. To do this, you configure the S3 bucket to be private and use ==Origin Access Control (OAC)==. OAC cryptographically signs the requests coming from CloudFront, proving to S3 that the upload is legitimately passing through your CDN.


``` mermaid
graph LR
    User((User)) -- "HTTPS PUT/POST\n(Custom Domain)" --> CF[CloudFront Edge Location]
    subgraph AWS Cloud
        CF -. "Validates TLS Cert" .-> ACM[ACM Certificate\n==Strictly us-east-1==]
        CF -- "Signs request\nvia OAC" --> S3[(Amazon S3 Bucket\nAny Region)]
    end
    
    style ACM stroke:#ff4b4b,stroke-width:2px
    style S3 stroke:#09f,stroke-width:2px
    style CF stroke:#f90,stroke-width:2px
```

## 🚀 When to Use It (Use Cases)

- **Global Media Uploads:** Allowing globally distributed users to reliably upload large video or image files to a centralized S3 bucket using edge network acceleration.
    
- **White-labeled Storage Endpoints:** Providing a secure, custom-branded URL (e.g., `media.company.com`) for a B2B SaaS application where clients drop off daily data files.


> [!TIP] Exam "Trigger" Keywords 🎯 
>** "CloudFront with custom domain" or "HTTPS via CloudFront"** → ==ACM certificate in us-east-1==. If the answer choices mention requesting the cert in the bucket's local region (e.g., eu-west-2), cross it out immediately.
> 
> **"Restrict direct S3 access" or "Secure CloudFront to S3"** → ==Origin Access Control (OAC)==. (Note: OAC is the modern replacement for the older Origin Access Identity / OAI).

> [!WARNING] Spotting The "Trap" / Distractor ⚠️ 
> **Don't confuse with:** S3 Static Website Endpoints
> 
> **The Difference:** S3 Static Website Endpoints only support ==GET and HEAD== requests. They are strictly for public, read-only website hosting. They **do not support PUT or POST** operations. If a scenario requires user uploads, an S3 static website endpoint as the origin will immediately fail. Always use the standard S3 REST API endpoint for uploads.
> 
> **Don't confuse with:** Pre-signed URLs for CloudFront vs. S3.
> 
> **The Difference:** The distractor mentioned using signed URLs to manage uploads. While S3 pre-signed URLs _can_ be used for direct-to-S3 uploads, the scenario explicitly asked to route the upload _through_ CloudFront. OAC is the native, seamless way to authorize CloudFront to write to your bucket.

## 💰 Cost & Performance Note

Using CloudFront for uploads actually improves performance significantly because the user's TCP handshake and TLS negotiation happen at the edge node closest to them. Once on the AWS backbone, the data travels over dedicated, optimized network paths to S3. Furthermore, ==Data Transfer IN to AWS (including CloudFront and S3) is entirely free==, meaning you only pay for the PUT requests themselves, not the inbound bandwidth.

---