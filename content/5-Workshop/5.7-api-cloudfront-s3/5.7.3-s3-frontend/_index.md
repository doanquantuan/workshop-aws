---
title: "S3 – Frontend Deployment"
date: 2026-12-18
weight: 3
chapter: false
pre: " <b> 5.7.3 </b> "
---

### Step 0: Prepare Required Values

Clone the frontend project repository: `https://github.com/doanquantuan/ticketing-web.git`

Note down the following values temporarily (do not include them in submitted documentation):

- **Distribution domain:** `dxxxxxxxx.cloudfront.net` (CloudFront, **General** tab).
- **Distribution ID** and **Account ID** (12 digits).
- **Cognito domain:** Cognito → User pool → **Branding** → **Domain**. If none exists yet, select **Create Cognito domain** and choose any available prefix. The URL has the form `https://<PREFIX>.auth.ap-southeast-1.amazoncognito.com`.
- **App client ID** for `ticketing-web`.

---

### Step 1: Edit `config.js`

Open the downloaded `config.js` file and fill in the following fields:

- `cognitoDomain`: include `https://`, without a trailing `/`.
- `clientId`: your App client ID.
- `apiBase`: leave as an empty string `''`, since the web app and API share the same CloudFront domain.
- `events`: each `id` must match the `eventId` in the `ticketing-events` table (for example, `evt-001`).

---

### Step 2: Create an S3 Bucket

1. Open **S3**, verify the Region is **Singapore (ap-southeast-1)**, and select **Create bucket**.
2. **Bucket name:** `ticketing-web-<ACCOUNT_ID>` (bucket names must be globally unique; append a suffix if needed).
   ![Enter S3 bucket name for frontend](/images/5-Workshop/5.7-S3/s3-1.png)
3. **Block all public access:** keep all options enabled.
4. **Default encryption:** keep **SSE-S3**. Do not select SSE-KMS for this bucket, as CloudFront would then require additional KMS key permissions to read objects.
   ![Keep default SSE-S3 encryption](/images/5-Workshop/5.7-S3/s3-2.png)
5. Select **Create bucket**.
   ![Confirm S3 bucket creation](/images/5-Workshop/5.7-S3/s3-3.png)
6. Open the bucket, select **Upload** → **Add files**, choose `index.html` and `config.js`, and select **Upload**.
   ![Open S3 bucket upload dialog](/images/5-Workshop/5.7-S3/s3-4.png)
   ![Select index.html and config.js files](/images/5-Workshop/5.7-S3/s3-5.png)
   ![Complete uploading frontend files to S3](/images/5-Workshop/5.7-S3/s3-6.png)
7. **Verify metadata:** open each uploaded file and check that **Type (Content-Type)** is `text/html` for `index.html` and `text/javascript` (or `application/javascript`) for `config.js`. If incorrect, the browser will fail to load the module script.

---

### Step 3: Add S3 as a CloudFront Origin

1. Open **CloudFront**, select `ticketing-cdn`, go to the **Origins** tab, and select **Create origin**.
   ![Create S3 origin in CloudFront](/images/5-Workshop/5.7-S3/s3-7.png)
2. **Origin domain:** choose the newly created bucket from the dropdown (in the format `ticketing-web-....s3.ap-southeast-1.amazonaws.com`). Do not use the website endpoint.
3. **Origin access:** select **Origin access control settings (recommended)**, then select **Create new OAC** with the default settings (Sign requests, S3) and click **Create**.
   ![Select Origin access control settings](/images/5-Workshop/5.7-S3/s3-8.png)
   ![Create new Origin Access Control](/images/5-Workshop/5.7-S3/s3-9.png)
   ![Confirm OAC creation and origin settings](/images/5-Workshop/5.7-S3/s3-10.png)
4. Open the S3 bucket, go to **Permissions** → **Bucket policy** → **Edit**, and paste the following policy (replacing `BUCKET_NAME`, `ACCOUNT_ID`, and `DISTRIBUTION_ID`):

```json
{
  "Version": "2008-10-17",
  "Statement": [{
    "Sid": "AllowCloudFrontServicePrincipal",
    "Effect": "Allow",
    "Principal": {"Service": "cloudfront.amazonaws.com"},
    "Action": "s3:GetObject",
    "Resource": "arn:aws:s3:::BUCKET_NAME/*",
    "Condition": {"StringEquals": {
      "AWS:SourceArn": "arn:aws:cloudfront::ACCOUNT_ID:distribution/DISTRIBUTION_ID"}}
  }]
}
```

   ![Edit S3 bucket policy for CloudFront OAC](/images/5-Workshop/5.7-S3/s3-11.png)

   Select **Save changes**. This policy grants read access strictly to your specific CloudFront distribution in accordance with least privilege.

---

### Step 4: Create Two Behaviors for the API First

Complete this step before changing the default behavior so the API remains uninterrupted.

1. Open the **Behaviors** tab and select **Create behavior**.
   ![Create CloudFront behavior for API](/images/5-Workshop/5.7-S3/s3-12.png)
2. Configure the behavior:
   - **Path pattern:** `/bookings` (exact lowercase, leading `/`, no `*`).
   - **Origin:** select the API Gateway origin.
   ![Select API Gateway origin for /bookings behavior](/images/5-Workshop/5.7-S3/s3-13.png)
   - **Viewer protocol policy:** Redirect HTTP to HTTPS.
   - **Allowed HTTP methods:** GET, HEAD, OPTIONS, PUT, POST, PATCH, DELETE.
   ![Configure allowed HTTP methods for API behavior](/images/5-Workshop/5.7-S3/s3-14.png)
   - **Cache policy:** CachingDisabled.
   - **Origin request policy:** AllViewerExceptHostHeader.
   ![Configure cache and origin request policies for API behavior](/images/5-Workshop/5.7-S3/s3-15.png)
3. Select **Create behavior**.
4. Repeat the exact same configuration with **Path pattern** set to `/checkin`.

---

### Step 5: Point the Default Behavior to S3

1. Select the `Default (*)` behavior and click **Edit**.
   ![Edit Default CloudFront behavior](/images/5-Workshop/5.7-S3/s3-16.png)
2. Update the settings:
   - **Origin:** select the S3 origin.
   - **Viewer protocol policy:** Redirect HTTP to HTTPS.
   - **Allowed HTTP methods:** GET, HEAD.
   ![Set S3 origin and GET, HEAD methods on Default behavior](/images/5-Workshop/5.7-S3/s3-17.png)
   - **Cache policy:** CachingOptimized.
   - **Origin request policy:** leave empty.
   - **Response headers policy:** select SecurityHeadersPolicy (managed) to add standard security headers.
   ![Select CachingOptimized and SecurityHeadersPolicy](/images/5-Workshop/5.7-S3/s3-18.png)
3. Select **Save changes**.

The resulting behavior list must be ordered `/bookings`, `/checkin`, and then `Default (*)` (specific paths before the catch-all default).

---

### Step 6: Set the Default Root Object

Open the **General** tab, go to **Settings** → **Edit**, enter `index.html` in **Default root object**, and select **Save changes**. Wait a few minutes for the distribution to finish deploying.
![Edit CloudFront distribution settings](/images/5-Workshop/5.7-S3/s3-19.png)
![Set Default root object to index.html](/images/5-Workshop/5.7-S3/s3-20.png)

> Note that WAF and the 300-requests-per-5-minutes-per-IP rate limit apply across the entire distribution, including static assets. Loading the page only uses a few requests, so normal browsing is unaffected.

---

### Step 7: Update the Cognito App Client

1. Open **User pool** → **App clients** → select `ticketing-web` → **Login pages** tab → **Edit** under **Managed login pages configuration**.
   ![Edit Cognito Managed login pages configuration](/images/5-Workshop/5.7-S3/s3-21.png)
2. Configure the following settings:
   - **Allowed callback URLs:** `https://dxxxxxxxx.cloudfront.net/`
   - **Allowed sign-out URLs:** same value as above.
   ![Set allowed callback and sign-out URLs](/images/5-Workshop/5.7-S3/s3-22.png)
   - **Identity providers:** Cognito user pool.
   - **OAuth 2.0 grant types:** Authorization code grant.
   - **OpenID Connect scopes:** OpenID, Email, Profile.
   ![Configure OAuth grant types and OpenID Connect scopes](/images/5-Workshop/5.7-S3/s3-23.png)
3. Select **Save changes**. You can also keep `http://localhost:3000/` for local testing, though doing so requires CORS configuration on the API and is not recommended.

---

### Step 8: Invalidate Cache and Test End-to-End

1. Go to **CloudFront** → `ticketing-cdn` → **Invalidations** tab → **Create invalidation**, enter `/*`, and select **Create**. Repeat this invalidation step whenever you update files in S3.
   ![Open CloudFront Invalidations tab](/images/5-Workshop/5.7-S3/s3-24.png)
   ![Create wildcard cache invalidation](/images/5-Workshop/5.7-S3/s3-25.png)
2. Open `https://dxxxxxxxx.cloudfront.net/`. You should see the sign-in screen.
3. Click sign in to open the Cognito login page. Sign in with `customer1@example.com`. You will be redirected back to the web app, with your email shown in the top corner and the booking and my-tickets sections available.
4. Book 1 ticket. A success message appears, the ticket email arrives in your inbox (check Spam if needed), and the QR code is visible in your tickets list.
5. Sign out and sign in with `staff1@example.com`. You should now see the **Check-in** section. Open the ticket QR code on another screen or phone, enable the camera to scan it, and verify the result shows valid. Scanning a second time should indicate the ticket has already been used. If no camera is available, paste the ticket ID into the manual input box.
6. Verify that signing in with `customer1` does not display the **Check-in** section.

---

### Common Errors

| Symptom | Common Cause |
| :--- | :--- |
| Cognito shows `redirect_mismatch` | Callback URL does not match character-for-character (missing trailing `/`, wrong `http` vs `https`, or wrong domain) |
| Page returns XML `AccessDenied` | Missing or incorrect bucket policy, wrong `DISTRIBUTION_ID`, or OAC not attached to the S3 origin |
| `/` fails while `/index.html` works | Default root object has not been set |
| Blank page with module script error in console | Wrong `Content-Type` on `config.js`, or the file was not uploaded to S3 |
| Still seeing the login screen after signing in | Open the browser Network tab and inspect `/oauth2/token`. Common causes are an incorrect `clientId` or a trailing `/` in `cognitoDomain` |
| Booking returns XML `AccessDenied` from S3 | Typo in the behavior path pattern, or the `/bookings` behavior was not created |
| Booking returns JSON 403 | The secret header on the API origin does not match Lambda, as configured in the WAF step |
| Booking returns HTML 403 | Blocked by WAF; inspect Sampled requests in AWS WAF |
| Staff user does not see Check-in | User is not in the `staff` group, or an older session lacks the group claim—sign out and sign in again |
| Camera does not turn on | HTTPS is required (provided by CloudFront) and camera permission must be granted in the browser |
| Still seeing old files after editing S3 | Cache invalidation for `/*` has not been run |
