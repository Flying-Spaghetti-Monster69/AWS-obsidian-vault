---
type: concept
certifications: [SAA-C03]
services: ["[[Amazon EFS]]"]
categories: ["[[Cost Optimization]]", "[[High Performance]]"]
related_exams: ["[[SAA-C03 - Skill Builder - Official Practice Exam]]"]
status: learning
confidence:
---

**Related:** [[Amazon EFS]]
**Quizzes Related:** [[SAA-C03 - Skill Builder - Official Practice Exam]]
**Categories:** [[Cost Optimization]], [[High Performance]]

**☁️ Mental Model:** **Bursting mode** is like a credit card where your spending limit is tied directly to your bank account balance (storage size). **Provisioned mode** is like paying for a premium, fixed-limit VIP card regardless of what is actually in your bank account.

### 🧠 The Concept

Amazon EFS performance is heavily dictated by its throughput mode. The core problem this solves is the disconnect between how much data you are storing and how fast you need to access it.

By default, EFS uses **==Bursting Throughput==**. In this mode, the baseline speed of your file system is strictly mathematically tied to its size. As your file system grows, your throughput capacity grows. However, if your file system is small (like in the exam scenario where files are constantly archived and deleted, keeping storage under 1 TB), your throughput is severely bottlenecked.

To break this link, you use **==Provisioned Throughput==**. This allows you to instantly dial up your read/write speeds (in MiB/s) to support heavy compute workloads, even if your file system is nearly completely empty.

#### Head-to-Head Comparison

| Feature                 | Bursting Throughput (Default)                                  | Provisioned Throughput                                             |
| ----------------------- | -------------------------------------------------------------- | ------------------------------------------------------------------ |
| **Speed Determinant**   | Strictly tied to **Storage Size**. Bigger size = faster speed. | Tied to your **Manual Configuration**. You define the MiB/s.       |
| **Throughput Behavior** | Accrues "burst credits" when idle, spends them during spikes.  | Consistent, dedicated throughput regardless of storage size.       |
| **Cost Structure**      | Included in the standard EFS storage price.                    | You pay for storage **PLUS** the throughput you provision.         |
| **Exam Red Flag 🚩**    | Fails when storage is small but compute/traffic is massive.    | Fails when the question asks for the "most cost-effective" option. |

Exportar a Hojas de cálculo

### 🚀 When to Use It (Use Cases)

**Use Bursting Throughput for:**

- Traditional file serving and content management.
    
- General-purpose web serving where the storage size naturally correlates with the traffic.
    
- Environments where you want to keep costs as low as possible.


**Use Provisioned Throughput for:**

- **High-Compute, Low-Storage:** CI/CD pipelines or batch jobs that generate rapid read/writes but delete artifacts quickly.
    
- **Machine Learning Inference:** Hundreds of ECS/EKS tasks needing rapid, simultaneous access to a small configuration dataset.
    
- **Performance Guarantees:** When strict SLA requirements demand consistent speeds that cannot rely on a "burst credit" system.

### Exam "Trigger" Keywords 🎯

- **"Small storage size" + "High throughput required"** → Points directly to **==Provisioned Throughput==**.
    
- **"Unpredictable spikes" + "Large dataset"** → Points to **Bursting Throughput** (or Elastic).
    
- **"Hundreds of concurrent tasks" + "Output size stays small"** → **Provisioned Throughput** (This matches your exact practice question).

### Spotting The "Trap" / Distractor ⚠️

- **Don't confuse with:** **Elastic Throughput**
    
    - **The Difference:** AWS introduced Elastic Throughput for workloads that are highly unpredictable. Unlike Provisioned (where you set a fixed limit and pay for it), Elastic automatically scales up and down, and you only pay for the metadata/data you actually read/write. Exam questions older than 2023 will mostly test Bursting vs. Provisioned, but newer questions might use Elastic as the optimal "hands-off" answer.

### 💰 Cost & Performance Note

Provisioned mode can get expensive very fast because you are billed for that high-speed lane 24/7, even if your ECS tasks are doing nothing. Always check if the exam question prioritizes **"highest throughput"** (choose Provisioned) or **"most cost-effective"** (choose Bursting, or Elastic if offered).