---
type: concept
certifications: [SAA-C03]
services: ["[[Amazon S3]]", "[[Amazon EC2]]", "[[Amazon RDS]]"]
categories: []
status: learning
confidence:
---

# Disaster Recovery (DR) Strategies

**Related:** [[Amazon S3]], [[Amazon EC2]], [[Amazon RDS]]

- **Backup & restore:** Rebuild from backups (EBS/RDS snapshots to another region). Low cost, High RTO/RPO.
- **Pilot light:** Minimal core infrastructure configured but *not active* (e.g., DB running, app dormant). Scale up on failover. Faster but cheap.
- **Warm standby:** Scaled-down version entirely *running* (active). Scale out on failover.
- **Multi-site (active-active):** Full production environments running simultaneously. Immediate failover, highest cost, lowest RTO/RPO.

> [!TIP] Exam Spotting
> - "Low cost, long RTO tolerable" ➔ **Backup & restore**
> - "Faster recovery than backup, core services dormant" ➔ **Pilot light**
> - "Continuous running, minimal downtime, scaled down" ➔ **Warm standby**
> - "Mission critical, zero downtime" ➔ **Multi-site**