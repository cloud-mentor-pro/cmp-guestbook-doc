# Bước 07 — Test end-to-end

**Thời lượng:** 8 phút

## Mục tiêu

- Xác nhận toàn bộ hệ thống hoạt động đúng qua ALB DNS **trước khi** gắn domain (bước 08) và vào 2 demo deploy (bước 09–10). Nếu bỏ qua, khi demo deploy gặp lỗi sẽ không biết do code mới hay do hạ tầng nền có vấn đề từ trước.
- Bấm build **AMI v2** chạy nền để dùng cho demo ở bước 10.

## Các bước thao tác

### Bước 1. Mở ứng dụng qua ALB DNS

Mở trình duyệt vào `http://<alb-dns-name>` (ghi lại ở bước 05, dùng **http**, không phải https).

Trang chủ phải hiển thị:

- Badge **Database: Connected** (màu xanh)
- Badge **Instance: i-xxxxxxxxxxxxxxxxx**

### Bước 2. Kiểm tra load balancing

Refresh trang nhiều lần và quan sát Instance ID (badge trên cùng, hoặc dòng "served by" ở cuối trang): phải thấy **2 Instance ID khác nhau** xuất hiện xen kẽ.

Trình duyệt hay giữ kết nối cũ nên có thể cứ ra 1 instance. Nếu vậy, dùng lệnh sau (macOS / Linux / Git Bash) để mỗi request là 1 kết nối mới:

```bash
for i in $(seq 1 10); do curl -s http://<alb-dns-name> | grep -oE -m1 "i-[0-9a-f]{17}"; done
```

### Bước 3. Gửi lời nhắn

1. Ở form **Để lại lời nhắn**, nhập **Tên** và **Lời nhắn**.
2. Bấm **Gửi lời nhắn**.
3. Lời nhắn mới phải xuất hiện trong danh sách **Lời nhắn gần đây**.
4. Refresh vài lần: lời nhắn vẫn hiện dù request rơi vào instance nào, vì cả 2 instance dùng chung 1 RDS.

### Bước 4. Upload ảnh

1. Nhập tên, chọn 1 ảnh ở ô **Ảnh** → **Gửi lời nhắn**.
2. Ảnh phải hiển thị ở lời nhắn vừa gửi.
3. Vào **S3 Console** → bucket `lab-guestbook-s3-<account-id>`: phải có object ảnh vừa upload (browser upload thẳng lên S3 bằng presigned URL, không đi qua EC2).

### Bước 5. Kiểm tra Target Group

**EC2 Console** → **Target Groups** → `lab-guestbook-tg` → tab **Targets**: cả 2 instance ở trạng thái `healthy`.

### Bước 6. Build AMI v2 (chạy nền cho bước 10)

Bước 10 cần AMI v2 đã `available`, nên bấm build ngay bây giờ để AMI chạy nền trong lúc làm bước 08–09.

**6.1.** Kết nối vào Bastion: **EC2 Console** → chọn `lab-guestbook-bastion` → **Connect** → **Session Manager** → **Connect**.

**6.2.** Tạo thay đổi nhận biết cho AMI v2, rồi dọn SSM Agent state (bắt buộc, giống bước 02):

```bash
sudo -i
echo "v2" > /etc/guestbook-ami-version
rm -rf /var/lib/amazon/ssm
systemctl stop amazon-ssm-agent
```

**6.3.** Thoát session (bỏ qua nếu session đã tự rớt):

```bash
exit
exit
```

**6.4.** **EC2 Console** → chọn `lab-guestbook-bastion` → **Actions** → **Image and templates** → **Create image** → **Image name**: `lab-guestbook-ami-v2` → **Create image**.

Bastion sẽ reboot, SSM Agent tự đăng ký lại sạch cho Bastion. AMI v2 không cần chờ, chuyển sang bước 08.

## Nếu có lỗi

| Hiện tượng | Nguyên nhân thường gặp | Cách xử lý |
|---|---|---|
| **Database: Disconnected** | `DB_HOST` / `DB_USER` / `DB_PASS` trong User Data sai, hoặc RDS chưa `available` | Sửa User Data → tạo Launch Template version mới, set Default → ASG **Instance refresh** |
| Gửi lời nhắn báo "Không lưu được vào database" | Chưa tạo bảng `guestbook` trên RDS | Làm lại Bước 4 của bước 03 |
| Upload ảnh lỗi | Đang truy cập bằng **https**, hoặc bucket CORS / IAM Role sai | Dùng **http**; mở DevTools (F12) → Console/Network để xem lỗi CORS hoặc 403 |
| Target `unhealthy` / ALB trả 502, 503 | App chưa chạy trên instance | Xem mục "Nếu Target ở trạng thái `unhealthy`" ở bước 06 |

## Checklist

- [ ] Truy cập ALB DNS thành công, badge **Database: Connected**
- [ ] Refresh nhiều lần thấy 2 Instance ID khác nhau
- [ ] Gửi lời nhắn thành công, lời nhắn hiển thị và không mất khi refresh
- [ ] Upload ảnh thành công, ảnh hiển thị và có object trong S3 bucket
- [ ] Cả 2 instance trong Target Group ở trạng thái `healthy`
- [ ] Đã bấm Create image `lab-guestbook-ami-v2` từ Bastion (sau khi dọn SSM Agent state)
