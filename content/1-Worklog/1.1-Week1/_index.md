---
title: "Week 1 Worklog"
date: 2026-09-14
weight: 1
chapter: false
pre: " <b> 1.1. </b> "
---

### Week 1 Objectives:

- Understand the First Cloud AI Journey (FCAJ) program guidelines, self-paced workshop methodology, and cloud account risk management principles.
- Secure the new AWS account from day one by enforcing MFA on the Root user, delegating administration to a dedicated IAM User, and setting up budget alerts.
- Complete the AWS Promotional Credit onboarding tasks and establish a strict post-lab resource cleanup habit.
- Design and deploy a Multi-AZ Amazon VPC while comparing stateful and stateless network access controls.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | - Attended FCAJ program onboarding and reviewed internship rules<br>- Created AWS account, enabled Virtual MFA on the Root user, and retired Root from daily tasks<br>- Configured AWS Budgets with email threshold notifications<br>- Created IAM Admin Group and personal IAM User (with MFA); reviewed AWS Support case workflow | 14/09/2026 | 14/09/2026 | [000001 – Account Setup & Credits](https://000001.awsfcaj.com/3-chi%E1%BA%BFn-l%C6%B0%E1%BB%A3c-nh%E1%BA%ADn-%C4%91%E1%BB%A7-200-credit/)<br>[AWS Docs – MFA for Root User](https://docs.aws.amazon.com/IAM/latest/UserGuide/enable-virt-mfa-for-root.html)<br>[000007 – Create AWS Budget](https://000007.awsfcaj.com/1-create-budget/)<br>[000002 – IAM Admin Group & User](https://000002.awsfcaj.com/2-create-admin-user-and-group/)<br>[000009 – AWS Support Plans](https://000009.awsfcaj.com/1-support-plans/) |
| Tue | - Completed all 5 exploration tasks to unlock AWS Promotional Credits:<br>&emsp;+ Launched a Linux EC2 instance and verified key-pair SSH login<br>&emsp;+ Tested foundation model prompts in Amazon Bedrock Playground<br>&emsp;+ Configured a monthly Cost Budget with alert thresholds<br>&emsp;+ Published a minimal web endpoint via AWS Lambda Function URL<br>&emsp;+ Provisioned a test RDS/Aurora instance and terminated it immediately after verification | 15/09/2026 | 15/09/2026 | [000001 – 5 Credit Tasks Guide](https://000001.awsfcaj.com/4-h%C6%B0%E1%BB%9Bng-d%E1%BA%ABn-chi-ti%E1%BA%BFt-5-nhi%E1%BB%87m-v%E1%BB%A5-ki%E1%BA%BFm-ti%E1%BB%81n/)<br>[000001 – Credit-Draining Services to Avoid](https://000001.awsfcaj.com/6-danh-s%C3%A1ch-s%C3%A1t-th%E1%BB%A7-credit-c%E1%BA%A7n-tr%C3%A1nh/) |
| Wed | - Studied VPC architecture in the *Amazon VPC & Site-to-Site VPN* workshop:<br>&emsp;+ Planned CIDR blocks and Public/Private Subnets across Availability Zones<br>&emsp;+ Analyzed routing behavior with Route Tables, Internet Gateways, and NAT Gateways<br>&emsp;+ Compared stateful Security Groups against stateless Network ACLs | 16/09/2026 | 16/09/2026 | [000003 – VPC Introduction](https://000003.awsfcaj.com/1-introduce/)<br>[000003 – Subnets](https://000003.awsfcaj.com/1-introduce/1.1-subnets/)<br>[000003 – Route Table](https://000003.awsfcaj.com/1-introduce/1.2-routetable/)<br>[000003 – Security Group](https://000003.awsfcaj.com/2-firewallinvpc/2.1-securitygroup/)<br>[000003 – Network ACLs](https://000003.awsfcaj.com/2-firewallinvpc/2.2-networkacls/) |
| Thu | - Built a Multi-AZ VPC environment hands-on:<br>&emsp;+ Provisioned VPC, 2 Public + 2 Private Subnets, Internet Gateway, and custom Route Tables<br>&emsp;+ Enabled VPC Flow Logs for network traffic auditing<br>&emsp;+ Launched public/private EC2 instances, attached a NAT Gateway, and verified packet paths with VPC Reachability Analyzer | 17/09/2026 | 17/09/2026 | [000003 – VPC Resource Map](https://000003.awsfcaj.com/2-firewallinvpc/2.3-vpc-resource-map/)<br>[000003 – Preparation Steps](https://000003.awsfcaj.com/3-prerequisite/)<br>[000003 – Create EC2](https://000003.awsfcaj.com/4-createec2server/4.1-createec2/)<br>[000003 – NAT Gateway](https://000003.awsfcaj.com/4-createec2server/4.3-natgateway/)<br>[000003 – Reachability Analyzer](https://000003.awsfcaj.com/4-createec2server/4.4-createreachabilityanalyzer/) |
| Fri | - Practiced zero-bastion private instance administration and monitoring:<br>&emsp;+ Accessed private EC2 instances via EC2 Instance Connect Endpoint<br>&emsp;+ Configured IAM Roles for keyless shell access through AWS Systems Manager Session Manager<br>&emsp;+ Created CloudWatch Alarms wired to an Amazon SNS email topic | 18/09/2026 | 18/09/2026 | [000003 – EC2 Instance Connect Endpoint](https://000003.awsfcaj.com/4-createec2server/4.5-eicendpoint/)<br>[000003 – SSM Session Manager](https://000003.awsfcaj.com/4-createec2server/4.6-sessionmanager/)<br>[000003 – CloudWatch Monitoring & SNS](https://000003.awsfcaj.com/4-createec2server/4.7-cloudwatchmonitoring/) |

### Week 1 Achievements:

- Hardened the personal AWS account: locked the Root account behind MFA with zero root access keys, switched daily work to an MFA-protected IAM User, and enabled automated spend alerts via AWS Budgets.
- Completed all 5/5 credit onboarding tasks and documented hourly-billed resources (NAT Gateways, RDS instances, unattached Elastic IPs) to prevent accidental charges.
- Built a segmented Multi-AZ VPC with VPC Flow Logs capturing `ACCEPT`/`REJECT` records for traffic inspection.
- Mastered the security distinction between ENI-level stateful Security Groups (implicit deny + return-traffic tracking) and subnet-level stateless Network ACLs (explicit `Allow`/`Deny` rules evaluated in order on both inbound and outbound directions).
- Replaced public SSH port `22` exposure and bastion hosts with SSM Session Manager and EC2 Instance Connect Endpoint.
