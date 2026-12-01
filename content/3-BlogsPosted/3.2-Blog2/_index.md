---
title: "Blog 2"
date: 2026-11-26
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

# CLOUDWATCH LOGS BILL HIGHER THAN YOUR LAMBDA COMPUTE? WATCH OUT FOR THE DEFAULT NEVER EXPIRE

> Posted in the AWS Study Group VN community: [View original post on Facebook](https://www.facebook.com/photo/?fbid=1881850276335941&set=gm.2353571818741110&idorvanity=660548818043427) · Author: **Do Thuan Phat**

![Preventing runaway CloudWatch Logs bills from Never expire|850](/images/3-BlogsPosted/blog2-cloudwatch-logs.png)

Many Serverless projects spend next to nothing on compute—Lambda costs just a few dollars a month—only to open AWS Cost Explorer six months later and find **Amazon CloudWatch** at the top of the bill. Two common habits usually explain why: dumping verbose debug payloads to stdout and leaving AWS's default log retention untouched.

This post breaks down how CloudWatch Logs charges work, why setting a retention policy alone is only half the fix, and how to structure lean, secure logging for small-to-medium workloads.

---

### 1. The Problem: Forever Retention and Expensive Data Ingestion

- When a Lambda function runs for the first time, AWS auto-creates its Log Group with `Retention` set to **Never expire**—meaning logs from two years ago keep accruing storage charges every month.
- Printing full `event` objects, multi-kilobyte JSON responses, or `DEBUG`-level traces in production multiplies log volume linearly with traffic.
- Most newcomers are surprised to learn that CloudWatch Logs' steepest fee is **Data Ingestion**, not storage—in Singapore (`ap-southeast-1`), ingesting 1 GB costs more than 20× storing 1 GB for a month.

---

### 2. Core Concepts

- **Log Group and Log Stream:** A Log Group acts like a folder holding logs for a single Lambda function or service, containing individual Log Streams per execution instance.
- **Retention Policy:** Automatically expires old logs after a set window (7, 14, 30, or 90 days) rather than keeping them forever.
- **Log Class:** CloudWatch Logs offers **Standard** (full support for Metric Filters, Subscription Filters, and Live Tail) and **Infrequent Access** (~50% lower ingestion price, without those real-time features).
- **Structured Logging:** Emitting compact JSON records (`level`, `requestId`, `message`) instead of free-form text makes filtering faster and eliminates noisy output.

Think of CloudWatch Logs like a mall parcel-check counter: the intake fee at the counter (*Ingestion*) is steep, while the monthly locker fee (*Storage*) is small—yet if you never clear out old lockers (*Never expire*), your rented locker count grows endlessly.

---

### 3. Lean Logging Architecture (See Diagram)

- **①** Applications emit compact structured JSON controlled via an environment variable (`INFO`, `WARN`, and `ERROR` only in production; `DEBUG` disabled).
- **②** Logs land in a CloudWatch Log Group pre-provisioned via IaC with explicit retention (7–14 days in `dev`, 30 days in `prod`). Workloads that only inspect logs post-incident without Metric Filters can select the **Infrequent Access** class at creation time.
- **③** **Metric Filters** and **CloudWatch Alarms** watch critical error patterns only.
- **④** When compliance requires 6+ months or multi-year retention, a **Subscription Filter** streams logs to **Amazon S3** with Lifecycle transitions to **S3 Glacier** instead of piling up in CloudWatch.

Pre-declaring a 30-day Log Group in AWS SAM / CloudFormation so Lambda does not auto-create an unexpiring group:

```yaml
Resources:
  OrderWorkerLogGroup:
    Type: AWS::Logs::LogGroup
    Properties:
      LogGroupName: /aws/lambda/my-app-order-worker
      RetentionInDays: 30
```

---

### 4. Cost Comparison: Before vs. After Optimization

Suppose a workload generates **100 GB of logs/month** in Singapore (`ap-southeast-1`, November 2026 reference rates):

- **Unoptimized** *(verbose `DEBUG` output + `Never expire`)*:
  - Standard Ingestion (~$0.70/GB): `100 GB × $0.70 = $70.00/month`
  - Storage (~$0.03/GB-month): after 12 months (1,200 GB accumulated), month-12 storage alone reaches `1,200 × $0.03 = $36.00/month` and keeps climbing
  - **Month-12 total: ~$106.00**
- **Optimized** *(disabling `DEBUG` and trimming payloads cuts volume by 70% to 30 GB/month + 30-day Retention)*:
  - Ingestion: `30 GB × $0.70 = $21.00/month`
  - Steady-state storage (~30 GB rolling window): `30 × $0.03 = $0.90/month`
  - **Monthly total: ~$21.90/month** *(nearly 80% lower than month 12 above)*

For long-term archival, **S3 Standard** in Singapore is `$0.025/GB-month`—and drops dramatically further once transitioned to **S3 Glacier**.

**Hidden costs to avoid:**
- Running **CloudWatch Logs Insights** queries across wide time ranges (e.g., scanning 30 days across hundreds of GB), since queries bill per GB scanned.
- Leaving verbose API Gateway Execution/Access Logging or VPC Flow Logs enabled in `dev` after troubleshooting.

---

### 5. Common Pitfalls & Lessons Learned

- **Setting Retention and seeing almost no drop next month:** Retention trims *storage*, whereas **Ingestion** dominates monthly spend—you must reduce log verbosity in application code.
- **Letting Lambda auto-create Log Groups instead of declaring them in IaC:** Re-creating functions or spinning up new stages silently reverts new Log Groups back to `Never expire`.
- **Assuming you can switch Log Class later:** `Infrequent Access` must be chosen when creating the Log Group and does not support Metric Filters, Subscription Filters, or Live Tail.
- **Logging raw headers or request bodies while debugging:** Accidentally writes plaintext passwords, JWT `Authorization` tokens, or customer PII into CloudWatch Logs.
- **Orphaned Log Groups from deleted test functions:** Deleting a Lambda function does *not* delete its Log Group, leaving old logs accruing monthly storage fees.

---

### 6. How to Verify

- Run AWS CLI to list any Log Groups missing a retention policy:
  ```bash
  aws logs describe-log-groups --query "logGroups[?!retentionInDays].logGroupName"
  ```
  An empty list confirms zero `Never expire` Log Groups remain.
- Trigger a `dev` endpoint with `LOG_LEVEL=INFO` and verify `DEBUG` lines disappear while entries remain valid JSON.
- Search sample streams for `Authorization`, `Bearer`, or `password` and confirm zero matches.
- Check **Cost Explorer** after one week under CloudWatch `DataProcessing-Bytes` (Ingestion) to measure the exact volume reduction.

---

### 3-Line Summary

- CloudWatch Logs' biggest cost driver is **Data Ingestion**, not just storage.
- Pre-declare Log Groups with explicit `RetentionInDays` in IaC and turn off `DEBUG` noise in production.
- Export long-term audit logs to **Amazon S3 + Glacier** rather than storing them forever in CloudWatch.

---

### References

- [Working with Log Groups and Log Streams – Amazon CloudWatch Logs](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/Working-with-log-groups-and-streams.html)
- [CloudWatch Logs Log Classes](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/CloudWatch_Logs_Log_Classes.html)
- [Amazon CloudWatch Pricing](https://aws.amazon.com/cloudwatch/pricing/)
- [Sending AWS Lambda logs to CloudWatch Logs](https://docs.aws.amazon.com/lambda/latest/dg/monitoring-cloudwatchlogs.html)

*Note: Illustrative 100 GB/month calculation referencing Singapore (`ap-southeast-1`) pricing as of November 2026.*
