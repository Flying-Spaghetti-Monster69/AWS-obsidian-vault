---
type: concept
certifications: [SAA-C03]
services: ["[[Amazon SQS]]"]
categories: ["[[Decoupling Systems]]"]
related_exams: ["[[SAA-C03 - Udemy - Maarek - Practice Exam 03]]"]
status: learning
confidence:
---

**Related:** [[Amazon SQS]]
**Quizzes Related:** [[SAA-C03 - Udemy - Maarek - Practice Exam 03]]
**Categories:** [[Decoupling Systems]]
## ☁️ Mental Model:

A **Delay Queue** is like a "Do Not Open Until Christmas" tag on a present (it hides the message _before_ anyone can take it), whereas a **Visibility Timeout** is like checking a book out of the library (it hides the message _after_ you take it, so no one else can read it while you work on it, unless you fail to return it in time).

## 🧠 The Concept

Amazon SQS is designed to decouple microservices. However, managing _when_ messages are seen by consumers is critical to preventing race conditions and duplicate processing. The core problem this solves is ==controlling message state and timing== in distributed, asynchronous systems.

- **Delay Queues:** When a producer sends a message to a Delay Queue, the message is ==invisible to consumers for a specific duration== (between 0 seconds and 15 minutes). The countdown starts the moment the message hits SQS. This is a queue-wide setting (though it can be overridden per message using Message Timers).
    
- **Visibility Timeout:** Once a consumer polls and receives a message, that message remains in the queue but becomes ==invisible to other consumers== for a set period (default 30 seconds, up to 12 hours). The consumer must process and explicitly `DeleteMessage` before this timeout expires. If the consumer crashes or takes too long, the timeout expires, and the message magically "reappears" on the queue for another consumer to pick up.

Here is how the flow works when both are at play:

``` mermaid
sequenceDiagram
    participant P as Producer
    participant S as SQS Queue
    participant C1 as Consumer A
    participant C2 as Consumer B

    P->>S: Send Message (Delay = 60s)
    Note over S: Message hidden in queue (Delay state)
    C1->>S: Polls Queue
    S-->>C1: No messages available
    
    Note over S: 60 Seconds Later...
    
    C1->>S: Polls Queue
    S-->>C1: Returns Message
    Note over S: ⏱️ Visibility Timeout Starts (e.g., 30s)
    
    C2->>S: Polls Queue
    S-->>C2: No messages available (Message is hidden by C1)
    
    Note over C1: Consumer A crashes or stalls
    Note over S: ⏱️ Visibility Timeout Expires!
    
    C2->>S: Polls Queue
    S-->>C2: Returns Message (Retry)
    C2->>S: Processed successfully -> DeleteMessage
    Note over S: Message permanently removed
```

## 🚀 When to Use It (Use Cases)

**Use Cases for Delay Queues:**

- **Eventual Consistency Buffers:** You need to give an upstream database time to commit a transaction or replicate data before the downstream consumer tries to read that data based on the SQS event.
    
- **Scheduled Processing:** A user signs up, and you want to send them a "Welcome" email exactly 15 minutes after registration. You put the message in a queue with a 15-minute delay.
    

**Use Cases for Visibility Timeouts:**

- **Preventing Duplicate Processing:** You have a fleet of EC2 worker nodes. You want to ensure that while Node A is resizing an image, Node B doesn't accidentally pick up the same task.
    
- **Fault Tolerance / Auto-Retries:** You want a built-in safety net. If a Lambda function times out or an EC2 instance dies mid-processing, you don't want to lose the message. The visibility timeout ensures the task will automatically become available for another worker once the timer expires.
    

> [!TIP] Exam "Trigger" Keywords 🎯
> 
> **"Postpone delivery of new messages"** → ==Delay Queues==. (Any scenario asking to delay the initial consumption of messages across the board).
> 
> **"Duplicate messages are being processed by multiple workers"** → ==Increase the Visibility Timeout==. (Workers are taking longer to process than the timeout duration, causing the message to reappear while still being worked on).
> 
> **"Processing time varies significantly / takes longer than expected"** → ==ChangeMessageVisibility API==. (The consumer should dynamically call this API to extend the timeout heartbeat if it knows it needs more time).

> [!WARNING] Spotting The "Trap" / Distractor ⚠️
> 
> **Don't confuse with:** Dead-Letter Queues (DLQ) vs. Visibility Timeouts.
> 
> **The Difference:** A Visibility Timeout puts the message back in the _original_ queue to be tried again. A DLQ is where the message goes _permanently_ after it has exceeded the `maxReceiveCount` (meaning it failed the visibility timeout retry loop too many times).
> 
> **Don't confuse with:** Delay Queues vs. Message Timers.
> 
> **The Difference:** A Delay Queue applies a blanket delay to ==all== messages entering the queue. A Message Timer applies a delay to a ==single specific message== at the time the producer sends it.

## 💰 Cost & Performance Note

Both features are native to SQS and do not cost anything extra to configure. However, ==optimizing your Visibility Timeout saves compute money==. If your timeout is too short, multiple consumers will process the same message simultaneously, burning redundant EC2 CPU cycles or AWS Lambda invocation costs. Setting an accurate timeout (and using `ChangeMessageVisibility` for outliers) ensures you only pay for processing a message once.