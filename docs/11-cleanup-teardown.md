# Bước 11 — Cleanup / Teardown

**Thời lượng:** 5 phút thao tác + thời gian chờ RDS và stack xoá (~10 phút, chạy nền)

## Mục tiêu

- Xoá toàn bộ tài nguyên của lab **theo đúng thứ tự phụ thuộc**, tránh phát sinh chi phí ngoài giờ học.
- **NAT Gateway** là tài nguyên tốn phí nhất (tính theo giờ + dung lượng). Nó do CloudFormation quản lý nên chỉ bị xoá ở **bước cuối (xoá stack)**, không xoá riêng được. Vì vậy hãy làm cleanup ngay sau buổi học, **không để qua đêm**.
- **RDS** cũng tính phí theo giờ. RDS tạo thủ công nên xoá độc lập được, và nên bấm xoá sớm vì mất vài phút để biến mất hoàn toàn.

## Các bước thao tác

Làm lần lượt từ Bước 1 đến Bước 9, trên **Console ở region `us-east-1`**.

### Bước 1. Xoá Route 53 Record

**Route 53** → **Hosted zones** → chọn Hosted Zone → chọn Alias record của lab → **Delete record**. Chỉ xoá record, **giữ lại Hosted Zone**.

### Bước 2. Xoá Auto Scaling Group

**EC2** → **Auto Scaling Groups** → chọn `lab-guestbook-asg` → **Delete** → gõ `delete` để xác nhận. ASG tự terminate toàn bộ instance nó quản lý.

Chờ tới khi các instance chuyển sang `Terminated` (**EC2** → **Instances**).

### Bước 3. Xoá Application Load Balancer

**EC2** → **Load Balancers** → chọn `lab-guestbook-alb` → **Actions** → **Delete load balancer** → xác nhận.

### Bước 4. Xoá Target Group

**EC2** → **Target Groups** → chọn `lab-guestbook-tg` → **Actions** → **Delete**. (Chỉ xoá được sau khi ALB đã xoá.)

### Bước 5. Xoá Launch Template

**EC2** → **Launch Templates** → chọn `lab-guestbook-lt` → **Actions** → **Delete template**. Thao tác này xoá tất cả version.

### Bước 6. Xoá RDS instance

**RDS** → **Databases** → chọn `lab-guestbook-db` → **Actions** → **Delete**:

- **Bỏ chọn** "Create final snapshot" (nếu không cần giữ dữ liệu).
- **Bỏ chọn** "Retain automated backups".
- Tick ô xác nhận, gõ `delete me` → **Delete**.

RDS mất vài phút để xoá hoàn toàn. Bấm xoá xong cứ làm tiếp Bước 7–8, nhưng phải **chờ RDS biến mất hẳn khỏi danh sách trước Bước 9**, vì DB Security Group và DB Subnet Group thuộc stack nên stack sẽ không xoá được khi RDS còn tồn tại.

### Bước 7. Xoá AMI và snapshot

**EC2** → **AMIs** → chọn `lab-guestbook-ami-v1` và `lab-guestbook-ami-v2` → **Actions** → **Deregister AMI** → tick **Delete associated snapshots** → xác nhận.

Nếu chỉ Deregister mà không tick tuỳ chọn này thì snapshot vẫn còn và vẫn tính phí.

### Bước 8. Làm rỗng S3 Bucket (bắt buộc trước khi xoá stack)

Bucket `lab-guestbook-s3-<account-id>` do CloudFormation tạo và **bật versioning**. Stack **không xoá được bucket còn dữ liệu** (kể cả version cũ và delete marker), nên phải làm rỗng trước.

1. **S3 Console** → chọn bucket `lab-guestbook-s3-<account-id>`.
2. Bấm **Empty**.
3. Gõ `permanently delete` để xác nhận → **Empty**. Thao tác này xoá cả các version cũ.

Chỉ **làm rỗng**, không tự xoá bucket: bucket sẽ được xoá cùng stack ở Bước 9.

### Bước 9. Xoá CloudFormation stack

**Console:** **CloudFormation** → chọn stack `lab-guestbook` → **Delete** → **Delete**.

Hoặc dùng lệnh:

```bash
aws cloudformation delete-stack --stack-name lab-guestbook --region us-east-1
aws cloudformation wait stack-delete-complete --stack-name lab-guestbook --region us-east-1
```

Stack xoá tự động: VPC, subnet, route table, Internet Gateway, **NAT Gateway + Elastic IP**, Security Group, IAM Role (App + Bastion), Bastion, S3 Bucket. Mất khoảng 3–5 phút, chờ tới khi stack ở trạng thái `DELETE_COMPLETE`.

## Kiểm tra lại

Chạy các lệnh sau trên máy local, kết quả đều phải **trống** (hoặc báo stack không tồn tại):

```bash
aws cloudformation describe-stacks --stack-name lab-guestbook --region us-east-1
aws rds describe-db-instances --query "DBInstances[].DBInstanceIdentifier" --output text --region us-east-1
aws ec2 describe-images --owners self --query "Images[].ImageId" --output text --region us-east-1
aws ec2 describe-snapshots --owner-ids self --query "Snapshots[].SnapshotId" --output text --region us-east-1
aws ec2 describe-nat-gateways --filter Name=state,Values=pending,available --query "NatGateways[].NatGatewayId" --output text --region us-east-1
```

Lệnh đầu tiên báo lỗi `Stack with id lab-guestbook does not exist` là đúng. Nếu account có tài nguyên khác ngoài lab thì kết quả các lệnh còn lại có thể không trống, chỉ cần không còn tài nguyên của lab.

Sau 24 giờ, mở **Billing Console** / **Cost Explorer** để chắc chắn không còn chi phí phát sinh.

## Nếu có lỗi

| Hiện tượng | Nguyên nhân thường gặp | Cách xử lý |
|---|---|---|
| Stack `DELETE_FAILED` ở `S3BucketGuestbook` ("bucket is not empty") | Chưa làm rỗng bucket, hoặc còn version cũ / delete marker | Làm lại Bước 8 (Empty bucket), rồi **Delete** stack lần nữa |
| Stack `DELETE_FAILED` ở Security Group / Subnet / DB Subnet Group | RDS, ALB hoặc instance ASG chưa xoá xong, còn network interface trong subnet | Chờ chúng biến mất hoàn toàn (Bước 2, 3, 6), rồi **Delete** stack lần nữa |
| Không xoá được Target Group | ALB chưa xoá xong | Chờ ALB biến mất khỏi danh sách rồi xoá lại |

## Checklist

- [ ] Route 53 record đã xoá (Hosted Zone vẫn giữ)
- [ ] ASG đã xoá, không còn instance nào chạy
- [ ] ALB và Target Group đã xoá
- [ ] Launch Template đã xoá
- [ ] RDS instance đã xoá hoàn toàn (không còn trong danh sách)
- [ ] AMI (v1, v2) đã deregister và snapshot liên quan đã xoá
- [ ] S3 Bucket đã **Empty** (kể cả version cũ) trước khi xoá stack
- [ ] CloudFormation stack ở trạng thái `DELETE_COMPLETE`
- [ ] Đã chạy các lệnh ở mục "Kiểm tra lại", không còn tài nguyên của lab
- [ ] Sau 24 giờ đã kiểm tra Billing / Cost Explorer
