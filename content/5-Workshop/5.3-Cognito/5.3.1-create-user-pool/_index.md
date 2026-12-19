---
title : "Create a User Pool"
date : 2026-12-18
weight : 1
chapter : false
pre : " <b> 5.3.1 </b> "
---

#### Step 1: Create a Cognito User Pool
1. In the AWS Console search bar, type Cognito and open the service. Click **Create user pool**.
![Open Amazon Cognito and select Create user pool](/images/5-Workshop/5.3-Cognito/user-pool.png)
2. Under **Application type**, select **Single-page application (SPA)**. Under **Name your application**, enter `ticketing-web`.
![Select Single-page application (SPA) and name the application ticketing-web](/images/5-Workshop/5.3-Cognito/name-user-pool.png)
3. Under **Configure options**:
- Sign-in identifiers: select **Email**.
- Enable self-registration so customers can sign up on their own.
- Required attributes for sign-up: select **email**.
![Configure email sign-in identifier, self-registration, and required email attribute](/images/5-Workshop/5.3-Cognito/user-pool-config-options.png)
4. Under **Add a return URL**, enter `http://localhost:3000`. You can change this later once you have a production domain.
5. Click **Create user directory** and wait a few seconds.
![Enter return URL and create the Cognito user directory](/images/5-Workshop/5.3-Cognito/create-user-directory.png)
6. You will land on the application overview page. The default feature tier is Essentials. According to AWS documentation, both Lite and Essentials include an always-free monthly tier, so your workshop testing usage should incur little to no cost; however, review the Cognito pricing page as pricing is based on monthly active users.
![Amazon Cognito application overview page after user pool creation](/images/5-Workshop/5.3-Cognito/finish-create.png)
7. Record the **User pool ID** (format: ap-southeast-1_xxxxxxxxx).
![Locate and record the Cognito User pool ID](/images/5-Workshop/5.3-Cognito/user-pool-id.png)

#### Step 2: Create Role Groups
1. Open the newly created User Pool, select **Groups** in the navigation menu, and click **Create group**:
![Open Groups menu in the User Pool and click Create group](/images/5-Workshop/5.3-Cognito/create-group.png)
2. Enter **Group name**: `admin` (for administrators) and **Precedence**: `1`.
{{% notice info %}}
Leave the IAM role field empty. A lower precedence number indicates higher priority. The group name will appear in the cognito:groups claim of the JWT, which Lambda functions will later use to check permissions.
{{% /notice %}}
![Configure the admin group with precedence 1](/images/5-Workshop/5.3-Cognito/config-create-group.png)
3. Click **Create group**.

4. Repeat the process to create the `customer` group (**Precedence**: `5`) and the `staff` group (**Precedence**: `10`).
