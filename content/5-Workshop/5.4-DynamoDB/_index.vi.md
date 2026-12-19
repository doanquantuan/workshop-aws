---
title : "Thiết lập Amazon DynamoDB"
date : 2026-12-18
weight : 4
chapter : false
pre : " <b> 5.4. </b> "
---

#### Tổng quan về Amazon DynamoDB

**Amazon DynamoDB** là dịch vụ cơ sở dữ liệu NoSQL (key-value và document) được AWS quản lý hoàn toàn, nổi bật với độ trễ chỉ vài mili giây ở mọi quy mô, khả năng tự động mở rộng theo lưu lượng truy cập (chế độ **On-demand**) và hỗ trợ giao dịch ACID (**TransactWriteItems**).

Trong workshop này, chúng ta thiết kế và tạo **3 bảng DynamoDB** cốt lõi cho hệ thống đặt vé:

| Tên bảng | Partition Key | Global Secondary Index (GSI) | Vai trò |
| :--- | :--- | :--- | :--- |
| **ticketing-events** | eventId (String) | — | Lưu thông tin sự kiện, tổng số vé (totalTickets) và số vé còn lại (availableTickets) |
| **ticketing-bookings** | bookingId (String) | userId-createdAt-index (PK: userId, SK: createdAt) | Lưu đơn đặt vé, trạng thái (PENDING / CONFIRMED) và truy vấn lịch sử đặt vé theo người dùng |
| **ticketing-tickets** | ticketId (String) | bookingId-index (PK: bookingId) | Lưu từng vé đã phát hành, trạng thái check-in và tra cứu danh sách vé theo đơn hàng |

Mỗi lựa chọn thiết kế đều có lý do cụ thể:
- **bookingId** do client sinh ra (UUID v4, gửi kèm request và được Lambda kiểm tra định dạng). Khi mạng chập chờn khiến client gửi lại request, thao tác ghi thứ hai sẽ bị chặn bởi điều kiện attribute_not_exists(bookingId) và Lambda trả về đơn hàng cũ thay vì trừ vé thêm lần nữa.
- **ticketId** có dạng bookingId + "-" + số thứ tự (ví dụ …-1, …-2). Do SQS có thể giao message nhiều hơn một lần, Ticket Lambda vẫn sinh ra đúng cùng một khóa và điều kiện attribute_not_exists ngăn tạo vé trùng.
- GSI **userId-createdAt-index** giúp liệt kê các đơn đặt vé của một khách hàng mà không phải Scan toàn bộ bảng.
- GSI **bookingId-index** giúp tìm tất cả vé thuộc về một đơn đặt vé nhanh chóng.

---

#### Bước 1: Tạo bảng ticketing-events

1. Mở **Amazon DynamoDB**, kiểm tra Region là **Singapore (ap-southeast-1)**, chọn **Tables**, rồi chọn **Create table**.

![create-table](/images/5-Workshop/5.4-DynamoDB/create-table.png)

2. Nhập **Table name** là `ticketing-events`, **Partition key** là `eventId` kiểu **String** (không có Sort key).
3. Ở **Table settings**, chọn **Customize settings** (không dùng Default settings để chọn chính xác chế độ dung lượng).

![table-name](/images/5-Workshop/5.4-DynamoDB/table-name.png)

4. Cấu hình các mục sau:
   - **Table class:** DynamoDB Standard.
   - **Read/write capacity settings:** On-demand. Chế độ này tính phí theo số lượng request thực tế, không cần dự trù dung lượng trước, rất phù hợp với lưu lượng tăng đột biến khi mở bán vé.

![config-table](/images/5-Workshop/5.4-DynamoDB/config-table.png)

   - **Encryption at rest:** giữ mặc định **Owned by Amazon DynamoDB** (sẽ chuyển sang khóa KMS ở bước 5.8).
   - **Deletion protection:** **Bật (Enable)** để tránh xóa nhầm bảng.

![config-table-2](/images/5-Workshop/5.4-DynamoDB/config-table-2.png)

   - **Tags:** thêm tag `Project = ticketing`.

5. Chọn **Create table**.

---

#### Bước 2: Tạo bảng ticketing-bookings

1. Thực hiện tương tự Bước 1 với **Table name** là `ticketing-bookings` và **Partition key** là `bookingId` (**String**).

![create-table-2](/images/5-Workshop/5.4-DynamoDB/create-table-2.png)

2. Trong phần **Secondary indexes** (hoặc vào tab **Indexes** sau khi tạo bảng), chọn **Create global index**:

![secondary-indexes](/images/5-Workshop/5.4-DynamoDB/secondary-indexes.png)

   - **Index name:** `userId-createdAt-index`
   - **Partition key:** `userId` (String)
   - **Sort key:** `createdAt` (String)
   - **Attribute projections:** All
   - Chọn **Create index**.

![config_index](/images/5-Workshop/5.4-DynamoDB/config_index.png)

3. Giữ nguyên các thiết lập dung lượng (On-demand), mã hóa, bảo vệ xóa và tag `Project = ticketing` như bảng ticketing-events, rồi chọn **Create table**.

---

#### Bước 3: Tạo bảng ticketing-tickets

1. Tạo bảng với **Table name** là `ticketing-tickets` và **Partition key** là `ticketId` (**String**).
2. Trong phần **Secondary indexes**, thêm một Global Secondary Index:
   - **Index name:** `bookingId-index`
   - **Partition key:** `bookingId` (String)
   - **Attribute projections:** All

![config-index-2](/images/5-Workshop/5.4-DynamoDB/config-index-2.png)

3. Giữ nguyên các thiết lập còn lại như hai bảng trên và chọn **Create table**.

---

#### Bước 4: Thêm dữ liệu sự kiện mẫu

1. Trong menu DynamoDB, chọn **Explore items**, chọn bảng **ticketing-events**, rồi bấm **Create item**.

![create-item](/images/5-Workshop/5.4-DynamoDB/create-item.png)

2. Chuyển sang **JSON view**, bật **View DynamoDB JSON** và dán nội dung sau:

```json
{
  "eventId": {"S": "evt-001"},
  "name": {"S": "Concert Test"},
  "startTime": {"S": "2026-12-31T19:00:00+07:00"},
  "venue": {"S": "Nhà hát Thành phố"},
  "totalTickets": {"N": "20"},
  "availableTickets": {"N": "20"},
  "status": {"S": "ACTIVE"}
}
```

3. Chọn **Create item**.

---

#### Bước 5: Kiểm tra trực tiếp cơ chế chống bán quá vé

Mở **AWS CloudShell** (đang ở Region Singapore ap-southeast-1) và chạy lần lượt các lệnh sau để kiểm chứng giao dịch TransactWriteItems trên bảng ticketing-events và ticketing-bookings.

```bash
REGION=ap-southeast-1
EV=evt-test

# Đặt lại sự kiện test với 20 vé và xóa các booking test cũ
reset() {
  aws dynamodb put-item --table-name ticketing-events --region $REGION --item "{
    \"eventId\":{\"S\":\"$EV\"},\"name\":{\"S\":\"Test Event\"},\"venue\":{\"S\":\"HCM\"},
    \"startTime\":{\"S\":\"2026-12-31T12:00:00Z\"},\"status\":{\"S\":\"ACTIVE\"},
    \"totalTickets\":{\"N\":\"20\"},\"availableTickets\":{\"N\":\"20\"}}"
  for id in $(aws dynamodb scan --table-name ticketing-bookings --region $REGION \
    --filter-expression "userId = :u" --expression-attribute-values '{":u":{"S":"test-user"}}' \
    --projection-expression bookingId --query 'Items[].bookingId.S' --output text); do
    aws dynamodb delete-item --table-name ticketing-bookings --region $REGION \
      --key "{\"bookingId\":{\"S\":\"$id\"}}"
  done
}

# Hàm tạo file giao dịch: mk BOOKING_ID SỐ_LƯỢNG TÊN_FILE
mk() {
cat > "$3" <<EOF
[
  {"Update": {"TableName":"ticketing-events",
    "Key":{"eventId":{"S":"$EV"}},
    "UpdateExpression":"SET availableTickets = availableTickets - :q",
    "ConditionExpression":"availableTickets >= :q AND #s = :active",
    "ExpressionAttributeNames":{"#s":"status"},
    "ExpressionAttributeValues":{":q":{"N":"$2"},":active":{"S":"ACTIVE"}}}},
  {"Put": {"TableName":"ticketing-bookings",
    "Item":{"bookingId":{"S":"$1"},"eventId":{"S":"$EV"},"userId":{"S":"test-user"},
            "quantity":{"N":"$2"},"status":{"S":"PENDING"},"createdAt":{"S":"2026-12-01T10:00:00Z"}},
    "ConditionExpression":"attribute_not_exists(bookingId)"}}
]
EOF
}

# Hai hàm kiểm tra nhanh: số vé còn lại và số booking test
avail() { aws dynamodb get-item --table-name ticketing-events --region $REGION \
  --key "{\"eventId\":{\"S\":\"$EV\"}}" \
  --query 'Item.availableTickets.N' --output text; }
nbook() { aws dynamodb scan --table-name ticketing-bookings --region $REGION \
  --filter-expression "userId = :u" --expression-attribute-values '{":u":{"S":"test-user"}}' \
  --select COUNT --query Count --output text; }

reset
avail; nbook     # kỳ vọng: 20 và 0
```

**Test 1: Đặt 15 vé khi còn 20 vé (phải thành công)**

```bash
mk 11111111-1111-4111-8111-111111111111 15 tx1.json
aws dynamodb transact-write-items --transact-items file://tx1.json --region $REGION
avail; nbook
```

Kỳ vọng: lệnh không báo lỗi, **avail** ra **5**, **nbook** ra **1**.

**Test 2: Đặt thêm 15 vé khi chỉ còn 5 vé (phải bị từ chối)**

```bash
mk 22222222-2222-4222-8222-222222222222 15 tx2.json
aws dynamodb transact-write-items --transact-items file://tx2.json --region $REGION
avail; nbook
```

Kỳ vọng: lỗi **TransactionCanceledException** với lý do **ConditionalCheckFailed** ở thao tác trừ vé. **avail** vẫn là **5** và **nbook** vẫn là **1**, chứng tỏ toàn bộ giao dịch được hủy nguyên tử (không trừ vé lẻ hay tạo booking lẻ).

**Test 3: 30 người cùng mua 1 vé khi chỉ còn 5 vé**

```bash
rm -f res_*.txt
for i in $(seq 1 30); do
  mk "$(cat /proc/sys/kernel/random/uuid)" 1 tx_$i.json
  ( aws dynamodb transact-write-items --transact-items file://tx_$i.json \
      --region $REGION >/dev/null 2>res_$i.txt && echo ok || echo fail ) &
done | sort | uniq -c
sleep 3
cat res_*.txt | grep -o 'ConditionalCheckFailed\|TransactionConflict' | sort | uniq -c
avail; nbook
```

Điều kiện đạt luôn đúng ở mọi lần chạy:
- Số **ok** không bao giờ vượt quá **5**.
- **avail** không bao giờ âm và luôn bằng 5 − số ok.
- **nbook** luôn bằng 1 + số ok.

> Thông thường kết quả sẽ là 5 ok và 25 fail. Đôi khi số ok thấp hơn 5 do nhiều giao dịch ghi đồng thời vào cùng một item gây ra TransactionConflict. Đây là hành vi bình thường của DynamoDB; trong hệ thống thật, client sẽ thử lại với cùng bookingId.

**Dọn dẹp sau khi test**

```bash
reset
aws dynamodb delete-item --table-name ticketing-events --region $REGION --key '{"eventId":{"S":"evt-test"}}'
rm -f tx*.json res_*.txt
```
