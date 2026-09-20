# Bước 04 — Tạo Target Group

**Thời lượng:** 5 phút

## Mục tiêu

- Target Group là nơi ALB gửi traffic đến, và là nơi Auto Scaling Group tự đăng ký / hủy đăng ký instance.
- Tạo Target Group **trước** ALB, vì Listener của ALB (bước 05) cần trỏ vào một Target Group có sẵn.

## Các bước thao tác

### Bước 1. Mở màn hình tạo Target Group

**EC2 Console** (region `us-east-1`) → **Target Groups** (menu trái, mục Load Balancing) → **Create target group**.

### Bước 2. Cấu hình

Cấu hình theo bảng, mục nào không nhắc tới thì giữ mặc định:

| Mục | Giá trị |
|---|---|
| Choose a target type | **Instances** |
| Target group name | `lab-guestbook-tg` |
| Protocol : Port | **HTTP** : **80** |
| IP address type | IPv4 |
| VPC | `lab-guestbook-vpc` |
| Protocol version | HTTP1 |
| Health check protocol | **HTTP** |
| Health check path | `/` |

Health check giữ các giá trị mặc định:

| Thông số | Mặc định | Ý nghĩa |
|---|---|---|
| Healthy threshold | 5 | Số lần check thành công liên tiếp để instance được coi là healthy |
| Unhealthy threshold | 2 | Số lần check thất bại liên tiếp để instance bị coi là unhealthy |
| Timeout | 5 giây | Thời gian chờ phản hồi cho mỗi lần check |
| Interval | 30 giây | Khoảng cách giữa 2 lần check |
| Success codes | 200 | Mã HTTP được coi là thành công |

### Bước 3. Tạo Target Group

1. Bấm **Next**.
2. Ở màn hình **Register targets**: **không chọn instance nào**, ASG sẽ tự đăng ký ở bước 06.
3. Bấm **Create target group**.

### Bước 4. Kiểm tra

Mở lại **Target Groups**, chọn `lab-guestbook-tg`, tab **Details** phải hiển thị:

- Protocol : Port = `HTTP: 80`
- Target type = `Instance`
- VPC = `lab-guestbook-vpc`

Tab **Targets** đang trống là đúng.

## Checklist

- [ ] Target Group `lab-guestbook-tg` đã tạo, protocol/port là `HTTP:80`, target type là `Instances`
- [ ] Health check path là `/`
- [ ] Chưa có target nào được đăng ký (ASG sẽ đăng ký ở bước 06)
