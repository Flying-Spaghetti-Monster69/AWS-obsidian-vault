---
type: concept
certifications: [SAA-C03]
services: ["[[Amazon EC2]]"]
categories: []
status: learning
confidence:
---

# Dedicated Hosts vs Dedicated Instances

**Related:** [[Amazon EC2]]

Both provide physically isolated hardware for your EC2 instances.

- **Dedicated Instance:** Hardware not shared with other AWS accounts. You have no control over which physical server it lands on (AWS decides placement).
- **Dedicated Host:** You get an entire physical server allocated to you, giving you visibility into sockets, cores, and the host ID.

> [!TIP] Exam Spotting
> Look for: "licensing" or "BYOL (Bring Your Own License)" tied to physical sockets/cores ➔ **Dedicated Host**. 
> "Hardware must not be shared with other customers" (but no software licensing requirement is mentioned) ➔ **Dedicated Instance** is cheaper.