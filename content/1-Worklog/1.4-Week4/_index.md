---
title: "Week 4 Worklog"
date: 2026-10-05
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Week 4 Objectives:

- Master core AWS Serverless building blocks: AWS Lambda, Amazon API Gateway, AWS SAM, and Amazon Cognito.
- Protect REST API endpoints using Cognito User Pools and JWT-based API Gateway Authorizers.
- Consolidate survey responses from local food businesses and align our team around a high-impact capstone domain.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | - Built event-driven Serverless functions with AWS Lambda:<br>&emsp;+ Created an S3-triggered image-processing Lambda function<br>&emsp;+ Scoped dedicated IAM Execution Roles granting least-privilege access to target S3 buckets and DynamoDB tables | 10/05/2026 | 10/05/2026 | [000078 – Lambda S3 Image Resize](https://000078.awsfcaj.com/2-resize-image-function/)<br>[000078 – Lambda Write to DynamoDB](https://000078.awsfcaj.com/3-write-data-to-dynaomodb/)<br>[AWS Docs – IAM Best Practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) |
| Tue | - Synthesized survey findings from family-owned eateries and small shops:<br>&emsp;+ Extracted 3 recurring pain points: paper-ticket order mix-ups, unexplained ingredient shrinkage, and shared staff credentials<br>&emsp;+ Noted usability constraints for non-technical shop owners to keep future UI workflows streamlined | 10/06/2026 | 10/06/2026 | [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html) |
| Wed | - Led a team evaluation session matching candidate ideas against FCAJ graduation rubrics:<br>&emsp;+ Compared restaurant/ingredient management against construction and general retail proposals<br>&emsp;+ Selected the F&B operations domain where all 4 Cybersecurity majors could showcase strong application and cloud security controls | 10/07/2026 | 10/07/2026 | [FCJ – FCJ Workforce Program](https://cloudjourney.awsfcaj.com/8-fcjworkforce/)<br>[Serverless Applications Lens](https://docs.aws.amazon.com/wellarchitected/latest/serverless-applications-lens/welcome.html) |
| Thu | - Packaged and deployed a full-stack Serverless sample using AWS SAM:<br>&emsp;+ Declared API Gateway routes, Lambda handlers, and DynamoDB tables in a single SAM template<br>&emsp;+ Tested end-to-end API requests from the web client and inspected execution traces in CloudWatch Logs | 10/08/2026 | 10/08/2026 | [000066 – Serverless with Lambda, API Gateway & SAM](https://000066.awsfcaj.com/) |
| Fri | - Implemented user authentication with Amazon Cognito:<br>&emsp;+ Created a Cognito User Pool with password complexity policies and an App Client<br>&emsp;+ Attached a Cognito User Pool Authorizer to API Gateway to validate JWT signatures prior to Lambda invocation | 10/09/2026 | 10/09/2026 | [000081 – Create User Pool](https://000081.awsfcaj.com/2-create-user-pool/)<br>[000081 – Create API & Lambda](https://000081.awsfcaj.com/3-create-api-and-lambda-function/)<br>[000081 – Test with Frontend](https://000081.awsfcaj.com/4-test-front-end/)<br>[AWS Docs – Cognito Authorizer for REST API](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-integrate-with-cognito.html) |

### Week 4 Achievements:

- Deployed event-driven Lambda functions backed by least-privilege IAM Execution Roles across S3 triggers and DynamoDB writes.
- Stood up a SAM-managed Serverless application protected by a Cognito User Pool Authorizer, confirming `401 Unauthorized` enforcement on unauthenticated requests.
- Distilled 3 evidence-backed user insights (manual order errors, untracked stock loss, and lack of role separation) that anchored our team's decision to build a security-focused restaurant management platform on AWS.
