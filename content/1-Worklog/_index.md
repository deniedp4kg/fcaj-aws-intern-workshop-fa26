---
title: "Worklog"
date: 2026-11-30
weight: 1
chapter: false
pre: " <b> 1. </b> "
---

This section records my internship worklog in the **First Cloud AI Journey (FCAJ) – AWS Vietnam** program, from **14/09/2026** to **14/12/2026** with report submission on **30/11/2026**.

Within our 4-member Cybersecurity capstone team building **SecureTable** (*a Serverless Restaurant Ingredient & QR Ordering Management System on AWS*, deployed in `ap-southeast-1`), I served as **Application Security (AppSec) Engineer & Project Lead (Member 4)**. This log documents my hands-on progression through core AWS services from a security perspective, user research with small eateries, team coordination on our shared Proposal and Workshop, dual-flow access control design (Guest QR Session Tokens & Cognito Staff RBAC), least-privilege IAM audits across 8 Lambda functions and 18 DynamoDB tables, and before/after security testing with AWS WAF.

**How this worklog is maintained:** Every working day I recorded completed tasks, configurations verified in the AWS Console/CLI, official reference links, and technical blockers; at the end of each week, those notes were consolidated into weekly objectives, daily task breakdowns, and concrete deliverables up to the **30/11/2026** report submission milestone.

**The journey spans three main phases:**

- **Phase 1 – AWS Foundations & User Problem Discovery (Weeks 1–5):** Completed core FCAJ hands-on labs (account hardening, cost governance, IAM, VPC, EC2, S3, CloudFront, RDS, DynamoDB, SNS/SQS, Lambda, API Gateway, Cognito, KMS, and WAF) while designing and running a survey for family-owned food businesses.
- **Phase 2 – SecureTable Formulation, Proposal & Serverless Optimization (Weeks 6–8):** Audited reference F&B architectures, steered the pivot to a 100% Serverless design ($7.60/month reference budget for a 10-table restaurant), balanced workloads across 4 members, co-authored the project *Proposal* and architecture diagram, and streamlined security and S3 backup services.
- **Phase 3 – Security Hardening, Observability, E2E/WAF Testing & Report Submission (Weeks 9–12):** Authored the STRIDE threat model, enforced access boundaries across Guest QR sessions and 4 Cognito Staff groups (`RECEPTION`, `KITCHEN`, `INVENTORY`, `ADMIN`), audited per-function IAM Execution Roles across 8 Lambdas, configured API Gateway Access Logging and CloudWatch Alarms, executed Pre-WAF & Post-WAF security verification, and finalized repository synchronization, Workshop docs, and the bilingual internship report for **30/11/2026** submission.

### Weekly Worklog Index:

**Week 1:** [AWS Account Hardening, Cost Governance, and Multi-AZ VPC Networking](1.1-week1/) *(14/09/2026 – 18/09/2026)*

**Week 2:** [Hybrid Site-to-Site VPN, EC2 Operations, IAM Roles, AWS CLI, and S3 – CloudFront Delivery](1.2-week2/) *(21/09/2026 – 25/09/2026)*

**Week 3:** [RDS & DynamoDB Databases, Event-Driven SNS/SQS, CloudFront OAC, and User Survey Design](1.3-week3/) *(28/09/2026 – 02/10/2026)*

**Week 4:** [Serverless Applications with Lambda – API Gateway – SAM, Cognito Auth, and Survey Analysis](1.4-week4/) *(05/10/2026 – 09/10/2026)*

**Week 5:** [Cloud Security Deep Dive: IAM Conditions, KMS Encryption, AWS WAF, and S3 Hardening](1.5-week5/) *(12/10/2026 – 16/10/2026)*

**Week 6:** [Reference Codebase Audit, AWS Backup – CloudWatch Labs, and Initial Proposal Drafting](1.6-week6/) *(19/10/2026 – 23/10/2026)*

**Week 7:** [SecureTable Serverless Architecture, Proposal Cost Budgeting, Workload Balancing, and QR/Cognito Auth Design](1.7-week7/) *(26/10/2026 – 30/10/2026)*

**Week 8:** [Security & Storage Optimization, DynamoDB Ingredient Transaction Review, and Repo Incident Response](1.8-week8/) *(02/11/2026 – 06/11/2026)*

**Week 9:** [STRIDE Threat Modeling, 8-Lambda / 18-Table RBAC Matrix, and Least-Privilege IAM Review](1.9-week9/) *(09/11/2026 – 13/11/2026)*

**Week 10:** [Reporting & PITR S3 Export Verification, Python AppSec Test Suite, and Workshop Authoring](1.10-week10/) *(16/11/2026 – 20/11/2026)*

**Week 11:** [CloudFront/API Logging Hardening, Pre/Post-WAF Security Verification, CloudTrail – Audit Dashboard Check & Technical Blogs](1.11-week11/) *(23/11/2026 – 27/11/2026)*

**Week 12:** [Final Team Repository Sync, Architecture & Workshop Audit, and Internship Report Submission](1.12-week12/) *(30/11/2026)*
