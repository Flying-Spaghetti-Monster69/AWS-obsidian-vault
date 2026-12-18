---
type: concept
certifications: [SAA-C03]
services: ["[[AWS Glue]]", "[[Amazon Athena]]", "[[Amazon S3]]"]
categories: []
status: learning
confidence:
---

# AWS Glue DataBrew

**Related:** [[AWS Glue]], [[Amazon Athena]], [[Amazon S3]]

AWS Glue DataBrew is a visual data preparation tool that makes it easy for data analysts and data scientists to clean and normalize data to prepare it for analytics and machine learning.

**When to use:** When you need a "code-free" visual tool for data preparation, profiling, and sharing data lineage on S3 data (like Parquet files).

> [!TIP] Exam Spotting
> Look for: "visually build transformation workflows", "no-code", "data profiling", "column statistics", "non-technical users".

> [!WARNING] The Trap
> Do not use Glue Studio or Athena for "no-code" profiling. Glue Studio requires some Spark knowledge/code and lacks comprehensive data *profiling*. Athena uses SQL (not code-free).