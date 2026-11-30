---
title: "Week 7 Worklog"
date: 2026-10-26
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Week 7 Objectives:

- Lock in the **100% Serverless SecureTable** architecture in `ap-southeast-1`, including the reference monthly budget and risk-mitigation table in our shared **Proposal**.
- Rebalance tasks across all 4 teammates to prevent Cloud infrastructure bottlenecks.
- Design a dual authentication model: open-bill-bound **Guest Session Tokens** for QR diners and **Amazon Cognito (`SecureTable-Staff`)** across 4 staff groups.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | - Compared 24/7 3-tier server costs against a pure Serverless model with the team:<br>&emsp;+ Finalized the Serverless stack (S3 + CloudFront, REST API Gateway, Python Lambda, On-Demand DynamoDB, Cognito, EventBridge Scheduler, SNS, CloudWatch, CloudTrail, AWS WAF)<br>&emsp;+ Formulated the Proposal's reference demo budget (10 tables, ~40,000 API requests & 60,000 Lambda invocations/month) at **$5.60/month** ($7.60/month including a $2.00 buffer) | 26/10/2026 | 26/10/2026 | [AWS Pricing Calculator](https://calculator.aws/)<br>[Serverless Applications Lens](https://docs.aws.amazon.com/wellarchitected/latest/serverless-applications-lens/welcome.html) |
| Tue | - Rebalanced 4-member task ownership as Project Lead:<br>&emsp;+ Shifted DynamoDB table creation, S3 frontend hosting, CloudFront setup, and monitoring widgets from Member 3 to Member 2 to eliminate bottlenecks<br>&emsp;+ Updated the 8-week (four 2-week sprint) delivery schedule on the team Project Board | 27/10/2026 | 27/10/2026 | [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html) |
| Wed | - Designed separated Guest and Staff authentication flows:<br>&emsp;+ **Guest flow:** accountless QR scan calling `POST /v1/guest/sessions`, issuing a `Guest Session Token` strictly when the target table is `OCCUPIED` and its bill is `OPEN`<br>&emsp;+ **Staff flow:** `SecureTable-Staff` Cognito User Pool configured as a public SPA using Authorization Code Grant with PKCE (no browser Client Secret, Self-Registration disabled) across 4 groups: `RECEPTION`, `KITCHEN`, `INVENTORY`, and `ADMIN` | 28/10/2026 | 28/10/2026 | [Cognito – User Pool Groups](https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools-user-groups.html)<br>[API Gateway – Cognito Authorizer](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-integrate-with-cognito.html)<br>[OWASP Top 10:2025](https://owasp.org/Top10/2025/) |
| Thu | - Finalized `SecureTable_Architecture.svg` and the *Risks & Mitigations* section of the **Proposal**:<br>&emsp;+ Documented the static QR copying limitation and mitigated remote abuse via open-bill session binding plus Reception dispute review<br>&emsp;+ Mandated two-layer staff enforcement: `SecureTableStaffAuthorizer` at API Gateway (`401`) plus explicit `cognito:groups` checks inside Lambda (`403`) | 29/10/2026 | 29/10/2026 | [Amazon DynamoDB Developer Guide](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Introduction.html) |
| Fri | - Audited **AWS WAF** and **DynamoDB PITR / S3 Backup** cost assumptions:<br>&emsp;+ Documented the distinction between CloudFront Free Plan WAF coverage and standalone Web ACL/rule charges in the Proposal budget notes<br>&emsp;+ Scheduled paid security/backup features around testing milestones to preserve team AWS credits | 30/10/2026 | 30/10/2026 | [AWS WAF – Pricing](https://aws.amazon.com/waf/pricing/)<br>[AWS WAF Developer Guide](https://docs.aws.amazon.com/waf/latest/developerguide/waf-chapter.html) |

### Week 7 Achievements:

- Delivered the bilingual **Proposal** and `SecureTable_Architecture` diagram shared across all 4 team members, backed by a transparent $7.60/month 10-table cost model.
- Rebalanced team responsibilities early so Frontend and Cloud tracks could progress in parallel without blockers.
- Established a frictionless yet controlled dual-auth design: open-bill-scoped `Guest Session Tokens` for diners and OAuth 2.0 PKCE Cognito authentication (`RECEPTION`, `KITCHEN`, `INVENTORY`, `ADMIN`) with backend group verification for staff.
