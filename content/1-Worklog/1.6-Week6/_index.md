---
title: "Week 6 Worklog"
date: 2026-10-19
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Week 6 Objectives:

- Audit a reference central-kitchen & franchise codebase (`CenFraMS`) to identify operational anti-fraud and auditability requirements for our project.
- Practice centralized observability with Amazon CloudWatch and automated backup/restore verification with AWS Backup.
- Draft the initial **Proposal** structure for **SecureTable** (QR table ordering & ingredient tracking) and establish 4-member team governance.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | - Reviewed the reference *CenFraMS* codebase from an AppSec perspective:<br>&emsp;+ Evaluated existing JWT, RBAC, BCrypt, and S3 controls while noting critical gaps for small eateries: no table-bound QR ordering sessions, no edge WAF protection, and no dedicated business `AuditLogs` to investigate stock discrepancies | 19/10/2026 | 19/10/2026 | [OWASP API Security Top 10](https://owasp.org/API-Security/)<br>[Well-Architected – Security Pillar](https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/welcome.html) |
| Tue | - Outlined the **Proposal** document for **SecureTable** in Region `ap-southeast-1`:<br>&emsp;+ Defined 5 user groups: `Guest` (accountless table QR ordering), `Reception`, `Kitchen`, `Inventory`, and `Admin`<br>&emsp;+ Designed structured `AuditLogs` fields to trace sensitive inventory and billing actions | 20/10/2026 | 20/10/2026 | [AWS CloudTrail User Guide](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html)<br>[OWASP Logging Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html) |
| Wed | - Practiced centralized logging and alerting with Amazon CloudWatch:<br>&emsp;+ Streamed execution logs into CloudWatch Log Groups for troubleshooting<br>&emsp;+ Published custom metrics and wired CloudWatch Alarms to SNS notifications | 21/10/2026 | 21/10/2026 | [000085 – CloudWatch Logs](https://000085.awsfcaj.com/2-cloudwatch-monitor/2-1-cloudwatch-log/)<br>[000085 – Custom Metrics](https://000085.awsfcaj.com/2-cloudwatch-monitor/2-2-cloudwatch-metric/)<br>[000085 – CloudWatch Alarms](https://000085.awsfcaj.com/2-cloudwatch-monitor/2-3-cloudwatch-alarm/) |
| Thu | - Practiced backup and recovery workflows using AWS Backup:<br>&emsp;+ Configured scheduled Backup Plans with job status notifications<br>&emsp;+ Ran a full restore verification test and analyzed archival storage vs. RPO/RTO trade-offs | 22/10/2026 | 22/10/2026 | [000013 – AWS Backup Introduction](https://000013.awsfcaj.com/1-introduce/)<br>[000013 – Create Backup Plan](https://000013.awsfcaj.com/3-createbackupplan/)<br>[000013 – Enable Notifications](https://000013.awsfcaj.com/4-enablenoti/)<br>[000013 – Test Restore](https://000013.awsfcaj.com/5-testrestore/) |
| Fri | - Facilitated our 4-member scope alignment meeting as Project Lead:<br>&emsp;+ Defined 4 specialized tracks (Backend, Frontend, Cloud/Infra, AppSec/Project Lead)<br>&emsp;+ Dropped multi-branch central-kitchen complexity to focus deeply on synchronized QR ordering, kitchen fulfillment, ingredient reservation/deduction, and billing for a single small restaurant | 23/10/2026 | 23/10/2026 | [AWS Well-Architected – Operational Excellence](https://docs.aws.amazon.com/wellarchitected/latest/operational-excellence-pillar/welcome.html) |

### Week 6 Achievements:

- Defined the core security architecture for **SecureTable**: decoupling accountless Guest QR ordering sessions from Cognito-authenticated Staff portals while enforcing backend role checks and business `AuditLogs`.
- Verified end-to-end CloudWatch log/alarm alerting and AWS Backup restore procedures.
- Drafted the initial **Proposal** outline and narrowed MVP scope to a 10-table single-restaurant footprint achievable with high quality in 8 weeks.
