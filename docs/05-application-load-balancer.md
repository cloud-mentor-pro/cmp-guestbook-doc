# Bước 05 — Tạo Application Load Balancer

**Thời lượng:** 12 phút

## Mục tiêu

- Tạo ALB làm điểm vào duy nhất (single entry point) cho ứng dụng.
- Đặt ALB trên 2 Public Subnet ở 2 AZ khác nhau: đây là yếu tố tạo nên **High Availability** ở tầng phân phối traffic.
- Gắn ALB vào Target Group đã tạo ở bước 04.
- ALB DNS name sẽ được dùng để test ở bước 07 và làm đích cho Alias Record ở bước 08.

## Các bước thao tác

### Bước 1. Mở màn hình tạo ALB

**EC2 Console** (region `us-east-1`) → **Load Balancers** → **Create load balancer** → ở mục **Application Load Balancer** bấm **Create**.

### Bước 2. Cấu hình

Cấu hình theo bảng, mục nào không nhắc tới thì giữ mặc định:

| Mục | Giá trị |
|---|---|
| Load balancer name | `lab-guestbook-alb` |
| Scheme | **Internet-facing** |
| Load balancer IP address type | IPv4 |
| VPC | `lab-guestbook-vpc` |
| Mappings | Chọn **2 AZ**, mỗi AZ chọn Public Subnet: `lab-guestbook-subnet-public-1` và `lab-guestbook-subnet-public-2` |
| Security groups | Chọn `lab-guestbook-sg-alb`, **xoá** `default` |
| Listener | **HTTP** : **80** → Default action: **Forward to** `lab-guestbook-tg` |

Không cấu hình HTTPS:443 trong lab này.

### Bước 3. Tạo ALB

Kéo xuống cuối trang → **Create load balancer** → **View load balancer**.

### Bước 4. Chờ ALB `Active` và ghi lại DNS name

ALB chuyển từ `Provisioning` sang `Active` sau vài phút. Trong lúc chờ, ghi lại **DNS name** (dạng `lab-guestbook-alb-xxxxxxxxx.us-east-1.elb.amazonaws.com`) ở tab **Details**.

Hoặc lấy bằng lệnh (chạy trên máy local):

```bash
aws elbv2 describe-load-balancers \
  --names lab-guestbook-alb \
  --query "LoadBalancers[0].[State.Code,DNSName]" \
  --output text \
  --region us-east-1
```

Kết quả dạng: `active   lab-guestbook-alb-xxxxxxxxx.us-east-1.elb.amazonaws.com`.

### Bước 5. Kiểm tra

Mở tab **Listeners and rules**: phải có 1 listener `HTTP:80` forward tới `lab-guestbook-tg`.

Truy cập thử `http://<alb-dns-name>` lúc này sẽ báo **503 Service Temporarily Unavailable**. Đây là bình thường vì Target Group chưa có instance nào (ASG tạo ở bước 06).

## Checklist

- [ ] ALB `lab-guestbook-alb` ở trạng thái `Active`
- [ ] ALB đặt trên 2 Public Subnet thuộc 2 AZ khác nhau
- [ ] Listener `HTTP:80` forward đúng tới `lab-guestbook-tg`
- [ ] Đã ghi lại ALB DNS name
- [ ] Truy cập ALB DNS trả về 503 (đúng dự kiến khi chưa có ASG)
