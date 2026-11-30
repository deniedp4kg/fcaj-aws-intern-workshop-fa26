---
title: "Self-Assessment"
date: 2026-11-30
weight: 6
chapter: false
pre: " <b> 6. </b> "
---

During my internship from **14/09/2026** to **14/12/2026** (with report submission on **30/11/2026**) at **Amazon Web Services Vietnam Co., Ltd.** – **First Cloud AI Journey** program, I was able to bridge classroom Information Security concepts with hands-on AWS cloud engineering.

As part of our 4-member team building **SecureTable** (*a Serverless Restaurant Ingredient & QR Ordering Management System on AWS*), I was responsible for **Application Security (AppSec) & team coordination**. My main contributions included:
- Designing the initial small-business survey, helping narrow our scope to a practical 10-table restaurant model, and rebalancing tasks across teammates to stay on track within an 8-week schedule.
- Modeling threats with STRIDE and defining access boundaries between accountless Guest QR ordering (`Guest Session Token` bound to an open bill) and our 4 Amazon Cognito staff groups (`RECEPTION`, `KITCHEN`, `INVENTORY`, `ADMIN`).
- Reviewing per-function IAM Execution Roles across 8 Lambda functions for least privilege, verifying CloudFront OAC, disabling edge caching on `/v1/*` APIs, setting up sanitized API Gateway Access Logging, and wiring CloudWatch Alarms to SNS.
- Writing API authorization and E2E security test cases, running pre-WAF vs. post-WAF verification tests on CloudFront, managing final team repository synchronization, and reviewing our shared Proposal and Workshop documentation.

Based on my actual performance across the 12 weeks leading up to report submission, here is my honest self-assessment:

| No. | Criteria | Description | Good | Fair | Average |
| :---: | --- | --- | :---: | :---: | :---: |
| 1 | **Technical Knowledge & Skills** | Applying Information Security fundamentals to IAM, Cognito, OAC, WAF, and API testing on AWS | ☐ | ✅ | ☐ |
| 2 | **Learning Ability** | Self-studying AWS documentation and completing labs from VPC/EC2 fundamentals to Serverless services | ☐ | ✅ | ☐ |
| 3 | **Proactiveness** | Proposing service simplifications to fit budget, writing API security tests, and monitoring account spend | ✅ | ☐ | ☐ |
| 4 | **Sense of Responsibility** | Tracking team milestones, completing security testing, weekly worklogs, and document reviews on time for `30/11/2026` | ✅ | ☐ | ☐ |
| 5 | **Discipline** | Enforcing MFA, avoiding daily Root account usage, and cleaning up billable resources after test runs | ✅ | ☐ | ☐ |
| 6 | **Openness to Feedback** | Incorporating feedback from mentors and teammates when refining inventory workflows and RBAC rules | ✅ | ☐ | ☐ |
| 7 | **Communication** | Coordinating clearly with Backend, Frontend, and Cloud teammates on `401`/`403` contracts and documentation | ☐ | ✅ | ☐ |
| 8 | **Teamwork** | Collaborating smoothly across our 4-person team and redistributing tasks when infrastructure work piled up | ✅ | ☐ | ☐ |
| 9 | **Professional Conduct** | Respecting meeting schedules, FCAJ guidelines, and the knowledge-sharing culture of AWS Study Group | ✅ | ☐ | ☐ |
| 10 | **Problem Solving** | Pinpointing root causes such as Cognito Authorizer not checking group claims by itself or missing S3 prefix permissions on DynamoDB exports | ☐ | ✅ | ☐ |
| 11 | **Contribution to Project / Community** | Contributing to SecureTable's security posture, our shared Workshop guide, and 3 technical posts for the study group | ✅ | ☐ | ☐ |
| 12 | **Overall Performance** | Overall fulfillment of learning and project goals throughout the internship | ☐ | ✅ | ☐ |

### Areas for Improvement

- **Deeper cloud log analysis & incident response:** So far I have worked with CloudWatch Logs, API Access Logs, and CloudTrail Event History at demo scale; I want to build stronger query and investigation skills for high-volume production environments.
- **Sharper early-stage effort estimation:** During the ideation weeks, we spent extra time exploring a larger multi-branch franchise concept before settling on a focused single-restaurant Serverless design; I aim to scope and cut complexity faster in future projects.
- **Automating security configuration checks:** Several IAM policy, S3 bucket policy, and WAF checks were verified manually in the AWS Console; moving forward, I want to automate more policy checks directly inside CI workflows.
