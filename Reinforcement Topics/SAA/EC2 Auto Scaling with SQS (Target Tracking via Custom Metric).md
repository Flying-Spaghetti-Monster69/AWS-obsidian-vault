**Related:** [[Amazon EC2]], [[Amazon SQS]], [[Amazon EC2 Auto Scaling]]
**Quizzes Related:** [[SAA - Udemy - Exam 3 maarek]]
**Categories:** [[Decoupling Systems]], [[Unpredictable Traffic]]

**Mental Model:** Using a target tracking policy with a backlog-per-instance metric is like a grocery store manager who decides to open new checkout lanes based on ==how many people are waiting per open cashier==, rather than just the total number of people inside the store.
### 🧠 The Concept

When your Amazon EC2 Auto Scaling Group (ASG) acts as a worker fleet pulling messages from an Amazon SQS queue, sudden traffic spikes can quickly overwhelm your instances and tank application performance.

You might intuitively think to scale based on the standard CloudWatch metric `ApproximateNumberOfMessagesVisible`. However, total queue size doesn't directly correlate to the exact number of instances you need.

**The Solution:** You need a **custom metric** called the ==Backlog per Instance==, paired with a ==Target Tracking Scaling Policy==.

1. **Calculate the Custom Metric:** `ApproximateNumberOfMessages` divided by the `Number of InService Instances`.
    
2. **Determine the Target Value:** `Acceptable latency` divided by `Average processing time per message`.
    
3. **Target Tracking:** Once set, Auto Scaling acts like a thermostat, automatically calculating exactly how many instances to add or remove to maintain that optimal target value.

### 🚀 When to Use It (Use Cases)

1. **E-commerce Order Processing:** Handling unpredictable, sudden spikes in customer transactions where worker nodes need to scale aggressively to maintain a strict SLA (e.g., all orders processed under 10 seconds).
    
2. **Decoupled Worker Tiers:** Any architecture where a fleet of EC2 instances is dedicated exclusively to processing asynchronous background jobs from an SQS queue (e.g., video rendering, email dispatching).

### 🎯 Exam "Trigger" Keywords

- **"Sudden spike in orders" + "SQS Queue"** → Points to ==Target Tracking== because it dynamically and proportionately adjusts to the exact demand curve without waiting for cooldowns.
    
- **"Acceptable backlog per instance" / "Custom Metric"** → Points to SQS ASG scaling. Total message count is a trap; you must divide by the number of instances to scale proportionately.
    
- **"Dynamically adjust to the demand curve"** → Points to ==Target Tracking==.

### ⚠️ The "Trap" / Distractor

- **Don't confuse with:** ==Simple Scaling==
    
    - **The Difference:** Simple scaling triggers an alarm, adds an instance, and then _locks up_ during a mandatory cooldown period. It cannot handle sudden spikes effectively.
        
- **Don't confuse with:** ==Step Scaling==
    
    - **The Difference:** Step scaling requires you to manually define thresholds (e.g., "if queue > 1000, add 5 instances"). It is an _approximation_. Target tracking mathematically calculates the _exact_ number of instances needed.
        
- **Don't confuse with:** ==Scheduled Scaling==
    
    - **The Difference:** Scheduled scaling is strictly for _predictable, time-based_ traffic (e.g., "scale up every Friday at 5 PM"). It cannot react to random, unexpected spikes.

### 💰 Cost & Performance Note

Using Target Tracking with a backlog-per-instance metric **optimizes both cost and performance simultaneously**. It prevents over-provisioning by strictly calculating the exact fleet size needed to hit your latency SLA, and aggressively scales in (terminates instances) the moment the queue clears up.

``` mermaid
graph TD
    A[Sudden Order Spikes] -->|Pushes Messages| B[(Amazon SQS Queue)]
    B --> C(ApproximateNumberOfMessages)
    D[ASG Worker Fleet] --> E(InService Instances Count)
    C --> F{Custom Metric: \nBacklog Per Instance}
    E --> F
    F -->|Breaches Target| G[Target Tracking Policy]
    G -->|Dynamically adjusts capacity| D
```