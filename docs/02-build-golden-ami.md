# Bước 02 — Build Golden AMI

**Thời lượng:** ~10 phút thao tác, AMI chạy nền song song với bước 03

## Mục tiêu

- Hiểu khái niệm **Golden AMI**: AMI chứa sẵn OS + runtime (Node.js) + `git`, **không chứa code ứng dụng**. Code được pull từ GitHub bằng User Data lúc instance khởi động (bước 06).
- Build AMI trực tiếp từ **Bastion** — instance AMI-builder duy nhất của lab (chỉ IAM Role của Bastion có quyền `ec2:CreateImage`).
- AMI này dùng cho Launch Template ở bước 06 và được build lại thành v2 ở bước 10 (demo deploy đổi AMI).
- Tạo AMI **ngay đầu buổi** rồi sang bước 03 luôn, không ngồi chờ: AMI mất 5–8 phút để chuyển sang `available`, trong lúc đó làm tiếp bước 03–05.

## Các bước thao tác

### Bước 1. Kết nối vào Bastion qua SSM Session Manager

1. Vào **EC2 Console** → chọn instance `lab-guestbook-bastion` → **Connect** → tab **Session Manager** → **Connect**.
2. Trong cửa sổ terminal vừa mở, chuyển sang root:

```bash
sudo -i
```

### Bước 2. Cài Node.js và git

```bash
dnf install -y nodejs20 git || yum install -y nodejs git
node -v && git --version
```

- Amazon Linux 2023 dùng `dnf`; `yum` là phương án dự phòng cho Amazon Linux 2.
- `git` là bắt buộc vì User Data ở bước 06 dùng `git clone` / `git pull` để lấy code.
- Cần Node.js mới hơn bản mặc định của `dnf`: chạy thêm `curl -fsSL https://rpm.nodesource.com/setup_20.x | bash -` **trước** lệnh `dnf install`.

### Bước 3. Tạo systemd unit `guestbook.service`

Tạo sẵn file service để User Data ở bước 06 chỉ cần `systemctl restart guestbook.service` sau khi pull code. Chưa có code ứng dụng ở bước này.

```bash
cat > /etc/systemd/system/guestbook.service <<'EOF'
[Unit]
Description=CMP Guestbook App
After=network.target

[Service]
Type=simple
WorkingDirectory=/opt/guestbook
EnvironmentFile=-/etc/guestbook.env
ExecStart=/usr/bin/node /opt/guestbook/src/server.js
Restart=always
User=root

[Install]
WantedBy=multi-user.target
EOF
```

Bật service tự chạy khi boot và kiểm tra lại nội dung file:

```bash
systemctl daemon-reload
systemctl enable guestbook.service
cat /etc/systemd/system/guestbook.service
```

- **Không** chạy `systemctl start` lúc này: chưa có code nên service sẽ fail.

### Bước 4. Dọn SSM Agent state (bắt buộc)

Làm ngay trong session đang mở, **trước khi** Create Image. Bastion đã tự đăng ký SSM từ lúc boot; nếu Create Image nguyên trạng, AMI mang theo registration key của Bastion và mọi instance App do ASG launch sẽ dùng chung identity đó, không tự đăng ký SSM riêng được (lỗi `TargetNotConnected` khi `aws ssm start-session`).

Xoá file trước, dừng agent sau:

```bash
rm -rf /var/lib/amazon/ssm
systemctl stop amazon-ssm-agent
```

Sau khi dừng agent, session có thể bị rớt và Bastion chuyển sang trạng thái không `Online` trên SSM — đây là bình thường, cứ làm tiếp bước 5.

### Bước 5. Thoát session

Bỏ qua bước này nếu session đã tự rớt.

```bash
exit
exit
```

### Bước 6. Create Image từ Bastion

Chọn 1 trong 2 cách.

**Cách A — Console:**

1. **EC2 Console** → chọn instance `lab-guestbook-bastion`.
2. **Actions** → **Image and templates** → **Create image**.
3. **Image name**: `lab-guestbook-ami-v1`.
4. Giữ nguyên các tuỳ chọn mặc định → **Create image**.

**Cách B — AWS CLI** (chạy trên máy local, thay `<bastion-instance-id>` bằng output `BastionInstanceId` của bước 01):

```bash
aws ec2 create-image \
  --instance-id <bastion-instance-id> \
  --name lab-guestbook-ami-v1 \
  --region us-east-1
```

Lệnh trả về `ImageId` dạng `ami-xxxxxxxxxxxxxxxxx`.

Mặc định Create Image sẽ **reboot** Bastion để AMI nhất quán ở tầng filesystem. Nếu đang mở SSM tunnel tới RDS (bước 03), tunnel sẽ rớt tạm thời — mở lại sau khi Bastion reboot xong. Sau reboot, SSM Agent tự đăng ký lại sạch cho chính Bastion, không cần làm thêm gì.

### Bước 7. Ghi lại AMI ID và chuyển sang bước 03

1. Vào **EC2 Console** → **AMIs**, tìm `lab-guestbook-ami-v1`, ghi lại **AMI ID** để dùng ở bước 06.
2. **Chuyển ngay sang bước 03 (tạo RDS)**, không chờ AMI xong.
3. Trước khi bắt đầu bước 06, kiểm tra AMI đã `available`:

```bash
aws ec2 describe-images \
  --owners self \
  --filters Name=name,Values=lab-guestbook-ami-v1 \
  --query 'Images[0].[ImageId,State]' \
  --output text \
  --region us-east-1
```

Kết quả mong đợi: `ami-xxxxxxxxxxxxxxxxx   available`.

## Checklist

- [ ] Đã cài Node.js và `git` trên Bastion (`node -v`, `git --version` có version)
- [ ] File `/etc/systemd/system/guestbook.service` đã tạo và `enable`
- [ ] Đã chạy `rm -rf /var/lib/amazon/ssm` rồi `systemctl stop amazon-ssm-agent` (đúng thứ tự) **trước khi** Create Image
- [ ] Đã Create Image với tên `lab-guestbook-ami-v1`
- [ ] Đã chuyển sang bước 03 ngay, không ngồi chờ AMI
- [ ] Trước bước 06: AMI ở trạng thái `available`
- [ ] Đã ghi lại AMI ID (để dùng cho Launch Template)
