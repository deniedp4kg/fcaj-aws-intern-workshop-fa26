---
title: "Week 3 Worklog"
date: 2026-09-28
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Week 3 Objectives:

- Compare relational (Amazon RDS) and serverless NoSQL (Amazon DynamoDB) databases across architecture, cost model, and access security.
- Build decoupled event-driven messaging flows using Amazon SNS and Amazon SQS.
- Lock down private S3 origins behind Amazon CloudFront using Origin Access Control (OAC).
- Design a structured user research survey for family-owned businesses to ground our capstone project in real operational problems.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | - Practiced relational database deployment with Amazon RDS:<br>&emsp;+ Isolated the RDS instance in a Private DB Subnet Group and restricted Security Group ingress to the application tier<br>&emsp;+ Connected an EC2 sample app to RDS, tested automated backups and snapshot restore, and terminated all instances afterward | 28/09/2026 | 28/09/2026 | [000005 – Get Started with Amazon RDS](https://000005.awsfcaj.com/)<br>[000005 – RDS Backup and Restore](https://000005.awsfcaj.com/6-backup/) |
| Tue | - Practiced NoSQL data modeling with Amazon DynamoDB:<br>&emsp;+ Studied Partition/Sort Keys, Global Secondary Indexes (GSIs), and On-Demand capacity pricing<br>&emsp;+ Executed CRUD operations and compared `Query` vs. `Scan` efficiency via Console, CloudShell, and Python `boto3` | 29/09/2026 | 29/09/2026 | [000060 – DynamoDB Introduction](https://000060.awsfcaj.com/1-introduce/)<br>[000060 – Secondary Indexes](https://000060.awsfcaj.com/1-introduce/1.3-secondaryindexes/)<br>[000060 – Console & CloudShell](https://000060.awsfcaj.com/2-prerequiste/)<br>[000060 – AWS SDK for Python (boto3)](https://000060.awsfcaj.com/3-gettingstartedwithawssdk/) |
| Wed | - Built event-driven messaging pipelines with Amazon SNS & SQS:<br>&emsp;+ Compared Standard vs. FIFO SQS queues<br>&emsp;+ Implemented a 1-to-many Pub/Sub fan-out pattern from an SNS topic to multiple SQS queues<br>&emsp;+ Configured attribute-based Message Filtering policies to drop irrelevant events | 30/09/2026 | 30/09/2026 | [000077 – Architecture & Event Flow](https://000077.awsfcaj.com/1-introduce/1.1-architecture/)<br>[000077 – SQS Queue Selection](https://000077.awsfcaj.com/1-introduce/1.3-sqs/)<br>[000077 – Simple Pub/Sub & Fan-Out](https://000077.awsfcaj.com/3-simplesubpub/)<br>[000077 – Message Filtering](https://000077.awsfcaj.com/4-messagefiltering/) |
| Thu | - Hardened static asset delivery with CloudFront + S3 Origin Access Control:<br>&emsp;+ Configured OAC signed requests from CloudFront to a private S3 bucket<br>&emsp;+ Applied a strict S3 Bucket Policy denying all direct requests outside the CloudFront distribution and tested path invalidations | 01/10/2026 | 01/10/2026 | [000094 – Create S3 Bucket](https://000094.awsfcaj.com/1.1-t%E1%BA%A1o-nh%C3%B3m-s3/)<br>[000094 – Configure CloudFront](https://000094.awsfcaj.com/1.3-c%E1%BA%A5u-h%C3%ACnh-amazon-cloudfront/)<br>[AWS Docs – Restrict S3 Origin with OAC](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html)<br>[AWS Docs – Cache Invalidation](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Invalidation.html) |
| Fri | - Kicked off capstone problem discovery with our 4-member team:<br>&emsp;+ Reviewed FCJ Workforce capstone evaluation criteria<br>&emsp;+ Drafted a 19-question user survey across 5 sections (business profile, daily workflows, bookkeeping & shrinkage pain points, account security habits, digitization needs) and distributed it to family-run shops and eateries | 02/10/2026 | 02/10/2026 | [FCJ – FCJ Workforce Program](https://cloudjourney.awsfcaj.com/8-fcjworkforce/)<br>[AWS Pricing Calculator](https://calculator.aws/) |

### Week 3 Achievements:

- Clarified the trade-offs between RDS and DynamoDB: RDS excels at relational joins but incurs hourly instance/VPC overhead and database password management, whereas DynamoDB On-Demand offers 25 GB permanent Free Tier storage and native IAM Role authorization.
- Built a working SNS → SQS fan-out pipeline with attribute-based filter policies.
- Locked down a private S3 bucket behind CloudFront OAC so assets are exclusively reachable over CloudFront HTTPS endpoints.
- Completed and sent out a 19-question, 5-section survey to small business owners to gather primary evidence before selecting our project topic.
