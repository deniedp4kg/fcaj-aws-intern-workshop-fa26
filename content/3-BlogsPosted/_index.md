---
title: "Blogs Posted"
date: 2026-11-25
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

During the **First Cloud AI Journey (FCAJ)** internship, I researched and authored **3 technical blog posts**—each accompanied by a custom architecture diagram—published in the [AWS Study Group VN](https://www.facebook.com/groups/awsstudygroupfcj) community. The series focuses on common security misconfigurations and hidden cost traps encountered when building Serverless applications on AWS.

---

### [Blog 1 – STILL PASTING DATABASE PASSWORDS INTO LAMBDA ENVIRONMENT VARIABLES? HERE IS THE RIGHT FIX](3.1-blog1/)

Examines the security risks of storing plaintext credentials inside AWS Lambda `Environment Variables` and demonstrates how to move secrets into **AWS Systems Manager Parameter Store** (free Standard tier) or **AWS Secrets Manager** (for automated rotation). Walks through local in-memory caching via the **AWS Parameters and Secrets Lambda Extension** (`localhost:2773`), cutting API call costs by nearly 95% and preventing throttling under burst traffic.

👉 **Original Post:** [View on AWS Study Group VN](https://www.facebook.com/photo?fbid=1881852033002432&set=gm.2353573508740941&idorvanity=660548818043427)

---

### [Blog 2 – CLOUDWATCH LOGS BILL HIGHER THAN YOUR LAMBDA COMPUTE? WATCH OUT FOR THE DEFAULT NEVER EXPIRE](3.2-blog2/)

Breaks down **Amazon CloudWatch Logs** pricing—where *Data Ingestion* costs over 20× more per GB than storage, compounded by Lambda's default `Never expire` log retention. Proposes a lean logging architecture: disabling `DEBUG` logs in production, pre-declaring `RetentionInDays` in IaC, choosing the right Log Class at creation time, and archiving long-term audit logs to **Amazon S3 + Glacier**.

👉 **Original Post:** [View on AWS Study Group VN](https://www.facebook.com/photo/?fbid=1881850276335941&set=gm.2353571818741110&idorvanity=660548818043427)

---

### [Blog 3 – OPENING A PUBLIC S3 BUCKET TO SERVE WEB IMAGES? HERE IS WHY YOU SHOULD STOP](3.3-blog3/)

Highlights the security exposure and `Data Transfer Out` charges caused by disabling *Block Public Access* on Amazon S3, and walks through the recommended pattern pairing **Amazon CloudFront** with **Origin Access Control (OAC)** using SigV4 request signing. Keeps the S3 bucket strictly private via `AWS:SourceArn` conditions while accelerating asset delivery at Edge Locations within CloudFront's 1 TB/month Always Free Tier.

👉 **Original Post:** [View on AWS Study Group VN](https://www.facebook.com/photo/?fbid=1881847436336225&set=gm.2353568312074794&idorvanity=660548818043427)
