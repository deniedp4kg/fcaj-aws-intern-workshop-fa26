---
title: "Week 9 Worklog"
date: 2026-11-09
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Week 9 Objectives:

- Build a **STRIDE Threat Model** covering Guest QR ordering, Cognito Staff workflows, and scheduled automation in **SecureTable**.
- Map a granular **RBAC Permission Matrix** linking all 5 actor types across **8 AWS Lambda functions** and **18 DynamoDB tables**.
- Audit per-function **IAM Execution Roles & Inline Policies** to enforce strict Least Privilege across compute and backup storage.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | - Mapped Data Flow Diagrams and trust boundaries across the system:<br>&emsp;+ Separated Guest traffic (`Guest → CloudFront → API Gateway /v1/guest/* → GuestServices/Ordering`) from Staff traffic (`Staff → Cognito SecureTable-Staff → API Gateway + SecureTableStaffAuthorizer → Lambda`) | 11/09/2026 | 11/09/2026 | [OWASP Top 10:2025](https://owasp.org/Top10/2025/)<br>[OWASP API Security Top 10](https://owasp.org/API-Security/)<br>[Threat Modeling Manifesto](https://www.threatmodelingmanifesto.org) |
| Tue | - Authored the **STRIDE** threat catalog aligned with the Proposal's risk register:<br>&emsp;+ Modeled external threats: copied static table QR codes used remotely, request-body price tampering, and direct calls to the default `execute-api` endpoint bypassing CloudFront WAF<br>&emsp;+ Modeled internal threats: unlogged inventory adjustments, improper bill closures, and stock manipulation | 11/10/2026 | 11/10/2026 | [Threat Composer (AWS Labs)](https://github.com/awslabs/threat-composer)<br>[OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org) |
| Wed | - Built the **RBAC Permission Matrix** across all 8 Lambda services:<br>&emsp;+ Enforced boundaries between `Guest` sessions (valid strictly while a table is `OCCUPIED` and its bill is `OPEN`) and the 4 Cognito Groups (`RECEPTION`, `KITCHEN`, `INVENTORY`, `ADMIN`)<br>&emsp;+ Mapped read/write permissions across all **18 DynamoDB tables** (`Tables`, `Bills`, `Orders`, `OrderItems` + 2 GSIs, `MenuItems`, `Ingredients`, `Inventory*`, `FinanceLedger`, `AuditLogs`, `GuestSessions`, `Idempotency`, `PendingByIngredient`, `NotificationOutbox`, `ReportDispatch`) | 11/11/2026 | 11/11/2026 | [Cognito – User Pool Groups](https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools-user-groups.html)<br>[OWASP Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html) |
| Thu | - Audited **IAM Execution Roles & Inline Policies** for all 8 Lambdas (`SecureTable-GuestServices`, `Ordering`, `Reception`, `Kitchen`, `AdminDashboard`, `Inventory`, `Report`, `Backup`):<br>&emsp;+ Scoped DynamoDB actions to exact table ARNs rather than `dynamodb:*`<br>&emsp;+ Verified `SecureTable-Backup` S3 write permissions (`s3:PutObject`, `s3:PutObjectAcl`, `s3:AbortMultipartUpload` matching `arn:aws:s3:::securetable-backup/securetable/weekly/*`) so async DynamoDB Export jobs do not fail silently with `AccessDenied` | 11/12/2026 | 11/12/2026 | [IAM Security Best Practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)<br>[DynamoDB – Export to S3](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/S3DataExport.HowItWorks.html) |
| Fri | - Authored the **Lambda Security Code-Review Checklist** and reviewed handlers with Backend:<br>&emsp;+ Enforced backend `cognito:groups` verification (never relying on frontend UI routing alone), server-side menu pricing from `SecureTable-MenuItems`, and sanitized client error payloads | 11/13/2026 | 11/13/2026 | [OWASP Error Handling Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Error_Handling_Cheat_Sheet.html)<br>[Powertools for AWS Lambda (Python)](https://docs.powertools.aws.dev/lambda/python/latest/) |

### Week 9 Achievements:

- Completed a comprehensive **STRIDE Threat Model** covering external QR/API attack vectors and internal operational fraud in full alignment with our team Proposal.
- Mapped a complete access-control contract spanning 5 user actors, 8 Lambda functions, and 18 On-Demand DynamoDB tables.
- Verified per-function **IAM Least Privilege** policies across all 8 Lambdas, proactively catching S3 prefix permission nuances required for asynchronous DynamoDB Export jobs.
