---
type: concept
certifications: [SAA-C03]
services: ["[[Amazon Cognito]]", "[[Amazon API Gateway]]", "[[AWS IAM]]"]
categories: []
status: learning
confidence:
---

# Amazon Cognito: User Pools vs Identity Pools

**Related:** [[Amazon API Gateway]], [[AWS IAM]]

Differentiating the Authentication and Authorization engines of Cognito.

- **User Pool (Authentication):** A user directory handling sign-up, sign-in, MFA. Returns JWT tokens. Acts as an "accounts database" (answers *who* the user is).
- **Identity Pool/Federated Identities (Authorization):** Exchanges a token (from User Pool, Google, SAML, guest) for temporary AWS IAM credentials, allowing client-side apps to talk directly to AWS services securely.

> [!TIP] Exam Spotting
> - "Sign in with social providers or SAML", "manage user profiles" ➔ **User Pools**.
> - "Give users direct access to AWS resources (upload directly to S3)", "temporary AWS credentials" ➔ **Identity Pools**.