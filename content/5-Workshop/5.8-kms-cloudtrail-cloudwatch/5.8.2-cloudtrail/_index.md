---
title: "AWS CloudTrail – Audit Logging"
date: 2026-12-19
weight: 2
chapter: false
pre: " <b> 5.8.2 </b> "
---

### Create a CloudTrail Trail for Management Events

1. Open **CloudTrail**, select **Trails**, and click **Create trail**.
2. **Trail name:** `ticketing-trail`. Under **Storage location**, select **Create new S3 bucket** and keep the default bucket name.
3. **Additional settings:**
   - **Log file SSE-KMS encryption:** uncheck **Enable** to use default S3 encryption for simplicity.
   - **Log file validation:** Enabled.
   - Leave SNS notification and CloudWatch Logs disabled (CloudWatch Logs incurs additional charges). Select **Next**.
4. **Choose log events:** keep **Management events**, with both **Read** and **Write** selected. Do not enable Data events or Insights (they incur extra charges).
   > Note that KMS API calls (Decrypt, GenerateDataKey) are also management events and can generate significant volume. To reduce log volume, you can check **Exclude AWS KMS events**, though you will lose visibility into key usage. For this project, keep the default.
5. Select **Next**, then **Create trail**. By default, the trail applies to all Regions—leave that enabled.
6. **Configure log retention:** Open the newly created S3 bucket (click the bucket name on the trail details page), go to the **Management** tab, select **Create lifecycle rule**, name it `expire-90d`, apply it to all objects in the bucket, and enable **Expire current versions of objects** after `90` days. Without this rule, logs accumulate indefinitely and gradually increase storage costs.
   ![Create S3 lifecycle rule expire-90d](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-34.png)
   ![Configure 90-day object expiration in lifecycle rule](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-35.png)

> Under current AWS pricing, the first copy of management events in each Region is generally free and costs are primarily S3 storage, though you should verify on the AWS pricing page.

---

### Verify CloudTrail

Open **Event history** in the CloudTrail sidebar (retains 90 days of events even without a trail) and filter **Event source** by `kms.amazonaws.com`. You should see `CreateKey` and `PutKeyPolicy` from section 5.8.1, along with `GenerateDataKey` or `Decrypt` events recorded after enabling encryption. Events may take several minutes to appear. Roughly 15 minutes after creating the trail, check the S3 bucket to confirm that the `AWSLogs/...` prefix contains log files.

![CloudTrail Event history filtered by kms.amazonaws.com](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-36.png)

---

### Record Values
- The S3 bucket name storing CloudTrail logs.
