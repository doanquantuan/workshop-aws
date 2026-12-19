---
title : "Notification Lambda"
date : 2026-12-18
weight : 5
chapter : false
pre : " <b> 5.6.5 </b> "
---
### Follow the Same Pattern as Ticket Lambda
1. Set Memory to **128 MB** and Timeout to **15 seconds**.
2. Add the environment variable: `FROM_EMAIL=<verified sender email in SES>`.
3. Attach the following inline IAM policy:
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {"Effect": "Allow",
      "Action": [
        "ses:SendEmail",
        "ses:SendRawEmail"
      ],
     "Resource": "arn:aws:ses:ap-southeast-1:<ACCOUNT_ID>:identity/*"}
  ]
}
```
4. Create a local `lambda-notification` directory and install the `qrcode` library:
   ```bash
   pip install --no-user "qrcode[pil]" -t .
   ```
   and
   ```bash
   python -m pip install --no-user --platform manylinux_2_28_aarch64 --target . --implementation cp --python-version 3.15 --abi cp315 --only-binary=:all: --upgrade qrcode pillow
   ```
5. Package the directory contents into a ZIP file.
6. In the **Code** tab, choose **Upload from**, then **.zip file**.

![Lambda Code tab Upload from .zip file option](/images/5-Workshop/5.6-Lambda/update-from-zip.png)

7. Choose **Upload** (or **Choose file**), select your ZIP package, and save.

![Selecting and uploading the Lambda deployment ZIP file](/images/5-Workshop/5.6-Lambda/choose-file.png)

8. Paste the following code into `lambda_function.py`:
```python
import json
import os
import boto3
import qrcode
import io
import uuid

from email.mime.multipart import MIMEMultipart
from email.mime.text import MIMEText
from email.mime.image import MIMEImage
from email.mime.application import MIMEApplication

ses = boto3.client("sesv2")

FROM_EMAIL = os.environ["FROM_EMAIL"]


def generate_qr(ticket_id):
    """Generate QR code image from ticket ID."""
    qr = qrcode.QRCode(
        version=1,
        box_size=10,
        border=4
    )

    qr.add_data(ticket_id)
    qr.make(fit=True)

    img = qr.make_image(
        fill_color="black",
        back_color="white"
    )

    buffer = io.BytesIO()
    img.save(buffer, format="PNG")
    buffer.seek(0)

    return buffer


def lambda_handler(event, context):
    for rec in event["Records"]:
        msg = json.loads(rec["Sns"]["Message"])

        to = msg.get("email")
        if not to:
            print("WARN no email for booking", msg.get("bookingId"))
            continue

        booking_id = msg["bookingId"]
        ticket_ids = msg["ticketIds"]

        # Create MIME email
        email = MIMEMultipart("mixed")
        email["Subject"] = "Vé của bạn đã sẵn sàng"
        email["From"] = FROM_EMAIL
        email["To"] = to

        body = MIMEMultipart("related")

        text = (
            "Cảm ơn bạn đã đặt vé!\n\n"
            f"Mã đặt vé: {booking_id}\n\n"
            "Mã QR của các vé được đính kèm trong email.\n"
            "Vui lòng xuất trình mã QR khi check-in.\n"
        )

        body.attach(MIMEText(text, "plain", "utf-8"))
        email.attach(body)

        # Attach QR images for each ticket
        for index, ticket_id in enumerate(ticket_ids, start=1):
            qr_buffer = generate_qr(ticket_id)

            image = MIMEImage(
                qr_buffer.read(),
                _subtype="png"
            )

            image.add_header(
                "Content-Disposition",
                "attachment",
                filename=f"ticket-{index}-{ticket_id}.png"
            )

            email.attach(image)

        # Send email using SES
        ses.send_email(
            FromEmailAddress=FROM_EMAIL,
            Destination={
                "ToAddresses": [to]
            },
            Content={
                "Raw": {
                    "Data": email.as_bytes()
                }
            }
        )

        print(f"Email sent successfully to {to}")
```

![Notification Lambda code editor with lambda_function.py deployed](/images/5-Workshop/5.6-Lambda/lambda-code.png)

9. Attach the SNS trigger: choose **Add trigger**, select **SNS** as the source, choose the `ticketing-ticket-issued` topic, and click **Add**.

![Adding the ticketing-ticket-issued SNS trigger to Notification Lambda](/images/5-Workshop/5.6-Lambda/trigger-sns.png)

The Console automatically creates the subscription and grants SNS permission to invoke the function.

#### Test the End-to-End Booking Flow
1. Reset the test data: set `availableTickets` back to 20, and delete the test bookings and tickets.
2. Open the `ticketing-booking` function and run **Test** with a new `bookingId` (change a few characters in the sample UUID).
3. After a few seconds, verify the following:
   - The booking has status CONFIRMED.
   - The `ticketing-tickets` table has 2 ISSUED tickets.
   - The confirmation email with attached QR codes arrives in your inbox.
   - Both the main SQS queue and the DLQ are empty.

If an error occurs, check the corresponding function's CloudWatch Logs. Common issues include mistyped environment variable names, missing IAM permissions, or an unverified email address in the SES sandbox.
If you do not see the email in your Inbox, check your Spam/Junk folder.

![Ticket confirmation email with attached QR code images received in inbox](/images/5-Workshop/5.6-Lambda/email-res.png)
