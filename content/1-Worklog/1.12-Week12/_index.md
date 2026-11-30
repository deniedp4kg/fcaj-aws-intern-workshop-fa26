---
title: "Week 12 Worklog"
date: 2026-11-30
weight: 12
chapter: false
pre: " <b> 1.12. </b> "
---

### Week 12 Objectives:

- Publish the bilingual Hugo internship report website on GitHub Pages and synchronize the shared team **Proposal** and **Workshop** sections.
- Execute **Round 2 Security Verification (Post-WAF)**, cross-check **AWS CloudTrail** management events against the **SecureTable Audit Dashboard**, and compile the **Before vs. After Security Report**.
- Finalize the presentation deck, rehearse the 15-minute live demo across all 4 teammates, and verify clean post-demo resource teardown procedures (`5.10-Cleanup`).

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | - Deployed the personal internship report website on GitHub Pages (`fcaj-aws-intern-workshop-fa26`):<br>&emsp;+ Configured GitHub Actions building Hugo `0.134.3` to `gh-pages`, updated `baseURL`, and added sub-path image/link render hooks<br>&emsp;+ Integrated the shared `2-Proposal` (with `SecureTable_Architecture.svg`) and `5-Workshop` modules from our team repo, fixing front-matter date formatting for a zero-warning Hugo build | 11/30/2026 | 11/30/2026 | [Hugo Documentation](https://gohugo.io/documentation/)<br>[GitHub Pages Documentation](https://docs.github.com/en/pages)<br>[FCAJ – Report Template](https://workshop-sample.awsfcaj.com/) |
| Tue | - Verified dual-layer auditability across **AWS CloudTrail** and the **SecureTable Audit Dashboard**:<br>&emsp;+ Inspected 90-day **CloudTrail Event History** in `ap-southeast-1` for AWS control-plane events across Lambda, IAM, DynamoDB, and S3<br>&emsp;+ Logged in as `ADMIN` to cross-check business-level entries in `SecureTable-AuditLogs` on the **Audit Dashboard** and verified `DynamoDB → Exports to S3` jobs reached `COMPLETED` | 12/01/2026 | 12/01/2026 | [AWS CloudTrail User Guide](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html)<br>[Serverless Applications Lens](https://docs.aws.amazon.com/wellarchitected/latest/serverless-applications-lens/welcome.html) |
| Wed | - Executed **Round 2 Security Testing (Post-WAF)** on CloudFront:<br>&emsp;+ Switched WAF rules to `Block`, re-ran identical SQLi, XSS, path-traversal, and rate-limit test suites alongside an OWASP ZAP baseline scan<br>&emsp;+ Captured `403 Forbidden` responses and WAF Traffic Overview `Allowed`/`Blocked` metrics; documented the architectural boundary around direct `execute-api` access to highlight why defense-in-depth (`SecureTableStaffAuthorizer` + Guest Session checks + Lambda RBAC) remains essential | 12/02/2026 | 12/02/2026 | [000026 – Testing WAF Rules](https://000026.awsfcaj.com/3-useawswaf/3.4-testingnewrule/)<br>[000026 – WAF Request Logging](https://000026.awsfcaj.com/3-useawswaf/3.5-logging/)<br>[OWASP ZAP](https://www.zaproxy.org) |
| Thu | - Authored the **Before vs. After Security Assessment Report** and finalized the team slide deck:<br>&emsp;+ Compiled quantitative Round 1 vs. Round 2 comparison tables mapped to the AWS Well-Architected Security Pillar alongside Cost Explorer spend evidence<br>&emsp;+ Completed the 15-slide narrative connecting user survey findings → QR Serverless architecture → atomic DynamoDB stock transactions → live security defense results | 12/03/2026 | 12/03/2026 | [Well-Architected – Security Pillar](https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/welcome.html)<br>[AWS Cost Explorer](https://docs.aws.amazon.com/cost-management/latest/userguide/ce-what-is.html) |
| Fri | - Rehearsed the timed 15-minute live Demo with all 4 teammates and verified cleanup procedures:<br>&emsp;+ Practiced Reception table open → Guest QR order → Kitchen processing → Inventory intake → Bill closure → Admin report & Audit Dashboard → live attack/block showcase (with a recorded backup video)<br>&emsp;+ Verified ordered teardown steps across EventBridge Schedules, CloudWatch Alarms/Logs, CloudFront, API Gateway, 8 Lambdas, Cognito, PITR + 18 DynamoDB tables, S3, and SNS | 12/04/2026 | 12/04/2026 | [AWS Security Incident Response Guide](https://docs.aws.amazon.com/whitepapers/latest/aws-security-incident-response-guide/welcome.html) |

### Week 12 Achievements:

- Published the bilingual Hugo internship report website on GitHub Pages with all 12 synchronized Worklog weeks alongside our shared Proposal and Workshop sections.
- Completed **Round 2 Security Verification (Post-WAF)** and the **Before vs. After Security Report**, demonstrating edge blocking via AWS WAF working in tandem with Guest Session validation, Cognito Authorizer, Lambda RBAC, and dual-layer auditing (CloudTrail + Audit Dashboard).
- Completed full-team rehearsals for the 15-minute live demo and verified complete resource cleanup steps to prevent any residual AWS charges.
