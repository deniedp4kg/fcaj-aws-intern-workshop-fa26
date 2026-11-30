---
title: "Week 10 Worklog"
date: 2026-11-16
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Week 10 Objectives:

- Validate the security and reliability of scheduled reporting (`SecureTable-Report`) and weekly backups across **13 business DynamoDB tables** (`PITR` + `DynamoDB Export to S3`).
- Establish an AWS-compliant **Security Test Plan & Rules of Engagement** and build an automated Python AppSec testing suite.
- Co-author and review the Security Hardening, Monitoring, and End-to-End Testing modules of our shared **Workshop** guide.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | - Audited the two decoupled automation pipelines:<br>&emsp;+ **Reporting:** EventBridge Scheduler invoking `SecureTable-Report`, tracking delivery state in `SecureTable-ReportDispatch`, and publishing admin emails via Amazon SNS<br>&emsp;+ **Backups:** verified **Point-in-Time Recovery (PITR)** prerequisites on all 13 business tables before `SecureTable-Backup` triggers `DynamoDB Export to S3` with S3 Glacier Flexible Retrieval lifecycle rules | 11/16/2026 | 11/16/2026 | [Amazon EventBridge Scheduler](https://docs.aws.amazon.com/scheduler/latest/UserGuide/what-is-scheduler.html)<br>[DynamoDB – Point-in-Time Recovery](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/PointInTimeRecovery.html)<br>[DynamoDB – Export to S3](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/S3DataExport.HowItWorks.html) |
| Tue | - Authored the **Security Test Plan & Rules of Engagement**:<br>&emsp;+ Aligned all test activity with the *AWS Customer Penetration Testing Policy* (strictly targeting our `ap-southeast-1` environment, zero volumetric DoS, bounded rate-limit probes)<br>&emsp;+ Covered both `/v1/guest/*` routes (Guest Session Token & open-bill validation) and Staff APIs (`SecureTableStaffAuthorizer` & `cognito:groups` checks) | 11/17/2026 | 11/17/2026 | [AWS Penetration Testing Policy](https://aws.amazon.com/security/penetration-testing/)<br>[OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) |
| Wed | - Configured AppSec tools and built automated authorization test scripts:<br>&emsp;+ Set up Postman, Burp Suite Community, OWASP ZAP, and Python (`requests`, `boto3`)<br>&emsp;+ Wrote scripts sweeping role-by-endpoint access across `RECEPTION`, `KITCHEN`, `INVENTORY`, and `ADMIN` alongside unauthenticated and expired Guest Session cases | 11/18/2026 | 11/18/2026 | [PortSwigger Web Security Academy](https://portswigger.net/web-security)<br>[OWASP ZAP](https://www.zaproxy.org)<br>[Boto3 Cognito IDP Docs](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/cognito-idp.html) |
| Thu | - Developed repeatable attack-simulation scripts:<br>&emsp;+ Built JWT payload-tampering tests mutating `cognito:groups` to `ADMIN` to verify `401` signature rejection at API Gateway<br>&emsp;+ Assembled SQLi, XSS, path-traversal, oversized-body, and duplicate-order `Idempotency-Key` replay test cases | 11/19/2026 | 11/19/2026 | [RFC 7519 – JSON Web Token](https://datatracker.ietf.org/doc/html/rfc7519)<br>[AWS Serverless Security Workshop](https://github.com/aws-samples/aws-serverless-security-workshop) |
| Fri | - Co-authored and reviewed the 10-part **SecureTable Workshop** (`5.1` through `5.10`):<br>&emsp;+ Contributed detailed verification procedures for *5.8 – Security Hardening & System Monitoring* and *5.9 – End-to-End System Testing*<br>&emsp;+ Cross-checked terminology consistency across English and Vietnamese Proposal and Workshop pages | 11/20/2026 | 11/20/2026 | [Well-Architected – Security Pillar](https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/welcome.html)<br>[AWS WAF Developer Guide](https://docs.aws.amazon.com/waf/latest/developerguide/waf-chapter.html) |

### Week 10 Achievements:

- Validated operational and security safeguards for scheduled SNS reporting and weekly 13-table DynamoDB exports to S3 (emphasizing checking `COMPLETED` status in `Exports to S3` rather than relying solely on Lambda invocation success).
- Completed a policy-compliant Python security testing toolkit covering both Guest QR sessions and all 4 Cognito Staff groups.
- Delivered bilingual drafts of the Security Hardening, Monitoring, and E2E Testing sections for our shared Workshop guide.
