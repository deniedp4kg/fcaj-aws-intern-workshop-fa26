---
title: "Week 11 Worklog"
date: 2026-11-23
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Week 11 Objectives:

- Harden **CloudFront Behaviors** (disabling edge caching on `/v1/*` APIs), enable sanitized **API Gateway Access Logging**, and connect **CloudWatch Alarms** to SNS notifications.
- Execute full-system End-to-End (E2E) validation and **Pre-WAF vs. Post-WAF** security testing on CloudFront while correlating **AWS CloudTrail** events with the **SecureTable Audit Dashboard**.
- Author 3 illustrated technical blog posts for the AWS Study Group VN community and finalize the team's product Demo workflow.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | - Hardened **S3 + CloudFront** edge settings and API access logging:<br>&emsp;+ Verified S3 `Block all public access` with CloudFront OAC and confirmed `/v1/*` API behavior uses `CachingDisabled` + `AllViewerExceptHostHeader` so Guest Sessions and staff payloads are never cached<br>&emsp;+ Enabled structured JSON Access Logging on `SecureTable-API` (`dev` stage, 14-day retention, excluding `Authorization` headers/bodies) and wired `SecureTable-Ordering-Errors` & `SecureTable-Kitchen-Errors` alarms to `SecureTable-SystemAlerts` | 23/11/2026 | 23/11/2026 | [CloudFront – Restrict S3 Origin with OAC](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html)<br>[API Gateway – Set Up CloudWatch Logging](https://docs.aws.amazon.com/apigateway/latest/developerguide/set-up-logging.html)<br>[000085 – CloudWatch Alarms](https://000085.awsfcaj.com/2-cloudwatch-monitor/2-3-cloudwatch-alarm/) |
| Tue | - Executed **Round 1 Security Testing (Pre-WAF)** across Staff and Guest QR flows:<br>&emsp;+ Confirmed `401` rejections on missing/tampered JWTs and `403` Lambda blocks when `RECEPTION` or `KITCHEN` accounts attempted unauthorized routes<br>&emsp;+ Verified `T01` QR session binding: scanning before bill opening was rejected; ordering on an `OPEN` bill reserved stock atomically; replaying the old Guest Session after bill closure was rejected | 24/11/2026 | 24/11/2026 | [000135 – Test APIs with Postman](https://000135.awsfcaj.com/3-test-api-by-postman/)<br>[OWASP Top 10:2025](https://owasp.org/Top10/2025/) |
| Wed | - Configured the **AWS WAF Web ACL** on CloudFront (Global) and ran **Round 2 Verification (Post-WAF)**:<br>&emsp;+ Validated legitimate traffic in `Count` mode first (preventing false blocks on shared restaurant Wi-Fi NAT IPs) before switching rules to `Block` against SQLi, XSS, path-traversal, and rate-limit test cases<br>&emsp;+ Recorded `403 Forbidden` blocks, WAF Traffic Overview `Allowed`/`Blocked` counters, and documented direct `execute-api` origin-exposure considerations | 25/11/2026 | 25/11/2026 | [000026 – Testing WAF Rules](https://000026.awsfcaj.com/3-useawswaf/3.4-testingnewrule/)<br>[000026 – WAF Request Logging](https://000026.awsfcaj.com/3-useawswaf/3.5-logging/)<br>[OWASP ZAP](https://www.zaproxy.org) |
| Thu | - Verified dual-layer audit logs and full-team End-to-End (E2E) integration:<br>&emsp;+ Cross-checked 90-day **CloudTrail Event History** against business entries in `SecureTable-AuditLogs` on the **Audit Dashboard** and confirmed `DynamoDB → Exports to S3` jobs reached `COMPLETED`<br>&emsp;+ Walked through Customer → Kitchen → Reception Billing → Inventory → SNS Report delivery to support product Demo recording | 26/11/2026 | 26/11/2026 | [AWS CloudTrail User Guide](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html)<br>[000135 – Test APIs with Frontend](https://000135.awsfcaj.com/4-test-front-end/) |
| Fri | - Authored 3 technical blog posts with custom architecture diagrams for AWS Study Group VN:<br>&emsp;+ Blog 1: Moving secrets out of Lambda `Environment Variables` with Parameter Store / Secrets Manager + Extension caching<br>&emsp;+ Blog 2: Controlling CloudWatch Logs `Never expire` retention and Data Ingestion bills<br>&emsp;+ Blog 3: Serving private S3 images safely via CloudFront OAC | 27/11/2026 | 27/11/2026 | [Parameter Store Lambda Extension](https://docs.aws.amazon.com/systems-manager/latest/userguide/ps-integration-lambda-extensions.html)<br>[CloudWatch Logs Classes](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/CloudWatch_Logs_Log_Classes.html)<br>[AWS Study Group VN](https://www.facebook.com/groups/awsstudygroupfcj) |

### Week 11 Achievements:

- Hardened edge delivery and observability: private S3 enforced via OAC, `/v1/*` caching disabled on CloudFront, token-safe JSON Access Logs active on API Gateway (14-day retention), and Lambda error alarms wired to `SecureTable-SystemAlerts`.
- Completed both **Pre-WAF and Post-WAF** security rounds, confirming open-bill QR session binding, 4-group Cognito RBAC, `403` edge blocking on SQLi/XSS payloads, and dual-layer auditing across CloudTrail Event History and the Audit Dashboard.
- Completed 3 illustrated technical blog posts submitted to the AWS Study Group VN community and validated the full E2E Demo workflow.
