---
type: concept
certifications: [SAA-C03]
services: ["[[Amazon SQS]]"]
categories: []
status: learning
confidence:
---

# Amazon SQS Queue Conversions

**Related:** [[Amazon SQS]]

Standard Queues offer massive throughput but aren't strictly ordered. FIFO Queues guarantee first-in-first-out processing and exactly-once processing delivery.

> [!WARNING] The Trap
> You **cannot** simply convert an existing Standard queue into a FIFO queue. You must delete the existing queue, recreate it entirely with the `.fifo` suffix on the name, and ensure your throughput requirements for the target don't exceed 3,000 messages per second (with batching).