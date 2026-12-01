---
title: "Blog 3"
date: 2026-11-27
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

# OPENING A PUBLIC S3 BUCKET TO SERVE WEB IMAGES? HERE IS WHY YOU SHOULD STOP

> Posted in the AWS Study Group VN community: [View original post on Facebook](https://www.facebook.com/photo/?fbid=1881847436336225&set=gm.2353568312074794&idorvanity=660548818043427) · Author: **Do Thuan Phat**

![Serving private S3 images via CloudFront + OAC|850](/images/3-BlogsPosted/blog3-cloudfront-oac.png)

Right after uploading images to Amazon S3, a tempting shortcut is turning off *Block Public Access* and opening global read permissions so S3 URLs drop straight into `<img>` tags. It works in a few clicks—at the cost of accidental data exposure, high latency for distant users, and steep egress charges.

This post walks through the standard AWS pattern for serving images and static web assets through **Amazon CloudFront** paired with **Origin Access Control (OAC)**—keeping your S3 bucket strictly private, explaining how SigV4 origin signing works, comparing monthly egress costs, and highlighting subtle setup traps.

---

### 1. The Problem: Serving Assets Directly from Public S3 Is Risky and Costly

- Disabling *Block Public Access* leaves zero margin for policy typos; accidentally granting write or `s3:ListBucket` exposes your entire bucket inventory.
- Every gigabyte downloaded directly from S3 to the internet incurs `Data Transfer Out` fees beyond the account's free allowance.
- Every viewer request travels all the way back to a single AWS Region (e.g., Singapore), increasing latency and S3 `GET` request charges.
- S3 Static Website Endpoints speak plain HTTP only and cannot attach custom-domain TLS certificates directly.

---

### 2. Core Concepts

- **Amazon CloudFront** is AWS's global Content Delivery Network (CDN), caching static assets at **Edge Locations** close to end users for low-latency delivery.
- **Origin Access Control (OAC)** signs every CloudFront origin fetch to S3 using **SigV4**, allowing your S3 bucket policy to accept reads exclusively from your specific CloudFront distribution while rejecting all direct external requests.
- **Cache Hit vs. Cache Miss:** When an Edge Location already holds the requested object, it serves a *Cache Hit* immediately; on a *Cache Miss*, CloudFront fetches the object once from S3.

Picture S3 as a locked central warehouse closed to walk-in shoppers, CloudFront as neighborhood convenience stores stocked with popular items, and **OAC** as the employee badge required for delivery vans to restock from the central warehouse.

---

### 3. Architecture Flow (See Diagram)

- **①** A user requests an image or web asset via your application domain, routed to the nearest CloudFront Edge Location.
- **②** On a *Cache Hit*, CloudFront serves the cached file immediately without touching S3.
- **③** On a *Cache Miss*, CloudFront uses OAC to sign a SigV4 request to the **S3 REST API endpoint**.
- **④** S3 evaluates its Bucket Policy, verifying both the `cloudfront.amazonaws.com` service principal and the exact distribution ARN before returning the object.
- **⑤** CloudFront caches the object according to its TTL / `Cache-Control` header and delivers it over HTTPS to the browser.

Key S3 Bucket Policy statement locking access to one exact CloudFront distribution:

```json
{
  "Effect": "Allow",
  "Principal": { "Service": "cloudfront.amazonaws.com" },
  "Action": "s3:GetObject",
  "Resource": "arn:aws:s3:::my-bucket/media/*",
  "Condition": {
    "StringEquals": {
      "AWS:SourceArn": "arn:aws:cloudfront::<ACCOUNT_ID>:distribution/E1234567890"
    }
  }
}
```

---

### 4. Cost Comparison: Significantly Cheaper Than Direct S3 Egress

Suppose a website serves **500 GB of images/month** from Singapore (`ap-southeast-1`, November 2026 reference pricing):

- **Direct from S3 to the Internet:** After subtracting 100 GB of monthly free data transfer out, the remaining 400 GB at `~$0.114/GB` costs **~$45.60/month**—plus S3 `GET` fees on every single browser load.
- **Through CloudFront:** CloudFront's **Always Free Tier** includes **1 TB (1,024 GB)** of monthly data transfer out and **10 million HTTP/HTTPS requests**, while origin fetches from S3 to CloudFront cost **$0.00**. At 500 GB/month, bandwidth cost drops to **$0.00**.

**Hidden costs to watch out for:**
- Running broad manual **Cache Invalidations** on every deploy: CloudFront includes 1,000 free invalidation paths/month and bills per path beyond that. Use content-hashed filenames (e.g., `app.a1b2c3.js`) so new deploys bypass stale caches automatically.
- Forwarding all headers, cookies, or query strings in your **Cache Policy**, which fragments cache keys, spikes *Cache Miss* rates, and drives up S3 `GET` requests.

---

### 5. Common Pitfalls & Lessons Learned

- **Pointing the Origin at the S3 Website Endpoint by mistake:** OAC works strictly with the **S3 REST API endpoint** (`my-bucket.s3.ap-southeast-1.amazonaws.com`), not the static website endpoint.
- **Getting `403` on SSE-KMS encrypted buckets despite a valid Bucket Policy:** When using a Customer Managed KMS Key, you must also grant `kms:Decrypt` to `cloudfront.amazonaws.com` conditioned on `AWS:SourceArn` inside the **KMS Key Policy**.
- **Following outdated tutorials that use legacy OAI:** AWS recommends **OAC** over legacy Origin Access Identity (OAI) for full SSE-KMS and newer Region support.
- **Using distribution-wide `403`/`404 → /index.html` error overrides on SPAs sharing a domain with APIs:** A blanket Custom Error Response can mask genuine `403`/`404` JSON responses from `/api/*`; use a lightweight CloudFront Function on frontend routes instead.
- **Forgetting prefix scoping in `Resource`:** If a bucket holds both temporary `uploads/` and public-facing `media/`, grant `s3:GetObject` strictly on `arn:aws:s3:::my-bucket/media/*`.

---

### 6. How to Verify

- Open the raw S3 object URL in a browser (`my-bucket.s3.ap-southeast-1.amazonaws.com/media/test.jpg`) and confirm `403 AccessDenied`.
- Load the same asset via your CloudFront URL once and inspect DevTools Response Headers for `x-cache: Miss from cloudfront`.
- Refresh the page and confirm the header flips to `x-cache: Hit from cloudfront`.
- Attach the same S3 bucket to a second test CloudFront distribution and confirm `403` rejection due to the `AWS:SourceArn` mismatch.

---

### 3-Line Summary

- Keep **Block Public Access** enabled on S3 and serve web assets exclusively through CloudFront.
- Use **OAC** instead of legacy OAI, and remember KMS Key Policy permissions when using SSE-KMS.
- Serving through CloudFront improves global latency while leveraging **1 TB/month Always Free** egress.

---

### References

- [Restrict access to an Amazon S3 origin (OAC) – Amazon CloudFront](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html)
- [Request and response behavior for Amazon S3 origins](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/RequestAndResponseBehaviorS3Origin.html)
- [Amazon CloudFront Pricing](https://aws.amazon.com/cloudfront/pricing/)
- [Blocking public access to your Amazon S3 storage](https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-control-block-public-access.html)

*Note: Reference architecture and illustrative calculation using Singapore (`ap-southeast-1`) pricing as of November 2026.*
