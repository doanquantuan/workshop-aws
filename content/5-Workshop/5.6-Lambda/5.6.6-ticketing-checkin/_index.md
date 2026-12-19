---
title : "Check-in Lambda"
date : 2026-12-18
weight : 6
chapter : false
pre : " <b> 5.6.6 </b> "
---
#### Follow the Same Pattern as Ticket Lambda
1. Set Memory to **128 MB** and Timeout to **10 seconds**.
2. Add the environment variable: `TICKETS_TABLE=ticketing-tickets`.
3. Attach the following inline IAM policy:
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {"Effect": "Allow", "Action": ["dynamodb:GetItem", "dynamodb:UpdateItem"],
     "Resource": "arn:aws:dynamodb:ap-southeast-1:<ACCOUNT_ID>:table/ticketing-tickets"}
  ]
}
```
4. Paste the following code into `lambda_function.py`:
```python
import base64
import json, os, datetime
import boto3
from botocore.exceptions import ClientError

ddb = boto3.client("dynamodb")
TICKETS_TABLE = os.environ["TICKETS_TABLE"]
ALLOWED_GROUPS = {"staff", "admin"}


def resp(code, body):
    return {"statusCode": code,
            "headers": {"Content-Type": "application/json"},
            "body": json.dumps(body)}


def groups_of(claims):
    g = claims.get("cognito:groups", [])
    if isinstance(g, str):  # HTTP API trả dạng chuỗi "[staff admin]"
        g = g.strip("[]").replace(",", " ").split()
    return set(g)

def get_body(event):
    raw = event.get("body") or "{}"
    if event.get("isBase64Encoded"):
        raw = base64.b64decode(raw).decode("utf-8")
    return json.loads(raw)

def lambda_handler(event, context):
    claims = event["requestContext"]["authorizer"]["jwt"]["claims"]
    if not groups_of(claims) & ALLOWED_GROUPS:
        return resp(403, {"result": "FORBIDDEN"})

    try:
        body = json.loads(event.get("body") or "{}")
        ticket_id = str(body["ticketId"]).strip()
        event_id = str(body["eventId"]).strip()
        if not ticket_id or not event_id:
            raise ValueError("empty")
    except (KeyError, ValueError, TypeError):
        return resp(400, {"result": "INVALID_REQUEST"})

    now = datetime.datetime.now(datetime.timezone.utc).isoformat()
    try:
        ddb.update_item(
            TableName=TICKETS_TABLE,
            Key={"ticketId": {"S": ticket_id}},
            UpdateExpression="SET #s = :used, usedAt = :now, usedBy = :by",
            ConditionExpression="#s = :issued AND eventId = :eid",
            ExpressionAttributeNames={"#s": "status"},
            ExpressionAttributeValues={
                ":used": {"S": "USED"}, ":issued": {"S": "ISSUED"},
                ":eid": {"S": event_id}, ":now": {"S": now},
                ":by": {"S": claims["sub"]}})
        return resp(200, {"result": "VALID", "ticketId": ticket_id})
    except ClientError as e:
        if e.response["Error"]["Code"] != "ConditionalCheckFailedException":
            print("ERROR", repr(e))
            return resp(503, {"result": "TRY_AGAIN"})

    item = ddb.get_item(TableName=TICKETS_TABLE,
                        Key={"ticketId": {"S": ticket_id}},
                        ConsistentRead=True).get("Item")
    if not item or item["eventId"]["S"] != event_id:
        return resp(404, {"result": "INVALID"})
    if item["status"]["S"] == "USED":
        return resp(409, {"result": "ALREADY_USED",
                          "usedAt": item.get("usedAt", {}).get("S")})
    return resp(409, {"result": "INVALID"})
```
#### Test
Grab a real `ticketId` from the `ticketing-tickets` table and use the following test event (replacing `<TICKET_ID>`):
```json
{
  "requestContext": {"authorizer": {"jwt": {"claims": {
    "sub": "staff-sub-1", "cognito:groups": "[staff]"}}}},
  "body": "{\"ticketId\":\"<TICKET_ID>\",\"eventId\":\"evt-001\"}"
}
```
Expected results for each scenario:

| Scenario | Expected Result |
| :--- | :--- |
| 1st run | 200 VALID, ticket status changes to USED |
| 2nd run | 409 ALREADY_USED |
| Wrong `eventId` | 404 INVALID |
| Change `cognito:groups` to `[customer]` | 403 FORBIDDEN |
