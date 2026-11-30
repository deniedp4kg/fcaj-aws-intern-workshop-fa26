---
title: "Week 5 Worklog"
date: 2026-10-12
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Week 5 Objectives:

- Master advanced IAM policy evaluation logic (`AssumeRole`, `Condition` operators, and `Explicit Deny`) for fine-grained access control.
- Implement encryption at rest with AWS KMS and audit cryptographic key usage via AWS CloudTrail and Amazon Athena.
- Configure web-layer defense using AWS WAF (Managed Rules, Custom/Rate-based Rules, Request Logging) and credential lifecycle management with AWS Secrets Manager.
- Apply comprehensive security hardening controls to Amazon S3 buckets.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | - Practiced context-aware authorization with IAM Roles & Conditions:<br>&emsp;+ Reviewed AWS request evaluation flow and `Explicit Deny` precedence<br>&emsp;+ Configured admin Switch Role restricted by source IP (`aws:SourceIp`) and active time window (`aws:CurrentTime`) | 12/10/2026 | 12/10/2026 | [000044 – IAM Role & Condition](https://000044.awsfcaj.com/)<br>[AWS Docs – IAM Security Best Practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) |
| Tue | - Practiced data encryption and key auditing with AWS KMS:<br>&emsp;+ Created a Customer Managed Key (CMK) with separated key-admin and key-user policies<br>&emsp;+ Encrypted S3 objects using SSE-KMS and queried CloudTrail logs in Amazon Athena to trace key usage events | 13/10/2026 | 13/10/2026 | [000033 – Encryption at Rest with KMS](https://000033.awsfcaj.com/)<br>[AWS KMS – Pricing](https://aws.amazon.com/kms/pricing/) |
| Wed | - Practiced application-layer protection with AWS WAF:<br>&emsp;+ Deployed a Web ACL combining AWS Managed Rule Groups against SQLi and XSS<br>&emsp;+ Added custom and rate-based blocking rules, enabled WAF request logging, and analyzed per-ACL/per-rule hourly pricing | 14/10/2026 | 14/10/2026 | [000026 – Use AWS WAF](https://000026.awsfcaj.com/3-useawswaf/)<br>[000026 – Testing New Rules](https://000026.awsfcaj.com/3-useawswaf/3.4-testingnewrule/)<br>[000026 – Request Logging](https://000026.awsfcaj.com/3-useawswaf/3.5-logging/)<br>[AWS WAF – Pricing](https://aws.amazon.com/waf/pricing/) |
| Thu | - Practiced secret storage and rotation with AWS Secrets Manager:<br>&emsp;+ Stored RDS database credentials in Secrets Manager instead of plaintext environment variables<br>&emsp;+ Verified runtime secret retrieval from AWS Fargate tasks and tested automated credential rotation | 15/10/2026 | 15/10/2026 | [000096 – Secrets Manager Intro](https://000096.awsfcaj.com/1-intro/)<br>[000096 – Using with RDS](https://000096.awsfcaj.com/3-rds-phase/)<br>[000096 – Using on Fargate](https://000096.awsfcaj.com/4-fargate-phase/)<br>[AWS Secrets Manager – Pricing](https://aws.amazon.com/secrets-manager/pricing/) |
| Fri | - Hardened Amazon S3 buckets following AWS security best practices:<br>&emsp;+ Enforced TLS-only transport (`aws:SecureTransport`) and mandatory server-side encryption via Bucket Policies<br>&emsp;+ Enabled account-level Block Public Access, disabled public ACLs, and audited external exposure using AWS Config and IAM Access Analyzer | 16/10/2026 | 16/10/2026 | [000069 – S3 Security Best Practices](https://000069.awsfcaj.com/)<br>[Well-Architected – Security Pillar](https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/welcome.html) |

### Week 5 Achievements:

- Enforced IP-restricted and time-bounded `AssumeRole` policies using IAM `Condition` blocks.
- Implemented SSE-KMS object encryption and audited exact `Decrypt` and `GenerateDataKey` callers through CloudTrail and Athena queries.
- Built and tested an AWS WAF Web ACL with Managed Rule Groups, rate limiting, and request logging while noting its fixed cost structure (~$5/ACL + $1/rule per month) for budget-aware testing in our project.
- Identified when Secrets Manager adds real value (external API keys or RDS passwords) versus when native IAM Roles suffice (Lambda to DynamoDB), alongside a repeatable 7-point S3 hardening checklist.
