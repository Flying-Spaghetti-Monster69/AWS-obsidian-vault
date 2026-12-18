---
type: concept
certifications: [SAA-C03]
services: ["[[AWS Lambda]]"]
categories: ["[[Cost Optimization]]"]
related_exams: ["[[SAA-C03 - Skill Builder - Official Practice Exam]]"]
status: learning
confidence:
---

**Related:** [[AWS Lambda]]
**Quizzes Related:** [[SAA-C03 - Skill Builder - Official Practice Exam]]
**Categories:** [[Cost Optimization]]

## Question

![[AWS-BenchPrep7.png]]

☁️ **Mental Model:** AWS Lambda billing is like renting a water pipe by the inch of its diameter per minute. If you double the pipe's width (memory) to flow water faster, it only saves you money if it takes **less than half** the time to drain the tank!

### 🧠 The Concept

AWS Lambda charges you based on two factors multiplied together: **Amount of Memory Allocated** × **Execution Time** (Duration in milliseconds). This metric is known as **GB-seconds**.

Crucially, in AWS Lambda, **CPU power scales linearly with memory**. If you double the memory, you automatically double the CPU and network bandwidth.

Your mistake in the question came down to the mathematical relationship between these two factors. Let's look at the baseline from your question (512 MB running for 2 minutes / 120 seconds):

- **Baseline Cost:** 512 MB × 120s = **61,440 MB-seconds**

To reduce costs, your new configuration's MB-seconds _must_ be lower than the baseline:

- ✅ **Option A (Correct):** Double memory to 1,024 MB. Cost/ms doubles. To save money, it must run more than twice as fast (under 60s). `1,024 MB × 59s = 60,416 MB-seconds`. _(Cheaper!)_
    
- ❌ **Option B (Your Mistake):** Double memory to 1,024 MB, but it runs in 90 seconds. `1,024 MB × 90s = 92,160 MB-seconds`. _(More expensive!)_
    
- ✅ **Option C (Correct):** Halve memory to 256 MB. Cost/ms is cut in half. To save money, it just needs to take _less_ than double the time (under 240s). `256 MB × 239s = 61,184 MB-seconds`. _(Cheaper!)_


``` mermaid
flowchart TD
    A[Want to Reduce Lambda Cost?] --> B{Are you increasing or decreasing memory?}
    B -->|Increasing Memory| C[Cost per ms goes UP]
    C --> D{Does Execution Time drop by a LARGER %?}
    D -->|Yes| E[✅ Cost Decreases]
    D -->|No| F[❌ Cost Increases]
    
    B -->|Decreasing Memory| G[Cost per ms goes DOWN]
    G --> H{Does Execution Time rise by a SMALLER %?}
    H -->|Yes| E
    H -->|No| F
```

### 🚀 When to Use It (Use Cases)

- **Cost Optimization for I/O Bound Tasks:** If a Lambda function mostly waits for API calls or database queries to finish, adding CPU/Memory won't make the external service reply faster. Lower the memory to the minimum required to save money.
    
- **Cost Optimization for CPU Bound Tasks:** If a Lambda function is doing heavy data processing, math, or encryption, _increasing_ the memory (and thus the CPU) might drastically slash the execution time, ultimately resulting in a lower AWS bill.

### Exam "Trigger" Keywords 🎯

- **"Reduce Lambda costs" + "Memory allocation"** → Immediately write out `Memory * Time = Cost` on your exam scratchpad. Do the math for each option.
    
- **"Compute-intensive Lambda"** → Points to _increasing_ memory to gain proportional CPU power.
    
- **"Network-bound / waiting on external APIs"** → Points to _decreasing_ memory since extra CPU is wasted waiting for a response.

### Spotting The "Trap" / Distractor ⚠️

- **Don't confuse with:** Provisioned Concurrency. Memory allocation dictates the _power_ of a single invocation; Provisioned Concurrency dictates the _warmth_ of the function to avoid cold starts.
    
- **The Trap:** Assuming that selecting a smaller memory size **always** saves money.
    
- **The Difference:** If you starve a function of memory/CPU, a task that used to take 1 second might suddenly take 5 seconds. If you quarter the memory but 5x the duration, your bill will actually go _up_. Always balance both variables.

### 💰 Cost & Performance Note

**AWS Lambda Power Tuning** is a heavily-tested open-source tool you should know. It uses AWS Step Functions to run your Lambda function at multiple different memory allocations simultaneously, outputting a graph that shows you the exact sweet spot where you get the best performance for the lowest cost. If you see this tool mentioned in an exam answer regarding Lambda optimization, it's highly likely to be the right choice!