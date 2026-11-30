---
title: "Week 2 Worklog"
date: 2026-09-21
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Week 2 Objectives:

- Complete the hybrid AWS Site-to-Site VPN topology, troubleshoot IPsec tunnel states, and tear down all networking resources in dependency order.
- Learn Infrastructure as Code (IaC) fundamentals with AWS CloudFormation and detect unauthorized console changes using Drift Detection.
- Practice Amazon EC2 lifecycle operations including resizing, EBS snapshots, custom AMIs, and lost key-pair recovery.
- Replace long-lived access keys on compute instances with temporary IAM Role credentials, operate AWS via CLI, and serve static sites through Amazon S3 and CloudFront.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | - Completed the *Site-to-Site VPN* lab modules:<br>&emsp;+ Built a simulated on-premises VPC, Virtual Private Gateway, Customer Gateway, and IPsec VPN Connection<br>&emsp;+ Customized tunnel parameters and practiced VPN connectivity troubleshooting<br>&emsp;+ Removed all VPC/VPN lab resources in strict dependency order to avoid idle charges | 21/09/2026 | 21/09/2026 | [000003 – VPN Environment](https://000003.awsfcaj.com/5-vpnsitetosite/5.1-createvpnenv/)<br>[000003 – Configure Site-to-Site VPN](https://000003.awsfcaj.com/5-vpnsitetosite/5.2-vpnsitetosite/)<br>[000003 – Customize VPN Tunnel](https://000003.awsfcaj.com/5-vpnsitetosite/5.2-vpnsitetosite/5.2.5-modifyvpn/)<br>[000003 – VPN Troubleshooting](https://000003.awsfcaj.com/5-vpnsitetosite/5.2-vpnsitetosite/5.2.7-troubleshootingguide/)<br>[000003 – Clean Up Resources](https://000003.awsfcaj.com/6-cleanup/) |
| Tue | - Practiced Infrastructure as Code with AWS CloudFormation:<br>&emsp;+ Reviewed Multi-AZ VPC templates (Parameters, Resources, Outputs, intrinsic functions)<br>&emsp;+ Created, updated, and deleted stacks from AWS CloudShell<br>&emsp;+ Ran Drift Detection to spot manual out-of-band modifications | 22/09/2026 | 22/09/2026 | [000003 – VPC IaC Templates](https://000003.awsfcaj.com/7-infrastructureascode/)<br>[000037 – CloudFormation Introduction](https://000037.awsfcaj.com/1-introduce/)<br>[000037 – Launch CloudShell](https://000037.awsfcaj.com/3-cloudformationbasic/3.1-launchawscloudshell/)<br>[000037 – Create Template](https://000037.awsfcaj.com/3-cloudformationbasic/3.2-createcloudformationtemplate/)<br>[000037 – Drift Detection](https://000037.awsfcaj.com/4-cloudformationadvance/4.3-driftdetection/) |
| Wed | - Hands-on Amazon EC2 administration:<br>&emsp;+ Launched Amazon Linux and Windows Server instances via SSH and RDP<br>&emsp;+ Modified instance types, captured EBS snapshots, and baked custom AMIs<br>&emsp;+ Executed root-volume recovery steps for a Linux instance after simulated SSH key loss | 23/09/2026 | 23/09/2026 | [000004 – Launch Linux Instance](https://000004.awsfcaj.com/4-launchlinuxinstance/)<br>[000004 – Amazon EC2 Basics](https://000004.awsfcaj.com/5-amazonec2basic/) |
| Thu | - Eliminated static credentials on compute workloads:<br>&emsp;+ Attached an IAM Role (instance profile) to EC2 and verified short-lived STS credentials vs. hardcoded access keys<br>&emsp;+ Installed and configured AWS CLI v2 locally to inspect IAM, EC2, VPC, and S3 resources | 24/09/2026 | 24/09/2026 | [000048 – IAM Role for EC2](https://000048.awsfcaj.com/3-iamroleec2/)<br>[000011 – AWS CLI Workshop](https://000011.awsfcaj.com/) |
| Fri | - Practiced static hosting and edge delivery with Amazon S3 and CloudFront:<br>&emsp;+ Configured S3 buckets, tested Block Public Access settings, and hosted static web assets<br>&emsp;+ Placed CloudFront in front of S3 while restricting direct bucket reads<br>&emsp;+ Tested S3 Versioning and Cross-Region Replication; reviewed weekly spend in AWS Cost Explorer | 25/09/2026 | 25/09/2026 | [000057 – S3 Static Website](https://000057.awsfcaj.com/3-staticwebsite/)<br>[000057 – CloudFront Integration](https://000057.awsfcaj.com/7-cloudfront/)<br>[000057 – S3 Versioning](https://000057.awsfcaj.com/8-versioning/)<br>[AWS Docs – Cost Explorer](https://docs.aws.amazon.com/cost-management/latest/userguide/ce-what-is.html) |

### Week 2 Achievements:

- Brought up dual-tunnel IPsec Site-to-Site VPN connectivity and verified clean teardown order (VPN → VGW/CGW → NAT Gateway → EIP → Subnets → VPC), keeping weekly charges at $0 in Cost Explorer.
- Provisioned repeatable CloudFormation stacks and verified Drift Detection as a control against unauthorized manual changes.
- Completed EC2 operational drills covering EBS snapshot backups, custom AMI launches, and emergency SSH access recovery.
- Demonstrated why IAM Roles outperform static access keys by relying on automatic STS token rotation instead of storing secrets on disk.
- Served versioned S3 static assets behind CloudFront with direct origin access blocked—a pattern directly reused later in our capstone frontend.
