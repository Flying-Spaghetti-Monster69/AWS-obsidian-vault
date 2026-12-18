---
type: exam
certifications: [SAA-C03]
provider:
attempt:
date:
score:
total_questions:
---

# SAA Practice Quiz

**Instructions:** Pick the best answer for each question. Answers are at the bottom — no peeking! 🚫

---

## Section 1: Concepts (Buffering & Throttling)

**Q1.** Your application receives bursts of traffic that overwhelm the backend processing layer. You want incoming requests to be stored temporarily so the backend can process them at its own pace without losing any data. Which pattern should you apply?

- A) Throttling
- B) Buffering
- C) Load shedding
- D) Circuit breaking

---

**Q2.** Which AWS service returns a `429 Too Many Requests` error when clients exceed a configured rate limit?

- A) Amazon SQS
- B) Amazon Kinesis Data Streams
- C) Amazon API Gateway
- D) Amazon S3

---

**Q3.** An application is losing data during traffic spikes. A solutions architect recommends adding Amazon SQS between the producer and consumer. What technique does this represent?

- A) Throttling — it rejects excess load to protect the system
- B) Buffering — it absorbs excess load for later processing
- C) Sharding — it distributes load across partitions
- D) Caching — it stores responses for faster retrieval

---

## Section 2: VPC

**Q4.** An organization with 40 AWS accounts needs resources across all accounts to communicate privately with low latency and minimal networking overhead. What should a solutions architect recommend?

- A) Create 40 VPCs and set up VPC peering between all of them
- B) Use AWS Transit Gateway to connect 40 separate VPCs
- C) Use VPC Sharing via AWS RAM to share subnets from a central VPC
- D) Set up AWS Site-to-Site VPN between all accounts

---

**Q5.** A company wants EC2 instances in a private subnet to access Amazon S3 without traversing the internet and at no additional cost. What should they use?

- A) NAT Gateway
- B) Interface Endpoint (PrivateLink)
- C) Gateway Endpoint
- D) Internet Gateway with S3 bucket policy

---

**Q6.** An on-premises data center connected via AWS Direct Connect needs to access Amazon SQS privately without going over the public internet. Which solution works?

- A) Gateway Endpoint for SQS
- B) Interface Endpoint (PrivateLink) for SQS
- C) NAT Gateway in a public subnet
- D) VPN connection with an S3 proxy

---

**Q7.** Which two AWS services are supported by VPC Gateway Endpoints? *(Choose two)*

- A) Amazon S3
- B) Amazon SQS
- C) Amazon DynamoDB
- D) Amazon SNS
- E) AWS Lambda

---

**Q8.** Which statement is TRUE about Interface Endpoints?

- A) They are free to use
- B) They add a route table entry like Gateway Endpoints
- C) They create an ENI in your subnet and support Security Groups
- D) They only work with S3 and DynamoDB

---

## Section 3: Migrations

**Q9.** A company has an on-premises NFS file system and needs to replicate newly created files to Amazon EFS daily over an existing AWS Direct Connect connection. What is the MOST operationally efficient solution?

- A) Write a cron job with `rsync` over SSH to copy files nightly
- B) Use AWS DataSync with a scheduled task over Direct Connect via a PrivateLink interface endpoint for EFS
- C) Use AWS Snowball Edge to ship files weekly
- D) Mount EFS on the on-premises server using NFS and copy files manually

---

## Section 4: EC2

**Q10.** A solutions architect needs to configure an Auto Scaling Group that uses a mix of On-Demand and Spot instances. Which option should they use?

- A) Launch Configuration
- B) Launch Template
- C) EC2 Fleet API only
- D) Spot Fleet without a template

---

**Q11.** Which statement about Launch Configurations is correct?

- A) They support versioning
- B) They can be used with Spot Fleets
- C) They are immutable — you must create a new one to change settings
- D) They are the AWS-recommended best practice

---

**Q12.** A company must run EC2 instances on hardware not shared with other AWS accounts AND use existing per-socket Oracle database licenses. What should they use?

- A) Dedicated Instances
- B) Dedicated Hosts
- C) Reserved Instances
- D) Spot Instances

---

**Q13.** What is the key differentiator between Dedicated Hosts and Dedicated Instances?

- A) Dedicated Instances are more expensive
- B) Dedicated Hosts allow visibility and control over physical server placement, enabling BYOL
- C) Dedicated Instances provide better performance
- D) Dedicated Hosts do not support Windows workloads

---

## Section 5: FSx

**Q14.** A company needs a high-performance file system for a machine learning training workload. The data is stored in S3 and needs to be processed in a parallel, distributed fashion. Which service should they use?

- A) Amazon EFS
- B) Amazon FSx for Windows File Server
- C) Amazon FSx for Lustre
- D) Amazon S3 Select

---

**Q15.** Which statement about FSx for Lustre is TRUE?

- A) It is designed for general-purpose Windows workloads
- B) It integrates with Amazon S3, presenting S3 objects as files
- C) It is only suitable for archival storage
- D) It does not support HPC workloads

---

## Section 6: S3

**Q16.** A company enabled S3 Cross-Region Replication (CRR) on a bucket that already contains 500,000 objects. New objects are replicating correctly, but the existing objects are not in the destination bucket. What should they do?

- A) Delete and recreate the CRR rule
- B) Use S3 Batch Replication to replicate existing objects
- C) Run `aws s3 sync` to copy all versions
- D) Enable versioning on the destination bucket — CRR will catch up automatically

---

**Q17.** What is the minimum storage duration before you can transition objects from S3 Standard to S3 Standard-IA or S3 One Zone-IA?

- A) 7 days
- B) 14 days
- C) 30 days
- D) 90 days

---

**Q18.** A company needs to grant cross-account access to a specific S3 bucket. Which approach provides centralized, bucket-level permission management?

- A) S3 ACLs
- B) IAM user policies on the requesting account
- C) S3 Bucket Policy
- D) Security Groups

---

## Section 7: DynamoDB

**Q19.** An application reads heavily from DynamoDB and requires microsecond response times. The team wants to add caching with **minimal code changes**. What should they use?

- A) Amazon ElastiCache (Redis)
- B) Amazon ElastiCache (Memcached)
- C) DynamoDB Accelerator (DAX)
- D) CloudFront

---

**Q20.** When should you choose ElastiCache over DAX?

- A) When you need to cache DynamoDB reads with no code changes
- B) When you need to cache results from RDS/Aurora, store sessions, or use Redis features like pub/sub
- C) When you only use DynamoDB and want microsecond latency
- D) When you want a fully managed DynamoDB-specific cache

---

## Section 8: RDS

**Q21.** A company needs a relational database that can serve read traffic from multiple AWS Regions with low latency and provide disaster recovery from region-wide outages. Which solution fits best?

- A) RDS Multi-AZ deployment
- B) RDS Read Replicas in each region
- C) Amazon Aurora Global Database
- D) DynamoDB Global Tables

---

**Q22.** An RDS database is experiencing performance issues due to a high volume of read queries. The team wants to reduce load on the primary database and potentially downsize the instance. What should they do?

- A) Enable Multi-AZ for the RDS instance
- B) Place Amazon ElastiCache in front of Amazon RDS
- C) Switch to DynamoDB
- D) Add more storage to the RDS instance

---

## Section 9: Global Accelerator

**Q23.** A company is performing a Blue/Green deployment and needs to shift traffic instantly between environments without being affected by DNS caching. What should they use?

- A) Amazon Route 53 weighted routing
- B) Amazon CloudFront
- C) AWS Global Accelerator
- D) Elastic Load Balancer

---

**Q24.** Which of the following is a good fit for AWS Global Accelerator? *(Choose two)*

- A) Serving static website content
- B) Gaming applications using UDP
- C) IoT applications using MQTT
- D) SQL database replication
- E) Image resizing at the edge

---

**Q25.** How does Global Accelerator differ from Route 53 for traffic shifting?

- A) Global Accelerator uses DNS-based routing with TTL
- B) Global Accelerator provides static IPs and shifts traffic instantly using traffic dials/endpoint weights, avoiding DNS caching delays
- C) Route 53 provides static IPs while Global Accelerator uses DNS
- D) There is no difference — they work the same way

---

## Section 10: CloudWatch

**Q26.** Which actions can Amazon CloudWatch alarms automatically perform on EC2 instances? *(Choose all that apply)*

- A) Stop
- B) Terminate
- C) Reboot
- D) Recover
- E) Resize
- F) Snapshot

---

## Section 11: Cognito

**Q27.** A mobile app needs users to sign in with Google and Facebook, then upload photos directly to an S3 bucket. Which Cognito components should be used?

- A) User Pool only
- B) Identity Pool only
- C) User Pool for authentication, then Identity Pool to get temporary AWS credentials for S3 access
- D) Neither — use IAM users for each mobile user

---

**Q28.** What does a Cognito User Pool return after successful authentication?

- A) Temporary IAM credentials (access key + secret key)
- B) JWT tokens (ID token, access token, refresh token)
- C) An S3 pre-signed URL
- D) A SAML assertion

---

**Q29.** A Cognito Identity Pool receives a JWT from a User Pool. What does it return?

- A) A new JWT token
- B) A session cookie
- C) Temporary IAM credentials (access key, secret key, session token)
- D) An OAuth authorization code

---

## Section 12: Lambda

**Q30.** A Lambda function must query an RDS database in a private subnet AND call a third-party payment API on the internet. How should the network be configured?

- A) Place Lambda in a public subnet with an Internet Gateway
- B) Place Lambda in a private subnet and route outbound traffic through a NAT Gateway
- C) Don't connect Lambda to the VPC — it has internet access by default
- D) Attach an Elastic IP directly to the Lambda function

---

**Q31.** Why can't a VPC-enabled Lambda function simply use an Internet Gateway (IGW) for internet access?

- A) Lambda functions don't support TCP/IP
- B) VPC-enabled Lambda functions do not get public IP addresses, so they cannot use an IGW directly
- C) Internet Gateways are incompatible with Lambda
- D) IGW only works with EC2 instances

---

## Section 13: SQS

**Q32.** A team needs to convert an existing SQS Standard queue to a FIFO queue. What steps are required? *(Choose all that apply)*

- A) Update the existing queue settings to change its type to FIFO
- B) Delete the existing Standard queue and create a new FIFO queue
- C) Ensure the FIFO queue name ends with the `.fifo` suffix
- D) Ensure throughput does not exceed 3,000 messages per second
- E) No changes needed — Standard queues automatically support FIFO ordering

---

## Section 14: Kinesis

**Q33.** A company needs to load streaming IoT data into Amazon S3 and Redshift with zero administration and auto-scaling. Which Kinesis service should they use?

- A) Kinesis Data Streams
- B) Kinesis Data Firehose
- C) Kinesis Data Analytics
- D) Kinesis Video Streams

---

**Q34.** An application needs custom, sub-second latency processing of a real-time data stream with the ability to replay data. Which Kinesis service should they use?

- A) Kinesis Data Firehose
- B) Kinesis Data Streams
- C) Kinesis Data Analytics
- D) Kinesis Video Streams

---

**Q35.** Three independent consumer applications are reading from the same Kinesis Data Stream and experiencing slow read throughput. What should a solutions architect recommend?

- A) Add more shards to the stream
- B) Enable Enhanced Fan-Out so each consumer gets its own 2MB/s per shard
- C) Switch to Kinesis Data Firehose
- D) Use S3 as an intermediary buffer

---

**Q36.** A company needs to stream data from S3 to Kinesis Data Streams with the least development effort. Which service should they use?

- A) AWS Lambda with custom code
- B) Amazon EventBridge
- C) AWS Database Migration Service (DMS)
- D) AWS Glue ETL

---

**Q37.** Which Kinesis service would you use to run SQL queries for real-time aggregations on streaming data?

- A) Kinesis Data Streams
- B) Kinesis Data Firehose
- C) Kinesis Data Analytics
- D) Kinesis Video Streams

---

## Section 15: Redshift

**Q38.** A company uses Amazon Redshift and has petabytes of historical data in S3 that is queried occasionally. They want to query this data using SQL without loading it into Redshift. What should they use?

- A) Amazon Athena
- B) Amazon Redshift Spectrum
- C) AWS Glue Data Catalog
- D) Amazon EMR

---

**Q39.** What is the key difference between Redshift Spectrum and Amazon Athena for querying data in S3?

- A) Athena requires a Redshift cluster; Spectrum is serverless
- B) Spectrum requires an existing Redshift cluster; Athena is serverless and standalone
- C) They are identical services with different names
- D) Spectrum is free; Athena charges per query

---

## Section 16: Mixed / Scenario-Based

**Q40.** A global media streaming platform wants static IP addresses for its endpoint, instant failover between regions, and uses both TCP and UDP protocols. Which service should they choose?

- A) Amazon CloudFront
- B) Amazon Route 53 with health checks
- C) AWS Global Accelerator
- D) Elastic Load Balancer with Global scope

---

**Q41.** An application uses DynamoDB with provisioned capacity. During peak hours, some requests fail with a `ProvisionedThroughputExceededException`. What is happening?

- A) Buffering — DynamoDB is queuing the requests
- B) Throttling — DynamoDB is rejecting requests that exceed provisioned capacity
- C) The DynamoDB table has been deleted
- D) The VPC endpoint is misconfigured

---

**Q42.** A company has a VPC with private subnets. EC2 instances need to access DynamoDB privately and at no extra networking cost, and also access Amazon SNS privately. What combination of endpoints should they use?

- A) Gateway Endpoint for DynamoDB + Gateway Endpoint for SNS
- B) Interface Endpoint for DynamoDB + Interface Endpoint for SNS
- C) Gateway Endpoint for DynamoDB + Interface Endpoint for SNS
- D) NAT Gateway for both services

---

**Q43.** A Lambda function connected to a VPC needs to access both a private RDS database and DynamoDB. The company wants to minimize costs. What's the best architecture?

- A) NAT Gateway for both RDS and DynamoDB access
- B) VPC-enabled Lambda for RDS + Gateway Endpoint for DynamoDB (free) 
- C) Remove the Lambda from the VPC and use public RDS
- D) Use Interface Endpoints for everything

---

**Q44.** A solutions architect is designing a system where mobile users authenticate via social login (Google, Facebook), then need to upload files directly to S3 and read items from a DynamoDB table. The architecture should minimize backend involvement. Which design is correct?

- A) Cognito User Pool → API Gateway → Lambda → S3/DynamoDB
- B) Cognito User Pool (authentication) → Cognito Identity Pool (temporary AWS credentials) → direct S3/DynamoDB access from mobile app
- C) IAM users for each mobile user with access keys embedded in the app
- D) Cognito Identity Pool only, without a User Pool

---

**Q45.** A company needs to migrate 10TB of existing data from one S3 bucket to another bucket in a different region AND ensure all future uploads are automatically replicated. What combination should they use?

- A) `aws s3 sync` for everything
- B) S3 Cross-Region Replication (CRR) for existing + new objects
- C) S3 Batch Replication for existing objects + S3 Cross-Region Replication (CRR) for new objects
- D) AWS DataSync for all objects

---

---

# 📝 Answer Key

| # | Answer | Explanation |
|---|--------|-------------|
| Q1 | **B** | Buffering absorbs excess load for later processing using a temporary queue. |
| Q2 | **C** | API Gateway throttles requests and returns 429 when rate/burst limits are exceeded. |
| Q3 | **B** | SQS acts as a buffer, absorbing messages for later consumption. |
| Q4 | **C** | VPC Sharing via RAM lets multiple accounts use shared subnets in a single VPC with minimal overhead. |
| Q5 | **C** | Gateway Endpoints for S3 are free and keep traffic private within AWS. |
| Q6 | **B** | Interface Endpoints (PrivateLink) are reachable from on-premises via Direct Connect/VPN. Gateway Endpoints are not. |
| Q7 | **A, C** | Gateway Endpoints only support S3 and DynamoDB. |
| Q8 | **C** | Interface Endpoints create an ENI in your subnet, and you can attach Security Groups to them. |
| Q9 | **B** | AWS DataSync is purpose-built for automated, scheduled transfers from on-prem NFS to EFS over Direct Connect. |
| Q10 | **B** | Launch Templates support mixed instance types (On-Demand + Spot) and Spot Fleets. Launch Configurations do not. |
| Q11 | **C** | Launch Configurations are immutable — you cannot edit them after creation. |
| Q12 | **B** | Dedicated Hosts give you visibility into sockets/cores, enabling BYOL for per-socket licenses like Oracle. |
| Q13 | **B** | Dedicated Hosts provide physical server visibility and placement control, which is required for BYOL licensing. |
| Q14 | **C** | FSx for Lustre is a high-performance file system designed for ML, HPC, and integrates natively with S3. |
| Q15 | **B** | FSx for Lustre integrates with S3, transparently presenting S3 objects as files. |
| Q16 | **B** | S3 Batch Replication handles objects that existed before CRR was enabled. CRR only copies new objects. |
| Q17 | **C** | The minimum storage duration is 30 days before transitioning from S3 Standard to Standard-IA or One Zone-IA. |
| Q18 | **C** | S3 Bucket Policies provide centralized, bucket-level access management including cross-account access. |
| Q19 | **C** | DAX is API-compatible with DynamoDB — swap the client SDK and get microsecond reads with almost no code changes. |
| Q20 | **B** | ElastiCache is for general-purpose caching (RDS, sessions, Redis features). DAX is exclusively for DynamoDB. |
| Q21 | **C** | Aurora Global Database spans multiple regions with fast local reads and region-level disaster recovery. |
| Q22 | **B** | ElastiCache in front of RDS offloads reads, allowing you to downsize the RDS instance and reduce costs. |
| Q23 | **C** | Global Accelerator uses static IPs and traffic dials for instant traffic shifting, avoiding DNS caching delays. |
| Q24 | **B, C** | Global Accelerator is ideal for non-HTTP use cases like gaming (UDP) and IoT (MQTT). |
| Q25 | **B** | Global Accelerator provides static IPs and uses traffic dials/endpoint weights for instant, deterministic traffic shifting. |
| Q26 | **A, B, C, D** | CloudWatch alarms can stop, terminate, reboot, or recover EC2 instances. Resize and snapshot are not supported actions. |
| Q27 | **C** | User Pool handles social login authentication; Identity Pool exchanges the token for temporary AWS credentials for S3 access. |
| Q28 | **B** | Cognito User Pools return JWT tokens (ID, access, refresh) after authentication. |
| Q29 | **C** | Identity Pools exchange tokens for temporary IAM credentials (access key, secret key, session token). |
| Q30 | **B** | VPC-enabled Lambda in a private subnet + NAT Gateway gives access to both private resources and the internet. |
| Q31 | **B** | VPC-enabled Lambdas don't get public IPs, so they can't use an IGW directly — they need a NAT Gateway. |
| Q32 | **B, C, D** | You must delete and recreate the queue as FIFO, name it with `.fifo`, and respect the 3,000 msg/s throughput limit. |
| Q33 | **B** | Firehose is fully managed, auto-scales, and delivers to S3/Redshift with zero admin. |
| Q34 | **B** | Data Streams supports custom consumers, sub-second latency, and data replay via configurable retention. |
| Q35 | **B** | Enhanced Fan-Out gives each consumer its own dedicated 2MB/s read throughput per shard. |
| Q36 | **C** | AWS DMS can use S3 as a source and Kinesis as a target with minimal development effort. |
| Q37 | **C** | Kinesis Data Analytics lets you run SQL or Apache Flink queries on streaming data in real-time. |
| Q38 | **B** | Redshift Spectrum queries S3 data in-place using SQL via an existing Redshift cluster. |
| Q39 | **B** | Spectrum requires a Redshift cluster; Athena is serverless and standalone. |
| Q40 | **C** | Global Accelerator provides static IPs, instant failover, and supports TCP + UDP (non-HTTP use cases). |
| Q41 | **B** | DynamoDB throttles requests that exceed provisioned capacity — it rejects, not buffers. |
| Q42 | **C** | Gateway Endpoint for DynamoDB (free) + Interface Endpoint for SNS (Gateway Endpoints don't support SNS). |
| Q43 | **B** | Gateway Endpoint for DynamoDB is free. NAT Gateway would work but costs more for DynamoDB traffic. |
| Q44 | **B** | User Pool authenticates → Identity Pool provides temp credentials → mobile app accesses AWS directly. Minimizes backend. |
| Q45 | **C** | Batch Replication for existing objects + CRR for future uploads. CRR alone won't copy the existing 10TB. |
