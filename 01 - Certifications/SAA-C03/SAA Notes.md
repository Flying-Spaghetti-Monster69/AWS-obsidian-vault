---
type: course
certifications: [SAA-C03]
---

# SAA Notes
****


## Table of contents

- [SAA Notes](#saa-notes)
  - [Table of contents](#table-of-contents)
  - [Concepts](#concepts)
    - [Buffering](#buffering)
    - [Throttling](#throttling)
    - [Buffering vs Throttling in short](#buffering-vs-throttling-in-short)
    - [Disaster Recovery (DR) strategies](#disaster-recovery-dr-strategies)
  - [VPC](#vpc)
    - [VPC sharing within an organization](#vpc-sharing-within-an-organization)
    - [Gateway Endpoints](#gateway-endpoints)
    - [Interface Endpoint](#interface-endpoint)
    - [Gateway Endpoint vs Interface Endpoint](#gateway-endpoint-vs-interface-endpoint)
    - [NAT instance vs NAT gateway](#nat-instance-vs-nat-gateway)
  - [Migrations](#migrations)
    - [NFS migration](#nfs-migration)
  - [EC2](#ec2)
    - [Launch template vs launch configuration](#launch-template-vs-launch-configuration)
    - [Dedicated hosts vs dedicated instances](#dedicated-hosts-vs-dedicated-instances)
    - [How gather the system metadata](#how-gather-the-system-metadata)
  - [FSx](#fsx)
    - [Lustre: what it is \& uses](#lustre-what-it-is--uses)
  - [S3](#s3)
    - [Copying data to other buckets in different regions](#copying-data-to-other-buckets-in-different-regions)
    - [Bucket policies vs IAM policies vs ACLs](#bucket-policies-vs-iam-policies-vs-acls)
    - [Minimum days for transition between storage tiers](#minimum-days-for-transition-between-storage-tiers)
    - [Prevent linking to assets in S3 website - CloudFront Origin Access Control (OAC) for S3](#prevent-linking-to-assets-in-s3-website---cloudfront-origin-access-control-oac-for-s3)
  - [Storage Gateway](#storage-gateway)
    - [Types of Storage Gateways](#types-of-storage-gateways)
    - [SAA Exam Tips for Storage Gateway](#saa-exam-tips-for-storage-gateway)
  - [DynamoDB](#dynamodb)
    - [DynamoDB Accelerator (DAX)](#dynamodb-accelerator-dax)
    - [DAX vs Elasticache](#dax-vs-elasticache)
  - [RDS](#rds)
    - [Types of DBs (EC2, managed, custom)](#types-of-dbs-ec2-managed-custom)
    - [Aurora Global DB](#aurora-global-db)
    - [How to reduce costs](#how-to-reduce-costs)
    - [RDS proxy](#rds-proxy)
  - [Global Acelerator](#global-acelerator)
    - [What is it \& when to use](#what-is-it--when-to-use)
    - [Testing deployments with Global Accelerator](#testing-deployments-with-global-accelerator)
  - [Cloudwatch](#cloudwatch)
    - [Actions for EC2 instances](#actions-for-ec2-instances)
  - [Cognito](#cognito)
    - [User pools](#user-pools)
    - [Identity pools](#identity-pools)
    - [User pools vs identity pools: differences \& which to use](#user-pools-vs-identity-pools-differences--which-to-use)
  - [Lambda](#lambda)
    - [VPC-enabled lambda](#vpc-enabled-lambda)
  - [SQS](#sqs)
    - [Switch from Standard queue to FIFO queue with batching](#switch-from-standard-queue-to-fifo-queue-with-batching)
    - [Amazon SQS Dead-Letter Queues (DLQ)](#amazon-sqs-dead-letter-queues-dlq)
  - [Kinesis Data Streams vs Data Firehose vs Video Streams vs Data Analytics](#kinesis-data-streams-vs-data-firehose-vs-video-streams-vs-data-analytics)
  - [Kinesis Data Streams](#kinesis-data-streams)
    - [Enhanced Fan Out](#enhanced-fan-out)
    - [Streaming data from S3 to Kinesis (via DMS)](#streaming-data-from-s3-to-kinesis-via-dms)
  - [Redshift](#redshift)
    - [Spectrum](#spectrum)
  - [Config](#config)
    - [AWS Config Conformance Packs](#aws-config-conformance-packs)
  - [DX](#dx)
    - [AWS Direct Connect (DX) Resiliency](#aws-direct-connect-dx-resiliency)
  - [Mock Exam Review: Common Mistakes \& Exam Keywords](#mock-exam-review-common-mistakes--exam-keywords)
    - [1. Database Connections \& Serverless Decoupling](#1-database-connections--serverless-decoupling)
    - [2. Spotting the right tool for Data Preparation](#2-spotting-the-right-tool-for-data-preparation)
    - [3. Storage Cost Computations](#3-storage-cost-computations)
    - [4. S3 Lifecycle Transitions and Transfer Acceleration](#4-s3-lifecycle-transitions-and-transfer-acceleration)
    - [5. EC2 Volumes and AMIs](#5-ec2-volumes-and-amis)
    - [6. RDS High Availability vs Scalability](#6-rds-high-availability-vs-scalability)
    - [7. Global Content Delivery (CloudFront vs Route 53)](#7-global-content-delivery-cloudfront-vs-route-53)
    - [8. Auditing API Calls in Near-Real-Time](#8-auditing-api-calls-in-near-real-time)
    - [9. Scheduling Auto Scaling Events](#9-scheduling-auto-scaling-events)
    - [10. EKS and Fine-Grained Security (Least Privilege)](#10-eks-and-fine-grained-security-least-privilege)
    - [11. Secure Cross-Account Private Connectivity (No Peering/Transit)](#11-secure-cross-account-private-connectivity-no-peeringtransit)

  
****

## Concepts

### Buffering

Buffering means putting incoming requests or data into a **temporary queue/buffer** so that the receiving system can process them at its own pace, without losing anything. Think of it as a waiting room — work piles up and gets handled when the system is ready.

**AWS services that use buffering:**
- **Amazon SQS** — queues messages between components so a producer can keep sending even if the consumer is slow
- **Amazon Kinesis Data Streams** — buffers real-time streaming data (clicks, logs, IoT) for consumers to read when ready
- **Amazon MQ / Amazon MSK** — message brokers that hold messages until downstream services consume them
- **Elastic Load Balancer (ALB/NLB)** — buffers incoming connections via surge queues when back-end targets are busy

### Throttling

Throttling means **limiting the rate** at which requests are accepted, so that a service doesn't get overwhelmed. Instead of queuing the excess, it actively rejects or slows down requests that exceed a defined limit. Think of it as a bouncer at the door — once capacity is reached, new arrivals are turned away (usually with a `429 Too Many Requests` error).

**AWS services that use throttling:**
- **Amazon API Gateway** — lets you set rate limits and burst limits per API key/stage; returns 429 when exceeded
- **AWS WAF** — rate-based rules can throttle IPs that send too many requests (helps block DDoS/abuse)
- **AWS Lambda** — has concurrency limits per function/account; excess invocations are throttled
- **Amazon DynamoDB** — throttles reads/writes that exceed provisioned capacity (in provisioned mode)
- **Amazon EC2 / AWS APIs** — all AWS API calls have account-level rate limits; exceeding them triggers throttling

### Buffering vs Throttling in short

 buffering *absorbs* the excess load for later processing; throttling *rejects* the excess load to protect the system.


### Disaster Recovery (DR) strategies

| DR Strategy | What it is | Best when… | Typical RTO | Typical RPO |
|-------------|------------|------------|-------------|-------------|
| **Backup & restore** | Periodic backups (EBS snapshots, RDS snapshots, S3) stored in another region. You rebuild resources from those backups after a failure. | Cost‑sensitive, can tolerate long outages, infrequent change, non‑critical data. | Hours to days (you need to restore & re‑configure). | Hours to days (depends on backup cadence). |
| **Pilot light** | Minimal core infrastructure **not active** (configured but not on) in recovery region (DB instance, essential services); scale‑up after event. | Moderate criticality – want faster recovery than backup, but still save costs by not running full stack. | Tens of minutes to a few hours (spin up full environment). | Minutes to an hour (replicate data continuously, but some lag). |
| **Warm standby** | A scaled‑down, but fully functional version of the environment **running** (active) in another region; scale‑out on failover. | Business needs shorter downtime, can afford some continuous running cost. | Minutes (scale up pre‑existing resources). | Seconds to minutes (data is kept in sync). |
| **Multi‑site (active–active)** | Full production environments running in two or more regions, with traffic distributed; immediate failover. | Mission‑critical systems requiring virtually zero downtime & zero data loss. | < 1 minute (automatic failover). | ~0 (synchronous replication). |


## VPC

### VPC sharing within an organization

**VPC Sharing** (via **AWS Resource Access Manager - RAM**) allows multiple AWS accounts to launch resources into the **same central VPC**.

- **Owner vs Participant:** The VPC Owner creates the network (VPC, subnets, route tables, NACLs) and shares specific **subnets** with Participant accounts.
- **Isolation:** Participants can launch EC2s, RDS, etc., into those shared subnets. They manage their own resources but cannot modify the network configuration or resources owned by other accounts.
- **Why use it?** It simplifies networking. Instead of connecting 50 different VPCs with peering or a Transit Gateway, everyone sits in one big network. Resources can talk privately using **local VPC routing** (low latency, high bandwidth) while keeping billing and permissions separate across accounts.

**SAA exam tip:** If the question mentions **multiple accounts** in an **Organization** needing to communicate with **low overhead**, or complains about the **complexity of managing many VPC peerings**, the answer is **VPC Sharing**. Look for the phrase *"share subnets"* or *"centralized network management with decentralized resource creation"*.

### Gateway Endpoints

A VPC Gateway Endpoint is a **private connection** that lets resources inside your VPC talk to certain AWS services **without going through the internet**. Think of it as a private door from your VPC directly to the service — no internet gateway, NAT gateway, or public IP needed.

**Key facts:**
- **Free** — there's no extra charge for using Gateway Endpoints
- Only available for **two services**: **Amazon S3** and **Amazon DynamoDB**
- You add a route in your **route table** pointing to the endpoint — that's it, traffic is automatically routed privately
- Traffic **never leaves the AWS network**
- You can attach an **endpoint policy** to control which buckets/tables can be accessed through it

### Interface Endpoint

A VPC Interface Endpoint (powered by **AWS PrivateLink**) places an **Elastic Network Interface (ENI) with a private IP** directly into your subnet. Your resources then talk to AWS services through that ENI instead of going over the internet. Think of it as plugging a private network cable from your VPC straight into the AWS service.

**Key facts:**
- Works with **almost every AWS service** (CloudWatch, SNS, SQS, API Gateway, Kinesis, ECS, etc.) — unlike Gateway Endpoints which only cover S3 & DynamoDB
- Creates an **ENI in your subnet** with a private IP → you can attach **Security Groups** to control access
- Supports **private DNS** — so existing code using the default service endpoint (e.g. `sqs.us-east-1.amazonaws.com`) automatically routes through the endpoint, no code changes needed
- **Reachable from on-premises** via VPN or Direct Connect — this is the big differentiator vs Gateway Endpoints
- **Costs money** — hourly fee per ENI + per-GB data processing charge

**Common SAA exam scenarios:**
- Access AWS services from a **private subnet with no internet access** → Interface Endpoint
- Access AWS services from **on-premises** over Direct Connect/VPN → Interface Endpoint
- Keep traffic **off the public internet** for compliance/security → Interface Endpoint

### Gateway Endpoint vs Interface Endpoint

| | **Gateway Endpoint** | **Interface Endpoint (PrivateLink)** |
|---|---|---|
| **Supported services** | S3 and DynamoDB only | Almost all other AWS services |
| **How it works** | Route table entry | Elastic Network Interface (ENI) in your subnet |
| **Cost** | Free | Hourly charge + data processing fee |
| **Access from on-premises** | ❌ Not directly | ✅ Yes (via VPN/Direct Connect) |

**SAA exam tip:** If the question asks about accessing **S3 or DynamoDB privately** from a VPC with **no extra cost**, the answer is **Gateway Endpoint**. If it mentions accessing S3 from **on-premises** through Direct Connect/VPN, think **Interface Endpoint** instead.

### NAT instance vs NAT gateway

![alt text](../../91%20-%20Attachments/Images/NAT%20Gateway%20vs%20NAT%20Instance.png)

## Migrations

### NFS migration

**Question:** A media company has created an AWS Direct Connect connection for migrating its flagship application to the AWS Cloud. 

The on-premises application writes hundreds of video files into a mounted NFS file system daily. 

Post-migration, the company will host the application on an Amazon EC2 instance with a mounted Amazon Elastic File System (Amazon EFS) file system. Before the migration cutover, the company must build a process that will replicate the newly created on-premises video files to the Amazon EFS file system.

**Which of the following represents the MOST operationally efficient way to meet this requirement?**

**Answer:** Configure an AWS DataSync agent on the on-premises server that has access to the NFS file system. Transfer data over the AWS Direct Connect connection to an AWS PrivateLink interface VPC endpoint for Amazon EFS by using a private VIF. Set up an AWS DataSync scheduled task to send the video files to the Amazon EFS file system every 24 hours

AWS DataSync is an online data transfer service that simplifies, automates, and accelerates copying large amounts of data between on-premises storage systems and AWS Storage services, as well as between AWS Storage services.

You can use AWS DataSync to migrate data located on-premises, at the edge, or in other clouds to Amazon S3, Amazon EFS, Amazon FSx for Windows File Server, Amazon FSx for Lustre, Amazon FSx for OpenZFS, and Amazon FSx for NetApp ONTAP.

![alt text](../../91%20-%20Attachments/Images/AWS%20DataSync%20File%20Migration.png)

## EC2

### Launch template vs launch configuration

**Launch Configurations** are the "old way" of defining EC2 parameters for Auto Scaling Groups. They are **immutable** (cannot be edited once created) and lack many modern features.

**Launch Templates** are the "new way." They are **mutable** (via versioning), support newer features, and are recommended for all new setups.

| Feature | Launch Configuration (Legacy) | Launch Template (Modern) |
| :--- | :--- | :--- |
| **Modifiability** | **Immutable** (must create a new one to change settings) | **Versioning** (create v1, v2, v3...) |
| **Scope** | Auto Scaling Groups only | Auto Scaling Groups + Spot Fleets + On-Demand instances |
| **Spot Instances** | Basic support | Advanced support (Spot Fleet, mixed instances) |
| **Recommendation** | Not recommended | **AWS Best Practice** |

**SAA exam tip:**
- If the question asks to **"update"** parameters for an Auto Scaling Group and mentions creating a **"new version"** of the config, the answer is **Launch Template**.
- If the question involves **Spot Fleets** or mixing On-Demand and Spot instances, the answer is **Launch Template**.
- **Launch Configurations** are effectively deprecated. Unless the question specifically asks about maintaining a legacy system, always choose Launch Templates.



### Dedicated hosts vs dedicated instances

Both give you **physical isolation** from other AWS customers, but at different levels of control:

- **Dedicated Instance** — your instance runs on hardware that's **not shared with other AWS accounts**, but you have **no control over which physical server** it lands on. AWS may move it to a different dedicated machine after a stop/start. Think of it as *"I want my own hardware, but I don't care which one."*

- **Dedicated Host** — you get an **entire physical server** allocated to you, and you can see and control **exactly which host** your instances run on (sockets, cores, host ID). Think of it as *"I want THIS specific machine and I need to track it."*

| | **Dedicated Instance** | **Dedicated Host** |
|---|---|---|
| **Isolation** | Hardware not shared with other accounts | Entire physical server is yours |
| **Visibility into hardware** | ❌ No control over placement | ✅ You see sockets, cores, host ID |
| **License control (BYOL)** | ❌ Cannot use server-bound licenses | ✅ Can use per-socket/per-core licenses (Windows Server, SQL Server, Oracle, etc.) |
| **Placement control** | AWS decides which host | You choose the specific host |
| **Cost** | Per-instance pricing + small per-region fee | Per-host pricing (you pay for the whole server) |
| **Compliance** | ✅ Meets "no multi-tenancy" requirements | ✅ Meets "no multi-tenancy" + licensing audit requirements |

**SAA exam tip:** The magic keyword is **"licensing"** or **"BYOL" (Bring Your Own License)**. If the question mentions needing to use **existing software licenses** that are tied to physical sockets, cores, or a specific machine → the answer is **Dedicated Host**. If it just says "hardware must not be shared with other customers" without mentioning licenses → **Dedicated Instance** is usually enough (and cheaper).

### How gather the system metadata

 run on the EC2 instance, **curl http://169.254.169.254/latest/meta-data/**

**The only way to retrieve instance metadata is to use the link-local address, which is 169.254.169.254.** This is a special IP address that is reserved for metadata retrieval and is not accessible from outside the instance. You can use this address to access various types of metadata, such as instance ID, instance type, availability zone, and more.

## FSx

### Lustre: what it is & uses

Amazon FSx for Lustre makes it easy and cost-effective to launch and run the world’s most popular **high-performance file system.**

It is **used for workloads such as machine learning, high-performance computing (HPC), video processing, and financial modeling.** 

The open-source Lustre file system is designed for applications that require fast storage – where you want your storage to keep up with your compute. 

FSx for Lustre **integrates with Amazon S3**, making it easy to process data sets with the Lustre file system. When linked to an S3 bucket, an FSx for Lustre file system transparently presents S3 objects as files and allows you to write changed data back to S3.

FSx for Lustre provides the **ability to both process the 'hot data' in a parallel and distributed fashion as well as easily store the 'cold data' on Amazon S3.** 

## S3

### Copying data to other buckets in different regions

When copying data between buckets (especially cross-region), the right tool depends on whether you are moving **existing data** or setting up a pipeline for **new data**.

| Method | Best for... | Key Characteristics |
| :--- | :--- | :--- |
| **S3 Batch Replication** | **Existing objects** (historical data) | The native way to replicate objects that existed *before* replication rules were enabled. Can also retry failed replications. |
| **S3 Cross-Region Replication (CRR)** | **New objects** (future uploads) | Automatic, asynchronous. Only copies objects uploaded *after* the rule is created. |
| **AWS CLI (`aws s3 sync`)** | **Ad-hoc / Simple copy** | Client-side command. Scans source/target and copies differences. **Warning:** Only copies the *current version* of objects, not the full version history. |

**SAA exam tip:**
- The most common trap: Standard S3 Replication (CRR) **DOES NOT** copy existing files, only new ones.
- If the question asks to replicate **"existing objects"** or **"historical data"** to a new region, the answer is **S3 Batch Replication**.
- If the question asks for a simple command to synchronize two buckets manually, **`aws s3 sync`** is valid, but avoid it for massive migration scenarios where a managed service (like DataSync or Batch Replication) is more robust.



### Bucket policies vs IAM policies vs ACLs

**Bucket policies** in Amazon S3 can be used to add or deny permissions across some or all of the objects within a single bucket. Policies can be attached to users, groups, or Amazon S3 buckets, enabling centralized management of permissions. With bucket policies, you can grant users within your AWS Account or other AWS Accounts access to your Amazon S3 resources.

![alt text](../../91%20-%20Attachments/Images/S3%20Access%20Control%20Comparison.png)

### Minimum days for transition between storage tiers

the minimum storage duration is 30 days before you can transition objects from Amazon S3 Standard to Amazon S3 One Zone-IA or Amazon S3 Standard-IA,

### Prevent linking to assets in S3 website - CloudFront Origin Access Control (OAC) for S3

When designing a website hosted on Amazon S3, you may need to **prevent users from linking directly to the underlying assets in the S3 bucket.** The most secure way to restrict this access is by using an Amazon CloudFront distribution paired with an Origin Access Control (OAC).

**How** **it** **works**:

  - You create an Amazon CloudFront distribution and associate an OAC with it.

  - You then update the S3 bucket policy to grant access permissions strictly to the OAC.

  - As a result, CloudFront can access and serve the files, but users can only access the website files through CloudFront, completely blocking direct access to the S3 bucket.

**Why other common services don't solve this specific issue:**
  - S3 Bucket Policies (Standard): While you can use bucket policies to require specific access rules, configuring them just for a static website URL still leaves the objects directly accessible in the bucket.

  - Amazon Route 53: Route 53 is a highly available DNS web service. Creating an alias record pointing to the static website URL provides a custom domain but still allows users to bypass it and access the S3 objects directly.

  - AWS WAF: AWS WAF evaluates web ACLs to block or allow requests based on conditions you specify. However, deploying WAF on a distribution does not inherently prevent a user from bypassing CloudFront and linking directly to the S3 origin.

**SAA exam tip:** If a question asks how to "prevent users from linking directly to the assets in an S3 bucket", look for the answer that combines Amazon CloudFront with an Origin Access Control (OAC). Do not be tricked into selecting Route 53 or AWS WAF, as neither of these services restricts direct access to the underlying S3 origin on their own.

## Storage Gateway

AWS Storage Gateway is a hybrid cloud storage service that gives your on-premises applications access to virtually unlimited cloud storage. It bridges the gap between your local environment and AWS.

### Types of Storage Gateways

| Type | Protocol | Backend Storage | Best Use Case |
| :--- | :--- | :--- | :--- |
| **S3 File Gateway** | NFS, SMB | Amazon S3 (as objects) | Storing flat files in S3, keeping local access to recent files, accessing data natively in S3. |
| **FSx File Gateway** | SMB | Amazon FSx for Windows | Native Windows file shares with full Active Directory integration and NTFS permissions. |
| **Volume Gateway (Cached)** | iSCSI (Block) | Amazon S3 / EBS Snapshots | Expanding on-premises block storage. Primary data in S3, frequently accessed data cached locally. |
| **Volume Gateway (Stored)** | iSCSI (Block) | Amazon S3 / EBS Snapshots | Low-latency access to *entire* dataset. All data stored locally, backed up asynchronously to S3. |
| **Tape Gateway** | iSCSI (VTL) | Amazon S3 / Glacier | Replacing physical tape backups without changing existing backup software (Veeam, Backup Exec, etc.). |

### SAA Exam Tips for Storage Gateway

- **"NFS or SMB" + "store as objects in S3"** → **S3 File Gateway**. If the question mentions wanting to run AWS analytics (like Athena) on the uploaded files, it must be File Gateway because it translates files directly into S3 objects.
- **"iSCSI" + "low latency for recent data" + "save local space"** → **Volume Gateway (Cached)**. 
- **"iSCSI" + "must have local access to ALL data" + "disaster recovery"** → **Volume Gateway (Stored)**.
- **"Windows File Server" + "SMB" + "NTFS" + "Active Directory"** → **FSx File Gateway**.
- **"iSCSI VTL" + "existing backup software" + "physical tapes"** → **Tape Gateway**.
- **Storage Gateway vs. DataSync:** Storage Gateway is for *continuous, ongoing* hybrid access (keeping data locally while backing it by AWS). DataSync is for *migrating* or making one-time/scheduled bulk transfers of data into AWS.

## DynamoDB

### DynamoDB Accelerator (DAX)

Amazon DynamoDB Accelerator (DAX) is a **fully managed, highly available, in-memory cache for Amazon DynamoDB** that delivers up to a 10 times performance improvement—from milliseconds to microseconds—even at millions of requests per second.

Amazon DynamoDB Accelerator (DAX) is tightly integrated with Amazon DynamoDB—you simply provision a DAX cluster, use the DAX client SDK to point your existing Amazon DynamoDB API calls at the DAX cluster, and let DAX handle the rest. Because DAX is API-compatible with Amazon DynamoDB, **you don't have to make any functional application code changes.** DAX is used to natively cache Amazon DynamoDB reads.

### DAX vs Elasticache

Both are **in-memory caching** solutions, but they serve different purposes:

| | **DAX** | **ElastiCache** |
|---|---|---|
| **What it caches** | Only DynamoDB queries & scans | Anything (DB results, API responses, sessions, etc.) |
| **Works with** | DynamoDB only | Any database or data source (RDS, Aurora, APIs, etc.) |
| **Code changes** | Almost none — swap the DynamoDB SDK client for the DAX client and you're done | You write the caching logic yourself (check cache → miss → query DB → store in cache) |
| **Engines** | Proprietary (built into DynamoDB) | Redis or Memcached |
| **Best for** | Speeding up **read-heavy DynamoDB** workloads with no code refactoring | General-purpose caching, session storage, leaderboards, pub/sub |

**When to pick each:**
- **DAX** → the question says "DynamoDB" + "reduce read latency" or "microsecond response times" → DAX is the answer, it's purpose-built for this
- **ElastiCache** → the question mentions caching for **RDS/Aurora**, storing **session data**, or needing **Redis features** (sorted sets, pub/sub, geospatial) → ElastiCache is the answer

**SAA exam tip:** If the scenario is *exclusively about DynamoDB reads*, pick **DAX**. If it involves any other database, general caching, or session management, pick **ElastiCache**.

## RDS

### Types of DBs (EC2, managed, custom)

![alt text](../../91%20-%20Attachments/Images/RDS%20Custom%20and%20RDS%20Responsibilities.png)

### Aurora Global DB

Amazon Aurora Global Database is designed for globally distributed applications, allowing a single Amazon Aurora database to span multiple AWS regions. It replicates your data with no impact on database performance, enables fast local reads with low latency in each region, and provides disaster recovery from region-wide outages. Amazon Aurora Global Database is the correct choice for the given use-case.

### How to reduce costs

- **Setup Amazon ElastiCache in front of Amazon RDS:** less reads to the main database, being able to downsize without any friction.

### RDS proxy

Amazon RDS Proxy is a fully managed, highly available database proxy for Amazon RDS and Amazon Aurora. Its main job is to sit between your application and your database to handle **connection pooling**.

Opening and closing database connections requires a lot of memory and CPU. Under heavy load (like a flash sale or thousands of Lambda functions firing at once), an application can exhaust connection limits and overwhelm the database, leading to timeouts or application failures. 

**What it does:**
- **Connection Pooling:** It maintains a pool of established connections to the database and reuses them across many client requests. This significantly reduces the compute and memory overhead on the database.
- **Surge Protection:** If there's a massive spike in traffic, RDS Proxy can safely queue (throttle) incoming connection requests instead of letting them straight through to crush the database. 
- **Faster Failover:** Reduces database failover times by up to 66%. If the primary database instance goes down, RDS Proxy automatically routes traffic to the new standby, completely hiding the connection drop from the application.

**SAA Exam Tips / How to spot it:**
- **Exam Keywords:** "connection pooling", "exhausted connections", "database timeouts during spikes", "minimize connection overhead", or "Lambda integrating with RDS/Aurora".
- **RDS Proxy vs. ElastiCache vs. Read Replicas:** Use **RDS Proxy** when the system is timing out due to *database connection saturation* especially for transactional writes. Use **ElastiCache** or **Read Replicas** only if you need to offload *read-heavy* traffic. ElastiCache is volatile and absolutely not suitable for caching durable transactional *writes* before they hit the DB!
- **Classic Decoupling Combo:** For extreme transactional traffic spikes (like a holiday event ticket sale), a perfect architectural pattern is to use **Amazon SQS** to decouple and buffer the purchase events asynchronously, alongside **RDS Proxy** to pool connections to the database.
- **Immediate Fixes:** RDS Proxy is functionally transparent, meaning you can drop it in without re-engineering your database layer or application code.

## Global Acelerator

### What is it & when to use

**AWS Global Accelerator** is a networking service that helps you improve the availability and performance of the applications that you offer to your global users.

AWS Global Accelerator is easy to set up, configure, and manage. It provides static IP addresses that provide a fixed entry point to your applications and eliminate the complexity of managing specific IP addresses for different AWS Regions and Availability Zones (AZs). 

AWS Global Accelerator always routes user traffic to the optimal endpoint based on performance, reacting instantly to changes in application health, your user’s location, and policies that you configure. 

**Global Accelerator is a good fit for non-HTTP use cases**, such as gaming (UDP), IoT (MQTT), or Voice over IP.

### Testing deployments with Global Accelerator

AWS Global Accelerator is excellent for **Blue/Green deployments** and A/B testing because it allows you to shift traffic **instantly**, avoiding the delays caused by **DNS caching**.

- **The Problem:** Traditional DNS-based traffic shifting (like Route 53) relies on TTL (Time To Live). Clients often cache DNS responses, meaning some users keep hitting the old environment long after you've switched.
- **The Solution:** Global Accelerator provides **static IPs** that never change. Behind those IPs, you use **Traffic Dials** (percentage of traffic to a specific Region) or **Endpoint Weights** (percentage to a specific resource) to route traffic.
- **Result:** You can shift 1%, 10%, or 100% of traffic to your new "Green" environment within seconds, with no dependency on client cache clearing.

**SAA exam tip:** Look for keywords like **"immediate failover"**, **"fast regional failover"**, **"avoid DNS caching delays"**, or **"deterministically shift traffic"**. If the scenario demands switching traffic instantly without waiting for TTL propagation, pick **AWS Global Accelerator** over Route 53.

## Cloudwatch

### Actions for EC2 instances

Using Amazon CloudWatch alarm actions, **you can create alarms that automatically stop, terminate, reboot, or recover your Amazon EC2 instances.**

You can use the stop or terminate actions to help you save money when you no longer need an instance to be running. 

You can use the reboot and recover actions to automatically reboot those instances or recover them onto new hardware if a system impairment occurs.

## Cognito

### User pools

A User Pool is basically a **user directory** — it handles all the sign-up and sign-in stuff. Think of it as your app's own "accounts database" managed by AWS.

- Provides **sign-up & sign-in** (email/password, phone, social logins like Google/Facebook/Apple)
- Returns **JWT tokens** (ID token, access token, refresh token) after authentication
- Supports **MFA**, password policies, email/phone verification
- Can customize the login flow with **Lambda triggers** (e.g. pre-sign-up validation)
- Works directly with **API Gateway** — you can use a Cognito User Pool as an authorizer to protect your APIs

**In short:** User Pools answer *"Who is this user?"* (authentication)

### Identity pools

An Identity Pool (also called **Federated Identities**) gives your users **temporary AWS credentials** so they can access AWS services directly (like S3, DynamoDB, etc.).

- Takes a token from a User Pool, Google, Facebook, SAML, or even unauthenticated guests and **exchanges it for temporary IAM credentials**
- Those credentials are scoped by **IAM roles** you define (one role for authenticated users, another for guests)
- Useful when your app needs to **talk directly to AWS services** from the client side (e.g. a mobile app uploading photos straight to S3)

**In short:** Identity Pools answer *"What is this user allowed to do in AWS?"* (authorization)

### User pools vs identity pools: differences & which to use

| | **User Pool** | **Identity Pool** |
|---|---|---|
| **Purpose** | Authentication (sign-in/sign-up) | Authorization (AWS credentials) |
| **Returns** | JWT tokens | Temporary IAM credentials (access key, secret key, session token) |
| **Think of it as** | A login system | A permissions bridge to AWS services |
| **Use when** | You need users to create accounts & log in | You need users to access AWS resources (S3, DynamoDB, etc.) directly |

**They are often used together:** User Pool authenticates the user → the JWT token is passed to an Identity Pool → Identity Pool gives back temporary AWS credentials → user accesses AWS services.

**SAA exam tip:** If the question mentions users needing to sign in (with social providers, SAML, etc.), think **User Pools**. If it mentions giving users direct access to AWS resources (e.g. uploading to S3 from a mobile app), think **Identity Pools**. Many scenarios use both.

## Lambda

### VPC-enabled lambda

By default, Lambda functions run in an AWS-managed environment with **direct internet access**. You only need to connect a Lambda to your VPC if it must access **private resources** (like an RDS database or ElastiCache) that reside in a private subnet.

**The trade-off:** Connecting a Lambda to a VPC removes its default internet access.

**How to get internet access back:**
If your VPC-enabled Lambda needs to reach public resources (public APIs, DynamoDB, S3 without an endpoint), you must:
1. Place the Lambda in a **Private Subnet**.
2. Route outbound traffic through a **NAT Gateway** located in a **Public Subnet**.

**SAA exam tip:**
- **Scenario:** A Lambda function needs to query a private RDS database (needs VPC) **AND** call a third-party payment API (needs Internet).
- **Solution:** Use a **NAT Gateway**.
- **Trap:** Simply attaching an Internet Gateway (IGW) is not enough because VPC-enabled Lambdas do not get public IP addresses. They *must* go through a NAT Gateway.



## SQS

### Switch from Standard queue to FIFO queue with batching

- Delete the existing standard queue and recreate it as a FIFO (First-In-First-Out) queue

- Make sure that the name of the FIFO (First-In-First-Out) queue ends with the .fifo suffix

- Make sure that the throughput for the target FIFO (First-In-First-Out) queue does not exceed 3,000 messages per second

### Amazon SQS Dead-Letter Queues (DLQ)

When decoupling applications with Amazon SQS, you need a robust strategy for **handling messages that repeatedly fail to process.** The architectural best practice is to use an SQS Dead-Letter Queue (DLQ) managed by a redrive policy on the main queue.

**How the architecture works:**

  - You create a separate SQS queue to serve specifically as the dead-letter queue.

  - You configure the main SQS queue with a redrive policy, specifying a maximum receive count (e.g., four times).

  - Once a message fails to be processed and exceeds that receive count, the main SQS queue automatically delivers it to the DLQ.

  - This natively removes the problematic message from the main queue and stores it safely for further investigation.

Why this native solution is the **BEST approach** (and why others fail):

  - **Automated and Native:** The SQS service handles the movement of the message automatically via the redrive policy.

  - **Consumers shouldn't move messages manually**: If the consuming microservice tries to manually add a failed message to a DLQ, the original message will still not be removed from the main SQS queue.

  - **Producers are completely decoupled:** The producing microservice has no way to know whether the consumer successfully processed the message or failed, so it cannot be responsible for DLQ logic.

  - **Queues push, they don't pull:** It is impossible to configure a dead-letter queue to actively "pull" or retrieve failed messages from another queue. The main queue must be configured to push them over.

**SAA exam tip:** If a question asks how to **handle SQS messages that fail to process after multiple retries**, look for the option that relies on configuring the main SQS queue to deliver messages to a dead-letter queue. **Always eliminate answers that require the producer or consumer applications to manually route the failed messages.**

## Kinesis Data Streams vs Data Firehose vs Video Streams vs Data Analytics

| Service | Purpose | Key Features | Best Use Case |
| :--- | :--- | :--- | :--- |
| **Kinesis Data Streams** | **Ingest & buffer** real-time data | Custom consumers, replay capability (retention 1-365 days), shards (manual scaling) | Building custom real-time apps that need to process data with low latency |
| **Kinesis Data Firehose** | **Load/Deliver** data to destinations | Fully managed, auto-scaling, near real-time (60s buffer), transforms data (Lambda) | Loading streaming data into **S3, Redshift, OpenSearch, or Splunk** |
| **Kinesis Data Analytics** | **Process/Analyze** streams with SQL | Real-time aggregation, filtering, joins using SQL or Apache Flink | Calculating running averages, metrics, or filtering stream data in real-time |
| **Kinesis Video Streams** | **Stream Video** | Securely stream video/audio for playback or ML analysis | Security cameras, live video feeds, integration with Rekognition |

**SAA exam tip:**
- **"Custom processing"** or **"real-time sub-second latency"** or **"replay data"** → **Data Streams**
- **"Load into S3/Redshift/OpenSearch"** or **"zero admin / fully managed"** → **Firehose**
- **"SQL queries on streaming data"** or **"real-time metrics/aggregations"** → **Data Analytics**
- **"Camera feeds"** or **"video playback"** → **Video Streams**

*Easy way to remember:* **Streams** is for *doing something* with the data yourself (code). **Firehose** is for *putting the data somewhere* (storage/db).



## Kinesis Data Streams

### Enhanced Fan Out

By default, the 2MB/second/shard output is shared between all of the applications consuming data from the stream. 

You should use enhanced fan-out **if you have multiple consumers retrieving data from a stream in parallel.** 

With enhanced fan-out developers can register stream consumers to use enhanced fan-out and receive their own 2MB/second pipe of read throughput per shard, and this throughput automatically scales with the number of shards in a stream.

**SAA exam tip:** If the question mentions **multiple applications/consumers** reading from the **same Kinesis stream** and experiencing **slow reads, latency, or throughput issues** → the answer is **Enhanced Fan-Out**. Keywords to look for: *"multiple consumers"*, *"parallel processing"*, *"independent read throughput"*, or *"each application needs its own stream data"*.

### Streaming data from S3 to Kinesis (via DMS)

Unexpectedly, **AWS Database Migration Service (DMS)** is the fastest tool to bridge **S3 -> Kinesis**.

- **How it works:** DMS treats the S3 bucket as a **source** endpoint and Kinesis Data Streams as a **target** endpoint.
- **Use case:** You have logs or data landing in S3 and want to ingest them into Kinesis for real-time processing **without writing custom code** (like Lambda functions). DMS creates a task that reads files and streams the records automatically.

**SAA exam tip:** If the question requires **streaming S3 data to Kinesis** with **"least development effort"** or **"fastest implementation"**, pick **AWS DMS**. Don't be fooled by the word "Database" in the name; it handles S3-to-Stream migration perfectly.

## Redshift

### Spectrum

Amazon Redshift Spectrum lets you **run SQL queries directly against data stored in Amazon S3** without having to load or move it into Redshift first. Think of it as extending your Redshift data warehouse to include all the data sitting in S3 — you query it as if it were just another table.

**Key facts:**
- **No data movement** — query S3 data in place (CSV, Parquet, ORC, JSON, etc.)
- Works alongside your regular Redshift tables — you can **JOIN** Redshift data with S3 data in the same query
- Scales out automatically — uses thousands of nodes to scan S3, so even huge datasets are fast
- **Pay per query** — you only pay for the amount of data scanned from S3
- Great for keeping **hot data in Redshift** (frequently queried) and **cold/historical data in S3** (queried occasionally) without loading everything into the cluster

**SAA exam tip:** If the question mentions **querying large amounts of data in S3 using SQL** while already using Redshift, or wants to **analyze data in S3 without loading it** into a data warehouse → the answer is **Redshift Spectrum**. Don't confuse it with **Athena** — Athena is serverless and standalone, while Spectrum **requires an existing Redshift cluster** to run queries.

## Config

### AWS Config Conformance Packs

AWS Config conformance packs are **collections of AWS Config rules and remediation actions.** You can **deploy these packs as a single entity within an account and a Region, or across an entire organization in AWS Organizations.** Think of it as a pre-packaged bundle of governance rules that makes it easy to enforce compliance and automatically fix violations at scale.

**Key differences from similar services:**

- **AWS Security Hub:** Provides a comprehensive view of your security state and checks against specific security industry standards and best practices, rather than a standard set of general governance evaluations.

- **AWS CloudTrail:** Records API calls to facilitate governance and auditing, but it does not make recommendations or provide remediation.

- **AWS Trusted Advisor:** Provides real-time guidance for provisioning resources according to best practices, but it does not provide remediation.

**SAA exam tip:** Look for keywords like **"standardize resource remediation"** or deploying a "standard set of governance evaluations" to "all member accounts in an organization" with the "least amount of operational effort". If you see these, the answer is AWS Config conformance packs.

**Trap warning:** Pay close attention to whether the question asks for remediation. If the prompt requires taking action to fix non-compliant resources, eliminate AWS CloudTrail and AWS Trusted Advisor immediately, as neither provides remediation capabilities.

## DX

### AWS Direct Connect (DX) Resiliency

When designing a hybrid network architecture using AWS Direct Connect (DX), it is crucial to understand that a single DX connection represents a single point of failure. To ensure high availability and resilience for critical workloads, you must design for redundancy to remove that single point of failure.

**When to choose these specific resiliency models:** 
AWS provides a Direct Connect Resiliency Toolkit to help you architect the right level of redundancy.

  - **Choose Maximum Resiliency:** When you have strictly critical workloads and need protection against device failures, connectivity issues, and complete location failures. This is achieved by provisioning separate connections that terminate on separate devices across more than one location.

  - **Choose High Resiliency:** When you need to protect critical workloads against fiber cuts, single device failures, and complete location failures, but don't need the absolute maximum redundancy. This is achieved by provisioning two single connections to multiple locations.

  - **Choose Development and Test Resiliency:** When you are working with non-critical workloads and only need to protect against a single device failure. This is achieved by using separate connections on separate devices within just one location.

Why other common configurations fall short of true resiliency:

  - **VPN on top of DX:** While establishing a VPN tunnel over Direct Connect provides additional encryption options, the underlying DX link is still a single point of failure.

  - **Multiple Virtual Interfaces (VIFs):** Creating multiple virtual interfaces on top of a single DX connection still relies entirely on that one physical connection.

  - **Using a "highly reliable" partner:** Even the most reliable Direct Connect partners experience problems occasionally. A single connection is never highly resilient, regardless of the provider.

**SAA exam tip:** If a question asks how to make a Direct Connect architecture **"highly resilient" or achieve "maximum resiliency",** the correct answer will almost **always involve configuring multiple DX connections across multiple DX locations.** Immediately eliminate any option that relies on a single physical connection, even if it adds VPNs or multiple VIFs.

## Mock Exam Review: Common Mistakes & Exam Keywords

This section contains a recap of specific exam scenarios, concepts, and keywords based on missed mock exam questions. Use this to quickly spot the right AWS service in exam questions.

### 1. Database Connections & Serverless Decoupling
* **The Problem:** Database (e.g., Aurora PostgreSQL) timing out or slowing down during sudden spikes in traffic (like flash sales). 
* **The Solution:** 
  * If the question asks to fix the database connection issues without reengineering: **Amazon RDS Proxy** (manages connection pooling).
  * If the question asks to decouple and process asynchronously: **Amazon SQS** + **EC2 ASG** or **AWS Lambda**.
* **Exam Keywords:** "database timeouts during spikes", "connection pooling", "exhausted connections" ➔ **RDS Proxy**.
* **Exam Keywords:** "buffer", "decouple web tier", "process asynchronously", "serverless to auto-scale" ➔ **Amazon SQS / Lambda**.

### 2. Spotting the right tool for Data Preparation
* **The Problem:** Need a "code-free" or "no-code" visual tool for data preparation, profiling, and sharing data lineage on S3 data (like Parquet files).
* **The Solution:** **AWS Glue DataBrew**.
* **Why not Glue Studio or Athena?** Glue Studio requires some Spark knowledge/code and lacks comprehensive built-in data *profiling*. Athena uses SQL (not code-free).
* **Exam Keywords:** "visually build transformation workflows", "no-code", "data profiling", "column statistics", "non-technical users" ➔ **AWS Glue DataBrew**.

### 3. Storage Cost Computations
* **The Concept:** 
  * **EBS:** You pay for the **PROVISIONED** capacity, not what you use. (e.g., 100GB allocated = you pay for 100GB, even if storing a 1GB file).
  * **EFS & S3:** You pay **ONLY** for what you use.
* **Cost Order for a 1GB file (Cheapest to Most Expensive):** **1. S3 Standard** ($0.023/GB) < **2. EFS Standard** ($0.30/GB) < **3. EBS gp2** ($10/month for 100GB provisioned). 

### 4. S3 Lifecycle Transitions and Transfer Acceleration
* **Invalid Transitions:** S3 strictly follows a "waterfall" down to colder storage. You **cannot** transition "up" to hotter storage or sideways improperly based on days. 
  * *Invalid Examples:* Intelligent-Tiering ➔ Standard. One Zone-IA ➔ Standard-IA.
* **S3TA Charges:** If Amazon determines that S3TA did **not** actually accelerate your transfer, **you are not charged** the S3TA fee. 
* **Exam Keywords:** "Waterfall model", "S3TA did not accelerate transfer" ➔ **No S3TA charges applied**.

### 5. EC2 Volumes and AMIs
* **Boot Volumes:** You **CANNOT** boot an EC2 instance from an HDD volume. Both `st1` (Throughput Optimized HDD) and `sc1` (Cold HDD) are invalid boot volumes. Use SSDs (gp2/gp3, io1/io2) or Instance Store.
* **Copying AMIs:** AMIs are based on underlying EBS snapshots. When you copy an AMI to another region, you are copying the AMI **AND** creating a new snapshot in that destination region. 
* **Exam Keywords:** "Cannot be used as a boot volume" ➔ **st1 or sc1**. "Copy AMI to another region" ➔ Creates **1 AMI and 1 Snapshot** in the destination.

### 6. RDS High Availability vs Scalability
* **Multi-AZ:** **Synchronous** replication. Used for High Availability (HA) & Disaster Recovery. Usually spans at least 2 AZs within a single region.
* **Read Replicas:** **Asynchronous** replication. Used to scale out read-heavy workloads. Can be Cross-AZ or Cross-Region.
* **Exam Keywords:** "Synchronous replication", "automated failover", "disaster recovery" ➔ **Multi-AZ**.
* **Exam Keywords:** "Asynchronous replication", "read-heavy", "offload reads" ➔ **Read Replicas**.

### 7. Global Content Delivery (CloudFront vs Route 53)
* **The Problem:** Need to optimize global loading times (e.g., users in Asia) for a dynamic website hosted **on-premises** in the US, requiring an immediate solution without migrating the backend.
* **The Solution:** **Amazon CloudFront** with a **Custom Origin** pointing to the on-premises server. CloudFront caches at edge locations globally to reduce latency.
* **Exam Keywords:** "Dynamic website", "on-premises backend", "low latency globally", "immediate solution" ➔ **CloudFront with Custom Origin** (Route 53 alone won't cache or reduce latency this way).

### 8. Auditing API Calls in Near-Real-Time
* **The Problem:** Need an automated way to trigger a near-real-time alarm if unexpected/illegal AWS API calls are made. 
* **The Solution:** **Amazon CloudWatch Metric Filters** scanning **AWS CloudTrail Logs**, connected to an **SNS Alarm**.
* **Exam Keywords:** "Near-real-time warnings", "API queries/calls", "track errors" ➔ **CloudWatch Metric Filters + CloudTrail**.

### 9. Scheduling Auto Scaling Events
* **The Problem:** Spikes in workloads happen predictably (e.g., specific hour on the last day of every month).
* **The Solution:** Use an **ASG Scheduled Action**. Set the `desired capacity` to the exact number of instances you need at that specific time to scale out proactively.
* **Exam Keywords:** "Predictable traffic patterns", "designated hour", "last day of the month" ➔ **Scheduled Scaling / Scheduled Action** (set *desired capacity*).

### 10. EKS and Fine-Grained Security (Least Privilege)
* **The Problem:** Securing specific Kubernetes Pods. e.g., Pod A should only access DynamoDB, Pod B should only access S3.
* **The Solution:** **IAM Roles for Service Accounts (IRSA)**. You map specific Kubernetes service accounts to unique IAM roles, enforcing exact least privilege.
* **Exam Keywords:** "Enforce access controls within EKS cluster", "least privilege for Pods", "frontend pods vs backend pods IAM" ➔ **IRSA (IAM Roles for Service Accounts)**.

### 11. Secure Cross-Account Private Connectivity (No Peering/Transit)
* **The Problem:** Connecting privately to a partner's RDS in another VPC without using the internet, VPNs, or VPC peering. 
* **The Solution:** **AWS PrivateLink**. The partner creates a **Network Load Balancer (NLB)** in front of their resources and shares it via a VPC Endpoint Service. The consumer uses an **Interface VPC Endpoint**. 
* **Exam Keywords:** "Partner's VPC", "no internet access", "cannot use VPC Peering or Transit Gateway", "secure private connectivity" ➔ **NLB + AWS PrivateLink**.