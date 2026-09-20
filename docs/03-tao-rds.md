# Bước 03 — Tạo RDS

**Thời lượng:** ~5 phút thao tác, RDS chạy nền song song với bước 02

## Mục tiêu

- Tạo RDS MySQL trong DB Subnet (private) đã dựng sẵn ở bước 01.
- Bấm tạo RDS **ngay sau khi Create Image ở bước 02**, không chờ AMI xong: RDS mất 5–10 phút để `available`, hai tiến trình chạy song song sẽ tiết kiệm ~10 phút.
- Tạo bảng `guestbook` trên RDS từ máy local qua SSM tunnel (không cần SSH, không cài `mysql client` trên Bastion).

## Các bước thao tác

### Bước 1. Tạo RDS instance

Vào **RDS Console** (region `us-east-1`) → **Databases** → **Create database** -> Full configuration, cấu hình theo bảng, mục nào không nhắc tới thì giữ mặc định:

| Mục | Giá trị |
|---|---|
| Engine type / version | **MySQL** (version mặc định) |
| Choose a database creation method | **Full configuration** |
| Templates | **Free tier** |
| Availability and durability | **Single-AZ** (không tạo standby) |
| DB instance identifier | `lab-guestbook-db` |
| Master username | tự đặt, vd `admin` |
| Credentials management | **Self managed** (không chọn Secrets Manager) |
| Master password | tự đặt, ví dụ `guestbook_password` |
| DB instance class | **`db.t3.micro`** (Burstable classes) |
| Storage | Mặc định (gp3, 20 GiB) |
| Virtual private cloud (VPC) | `lab-guestbook-vpc` |
| DB subnet group | `lab-guestbook-dbsubnetgroup` |
| Public access | **No** |
| VPC security group | **Choose existing** → chọn `lab-guestbook-sg-db`, **xoá** `default` |

Bấm **Create database**.

### Bước 2. Ghi lại thông tin kết nối

Ghi lại vào note để dùng ở bước 06 (User Data):

- Master username
- Master password
- Tên database: `guestbook` (tạo ở Bước 4)
- Endpoint: lấy ở Bước 3, cần có **trước bước 06** để điền `DB_HOST` vào User Data

### Bước 3. Chuyển sang doc 04 và chờ RDS `available`

Không chờ RDS xong: chuyển sang doc 04 (Target Group) và 05 (ALB). RDS thường xong trước khi bạn làm tới bước 06.

Kiểm tra trạng thái và lấy endpoint (chạy trên máy local), lặp lại cho tới khi thấy `available`:

```bash
aws rds describe-db-instances \
  --db-instance-identifier lab-guestbook-db \
  --query "DBInstances[0].[DBInstanceStatus,Endpoint.Address]" \
  --output text \
  --region us-east-1
```

Kết quả dạng: `available   lab-guestbook-db.xxxxxxxxxxxx.us-east-1.rds.amazonaws.com`. Ghi lại endpoint này.

### Bước 4. Tạo bảng `guestbook` qua SSM tunnel

Làm khi RDS đã `available`, tốt nhất ngay trước khi tạo ASG ở bước 06 và **bắt buộc xong trước bước 07**. Máy local cần AWS CLI v2 + Session Manager plugin (đã chuẩn bị trước buổi học).

**4.1. Lấy Bastion instance ID:**

```bash
aws ec2 describe-instances \
  --filters "Name=tag:Name,Values=lab-guestbook-bastion" "Name=instance-state-name,Values=running" \
  --query "Reservations[].Instances[].InstanceId" \
  --output text \
  --region us-east-1
```

**4.2. Terminal 1 — mở tunnel, giữ terminal này mở.** Thay `<bastion-instance-id>` và `<rds-endpoint>` bằng giá trị vừa lấy:

```bash
aws ssm start-session \
  --target <bastion-instance-id> \
  --document-name AWS-StartPortForwardingSessionToRemoteHost \
  --parameters host=<rds-endpoint>,portNumber=3306,localPortNumber=13306 \
  --region us-east-1
```

Thấy dòng `Waiting for connections...` là tunnel đã sẵn sàng.

Trên macOS/Linux/Git Bash có thể dùng script thay cho lệnh trên:

```bash
./scripts/db-tunnel.sh <bastion-instance-id> <rds-endpoint> 13306
```

**4.3. Terminal 2 — kết nối RDS qua tunnel.** Nhập master password khi được hỏi (hoặc dùng TablePlus / DBeaver / MySQL Workbench trỏ vào `127.0.0.1:13306`):

```bash
mysql -h 127.0.0.1 -P 13306 -u <username> -p
```

**4.4. Tạo database và bảng:**

```sql
CREATE DATABASE guestbook;
USE guestbook;

CREATE TABLE guestbook (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    message VARCHAR(255),
    image_key VARCHAR(255),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

SHOW TABLES;
```

Kết quả `SHOW TABLES` phải có bảng `guestbook`. Gõ `exit` để thoát mysql.

**4.5.** Nhấn `Ctrl+C` ở Terminal 1 để đóng tunnel.

## Checklist

- [ ] Đã bấm Create database cho `lab-guestbook-db` (Public access = No, security group = `lab-guestbook-sg-db`)
- [ ] Đã ghi lại master username và password
- [ ] Trước bước 06: RDS ở trạng thái `available`, đã ghi lại endpoint
- [ ] Trước bước 07: đã tạo database `guestbook` và bảng `guestbook` (`SHOW TABLES` thấy bảng)
