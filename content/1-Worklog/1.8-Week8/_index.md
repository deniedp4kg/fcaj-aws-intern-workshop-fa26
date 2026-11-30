---
title: "Week 8 Worklog"
date: 2026-11-02
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Week 8 Objectives:

- Propose and finalize security and storage optimizations for **SecureTable** suited to a small-restaurant Serverless footprint.
- Audit atomic data-consistency controls (**DynamoDB Transactions**, **TTL**, **Idempotency-Key**) across ingredient reservation, kitchen processing, bill closing, and stock reconciliation.
- Review team infrastructure Pull Requests as Project Lead and coordinate same-day remediation of repository data-exposure incidents.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | - Submitted an AWS service optimization proposal for team review:<br>&emsp;+ Dropped Amazon GuardDuty (unnecessary overhead for a small serverless scope) and AWS Secrets Manager (IAM Execution Roles authenticate Lambda to DynamoDB without stored passwords)<br>&emsp;+ Paired default 90-day CloudTrail Event History with dedicated application `SecureTable-AuditLogs` | 02/11/2026 | 02/11/2026 | [Amazon GuardDuty – Pricing](https://aws.amazon.com/guardduty/pricing/)<br>[AWS Secrets Manager – Pricing](https://aws.amazon.com/secrets-manager/pricing/)<br>[Well-Architected – Cost Optimization](https://docs.aws.amazon.com/wellarchitected/latest/cost-optimization-pillar/welcome.html) |
| Tue | - Designed S3 storage separation and scheduled reporting/backup flows:<br>&emsp;+ Isolated the OAC-fronted S3 Frontend bucket from the private `securetable-backup` bucket<br>&emsp;+ Configured **S3 Lifecycle** transitions to **S3 Glacier Flexible Retrieval** for weekly table exports and adopted **EventBridge Scheduler + Amazon SNS** for automated reports | 03/11/2026 | 03/11/2026 | [Amazon S3 – Object Lifecycle](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lifecycle-mgmt.html)<br>[Amazon EventBridge Scheduler](https://docs.aws.amazon.com/scheduler/latest/UserGuide/what-is-scheduler.html) |
| Wed | - Reviewed concurrency and session-expiration safeguards on DynamoDB:<br>&emsp;+ Verified **DynamoDB Transactions** and conditional writes so simultaneous guest orders cannot over-allocate stock<br>&emsp;+ Enabled **Time to Live (TTL)** on `SecureTable-GuestSessions` (`expires_at`) and `SecureTable-Idempotency` (`ttl`), ensuring Lambda still validates session timestamps explicitly since TTL eviction is asynchronous | 04/11/2026 | 04/11/2026 | [DynamoDB – Transactions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/transaction-apis.html)<br>[DynamoDB – Time to Live (TTL)](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/TTL.html) |
| Thu | - Audited detailed inventory and billing state machines:<br>&emsp;+ Checked table transitions (`FREE` ↔ `OCCUPIED`) and bill lifecycle (`OPEN` → `CLOSING` → finalized closure releasing the table)<br>&emsp;+ Reviewed receipt intake (`InventoryReceipts`), receipt adjustments (`InventoryCorrections`), stock counts (`InventoryCounts`), and removal of non-core HR shift scheduling | 05/11/2026 | 05/11/2026 | [Well-Architected – Reliability Pillar](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/welcome.html) |
| Fri | - Reviewed stacked infrastructure PRs and led repository incident response:<br>&emsp;+ Enforced immediate revocation and rotation of an IAM Access Key exposed in a configuration screenshot<br>&emsp;+ Coordinated Git history scrubbing to remove raw `.xlsx` survey spreadsheets and strengthened `.gitignore` rules | 06/11/2026 | 06/11/2026 | [GitHub – Removing Sensitive Data](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository)<br>[AWS Docs – Manage Access Keys](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_access-keys.html)<br>[Gitleaks](https://github.com/gitleaks/gitleaks) |

### Week 8 Achievements:

- Streamlined the **SecureTable** service footprint by cutting GuardDuty and Secrets Manager while isolating S3 Frontend assets from `securetable-backup` (backed by S3 Glacier Flexible Retrieval lifecycle rules).
- Hardened business data consistency through **DynamoDB Transactions**, **Idempotency-Key** replay protection, and explicit session-expiry validation alongside DynamoDB **TTL**.
- Maintained strict PR review gates on `main` and resolved credential and survey-data leaks on the same day they were detected.
