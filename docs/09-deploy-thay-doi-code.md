# Bước 09 — Demo Deploy: Thay đổi Code (không build lại AMI)

**Thời lượng:** 15 phút

## Mục tiêu

- Chứng minh: khi chỉ đổi **code ứng dụng** (không đổi runtime/OS) thì **không cần build lại AMI** và **không cần sửa Launch Template**.
- Cách làm: đưa code mới lên nhánh `main` của repo GitHub, rồi chạy **Instance Refresh** để ASG thay instance. Instance mới sẽ `git clone` bản code mới nhất lúc khởi động.
- `APP_REF` trong User Data **luôn giữ `main`**. Nếu đổi sang tag mới cho mỗi version thì phải sửa User Data, tức là phải tạo Launch Template version mới, và bước demo này mất ý nghĩa.

## Chuẩn bị

- Ứng dụng đang chạy bình thường qua domain ở bước 08 (`http://<app-domain-name>`).
- Repo `cmp-guestbook-app` đã fork về tài khoản GitHub của bạn, và `APP_REPO_URL` trong User Data (bước 06) đang trỏ vào repo fork đó.

## Các bước thao tác

### Bước 1. Ghi lại Instance ID hiện tại

Mở `http://<app-domain-name>`, refresh vài lần và ghi lại 2 Instance ID đang phục vụ (badge trên cùng). Sau khi refresh xong, cả 2 ID này phải đổi.

Hoặc xem ở **ASG Console** → `lab-guestbook-asg` → tab **Instance management**.

### Bước 2. Sửa code trên GitHub

Sửa 1 chỗ nhỏ, dễ thấy bằng mắt. Cách nhanh nhất là sửa trực tiếp trên web:

1. Vào repo fork trên GitHub → mở file `src/views/index.ejs`.
2. Bấm biểu tượng **bút chì** (Edit this file).
3. Tìm dòng 18 và thêm ` v2`:

   ```html
   <span class="brand-tag">GUESTBOOK v2</span>
   ```

4. Bấm **Commit changes** → chọn **Commit directly to the `main` branch** → **Commit changes**.

Nếu dùng git trên máy local: sửa dòng trên rồi chạy `git add . && git commit -m "v2" && git push origin main`.

Lúc này trang web **chưa đổi** vì các instance đang chạy vẫn giữ code cũ.

### Bước 3. Chạy Instance Refresh

1. **EC2 Console** → **Auto Scaling Groups** → `lab-guestbook-asg` → tab **Instance refresh** → **Start instance refresh**.
2. Cấu hình:

   | Mục | Giá trị |
   |---|---|
   | Minimum healthy percentage | `50` (ASG có 2 instance, nên thay từng instance một, luôn còn ít nhất 1 instance phục vụ) |
   | Skip matching | **Không bật** (Launch Template không đổi, nếu bật thì ASG sẽ bỏ qua tất cả instance và không làm gì) |

3. Bấm **Start**.

### Bước 4. Quan sát trong lúc refresh

Instance Refresh mất khoảng 6–10 phút (mỗi instance cần vài phút để boot, chạy User Data và qua health check).

- Tab **Instance refresh**: xem thanh tiến độ, trạng thái `In progress` → `Successful`.
- **Target Groups** → `lab-guestbook-tg` → tab **Targets**: instance cũ chuyển sang `draining`, instance mới đi từ `initial` sang `healthy`.
- Trong lúc chờ, liên tục refresh **domain** (không phải ALB DNS) để thấy domain không đổi và trang vẫn được phục vụ khi backend đang thay instance. Hoặc chạy vòng lặp này ở terminal (macOS / Linux / Git Bash), mã `200` là bình thường:

  ```bash
  while true; do curl -s -o /dev/null -w "%{http_code} " http://<app-domain-name>; sleep 2; done
  ```

  Bấm `Ctrl+C` để dừng.

### Bước 5. Xác nhận kết quả

Khi Instance Refresh ở trạng thái `Successful`:

1. Refresh `http://<app-domain-name>`: nhãn trên cùng phải hiện **GUESTBOOK v2**.
2. Cả 2 Instance ID **khác hoàn toàn** so với Bước 1 (instance mới hoàn toàn).
3. Vào **Launch Templates** → `lab-guestbook-lt`: vẫn chỉ có version cũ, không có version mới.

## Nếu có lỗi

| Hiện tượng | Nguyên nhân thường gặp | Cách xử lý |
|---|---|---|
| Refresh xong nhưng trang vẫn hiện bản cũ | Commit chưa lên nhánh `main` của đúng repo fork, hoặc `APP_REPO_URL` đang trỏ repo khác | Kiểm tra commit trên GitHub và `APP_REPO_URL` trong User Data |
| Instance Refresh báo thành công rất nhanh, instance không đổi | Đã bật **Skip matching** | Chạy lại Instance Refresh, không bật Skip matching |
| Instance mới `unhealthy`, refresh bị kẹt | User Data lỗi (vd `git clone`, `npm install`) | Xem mục "Nếu Target ở trạng thái `unhealthy`" ở bước 06 |

## Checklist

- [ ] Đã commit thay đổi lên nhánh `main` của repo fork
- [ ] Instance Refresh ở trạng thái `Successful`
- [ ] Trang web qua domain hiển thị **GUESTBOOK v2**
- [ ] Cả 2 Instance ID khác so với trước khi refresh
- [ ] Launch Template không có version mới (đúng: đổi code không cần đổi Launch Template hay AMI)
