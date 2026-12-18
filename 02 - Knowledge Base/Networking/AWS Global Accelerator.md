---
type: concept
certifications: [SAA-C03]
services: ["[[AWS Global Accelerator (Service)]]", "[[Amazon Route 53]]"]
categories: []
status: learning
confidence:
---

# AWS Global Accelerator

**Related:** [[Amazon Route 53]]

A networking service providing static IP addresses that act as a fixed entry point to your global applications.

**When to use:** It routes traffic through the fast AWS global network backbone, improving performance and avoiding DNS caching delays entirely. Good for non-HTTP use cases (gaming, IoT, VoIP).

**Blue/Green Deployments:** Because it uses static IPs, you can use Traffic Dials/Endpoint Weights to shift 1-100% of traffic instantly, entirely bypassing client DNS TTL caching delays.

> [!TIP] Exam Spotting
> Look for: "immediate failover", "fast regional failover", "avoid DNS caching delays", "deterministically shift traffic", "non-HTTP use cases (UDP/MQTT)".