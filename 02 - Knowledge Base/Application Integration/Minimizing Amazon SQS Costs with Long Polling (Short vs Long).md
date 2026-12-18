---
type: concept
certifications: [SAA-C03]
services: ["[[Amazon SQS]]"]
categories: ["[[Decoupling Systems]]", "[[Cost Optimization]]"]
related_exams: ["[[SAA-C03 - Udemy - Maarek - Practice Exam 03]]"]
status: learning
confidence:
---

**Related:** [[Amazon SQS]]
**Quizzes Related:** [[SAA-C03 - Udemy - Maarek - Practice Exam 03]]
**Categories:** [[Decoupling Systems]] [[Cost Optimization]]

☁️ Mental Model: Amazon SQS Long Polling is like telling a waiter, "Don't come back to my table until my food is ready," instead of having them repeatedly check on you every five seconds when there's nothing to serve.

🧠 The Concept

Amazon Simple Queue Service (SQS) is a fully managed message queuing service. When consumers retrieve messages from an SQS queue, they make a `ReceiveMessage` API call which is billed.

By default, SQS uses ==Short Polling==. With short polling, the SQS API queries only a subset of the underlying servers and returns a response immediately—even if no messages are found. This leads to a high number of "empty receives," which you still have to pay for, driving up your AWS bill unnecessarily.

==Long Polling== solves this problem. When configured, it tells SQS to keep the connection open and wait until a message becomes available (up to 20 seconds, configured via `WaitTimeSeconds`) before sending a response back to the consumer. This drastically reduces the number of empty API responses, lowering your AWS bill while ensuring you retrieve messages as soon as they hit the queue.

``` mermaid
sequenceDiagram
    autonumber
    participant Consumer
    participant SQS
    
    Note over Consumer,SQS: ❌ Short Polling (The Mistake)
    Consumer->>SQS: ReceiveMessage (WaitTime = 0s)
    SQS-->>Consumer: Empty Response (Immediate)
    Consumer->>SQS: ReceiveMessage (WaitTime = 0s)
    SQS-->>Consumer: Empty Response (Immediate)
    
    Note over Consumer,SQS: ✅ Long Polling (The Fix)
    Consumer->>SQS: ReceiveMessage (WaitTime = 20s)
    Note right of SQS: SQS holds connection open...
    SQS-->>Consumer: Message Delivered (Once available)
```


🚀 When to Use It (Use Cases)

- **Cost Optimization:** When your queue has idle periods and you want to reduce the cost of constant, empty polling requests.
    
- **Immediate Processing:** When you want consumers to process messages the exact millisecond they arrive, rather than waiting for the next polling cycle to begin.


> [!TIP] Exam "Trigger" Keywords 🎯
> 
> ==Minimize costs of using Amazon SQS== → Points to Long Polling, as it reduces API calls by preventing empty receives.
> 
> ==Reduce empty receives== → Points to Long Polling, which waits for a message instead of returning an instant, empty response.

> [!WARNING] Spotting The "Trap" / Distractor ⚠️ 
> **Don't confuse with:** ==Short Polling==
>
> **The Difference:** Short polling is the default and returns immediately. It is an anti-pattern when the question specifically asks to _minimize costs_.
> 
> **Don't confuse with:** ==Visibility Timeout==
> 
> **The Difference:** Visibility Timeout is the period during which SQS prevents _other_ consumers from seeing and processing a message that is currently being worked on. It prevents duplicate processing; it does _not_ help retrieve messages or save polling costs.
> 
> **Don't confuse with:** ==Message Timers==
> 
> **The Difference:** A message timer delays a message from being visible in the queue _when it is first sent_. It doesn't govern how consumers poll for data.

💰 Cost & Performance Note

SQS bills you per API request. Because ==Long Polling== dramatically reduces the number of `ReceiveMessage` requests that return empty, it is the absolute best mechanism to save money on SQS polling (often reducing polling costs by up to 90% for sparse queues).

