---
title: "Week 11 Worklog"
date: 2026-11-23
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Week 11 Objectives:

- Harden **CloudFront Behaviors** (disabling edge caching on sensitive `/v1/*` APIs), enable sanitized **API Gateway Access Logging**, and wire **CloudWatch Alarms** to SNS notifications.
- Execute **End-to-End (E2E) & Round 1 Security Testing (Pre-WAF)** to verify staff RBAC, open-bill QR session binding, and baseline attack behavior.
- Attach the **AWS WAF Web ACL** on Global/CloudFront scope (validating in `Count` mode prior to `Block`) and initialize the personal Hugo report repository.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | - Verified **S3 + CloudFront** edge security settings in the deployed environment:<br>&emsp;+ Confirmed S3 `Block all public access` is enabled with read access granted solely via CloudFront OAC<br>&emsp;+ Verified both CloudFront Behaviors: `Default (*)` enforcing `Redirect HTTP to HTTPS` to S3, and `/v1/*` routed to API Gateway with `CachingDisabled` and `AllViewerExceptHostHeader` so Guest Sessions and staff responses are never cached | 11/23/2026 | 11/23/2026 | [CloudFront – Restrict S3 Origin with OAC](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html)<br>[000137 – Create CloudFront Distribution](https://000137.awsfcaj.com/4-create-cloud-front/) |
| Tue | - Enabled **Access Logging** on `SecureTable-API` (`dev` stage) and configured operational alarms:<br>&emsp;+ Created a dedicated API Gateway logging IAM Role (`AmazonAPIGatewayPushToCloudWatchLogs`) writing structured JSON to `/aws/apigateway/SecureTable-API-dev-access` (14-day retention) while excluding `Authorization` headers and session bodies<br>&emsp;+ Created the `SecureTable-SystemAlerts` SNS topic and attached `SecureTable-Ordering-Errors` and `SecureTable-Kitchen-Errors` CloudWatch Alarms | 11/24/2026 | 11/24/2026 | [API Gateway – Set Up CloudWatch Logging](https://docs.aws.amazon.com/apigateway/latest/developerguide/set-up-logging.html)<br>[000085 – CloudWatch Alarms](https://000085.awsfcaj.com/2-cloudwatch-monitor/2-3-cloudwatch-alarm/) |
| Wed | - Executed **Round 1 Security Testing (Pre-WAF)** across Staff and Guest QR flows:<br>&emsp;+ Confirmed `401` rejections on missing/tampered JWTs and `403` Lambda blocks when `RECEPTION` or `KITCHEN` accounts attempted unauthorized routes<br>&emsp;+ Validated `T01` QR session lifecycle: scanning before Reception opened a bill was rejected; ordering on an `OPEN` bill reserved ingredients atomically; replaying the old Guest Session after bill closure was rejected | 11/25/2026 | 11/25/2026 | [000135 – Test APIs with Postman](https://000135.awsfcaj.com/3-test-api-by-postman/)<br>[OWASP Top 10:2025](https://owasp.org/Top10/2025/) |
| Thu | - Captured pre-WAF injection baselines and configured the **AWS WAF Web ACL** on CloudFront (Global / `us-east-1` scope):<br>&emsp;+ Recorded baseline evidence of SQLi, XSS, and burst requests reaching API Gateway without edge filtering<br>&emsp;+ Associated the Web ACL with CloudFront, observing legitimate traffic in `Count` mode first (avoiding false blocks on shared restaurant Wi-Fi NAT IPs) before switching rules to `Block` for Round 2 | 11/26/2026 | 11/26/2026 | [000026 – AWS WAF](https://000026.awsfcaj.com/3-useawswaf/)<br>[AWS WAF – Rate-Based Rules](https://docs.aws.amazon.com/waf/latest/developerguide/waf-rule-statement-type-rate-based.html) |
| Fri | - Ran full-team End-to-End (E2E) testing and initialized the personal report repo:<br>&emsp;+ Verified Customer → Kitchen (`Complete`/`Reject`) → Reception Billing → Inventory receipt intake → `SecureTable-Report` email delivery → `SecureTable-Backup` `dry_run`<br>&emsp;+ Forked the FCAJ Hugo template (`fcaj-aws-intern-workshop-fa26`) to prepare GitHub Pages deployment | 11/27/2026 | 11/27/2026 | [000135 – Test APIs with Frontend](https://000135.awsfcaj.com/4-test-front-end/)<br>[FCAJ – Report Template](https://workshop-sample.awsfcaj.com/) |

### Week 11 Achievements:

- Hardened edge delivery and observability: private S3 enforced via OAC, `/v1/*` caching disabled on CloudFront, token-safe JSON Access Logs active on API Gateway (14-day retention), and Lambda error alarms wired to `SecureTable-SystemAlerts`.
- Confirmed end-to-end Guest QR session binding (rejecting orders both prior to bill opening and immediately after bill closure) alongside strict 4-group Cognito RBAC.
- Captured complete Round 1 (Pre-WAF) baseline evidence and staged the CloudFront Web ACL for Round 2 blocking verification.
