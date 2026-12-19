---
title : "Set up Amazon Cognito"
date : 2026-12-18
weight : 3
chapter : false
pre : " <b> 5.3. </b> "
---

#### Overview of Amazon Cognito

**Amazon Cognito** is a fully managed AWS identity and user authentication service that makes it easy to add sign-up, sign-in, and access control to web and mobile applications without building or operating your own authentication infrastructure.

In this workshop's serverless event ticketing system, **Amazon Cognito User Pool** handles the identity and authorization layer with the following key roles:

- **User Directory Management:** Stores account details, supports email sign-in, and allows customers to self-register.
- **JSON Web Token (JWT) Issuance:** After a user signs in successfully, Cognito issues a set of tokens (IdToken, AccessToken, RefreshToken) following OIDC/OAuth 2.0 standards.
- **Group-Based Authorization (User Groups):** Organizes users into 3 role groups: **admin** (administrators), **customer** (ticket buyers), and **staff** (check-in personnel). Group names are included in the cognito:groups claim of the JWT so Lambda functions can accurately enforce permissions.
- **Direct Integration with API Gateway:** Later in the workshop, API Gateway (HTTP API) uses a JWT Authorizer to validate Cognito-issued tokens directly at the gateway layer, rejecting invalid requests before Lambda is invoked.

#### Steps in This Section

In this section, you will complete two steps in order:

1. [Create a User Pool](5.3.1-create-user-pool/): Create a Cognito User Pool for the Single-Page Application (ticketing-web), configure email sign-in, enable self-registration, and create the 3 role groups (admin, customer, staff).
2. [Create Sample Users and Test](5.3.2-test-user-pool/): Create 3 test accounts corresponding to each group, configure the App Client to test sign-in via AWS CloudShell, retrieve real JWT tokens, and inspect the cognito:groups claim in the IdToken.
