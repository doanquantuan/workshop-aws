---
title : "Tạo bảng"
date : 2024-01-01
weight : 1
chapter : false
pre : " <b> 5.4.1 </b> "
---

Ở bước này ta sẽ tạo 4 bảng:


Mỗi lựa chọn có lý do riêng:
- `bookingId` do client sinh ra (UUID v4, gửi kèm request, Lambda kiểm tra đúng định dạng). Khi mạng chập chờn và client gửi lại, booking thứ hai sẽ thất bại vì điều kiện `attribute_not_exists(bookingId)`. Lambda khi đó trả lại booking cũ chứ không trừ vé lần nữa.
- `ticketId = bookingId + "-" + số thứ tự` (ví dụ `…-1`, `…-2`). Do SQS có thể giao message hai lần, Ticket Lambda ghi lại vẫn ra đúng cùng một khóa, và điều kiện `attribute_not_exists` ngăn tạo vé trùng. Vì `bookingId` là UUID ngẫu nhiên nên mã vé không đoán được.
- GSI `userId-createdAt-index` để liệt kê vé của một khách mà không phải scan cả bảng.
- GSI `bookingId-index` để tìm tất cả vé của một booking.

#### Tạo bảng ticketing-events
1. Mở DynamoDB, kiểm tra Region là Singapore, chọn **Tables**, rồi **Create table**.

![create-table](/images/5-Workshop/5.4-DynamoDB/create-table.png)

2. Nhập Table name `ticketing-events`, Partition key `eventId` kiểu **String**, không có sort key.

3. Ở Table settings, chọn **Customize settings** (không dùng Default settings, để chắc chắn chọn được đúng chế độ dung lượng).

![table-name](/images/5-Workshop/5.4-DynamoDB/table-name.png)

4. Điền các mục:
   - Table class: **DynamoDB Standard**.
   - Read/write capacity settings: **On-demand**. Chế độ này trả tiền theo số request, không phải tính trước dung lượng, hợp với lưu lượng đột biến lúc mở bán vé.

![config-table](/images/5-Workshop/5.4-DynamoDB/config-table.png)

   - Encryption at rest: giữ mặc định **Owned by Amazon DynamoDB**. Chúng ta sẽ chỉnh sửa KMS sau.
   - Deletion protection: **bật**, để tránh xóa nhầm bảng

![config-table-2](/images/5-Workshop/5.4-DynamoDB/config-table-2.png)

   - Tag: `Project=ticketing`

5. Chọn **Create table**.


#### Tạo bảng ticketing-bookings
1. Làm như tạo các bảng trên với tên `ticketing-bookings` và Partition key `bookingId` (String).

![create-table-2](/images/5-Workshop/5.4-DynamoDB/create-table-2.png)

2. Trong phần **Secondary indexes** (hoặc sau khi tạo bảng, vào tab **Indexes**), chọn **Create global index**:

![secondary-indexes](/images/5-Workshop/5.4-DynamoDB/secondary-indexes.png)

   - Index name: `userId-createdAt-index`.
   - Partition key: `userId` (String).
   - Sort key: `createdAt` (String).
   - Attribute projections: **All**.
   - Chọn **Create index**.

![config_index](/images/5-Workshop/5.4-DynamoDB/config_index.png)

3. Các mục còn lại giống bảng `ticketing-events`, rồi **Create table**.

#### Tạo bảng ticketing-tickets
1. Tên `ticketing-tickets`, Partition key `ticketId` (String).
2. Thêm một GSI: Partition key `bookingId` (String), tên `bookingId-index`, projection **All**.

![config-index-2](/images/5-Workshop/5.4-DynamoDB/config-index-2.png)

3. Các thiết lập khác như các bảng trên. Chọn **Create table**.

#### Tạo bảng ticketing-queue
1. Tên `ticketing-queue`, Partition key `queueId` (String), Sort key `userId`.
ticketing-queue → Additional settings → Time to Live (TTL) → Turn on.
ttl.png
TTL attribute name:	expiresAt
enable-ttl.png
index-queue.png
#### Bật sao lưu
Với từng bảng, vào tab **Backups**, ở mục **Point-in-time recovery** chọn **Edit**, rồi **Turn on**. Việc này cho phép khôi phục dữ liệu về bất kỳ thời điểm nào trong 35 ngày gần nhất, rất hữu ích nếu code ghi sai dữ liệu.

![backup](/images/5-Workshop/5.4-DynamoDB/backup.png)

![save-backup](/images/5-Workshop/5.4-DynamoDB/save-backup.png)

#### Thêm một sự kiện mẫu cho sự kiện

1. Chọn **Explore items**, mở `ticketing-events`, rồi **Create item**.

![create-item](/images/5-Workshop/5.4-DynamoDB/create-item.png)

2. Chuyển sang **JSON view**, bật **View DynamoDB JSON** và dán:
```json
{
  "eventId": {"S": "evt-001"},
  "name": {"S": "Concert Test"},
  "startTime": {"S": "2026-12-31T19:00:00+07:00"},
  "venue": {"S": "Nhà hát Thành phố"},
  "status": {"S": "ACTIVE"}
}
```
3. Chọn **Create item**.

#### Thêm dữ liệu mẫu cho loại vé của sự kiện đó
Thực hiện tương tự như trên và dán:

Tạo vé thường:
```json
{
    "eventId":{"S":"evt-001"},
    "typeId":{"S":"STD"},
    "name":{"S":"Vé thường"},
    "price":{"N":"100000"},
    "totalQuantity":{"N":"20"},
    "availableQuantity":{"N":"20"},
    "status":{"S":"ACTIVE"}
}
```

Tạo vé VIP:
```json
{
    "eventId":{"S":"evt-001"},
    "typeId":{"V":"VIP"},
    "name":{"S":"Vé VIP"},
    "price":{"N":"200000"},
    "totalQuantity":{"N":"20"},
    "availableQuantity":{"N":"20"},
    "status":{"S":"ACTIVE"}
}
```

#### Kiểm tra trực tiếp rằng không bán quá số vé
Mở **CloudShell** (đang ở Region Singapore) và chạy theo thứ tự.
```bash
REGION=ap-southeast-1
EV=evt-test

# Tạo sự kiện test
aws dynamodb put-item --table-name ticketing-events --region $REGION --item '{
 "eventId":{"S":"evt-test"},"name":{"S":"Test"},"venue":{"S":"HCM"},
 "startTime":{"S":"2026-12-31T12:00:00Z"},"status":{"S":"ACTIVE"}}'

# Đặt lại hai loại vé: STD 20 vé, VIP 5 vé (chạy lại hàm này để làm lại bài test)
reset() {
  for spec in "STD:Vé thường:100000:20" "VIP:Vé VIP:500000:5"; do
    IFS=: read tid name price qty <<< "$spec"
    aws dynamodb put-item --table-name ticketing-ticket-types --region $REGION --item "{
     \"eventId\":{\"S\":\"$EV\"},\"typeId\":{\"S\":\"$tid\"},\"name\":{\"S\":\"$name\"},
     \"price\":{\"N\":\"$price\"},\"totalQuantity\":{\"N\":\"$qty\"},
     \"availableQuantity\":{\"N\":\"$qty\"},\"status\":{\"S\":\"ACTIVE\"}}"
  done
  for id in $(aws dynamodb scan --table-name ticketing-bookings --region $REGION \
    --filter-expression "userId = :u" --expression-attribute-values '{":u":{"S":"test-user"}}' \
    --projection-expression bookingId --query 'Items[].bookingId.S' --output text); do
    aws dynamodb delete-item --table-name ticketing-bookings --region $REGION \
      --key "{\"bookingId\":{\"S\":\"$id\"}}"
  done
}

# Hàm tạo file giao dịch: mk BOOKING_ID TYPE_ID SỐ_LƯỢNG GIÁ TÊN_FILE
mk() {
cat > "$5" <<EOF
[
 {"ConditionCheck": {"TableName":"ticketing-events",
   "Key":{"eventId":{"S":"$EV"}},
   "ConditionExpression":"#s = :active",
   "ExpressionAttributeNames":{"#s":"status"},
   "ExpressionAttributeValues":{":active":{"S":"ACTIVE"}}}},
 {"Update": {"TableName":"ticketing-ticket-types",
   "Key":{"eventId":{"S":"$EV"},"typeId":{"S":"$2"}},
   "UpdateExpression":"SET availableQuantity = availableQuantity - :q",
   "ConditionExpression":"availableQuantity >= :q AND #s = :active AND price = :p",
   "ExpressionAttributeNames":{"#s":"status"},
   "ExpressionAttributeValues":{":q":{"N":"$3"},":active":{"S":"ACTIVE"},":p":{"N":"$4"}}}},
 {"Put": {"TableName":"ticketing-bookings",
   "Item":{"bookingId":{"S":"$1"},"eventId":{"S":"$EV"},"userId":{"S":"test-user"},
           "quantity":{"N":"$3"},"status":{"S":"PENDING"},"createdAt":{"S":"2026-12-01T10:00:00Z"},
           "items":{"L":[{"M":{"typeId":{"S":"$2"},"name":{"S":"test"},"price":{"N":"$4"},"quantity":{"N":"$3"}}}]}},
   "ConditionExpression":"attribute_not_exists(bookingId)"}}
]
EOF
}

# Hai hàm kiểm tra: số vé còn lại của một loại, và số booking test
avail() { aws dynamodb get-item --table-name ticketing-ticket-types --region $REGION \
  --key "{\"eventId\":{\"S\":\"$EV\"},\"typeId\":{\"S\":\"$1\"}}" \
  --query 'Item.availableQuantity.N' --output text; }
nbook() { aws dynamodb scan --table-name ticketing-bookings --region $REGION \
  --filter-expression "userId = :u" --expression-attribute-values '{":u":{"S":"test-user"}}' \
  --select COUNT --query Count --output text; }

reset
avail STD; avail VIP; nbook     # kỳ vọng: 20, 5, 0
```

**Test 1: đặt 15 vé thường khi còn 20 (phải thành công)**
```bash
mk 11111111-1111-4111-8111-111111111111 STD 15 100000 tx1.json
aws dynamodb transact-write-items --transact-items file://tx1.json --region $REGION
avail STD; nbook
```
Kỳ vọng: lệnh không in lỗi nào, `avail STD` ra `5`, `nbook` ra `1`.

**Test 2: đặt thêm 15 vé khi chỉ còn 5 (phải bị từ chối)**
```bash
mk 22222222-2222-4222-8222-222222222222 STD 15 100000 tx2.json
aws dynamodb transact-write-items --transact-items file://tx2.json --region $REGION
avail STD; nbook
```
Kỳ vọng: lỗi `TransactionCanceledException`, trong danh sách lý do có `ConditionalCheckFailed` ở hành động thứ hai (trừ vé). `avail STD` vẫn là `5` và `nbook` vẫn là `1`, nghĩa là cả giao dịch bị hủy chứ không trừ vé hay tạo booking riêng lẻ.

**Test 3: 30 người cùng mua 1 vé thường khi còn 5**
```bash
rm -f res_*.txt
for i in $(seq 1 30); do
  mk "$(cat /proc/sys/kernel/random/uuid)" STD 1 100000 tx_$i.json
  ( aws dynamodb transact-write-items --transact-items file://tx_$i.json \
      --region $REGION >/dev/null 2>res_$i.txt && echo ok || echo fail ) &
done | sort | uniq -c
sleep 3
cat res_*.txt | grep -o 'ConditionalCheckFailed\|TransactionConflict' | sort | uniq -c
avail STD; nbook
```
Điều kiện đạt (bất biến) luôn đúng ở mọi lần chạy:
- Số `ok` không bao giờ vượt `5`.
- `avail STD` không bao giờ âm và bằng `5 - số ok`.
- `nbook` bằng `1 + số ok`.

Thông thường bạn sẽ thấy `5 ok` và `25 fail`. Đôi khi số `ok` thấp hơn `5`. Lý do là nhiều giao dịch cùng ghi một item sẽ va chạm nhau, và DynamoDB hủy chúng với lý do `TransactionConflict` (đếm ở dòng `grep`) chứ không phải hết vé. Đó là hành vi bình thường, và client sẽ thử lại cùng `bookingId`. Nếu `avail STD` còn lớn hơn `0`, chạy lại đoạn trên cho tới khi còn `0`.

**Dọn dẹp sau khi test**
```bash
reset
aws dynamodb delete-item --table-name ticketing-ticket-types --region $REGION --key '{"eventId":{"S":"evt-test"},"typeId":{"S":"STD"}}'
aws dynamodb delete-item --table-name ticketing-ticket-types --region $REGION --key '{"eventId":{"S":"evt-test"},"typeId":{"S":"VIP"}}'
aws dynamodb delete-item --table-name ticketing-events --region $REGION --key '{"eventId":{"S":"evt-test"}}'
rm -f tx*.json t.json res_*.txt
```
