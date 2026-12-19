---
title : "Create Sample Users and Test"
date : 2026-12-18
weight : 2
chapter : false
pre : " <b> 5.3.2 </b> "
---

#### Create Test Users
1. Go to the **Users** menu and click **Create user**.

![Open Users menu in Cognito User Pool and click Create user](/images/5-Workshop/5.3-Cognito/create-test-user.png)
2. Fill in the following fields:
- Invitation message: select **Don't send an invitation**.
- Email address: for example, `customer1@example.com`.
- Enable **Mark email address as verified**.
- Temporary password: select **Set a password** and enter the temporary password `Password123@`.

![Configure test user email, verified status, and temporary password](/images/5-Workshop/5.3-Cognito/config-test-user.png)

3. Click **Create user**.
![Confirm and create the test user in Cognito](/images/5-Workshop/5.3-Cognito/create-user.png)

Repeat this step for `staff1@example.com` and `admin1@example.com`.

4. Open each user and select **Add user to group**: add customer1 to `customer`, staff1 to `staff`, and admin1 to `admin`.

![Select Add user to group on the Cognito user details page](/images/5-Workshop/5.3-Cognito/add-group-user.png)

![Assign the customer1 user to the customer group](/images/5-Workshop/5.3-Cognito/add-customer.png)

#### Verify with Real Tokens

1. Go to **App clients**, open **ticketing-web**, and click **Edit**.
![Open the ticketing-web app client and select Edit](/images/5-Workshop/5.3-Cognito/app-client.png)

2. Enable **ALLOW_USER_PASSWORD_AUTH**. This is only for testing and should be disabled at the end of the project.
![Enable ALLOW_USER_PASSWORD_AUTH authentication flow for testing](/images/5-Workshop/5.3-Cognito/allow-user-pw-auth.png)

3. Record the **Client ID** of the app client.

4. Open **AWS CloudShell** and make sure the selected Region is Asia Pacific (Singapore) – ap-southeast-1. Then run the following commands in order:

Step 1: Set a permanent password for the user

Replace `<POOL_ID>` with your User Pool ID.
```
aws cognito-idp admin-set-user-password \
  --user-pool-id <POOL_ID> \
  --username customer1@example.com \
  --password 'Password123@' \
  --permanent \
  --region ap-southeast-1
```

Step 2: Test sign-in authentication

Replace `<CLIENT_ID>` with your App Client ID.
```
aws cognito-idp initiate-auth \
  --auth-flow USER_PASSWORD_AUTH \
  --client-id <CLIENT_ID> \
  --auth-parameters USERNAME=customer1@example.com,PASSWORD='Password123@' \
  --region ap-southeast-1
```

Expected result: If authentication succeeds, Amazon Cognito returns tokens such as AccessToken, IdToken, and RefreshToken (if applicable). This confirms that the user's password is set and sign-in works properly.

![AWS CloudShell output returning Cognito AccessToken, IdToken, and RefreshToken](/images/5-Workshop/5.3-Cognito/result-test-user.png)

5. The response contains IdToken, AccessToken, and RefreshToken. Paste the IdToken into jwt.io to decode it. Only paste tokens belonging to test users—never paste real user tokens.

6. Verify that the decoded payload contains `"cognito:groups": ["customer"]`. Repeat the test for `staff1@example.com` and `admin1@example.com`.
![Decoded IdToken payload on jwt.io showing the cognito:groups claim](/images/5-Workshop/5.3-Cognito/test_idToken.png)
