---
title: "Blog 1"
date: 2026-11-25
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

# STILL PASTING DATABASE PASSWORDS INTO LAMBDA ENVIRONMENT VARIABLES? HERE IS THE RIGHT FIX

> Posted in the AWS Study Group VN community: [View original post on Facebook](https://www.facebook.com/photo?fbid=1881852033002432&set=gm.2353573508740941&idorvanity=660548818043427) · Author: **Đỗ Thuận Phát**

![Removing secrets from Lambda Environment Variables|850](/images/3-BlogsPosted/blog1-lambda-secrets.png)

When starting out on AWS, the quickest way to pass a database password or third-party API key into AWS Lambda is pasting it straight into `Environment Variables` in the Console—one `os.environ` lookup and it works. That convenience comes with serious security downsides: anyone allowed to inspect function configuration sees the secret in plaintext, and every password rotation forces redeployments across multiple functions.

This post summarizes how to move secrets out of environment variables using **AWS Systems Manager Parameter Store** and **AWS Secrets Manager**—covering which service saves money for each use case, how to cache secrets locally to avoid throttling, and common deployment traps.

---

### 1. The Problem: Environment Variables Are Not Built for Sensitive Secrets

- Every value inside `Environment Variables` is visible in plaintext in the AWS Console to any principal granted `lambda:GetFunctionConfiguration`.
- Plaintext values easily leak through IaC variable files (`terraform.tfvars`, `template.yaml`) or CI/CD build logs when misconfigured.
- Periodic rotation—or emergency rotation after a suspected leak—requires updating and redeploying every dependent service.
- Conversely, teams that discover Secrets Manager often dump 20 small config strings into it, racking up unnecessary fixed monthly charges.

---

### 2. Core Concepts

- **AWS Systems Manager Parameter Store** stores hierarchical configuration and secrets by path (for example, `/my-app/prod/stripe-key`). Its `SecureString` type encrypts values with AWS KMS, and the **Standard** tier is free for up to 10,000 parameters (up to 4 KB each).
- **AWS Secrets Manager** is purpose-built for secret lifecycle management. Its standout capability is built-in **automatic rotation** for RDS, DocumentDB, and Redshift plus cross-account secret sharing, billed per secret per month and per 10,000 API calls.
- **AWS Parameters and Secrets Lambda Extension** is an AWS-provided Lambda Layer running inside the execution environment that fetches and caches secrets in memory so your handler does not make external API calls on every invocation.

Think of `Environment Variables` like a sticky note taped to your monitor—anyone walking past can read it. `Parameter Store` is a free locked desk drawer for rarely changed keys, while `Secrets Manager` is a managed vault service whose staff automatically rotates the combination for a monthly fee.

---

### 3. Cached Secret Retrieval Architecture (See Diagram)

- **①** On cold start or cache expiry, application code queries the local Lambda Extension endpoint at `http://localhost:2773` with the `X-Aws-Parameters-Secrets-Token` header.
- **②** On a cache miss, the Extension uses the Lambda function's own IAM Execution Role to call Parameter Store (with decryption enabled) or Secrets Manager.
- **③** AWS KMS verifies `kms:Decrypt` permission on the IAM Role and returns the decrypted secret to the Extension.
- **④** The Extension caches the secret in memory (e.g., 5-minute TTL) and returns it to the handler to connect to RDS or external APIs. Subsequent warm invocations read directly from local memory with zero external AWS API calls.

Minimal Python snippet reading a decrypted parameter through the local Lambda Extension:

```python
import os, json, urllib.request

def get_secret_param(name):
    url = f"http://localhost:2773/systemsmanager/parameters/get?name={name}&withDecryption=true"
    req = urllib.request.Request(url)
    req.add_header("X-Aws-Parameters-Secrets-Token", os.environ["AWS_SESSION_TOKEN"])
    with urllib.request.urlopen(req) as resp:
        return json.loads(resp.read())["Parameter"]["Value"]
```

---

### 4. Cost Breakdown: Right Tool + Caching Saves Nearly 95%

Consider a workload in Singapore (`ap-southeast-1`, November 2026 reference pricing) with **10 static API keys/config values**, **1 auto-rotated RDS password**, and **1 million Lambda invocations/month**:

- **Putting all 11 items in Secrets Manager with no caching** *(~$0.40/secret/month + $0.05 per 10,000 API calls)*:
  - Storage: `11 × $0.40 = $4.40/month`
  - API calls: `(1,000,000 / 10,000) × $0.05 = $5.00/month`
  - **Total: $9.40/month**
- **Splitting tools properly** *(10 items in Parameter Store Standard at $0, 1 RDS secret in Secrets Manager at $0.40/month)* + **Lambda Extension caching** *(~10,000 API calls/month)*:
  - Storage: `$0.40` + API calls: `1 × $0.05 = $0.05`
  - **Total: $0.45/month**

**Hidden costs to watch out for:**
- Switching Parameter Store to the **Advanced** tier (values > 4 KB or parameter policies) or enabling **Higher Throughput** introduces both storage and API charges.
- Using a **Customer Managed KMS Key** adds `~$1.00/key/month`, whereas default AWS-managed keys (`aws/ssm`, `aws/secretsmanager`) carry no fixed monthly key fee.

---

### 5. Common Pitfalls & Lessons Learned

- **Calling `GetParameter` or `GetSecretValue` on every invocation without caching:** Increases latency, inflates API bills, and easily triggers `ThrottlingException` against Parameter Store Standard's default ~40 requests/second limit during traffic spikes.
- **Recreating a deleted secret with the same name fails:** Secrets Manager enforces a minimum 7-day recovery window by default; running `terraform destroy` followed by `terraform apply` fails unless force-deletion is enabled in test environments.
- **Granting wildcard `Resource: "*"` on `ssm:GetParameter`:** Allows Service A's Lambda to read Service B's database credentials in the same account. Always namespace paths like `/my-app/service-a/*` and scope IAM `Resource` ARNs to that exact prefix.
- **Stale credentials briefly after password rotation:** Warm Lambda containers hold cached values until TTL expiry; handle database authentication errors gracefully by invalidating/reloading the secret on auth failure.
- **Storing secret values instead of parameter paths:** Keep only the parameter path in `Environment Variables` (e.g., `DB_SECRET_NAME=/my-app/prod/db`), never the secret itself.

---

### 6. How to Verify

- Open **Configuration → Environment variables** on the Lambda Console and confirm only parameter names/paths appear—zero plaintext keys or passwords.
- Modify Service A's Lambda to request `/my-app/service-b/db-pass` and confirm IAM returns `AccessDeniedException`.
- Temporarily remove `kms:Decrypt` from the Lambda IAM Role and confirm invocation fails, proving KMS encryption is enforced.
- Invoke the endpoint twice in a row on a warm container and compare `Duration` in CloudWatch Logs—the second call should drop noticeably thanks to local Extension caching.

---

### 3-Line Summary

- Never paste real passwords into Lambda `Environment Variables`; store only parameter paths.
- Put static API keys in **Parameter Store Standard ($0)** and reserve **Secrets Manager** for credentials requiring automated rotation.
- Always enable caching (via **Lambda Extension**) to cut API costs and prevent throttling under load.

---

### References

- [AWS Systems Manager Parameter Store Documentation](https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-parameter-store.html)
- [What is AWS Secrets Manager?](https://docs.aws.amazon.com/secretsmanager/latest/userguide/intro.html)
- [Using Parameter Store parameters in AWS Lambda functions (Extension)](https://docs.aws.amazon.com/systems-manager/latest/userguide/ps-integration-lambda-extensions.html)
- [AWS Secrets Manager Pricing](https://aws.amazon.com/secrets-manager/pricing/)

*Note: Reference architecture and illustrative calculation for 1 million requests/month using Singapore (`ap-southeast-1`) pricing as of November 2026.*
