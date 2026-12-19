---
title: "API Gateway"
date: 2026-12-18
weight: 1
chapter: false
pre: " <b> 5.7.1 </b> "
---

### Step 1: Create an HTTP API and Configure Routes

1. Open **API Gateway** in the **Singapore (ap-southeast-1)** Region and select **Create API**.
   ![Create API in API Gateway](/images/5-Workshop/5.7-API/api.png)
2. Under **HTTP API**, select **Build**.
   ![Build HTTP API](/images/5-Workshop/5.7-API/http-api.png)
3. Under **Integrations**, enter `ticketing-api` for **API name**.
   ![Enter API name ticketing-api](/images/5-Workshop/5.7-API/api-name.png)
4. Select **Add integration**, choose **Lambda**, and add the three Lambda functions: `waiting-room`, `booking`, and `checkin`.
   ![Add Lambda integrations](/images/5-Workshop/5.7-API/integration.png)
5. Select **Next**.
6. Under **Configure routes**, create two routes (modify the default route if present):

| Method | Resource path | Integration target |
| :--- | :--- | :--- |
| POST | `/bookings` | `ticketing-booking` |
| POST | `/checkin` | `ticketing-checkin` |

   ![Configure API Gateway routes](/images/5-Workshop/5.7-API/config-route.png)
7. Select **Next**, then **Create**.

---

### Step 2: Create a JWT Authorizer for Cognito

1. Inside the API, go to **Authorization**, open the **Manage authorizers** tab, and select **Create**.
   ![Manage authorizers tab](/images/5-Workshop/5.7-API/author.png)
2. Configure the authorizer with the following values:
   - **Authorizer type:** JWT
   - **Name:** `cognito-jwt`
   - **Identity source:** `$request.header.Authorization`
   - **Issuer URL:** `https://cognito-idp.ap-southeast-1.amazonaws.com/<USER_POOL_ID>`
   - **Audience:** `<APP_CLIENT_ID>`
   ![Create JWT authorizer settings](/images/5-Workshop/5.7-API/author-type.png)
3. Select **Create**.
4. Return to the **Attach authorizers to routes** tab, select each route, choose `cognito-jwt`, and select **Attach authorizer**. Leave authorization scopes empty (ID tokens do not contain scopes).
   ![Attach JWT authorizer to routes](/images/5-Workshop/5.7-API/author-route.png)

> **Note:** When calling the API, the client sends the ID token in the `Authorization` header (without the Bearer prefix, though HTTP API accepts both). If an Access token is sent by mistake, the request still passes the authorizer, but Lambda will not find the `email` claim and the booking will have an empty email field.

---

### Step 3: Configure Throttling

1. Go to **Throttling**, select stage `$default`, and under **Default route throttling** select **Edit**.
   ![Default route throttling view](/images/5-Workshop/5.7-API/route-throttling.png)
2. Set **Rate** to `100` requests per second and **Burst** to `200`, then select **Save**. These are baseline values for the project and can be adjusted later based on load test results.
   ![Edit throttling rate and burst limits](/images/5-Workshop/5.7-API/edit-throttling.png)

---

### Step 4: Configure CORS

1. Go to **CORS** and select **Configure**.
   ![Configure CORS menu](/images/5-Workshop/5.7-API/cors.png)
2. Enter the following settings:
   - **Access-Control-Allow-Origin:** `http://localhost:3000` (replace with your production domain when deploying)
   - **Access-Control-Allow-Headers:** `authorization`, `content-type`
   - **Access-Control-Allow-Methods:** POST, OPTIONS
   ![CORS configuration settings](/images/5-Workshop/5.7-API/config-cors.png)
3. Select **Save**.

---

### Step 5: Test with Real Tokens

Prepare the variables and helper function to retrieve tokens (replace the placeholders in `< >`):

```bash
API=https://<api-id>.execute-api.ap-southeast-1.amazonaws.com
login() { aws cognito-idp initiate-auth --auth-flow USER_PASSWORD_AUTH \
  --client-id <CLIENT_ID> \
  --auth-parameters USERNAME=$1,PASSWORD='Password123@' \
  --region ap-southeast-1 --query 'AuthenticationResult.IdToken' --output text; }
CUS=$(login customer1@example.com)
STF=$(login staff1@example.com)
BID=$(cat /proc/sys/kernel/random/uuid)
```

Before testing, open DynamoDB, set `availableTickets` to `20` for `evt-001`, and clean up any old bookings and tickets.

**Test Group 1: Authentication checks**

```bash
curl -s -X POST $API/bookings -d '{}'                                  # expected 401
curl -s -X POST $API/bookings -H "Authorization: abc" -d '{}'          # expected 401
```

**Test Group 2: Booking**

```bash
post() { curl -s -X POST "$API$1" -H "Authorization: $2" \
  -H "Content-Type: application/json" -d "$3"; echo; }

post /bookings "$CUS" "{\"eventId\":\"evt-001\",\"quantity\":2,\"bookingId\":\"$BID\"}" #status=PENDING

post /bookings "$CUS" "{\"eventId\":\"evt-001\",\"quantity\":2,\"bookingId\":\"$BID\"}" #status=CONFIRM
post /bookings "$CUS" '{"eventId":"evt-001"}'  # INVALID_REQUEST
```

After a few seconds, verify that the booking status is CONFIRMED, `availableTickets` is 18, two tickets were created, and the confirmation email arrived in your inbox (check Spam if needed).

**Test Group 3: Check-in and authorization**

```bash
post /checkin "$CUS" "{\"ticketId\":\"$BID-1\",\"eventId\":\"evt-001\"}" # FORBIDDEN
post /checkin "$STF" "{\"ticketId\":\"$BID-1\",\"eventId\":\"evt-001\"}" # VALID
post /checkin "$STF" "{\"ticketId\":\"$BID-1\",\"eventId\":\"evt-001\"}" # ALREADY_USED
```

A passing result in Group 3 also confirms that Lambda parses `cognito:groups` in string format such as `"[staff]"`. If `staff1` receives 403, the claim is in a different format—in that case, add `print(claims)` at the beginning of `lambda_handler` in `ticketing-checkin`, re-run the test, and inspect the CloudWatch Logs.

---

### Common Errors

| Symptom | Common Cause |
| :--- | :--- |
| 401 Unauthorized despite providing a token | Incorrect Issuer URL (missing `https://`, wrong Region or Pool ID), wrong Audience, or expired token (1 hour) |
| 500 Internal Server Error | API Gateway lacks permission to invoke Lambda (route created manually instead of via the wizard), or Lambda threw an error—check CloudWatch Logs |
| 403 Forbidden with `{"message":"Forbidden"}` | Route does not exist (wrong HTTP method or path) |
| 429 Too Many Requests | Hit the throttling limit configured in Step 3 |
| Booking returns 202 but no email arrives | Sent an Access token instead of an ID token—check the `email` field on the booking record |

---

### Clean Up Test Data and Record Values

Delete the test bookings and tickets, and reset `availableTickets` back to `20`. Record the **Invoke URL** and **API ID**.
