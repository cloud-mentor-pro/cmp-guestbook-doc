# Bước 10 — Demo Deploy: Thay đổi AMI (rebuild runtime)

**Thời lượng:** 15 phút

## Mục tiêu

- Chứng minh: khi thay đổi ở tầng **runtime/OS** (nâng Node.js, thêm package, patch OS...) thì **bắt buộc phải có AMI mới** và **Launch Template version mới**. Chỉ đổi code trên GitHub như bước 09 là không đủ.
- Rollout bằng đúng thao tác **Instance Refresh** như bước 09, khác ở chỗ lần này Launch Template có version mới.

## Chuẩn bị

AMI `lab-guestbook-ami-v2` (build ở bước 07) phải ở trạng thái `available`. Kiểm tra bằng lệnh (chạy trên máy local):

```bash
aws ec2 describe-images \
  --owners self \
  --filters Name=name,Values=lab-guestbook-ami-v2 \
  --query 'Images[0].[ImageId,State]' \
  --output text \
  --region us-east-1
```

Kết quả mong đợi: `ami-xxxxxxxxxxxxxxxxx   available`. Ghi lại **AMI ID** này để đối chiếu ở Bước 5.

## Các bước thao tác

### Bước 1. Tạo Launch Template version mới

1. **EC2 Console** (region `us-east-1`) → **Launch Templates** → chọn `lab-guestbook-lt`.
2. **Actions** → **Modify template (Create new version)**.
3. Cấu hình:

   | Mục | Giá trị |
   |---|---|
   | Template version description | `v2 - AMI v2` |
   | Source template | Version hiện tại (`1`) |
   | Application and OS Images | Tab **My AMIs** → chọn `lab-guestbook-ami-v2` |

4. Giữ nguyên mọi mục khác (Security group, IAM instance profile, User data).
5. Bấm **Create template version**.

### Bước 2. Đặt version mới làm Default

1. Ở trang `lab-guestbook-lt`: **Actions** → **Set default version** → chọn version `2` → **Set as default version**.
2. Kiểm tra ASG đang dùng version Default: **Auto Scaling Groups** → `lab-guestbook-asg` → tab **Details** → mục **Launch template**, dòng **Version** phải là `Default` (hoặc `Latest`). Nếu là số cố định (vd `1`) thì ASG sẽ không dùng version mới.

### Bước 3. Chạy Instance Refresh

1. **Auto Scaling Groups** → `lab-guestbook-asg` → tab **Instance refresh** → **Start instance refresh**.
2. Cấu hình:

   | Mục | Giá trị |
   |---|---|
   | Minimum healthy percentage | `50` |
   | Skip matching | Để **tắt** |

3. Bấm **Start**.

### Bước 4. Quan sát trong lúc refresh

Instance Refresh mất khoảng 6–10 phút.

- Tab **Instance refresh**: trạng thái `In progress` → `Successful`.
- **Target Groups** → `lab-guestbook-tg` → tab **Targets**: instance cũ (AMI v1) chuyển `draining`, instance mới (AMI v2) đi từ `initial` sang `healthy`.
- Refresh liên tục `http://<app-domain-name>` để thấy domain vẫn được phục vụ trong lúc thay instance.

### Bước 5. Xác nhận toàn bộ instance chạy AMI v2

Khi Instance Refresh ở trạng thái `Successful`, kiểm tra AMI của các instance đang chạy (chạy trên máy local):

```bash
aws ec2 describe-instances \
  --filters "Name=tag:aws:autoscaling:groupName,Values=lab-guestbook-asg" "Name=instance-state-name,Values=running" \
  --query "Reservations[].Instances[].[InstanceId,ImageId]" \
  --output text \
  --region us-east-1
```

Cả 2 dòng phải có `ImageId` bằng AMI ID của `lab-guestbook-ami-v2` ở phần Chuẩn bị.

Kiểm tra thêm dấu hiệu bên trong instance: vào 1 instance mới bằng **Session Manager** (EC2 Console → chọn instance → Connect → Session Manager) và chạy:

```bash
cat /etc/guestbook-ami-version
```

Kết quả phải là `v2` (file này được tạo ở bước 07 trước khi build AMI v2).

Ứng dụng vẫn chạy bình thường qua domain: **Database: Connected**, instance `healthy` trong Target Group.

## So sánh bước 09 và bước 10

| | Bước 09: Đổi code | Bước 10: Đổi AMI |
|---|---|---|
| Thay đổi ở đâu | Code trên GitHub (nhánh `main`) | Golden AMI |
| Launch Template | Không đổi | Tạo version mới, trỏ AMI mới |
| Chuẩn bị | Push GitHub, tức thì | Build AMI, 5–8 phút |
| Cơ chế rollout | Instance Refresh (instance mới `git clone` code mới) | Instance Refresh (instance mới chạy AMI mới) |
| Dùng khi nào | Sửa UI, sửa logic ứng dụng | Nâng runtime, patch OS, đổi package hệ thống |

Cùng một thao tác Instance Refresh, khác nhau ở chỗ Launch Template có version mới hay không. Đây cũng là lý do lab tách AMI (runtime) khỏi Code (GitHub): nếu gộp chung thì mọi thay đổi nhỏ đều phải build lại AMI.

## Nếu có lỗi

| Hiện tượng | Nguyên nhân thường gặp | Cách xử lý |
|---|---|---|
| Instance mới vẫn chạy AMI v1 | Version mới chưa là Default, hoặc ASG dùng version cố định | Làm lại Bước 2 |
| Instance mới không SSM vào được (`TargetNotConnected`) | Bastion chưa dọn SSM Agent state trước khi build AMI v2 | Build lại AMI v2 theo Bước 6 của bước 07 |
| Instance mới `unhealthy`, refresh bị kẹt | User Data lỗi (vd `git clone`, `npm install`) | Xem mục "Nếu Target ở trạng thái `unhealthy`" ở bước 06 |

## Checklist

- [ ] AMI `lab-guestbook-ami-v2` ở trạng thái `available` trước khi bắt đầu
- [ ] Launch Template có version mới trỏ AMI v2, đã đặt làm Default
- [ ] Instance Refresh ở trạng thái `Successful`
- [ ] Cả 2 instance đang chạy có `ImageId` là AMI v2, `cat /etc/guestbook-ami-version` ra `v2`
- [ ] Ứng dụng vẫn hoạt động qua domain, Target Group `healthy`
