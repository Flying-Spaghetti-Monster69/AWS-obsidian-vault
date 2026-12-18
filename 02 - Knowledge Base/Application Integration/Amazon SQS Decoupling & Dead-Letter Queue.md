---
type: concept
certifications: [SAA-C03]
services: ["[[Amazon EC2 Auto Scaling]]", "[[AWS Lambda]]", "[[Amazon SQS]]"]
categories: []
related: ["[[Amazon RDS Proxy]]"]
status: learning
confidence:
---

# Amazon SQS Decoupling & Dead-Letter Queues

**Related:** [[Amazon EC2 Auto Scaling]], [[AWS Lambda]], [[Amazon RDS Proxy]], [[Amazon SQS]]

Amazon SQS is used to buffer and decouple applications. A classic decoupling combo for extreme transactional traffic spikes is to use SQS to decouple and buffer the purchase events asynchronously.

When decoupling applications with Amazon SQS, you need a robust strategy for handling messages that repeatedly fail to process. The native architectural best practice is to use an **SQS Dead-Letter Queue (DLQ)** managed by a redrive policy on the main queue.
	
- Create a separate SQS queue to serve as the DLQ.
- Configure the main SQS queue with a redrive policy, specifying a maximum receive count.
- Once a message fails and exceeds that count, the main Q automatically pushes it to the DLQ.

> [!TIP] Exam Spotting
> Look for: "buffer", "decouple web tier", "process asynchronously", "serverless to auto-scale", "handle SQS messages that fail to process after multiple retries".

> [!WARNING] The Trap
> Always eliminate answers that require the producer or consumer applications to manually route the failed messages to a DLQ. Queues push, they don't pull; it is impossible to configure a DLQ to "pull" failed messages.