---
title : "Notification Lambda"
date : 2024-01-01
weight : 5
chapter : false
pre : " <b> 5.6.5 </b> "
---
### Thực hiện tương tự Ticket Lambda
1. Memory `128 MB`, Timeout `15 giây`.
2. Biến môi trường: `FROM_EMAIL=<email gửi đã xác minh ở SNS>`.
3. Policy:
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
4. Tạo thư mục `lambda-notification` trên local và cài thư viện `qrcode` như sau:
   ```bash
   pip install --no-user "qrcode[pil]" -t .
   ```
   và
   ```bash
   python -m pip install --no-user --platform manylinux_2_28_aarch64 --target . --implementation cp --python-version 3.15 --abi cp315 --only-binary=:all: --upgrade qrcode pillow
   ```
5. Đóng gói các thư mục thành file zip.
6. Trong tab **Code**, chọn **Update**, **Update from a .zip file**.

![update-from-zip](/images/5-Workshop/5.6-Lambda/update-from-zip.png)

7. Chọn **Choose file** và chọn file tải lên, chọn **Update**.

![choose-file](/images/5-Workshop/5.6-Lambda/choose-file.png)

8. Dán code sau vào file `lambda_function.py`:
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

![lambda-code](/images/5-Workshop/5.6-Lambda/lambda-code.png)

9. Gắn trigger SNS. Chọn **Add trigger**, nguồn **SNS**, chọn topic `ticketing-ticket-issued`, rồi **Add**.

![trigger-sns](/images/5-Workshop/5.6-Lambda/trigger-sns.png)

Console sẽ tự tạo subscription và cấp quyền cho SNS gọi hàm.

#### Kiểm tra toàn luồng đặt vé
1. Đặt lại dữ liệu: `availableTickets = 20`, xóa các booking và ticket test.
2. Mở hàm `ticketing-booking`, chạy Test với `bookingId` mới (đổi vài ký tự của UUID mẫu).
3. Sau vài giây, kiểm tra:
   - Booking có `status = CONFIRMED`.
   - Bảng `tickets` có 2 vé `ISSUED`.
   - Email "Vé của bạn đã sẵn sàng" và mã QR về hộp thư.
   - Hàng đợi chính và DLQ đều trống.

Nếu có lỗi, mở log của hàm tương ứng ở CloudWatch. Lỗi thường gặp là sai tên biến môi trường, thiếu quyền IAM, hoặc email chưa được xác minh trong SES sandbox.
Nếu trong Hộp thư đến không thấy thì hãy kiểm tra ở mục Thư rác.

![email-res](/images/5-Workshop/5.6-Lambda/email-res.png)
