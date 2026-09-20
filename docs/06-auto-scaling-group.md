# Bước 06 — Launch Template & Auto Scaling Group

**Thời lượng:** 15 phút

## Mục tiêu

- Tạo **Launch Template**: định nghĩa AMI, instance type, Security Group, IAM Instance Profile và **User Data** (pull code từ GitHub lúc instance khởi động).
- Tạo **Auto Scaling Group** dùng Launch Template trên, đặt trong 2 App Subnet (private, 2 AZ) và gắn vào Target Group ở bước 04.

## Chuẩn bị

Cần có sẵn các giá trị sau trước khi bắt đầu:

- AMI `lab-guestbook-ami-v1` ở trạng thái `available` (bước 02).
- RDS `lab-guestbook-db` ở trạng thái `available`, có **endpoint**, **username**, **password** (bước 03).
- **S3 bucket name**: Output `S3BucketGuestbookName` của stack CloudFormation (bước 01). Lấy bằng lệnh:

```bash
aws cloudformation describe-stacks \
  --stack-name lab-guestbook \
  --query "Stacks[0].Outputs[?OutputKey=='S3BucketGuestbookName'].OutputValue" \
  --output text \
  --region us-east-1
```

- Tên tài khoản GitHub (`<github-username>`) đã fork repo `cmp-guestbook-app`.

## Các bước thao tác

### Bước 1. Tạo Launch Template

**EC2 Console** (region `us-east-1`) → **Launch Templates** → **Create launch template**, cấu hình theo bảng, mục nào không nhắc tới thì giữ mặc định:

| Mục | Giá trị |
|---|---|
| Launch template name | `lab-guestbook-lt` |
| Template version description | `v1` |
| Application and OS Images | Tab **My AMIs** → chọn `lab-guestbook-ami-v1` |
| Instance type | `t3.micro` |
| Key pair | **Don't include in launch template** (truy cập qua SSM) |
| Subnet | **Don't include in launch template** (chọn ở ASG) |
| Security groups | `lab-guestbook-sg-app` |
| Advanced details → IAM instance profile | `lab-guestbook-profile-app` |
| Advanced details → User data | Dán script ở Bước 2 |

### Bước 2. Điền User Data

Copy script bên dưới, thay 5 giá trị trong `<...>` bằng giá trị thật rồi dán vào ô **User data**:

| Placeholder | Lấy ở đâu |
|---|---|
| `<github-username>` | Tài khoản GitHub đã fork repo |
| `<rds-endpoint>` | Endpoint RDS (bước 03) |
| `<db-username>` / `<db-password>` | Master username / password RDS (bước 03) |
| `<bucket-name>` | Output `S3BucketGuestbookName` (bước 01) |

```bash
#!/bin/bash
set -euo pipefail

APP_DIR="/opt/guestbook"
APP_REPO_URL="https://github.com/<github-username>/cmp-guestbook-app.git"
APP_REF="main"

cat > /etc/guestbook.env <<'ENV'
PORT=80
DB_HOST=<rds-endpoint>
DB_USER=<db-username>
DB_PASS=<db-password>
DB_NAME=guestbook
S3_BUCKET=<bucket-name>
AWS_REGION=us-east-1
ENV
chmod 600 /etc/guestbook.env

if [ -d "$APP_DIR/.git" ]; then
  cd "$APP_DIR"
  git fetch origin
  git reset --hard "origin/$APP_REF"
else
  git clone --branch "$APP_REF" "$APP_REPO_URL" "$APP_DIR"
fi

cd "$APP_DIR"
npm install --production

systemctl restart guestbook.service
```

Script làm 4 việc: ghi biến môi trường vào `/etc/guestbook.env`, clone code từ GitHub, cài package, restart service `guestbook`.

Bấm **Create launch template**.

### Bước 3. Tạo Auto Scaling Group

**EC2 Console** → **Auto Scaling Groups** → **Create Auto Scaling group**, đi qua từng màn hình:

**Step 1 — Choose launch template**

| Mục | Giá trị |
|---|---|
| Auto Scaling group name | `lab-guestbook-asg` |
| Launch template | `lab-guestbook-lt` |

**Step 2 — Choose instance launch options**

| Mục | Giá trị |
|---|---|
| VPC | `lab-guestbook-vpc` |
| Availability Zones and subnets | Chọn `lab-guestbook-subnet-app-1` và `lab-guestbook-subnet-app-2` (**private**, không chọn public/db) |

**Step 3 — Configure advanced options**

| Mục | Giá trị |
|---|---|
| Load balancing | **Attach to an existing load balancer** → **Choose from your load balancer target groups** → chọn `lab-guestbook-tg` |
| Health checks | Tick **Turn on Elastic Load Balancing health checks** (ASG dựa vào health check của ALB thay vì chỉ kiểm tra instance sống/chết) |

**Step 4 — Configure group size and scaling**

| Mục | Giá trị |
|---|---|
| Desired capacity | `2` |
| Min desired capacity | `2` |
| Max desired capacity | `4` |
| Automatic scaling | **No scaling policies** |

Bấm **Next** qua các màn hình còn lại (Notifications, Tags) → **Create Auto Scaling group**.

### Bước 4. Kiểm tra

Instance mất khoảng 3–5 phút để boot, chạy User Data và qua health check.

1. **Auto Scaling Groups** → `lab-guestbook-asg` → tab **Instances**: có 2 instance `InService`, mỗi instance nằm ở 1 AZ khác nhau.
2. **Target Groups** → `lab-guestbook-tg` → tab **Targets**: cả 2 instance ở trạng thái `healthy`.

### Nếu Target ở trạng thái `unhealthy`

Kết nối vào instance qua **Session Manager** (EC2 Console → chọn instance → Connect → Session Manager), rồi chạy:

```bash
sudo tail -n 50 /var/log/cloud-init-output.log
sudo systemctl status guestbook.service
```

- `cloud-init-output.log`: xem User Data có lỗi (`git clone`, `npm install`...) không.
- `systemctl status`: xem app có đang chạy không.

## Checklist

- [ ] Launch Template `lab-guestbook-lt` đúng AMI, `lab-guestbook-sg-app`, `lab-guestbook-profile-app` và User Data
- [ ] ASG `lab-guestbook-asg` đặt trong 2 App Subnet (private), gắn `lab-guestbook-tg`, bật ELB health check
- [ ] Desired / Min / Max = 2 / 2 / 4, có 2 instance `InService`
- [ ] Cả 2 instance ở trạng thái `healthy` trong Target Group
