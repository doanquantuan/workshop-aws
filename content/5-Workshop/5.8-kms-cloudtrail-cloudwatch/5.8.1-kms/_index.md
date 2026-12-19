---
title: "AWS KMS – Data Encryption"
date: 2026-12-19
weight: 1
chapter: false
pre: " <b> 5.8.1 </b> "
---

### Step 0: Run a Baseline Test Before Making Changes

Run a booking request through CloudFront (refresh your token if it is older than 1 hour):

```bash
BID=$(cat /proc/sys/kernel/random/uuid)
post $CF /bookings "$CUS" "{\"eventId\":\"evt-001\",\"quantity\":1,\"bookingId\":\"$BID\"}"
```

The request must return **202**, the booking must transition to **CONFIRMED**, and the confirmation email must arrive. If anything fails here, resolve it before proceeding so that any issues introduced afterward can be isolated to KMS.

---

### Step 1: Create a KMS Key

1. Open **Key Management Service (KMS)**, verify the Region is **Singapore (ap-southeast-1)**, select **Customer managed keys**, and click **Create key**.
   ![Open KMS Customer managed keys and click Create key](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-1.png)
2. Configure the key settings:
   - **Key type:** Symmetric
   - **Key usage:** Encrypt and decrypt
   - **Advanced options:** Key material origin KMS, Regionality Single-Region key. Select **Next**.
   ![Configure Symmetric key type and Encrypt and decrypt usage](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-2.png)
   ![Configure KMS key material origin](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-3.png)
   ![Select Single-Region key regionality](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-4.png)
3. **Alias:** enter `ticketing-key` and add a description.
   ![Set KMS key alias to ticketing-key](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-5.png)
4. Select **Add tag**, add `Project = ticketing`, and select **Next**.
   ![Add Project = ticketing tag to KMS key](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-6.png)
5. **Key administrators:** select the `admin-dev` user, keep the other defaults, and select **Next**.
   ![Select admin-dev as KMS key administrator](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-7.png)
   ![Review key administrator permissions](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-8.png)
6. **Key users:** select the three Lambda execution roles (filter by `ticketing` to find them easily):
   - `ticketing-booking-role-...`
   - `ticketing-ticket-role-...`
   - `ticketing-checkin-role-...`
   ![Select Lambda execution roles as KMS key users](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-9.png)

   The Notification Lambda does not need key user access because SNS delivers messages to it directly. The wizard automatically adds encrypt, decrypt, and data-key permissions for the three roles to the key policy, so you do not need to edit each role's IAM policy. Select **Next**, review the configuration, and select **Finish**.
   ![Review KMS key configuration summary](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-10.png)
   ![Review generated KMS key policy](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-11.png)
   ![Finish creating KMS key](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-12.png)

7. Open the newly created key, go to the **Key material and rotations** tab, and under **Automatic key rotation** select **Edit**.
   ![Edit automatic key rotation settings](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-13.png)
8. Select **Enable**, then **Save**. Record the **Key ARN**.
   ![Enable automatic key rotation and save](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-14.png)

9. **Grant permission for CloudWatch Alarms:** On the same key, open the **Key policy** tab, choose **Policy View (JSON)**, and select **Edit**. Add the following statement to the `Statement` array (remember the comma separating it from the preceding statement), replacing `ACCOUNT_ID` with your 12-digit AWS account ID:

```json
{
  "Sid": "AllowCloudWatchAlarmsToUseKey",
  "Effect": "Allow",
  "Principal": {"Service": "cloudwatch.amazonaws.com"},
  "Action": ["kms:Decrypt", "kms:GenerateDataKey*"],
  "Resource": "*",
  "Condition": {"StringEquals": {"aws:SourceAccount": "ACCOUNT_ID"}}
}
```

   ![Add CloudWatch Alarms statement to KMS key policy JSON](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-15.png)

   Select **Save changes**. If alarm emails in section 5.8.3 fail to arrive later, try removing this `Condition` block first, as it is the most common source of mismatch.

---

### Step 2: Enable Encryption on SNS, SQS, and DynamoDB

With key permissions configured in Step 1, enable encryption on each service:

- **SNS (2 topics):** Open the topic, select **Edit**, under **Encryption** choose **Enable encryption**, select `ticketing-key` from the list, and click **Save changes**. Repeat for both `ticketing-ticket-issued` and `ticketing-ops-alerts`.
  ![Open SNS topic Edit settings](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-16.png)
  ![Enable KMS encryption on SNS topic](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-17.png)
  ![Select ticketing-key for SNS topic encryption](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-18.png)

- **SQS (2 queues):** Open the queue, select **Edit**, under **Encryption** choose **Enabled**, select **SSE-KMS**, choose `ticketing-key`, keep **Data key reuse period** at 5 minutes, and click **Save**. Repeat for `ticketing-ticket-issuance` and `ticketing-ticket-issuance-dlq`. Using the same key for both queues ensures seamless message redrive to the DLQ.
  ![Open SQS queue Edit settings](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-19.png)
  ![Enable SSE-KMS encryption on SQS queue](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-20.png)
  ![Select ticketing-key and save SQS encryption](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-21.png)

- **DynamoDB (3 tables):** Open the table, go to **Additional settings**, under **Encryption** select **Manage encryption**, choose **Customer managed key**, select `ticketing-key`, and click **Save changes**. Repeat for `ticketing-events`, `ticketing-bookings`, and `ticketing-tickets`. Tables remain Active during key migration, though the update may take a few minutes to complete.
  ![Switch DynamoDB table encryption to Customer managed key](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-22.png)

**Verify after enabling encryption:** Re-run the exact test from Step 0 with a new `BID`. The outcome must be identical: **202**, booking **CONFIRMED**, email delivered, and both queues empty. Wait up to 5 minutes if you see transient errors while data keys refresh in cache.

| Error in Logs | Cause | Resolution |
| :--- | :--- | :--- |
| `AccessDeniedException` mentioning `kms:` in Lambda | Execution role is not listed as a key user | Go to KMS → key → **Key policy** and verify the role is in the key users list; add it if missing |
| Booking stays PENDING with no ticket created | Ticket Lambda cannot decrypt SQS messages | Verify the ticket Lambda role is included in KMS key users |
| Similar error when reading a table in the Console | Insufficient permissions on the signed-in IAM user | The admin user already has AdministratorAccess, so this should not occur |

> If you get stuck, you can revert KMS encryption on each individual service and the system will continue operating normally.

---

### Record Values
- The **Key ARN** of `ticketing-key` and where the key policy is stored.
