---
type: concept
certifications: [SAA-C03]
services: ["[[Amazon SQS]]", "[[Amazon Kinesis]]", "[[Amazon API Gateway]]", "[[AWS Lambda]]"]
categories: []
status: learning
confidence:
---

# Buffering vs Throttling

**Related:** [[Amazon SQS]], [[Amazon Kinesis]], [[Amazon API Gateway]], [[AWS Lambda]]

Concepts for handling sudden influxes of traffic or requests.

- **Buffering:** Put incoming requests/data into a temporary queue so the system can process at its own pace (absorbs excess load for later). *Used by: SQS, Kinesis Data Streams, Amazon MQ, ALBs (surge queues).*
- **Throttling:** Limit the rate at which requests are accepted. Rejects/slows down excess requests (protects resources). *Used by: API Gateway (limits/bursts), AWS WAF, Lambda, DynamoDB.*

> [!TIP] Exam Spotting
> - Need to absorb shock without dropping traffic? ➔ **Buffering** 
> - Need to actively protect the backend API from overload / return a 429? ➔ **Throttling**