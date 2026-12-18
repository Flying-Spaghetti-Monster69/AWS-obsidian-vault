---
type: concept
certifications: [SAA-C03]
services: ["[[AWS Organizations]]"]
categories: ["[[Security & Identity]]"]
related_exams: ["[[SAA-C03 - Udemy - Maarek - Practice Exam 03]]"]
status: learning
confidence:
---

**Related:** [[AWS Organizations]]
**Quizzes Related:** [[SAA-C03 - Udemy - Maarek - Practice Exam 03]]
**Categories:** [[Security & Identity]]

## ☁️ Mental Model:

Service Control Policies (SCPs) are like an invisible electric fence around a property—they define the absolute outer boundary of what is allowed, and even the owner of the house (the root user) cannot step outside of it, though the automated security system (service-linked roles) is exempt from the shock.

## 🧠 The Concept

When managing multiple AWS accounts, organizations need a way to enforce baseline security guardrails centrally. Relying on individual account administrators to configure IAM policies perfectly is risky and unscalable.

**Service Control Policies (SCPs)** solve this by offering centralized control over the ==maximum available permissions== for all accounts within an AWS Organization.

They act as a filter. **SCPs do not grant permissions**; they only dictate what is _allowed_ to be granted. If an action is not explicitly allowed (or is explicitly denied) by an SCP, access is denied—even if a local IAM administrator or the account's ==root user== tries to allow it.

### 🔑 Critical Quiz Takeaways:

- **Root Users are Bound:** SCPs affect ==all users and roles== in the member accounts, **including** the root user of those member accounts.
    
- **IAM vs. SCP Override:** If a user/role has an IAM allow policy, but the SCP explicitly denies (or fails to allow) the action, the ==SCP overrides the IAM policy==, and the action is **denied**.
    
- **The Exception:** SCPs do ==not affect service-linked roles==. AWS services need to be able to perform their necessary background tasks without being accidentally blocked by an organization's broad SCP.

``` mermaid
flowchart TD
    A[Action Requested] --> B{Does SCP Allow?}
    B -- No / Explicit Deny --> C[==Access Denied==]
    B -- Yes --> D{Does IAM Policy Allow?}
    D -- No --> E[==Access Denied==]
    D -- Yes --> F[Access Granted]
    
    %% Exceptions and Rules
    G([Root User of Member Account]) -.-> A
    H([Service-Linked Role]) -.-> |Bypasses SCP Guardrails| D
```

## 🚀 When to Use It (Use Cases)

- **Enforcing Data Sovereignty:** Creating an SCP that explicitly denies access to AWS Regions outside of your required geographic location (e.g., blocking all regions except `eu-central-1`).
    
- **Restricting Root User Access:** Preventing the root user in member accounts from taking destructive actions, like deleting Amazon S3 buckets or leaving the AWS Organization.
    
- **Service Guardrails:** Disabling the use of expensive or non-compliant AWS services across the entire organization (e.g., denying the `ec2:RunInstances` action in a purely auditing-focused AWS account).

> [!TIP] Exam "Trigger" Keywords 🎯 
> **"Limit maximum permissions across multiple accounts"** → Points to SCPs (used in AWS Organizations).
> 
> **"Restrict the root user of a member account"** → Points to SCPs, as IAM policies alone cannot restrict an account's root user.
> 
> **"Centralized guardrails"** → Points to SCPs, usually applied at the Organizational Unit (OU) level.

> [!WARNING] Spotting The "Trap" / Distractor ⚠️ 
> **Don't confuse with:** IAM Permission Boundaries.
> 
> **The Difference:** An _IAM Permission Boundary_ sets the maximum permissions for a specific IAM user or role within a single account. An _SCP_ sets the maximum permissions for an **entire AWS account** (and all principals within it) inside an AWS Organization.
> 
> **Another Trap:** Assuming SCPs block everything. Remember that SCPs ==do not affect service-linked roles==. Distractors often try to trick you into thinking a service-linked role will fail because of an SCP.

## 💰 Cost & Performance Note

SCPs are entirely **free** to use. They are a native feature of AWS Organizations. Utilizing them costs nothing and significantly reduces the financial risk of a compromised root account or a rogue admin spinning up expensive resources.