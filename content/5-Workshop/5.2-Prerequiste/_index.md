---
title : "Prerequisites"
date : 2026-12-18
weight : 2
chapter : false
pre : " <b> 5.2. </b> "
---

#### Secure the Root Account
Sign in with the root account, click the account name in the top-right corner, go to **Security credentials**, and enable MFA. After that, use the root account only when strictly required.

#### Set up an IAM User and Administrative Access via an IAM Role (MFA & Least Privilege)
**Step 1: Create the IAM User** `admin-dev`
1. Sign in to AWS with the **Root Account**.
2. Open **IAM** → **Users** → **Create user**.
3. Enter the username `admin-dev`.
4. Enable **AWS Management Console** access and create a password for the user. Click **Next**.
![Create IAM user admin-dev with AWS Management Console access](/images/5-Workshop/5.2-Prerequisite/create-admin-dev.png)
5. On the **Set permissions** step, click **Next**, then click **Create user**.
![Skip permissions on the Set permissions step when creating admin-dev](/images/5-Workshop/5.2-Prerequisite/set-permissions.png)
6. Open the newly created user, go to **Security credentials → Assign MFA device**, and configure MFA.
![Assign an MFA device to the admin-dev user](/images/5-Workshop/5.2-Prerequisite/setup-mfa.png)

**Step 2: Create the Role** `ticketing-admin`
1. Open **IAM** → **Roles** → **Create role**.
![Open Create role in the IAM console](/images/5-Workshop/5.2-Prerequisite/create-role-ticketing-admin.png)
2. For Trusted entity type, select **AWS account**, choose **This account**, and check **Require MFA**. Click **Next**.
![Select AWS account trusted entity type with Require MFA enabled](/images/5-Workshop/5.2-Prerequisite/select-role-type.png)
3. Attach the **AdministratorAccess** policy and click **Next**.
![Attach AdministratorAccess policy to the ticketing-admin role](/images/5-Workshop/5.2-Prerequisite/add-permistion.png)
4. Set Role name to `ticketing-admin`, then click **Create role**.
![Set the role name to ticketing-admin](/images/5-Workshop/5.2-Prerequisite/role-name.png)
5. Open the newly created role, go to the **Trust relationships** tab → **Edit trust policy**, and replace it with the following content (replace `ACCOUNT_ID` with your AWS account ID):
```
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": {
      "AWS": "arn:aws:iam::ACCOUNT_ID:user/admin-dev"
    },
    "Action": "sts:AssumeRole",
    "Condition": {
      "Bool": {
        "aws:MultiFactorAuthPresent": "true"
      }
    }
  }]
}
```
6. On the Role summary page, verify that **Maximum session duration** is set to 1 hour.
![Verify Maximum session duration is set to 1 hour](/images/5-Workshop/5.2-Prerequisite/maximum-session-duration.png)

**Step 3: Grant AssumeRole Permission to** `admin-dev`
Open user `admin-dev` → **Permissions** → **Add permissions** → **Create inline policy** → **JSON**:
```
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": "sts:AssumeRole",
    "Resource": "arn:aws:iam::ACCOUNT_ID:role/ticketing-admin"
  }]
}
```

Name the policy `assume-ticketing-admin`, then create the policy.

**Step 4: Grant Read-Only Access to AWS Resources**
1. Open user `admin-dev` → **Permissions** → **Add permissions**.
2. Select **Attach policies directly**.
3. Search for and select the **ReadOnlyAccess** policy. Click **Next**.
![Attach ReadOnlyAccess policy directly to admin-dev](/images/5-Workshop/5.2-Prerequisite/ReadOnlyAccess.png)

4. Click **Add permissions**.

After this step, `admin-dev` has:
- *ReadOnlyAccess*: view AWS resource information and configurations.
- *assume-ticketing-admin*: switch to the administrative role when needed.
- *MFA*: additional authentication required when assuming the role.

**Step 5: Test Role Switching**
1. Sign out of the Root Account.
2. Sign in as `admin-dev` and complete MFA authentication.
3. Click the account name in the top-right corner → **Switch role**.
4. Enter your Account ID and the Role name `ticketing-admin`.
5. Confirm that the role switch succeeded by performing an administrative action.


#### **Set up Cost Alerts (AWS Budget)**
1. Go to **Billing and Cost Management → Budgets → Create budget**.
![Open Create budget in AWS Billing and Cost Management](/images/5-Workshop/5.2-Prerequisite/create-budget.png)
2. Select the **Monthly cost budget** template.
![Select the Monthly cost budget template](/images/5-Workshop/5.2-Prerequisite/template-budget.png)
3. Set the budget name to `ticketing-monthly-cost-budget`.
4. Set the monthly budget amount to **10 USD**.
5. Enter the email address to receive alerts when costs reach the notification threshold.
6. Click **Create budget** to finish.
![Configure budget name, 10 USD monthly limit, and alert email recipient](/images/5-Workshop/5.2-Prerequisite/budget-name.png)


#### Select the AWS Region
Select **Asia Pacific (Singapore) ap-southeast-1** in the top-right corner and use this Region for all resources. The only exception is the AWS WAF Web ACL attached to CloudFront, which must be created in **us-east-1** (we will remind you when we reach that step).

#### AWS Resource Naming Convention
Use the prefix `ticketing-` for all resources and attach the tag `Project = ticketing` to make resources easy to locate and clean up.
