# Bước 08 — Route 53: Gắn Custom Domain

**Thời lượng:** 10 phút

## Mục tiêu

- Tạo **Alias Record** trỏ domain riêng vào ALB.
- Từ bước này trở đi, dùng **domain** thay cho ALB DNS name để quan sát 2 demo deploy (bước 09–10): domain (entry point) đứng yên trong khi ASG instances xoay vòng phía sau.

## Chuẩn bị

- **Hosted Zone** của domain đã có sẵn trong Route 53 (chuẩn bị trước buổi học).
- ALB `lab-guestbook-alb` ở trạng thái `Active` (bước 05).
- Domain của bạn phải **khớp chính xác** với `AppDomainName` đã điền ở bước 01, vì S3 CORS chỉ cho phép đúng origin `http://<AppDomainName>`. Nếu khác (dù 1 ký tự, hay thừa/thiếu `www.`), upload ảnh qua domain sẽ bị lỗi `blocked by CORS policy`.

Lấy lại giá trị `AppDomainName` đã dùng khi deploy stack:

```bash
aws cloudformation describe-stacks \
  --stack-name lab-guestbook \
  --query "Stacks[0].Parameters[?ParameterKey=='AppDomainName'].ParameterValue" \
  --output text \
  --region us-east-1
```

## Các bước thao tác

### Bước 1. Mở Hosted Zone

**Route 53 Console** → **Hosted zones** → chọn Hosted Zone của bạn → **Create record**.

### Bước 2. Cấu hình Alias Record

Ví dụ: `AppDomainName` là `guestbook.example.com`, Hosted Zone là `example.com`.

| Mục | Giá trị |
|---|---|
| Record name | Phần đứng trước tên Hosted Zone, ví dụ `guestbook` (ghép với zone thành đúng `AppDomainName`) |
| Record type | **A – Routes traffic to an IPv4 address and some AWS resources** |
| Alias | **Bật** |
| Route traffic to | **Alias to Application Load Balancer** |
| Region | **US East (N. Virginia)** |
| Load balancer | Chọn `lab-guestbook-alb` |
| Evaluate target health | Giữ mặc định (**Yes**) |

Bấm **Create records**.

### Bước 3. Kiểm tra DNS

Đợi khoảng 1 phút, chạy trên máy local (thay `<app-domain-name>` bằng domain của bạn):

```bash
nslookup <app-domain-name>
```

Kết quả phải trả về các địa chỉ IP (là IP của ALB). Nếu báo `NXDOMAIN`, đợi thêm rồi thử lại, và kiểm tra lại Record name.

### Bước 4. Test ứng dụng qua domain

1. Mở `http://<app-domain-name>` (dùng **http**, không phải https).
2. Trang chủ phải hiển thị **Database: Connected** và Instance ID như khi truy cập bằng ALB DNS.
3. Gửi 1 lời nhắn kèm **ảnh**: ảnh phải upload và hiển thị bình thường, không lỗi CORS.

Từ giờ dùng domain này cho bước 09 và 10.

### Nếu upload ảnh lỗi CORS

Mở DevTools (F12) → tab **Console** để xem lỗi, rồi:

1. So khớp domain đang truy cập với `AppDomainName` (lệnh ở phần Chuẩn bị).
2. Nếu khác, sửa `AppDomainName` trong `cloudformation/parameters.json` cho đúng rồi chạy lại `./scripts/deploy.sh` để cập nhật CORS của S3 bucket.

## Checklist

- [ ] Alias Record (type A) trỏ vào `lab-guestbook-alb`
- [ ] Domain khớp chính xác với `AppDomainName` (bước 01)
- [ ] `nslookup <app-domain-name>` trả về IP
- [ ] Truy cập `http://<app-domain-name>` thấy ứng dụng, Database: Connected
- [ ] Upload ảnh qua domain thành công, không lỗi CORS
