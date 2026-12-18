---
type: concept
certifications: []
services: ["[[Amazon EC2]]", "[[Amazon VPC]]"]
categories: []
status: learning
confidence:
---

**Related:**
**Quizzes Related:**
**Categories:**

``` mermaid
graph TD
    subgraph VPC [Your Virtual Private Cloud]
        subgraph AZ1 [Availability Zone A]
            EC2_A[EC2 Node 1 <br> Private IP: 10.0.1.10 <br> Public IP: 203.0.113.5]
        end
        subgraph AZ2 [Availability Zone B]
            EC2_B[EC2 Node 2 <br> Private IP: 10.0.2.20 <br> Public IP: 198.51.100.7]
        end
        IGW[Internet Gateway]
    end
    Internet((Public Internet))

    EC2_A -- "Using Public IP\n(Expensive & Exposed)" --> IGW
    IGW --> Internet
    Internet --> IGW
    IGW --> EC2_B

    EC2_A -. "Using Private IP\n(Cheap & Secure)" .-> EC2_B

    classDef expensive stroke:#ff4747,stroke-width:2px,color:#ff4747;
    classDef secure stroke:#2ea043,stroke-width:2px,stroke-dasharray: 5 5;
    
    linkStyle 0,1,2,3 stroke:#ff4747,stroke-width:2px;
    linkStyle 4 stroke:#2ea043,stroke-width:3px;
```

## 🚀 When to Use It (Use Cases)