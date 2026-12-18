---
type: concept
certifications: [SAA-C03]
services: ["[[Amazon SQS]]"]
categories: ["[[Decoupling Systems]]"]
related_exams: ["[[SAA-C03 - Udemy - Maarek - Practice Exam 06]]"]
status: learning
confidence:
---

**Related:** [[Amazon SQS]]
**Quizzes Related:** [[SAA-C03 - Udemy - Maarek - Practice Exam 06]]
**Categories:** [[Decoupling Systems]]
## ☁️ Mental Model:

Amazon SQS Temporary Queues are like setting up hundreds of ==temporary virtual extension numbers== on a single company phone line, allowing many simultaneous two-way conversations without paying to install a separate, dedicated phone line for each caller.

## 🧠 The Concept

When applications need a ==request-response message pattern== (where a sender sends a message and waits for a **specific reply**), creating a dedicated SQS queue for every single response channel quickly becomes unmanageable and expensive due to high API call volumes.

**Amazon SQS Temporary Queues** solve this by using the **Amazon SQS Temporary Queue Client**. This client lets you create ==virtual queues== that act as lightweight, short-lived messaging destinations. Instead of making an AWS API call to create a real SQS queue every time, the client creates a local buffer and ==multiplexes== (combines) multiple low-traffic virtual queues onto a **single, static Amazon SQS queue**.

This dramatically reduces the number of API calls made to AWS, automates the cleanup of unused queues, and allows for high-throughput messaging while keeping costs incredibly low.

``` mermaid
graph TD
    subgraph SQS Temporary Queue Client
        App[Application Thread]
        VQ1[Virtual Queue 1]
        VQ2[Virtual Queue 2]
        App --> |Request| VQ1
        App --> |Request| VQ2
    end
    
    SQS[Single Amazon SQS Queue]
    Backend[Backend Consumer]

    VQ1 == Multiplexed Request ==> SQS
    VQ2 == Multiplexed Request ==> SQS
    
    SQS --> |Process| Backend
    Backend --> |Response via VQ| SQS
    SQS == Demultiplexed Response ==> VQ1
    SQS == Demultiplexed Response ==> VQ2
```

## 🚀 When to Use It (Use Cases)

- **Request-Response Patterns:** When a client application needs to send a message to a backend system and wait for a synchronous or asynchronous reply.
    
- **Lightweight Thread Communication:** Creating temporary communication channels for specific threads or processes that are spawned on-demand and destroyed quickly.
    
- **Cost-Optimized High Throughput:** When you have high-throughput applications that would otherwise generate massive SQS API bills if they created standard SQS queues for every interaction.


> [!TIP] Exam "Trigger" Keywords 🎯
>  **"Request-response message pattern"** → Points directly to Temporary Queues to handle the reply channels efficiently.
> 
> **"Save development time and deployment costs" + "SQS"** → Temporary queues save costs by minimizing API calls and preventing queue bloat.
> 
> **"Short-lived messaging destinations"** → Virtual queues are built specifically for resources that don't need to persist.

> [!WARNING] Spotting The "Trap" / Distractor ⚠️
>  **Don't confuse with:** ==Amazon SQS FIFO Queues== (The mistake made!)
> 
> **The Difference:** You chose FIFO, which guarantees strict ordering (First-In-First-Out) and exactly-once processing. However, FIFO queues have a **limited transactions per second (TPS)** and do absolutely nothing to solve the _cost_ or _development overhead_ of a request-response pattern. FIFO is for strict order, Temporary Queues are for cheap, multiplexed request-reply patterns.

### SQS Queue Types Comparison

|Queue Type|Primary Use Case|Key Trait|Exam Trap|
|---|---|---|---|
|**Temporary Queues**|Request-Response patterns|Multiplexes ==virtual queues== onto a single SQS queue.|Confusing with standard queues for replies.|
|**FIFO Queues**|Strict ordering required|First-in, first-out. Exactly-once processing. Limited TPS.|Doesn't scale infinitely like standard SQS; more expensive.|
|**Dead-Letter Queues (DLQ)**|Error handling & debugging|Isolates messages that fail to process multiple times.|Requires manual creation (not automatic).|
|**Delay Queues**|Postponing message delivery|Messages remain invisible to consumers for 0 secs to 15 mins.|Confusing with Visibility Timeout (which hides messages _after_ they are picked up).|

Exportar a Hojas de cálculo

## 💰 Cost & Performance Note

**Massive Cost Saver:** Creating a ==virtual queue== happens entirely locally within the client and requires **zero API calls** to AWS. Because SQS charges per API request, multiplexing thousands of virtual queues onto a single standard SQS queue keeps your AWS bill incredibly low while maintaining high throughput.