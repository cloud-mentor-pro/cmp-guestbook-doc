# Bước 01 — CloudFormation: Dựng hạ tầng nền

**Thời lượng:** 15 phút

**File liên quan:**
- `cloudformation/template.yaml`
- `cloudformation/parameters.json`
- `scripts/deploy.sh`

## Parameter

Tham số được tách riêng trong `cloudformation/parameters.json`, không hard-code trong template — để tái sử dụng cho nhiều lớp học và học viên không phải sửa code CloudFormation.

| Parameter | Giá trị trong `parameters.json` | Ghi chú |
|---|---|---|
| `Environment` | `lab` | Prefix đặt tên tài nguyên |
| `AppDomainName` | `guestbook.cloudmentor-pro.click` | **Bắt buộc điền domain riêng của bạn** (đã có sẵn Hosted Zone). Dùng để cấu hình CORS cho S3 ngay từ bước này, dù Alias Record chỉ tạo ở bước 08 |
| `VpcCidr` | `10.9.0.0/16` | Cố ý tránh dải `10.0.0.0/16` để không trùng VPC khác trong account |
| `PublicSubnet1Cidr` / `PublicSubnet2Cidr` | `10.9.0.0/24` / `10.9.1.0/24` | Tier ALB |
| `AppSubnet1Cidr` / `AppSubnet2Cidr` | `10.9.10.0/24` / `10.9.11.0/24` | Tier ứng dụng |
| `DbSubnet1Cidr` / `DbSubnet2Cidr` | `10.9.20.0/24` / `10.9.21.0/24` | Tier database |
| `BastionInstanceType` | `t3.micro` | Chỉ nhận `t3.micro` hoặc `t3.small` |
| `BastionAmiId` | (không có trong `parameters.json`) | Dùng giá trị mặc định của template: SSM Parameter trỏ tới Amazon Linux 2023 mới nhất, tự resolve khi deploy |

## Cách thực hiện

1. Mở `cloudformation/parameters.json`, điền `AppDomainName` bằng domain riêng của bạn.
2. Chạy script deploy (tự chạy `cfn-lint` nếu máy có cài, sau đó `aws cloudformation deploy` với `CAPABILITY_NAMED_IAM`):

   ```bash
   ./scripts/deploy.sh                          # stack "lab-guestbook", profile "default"
   ./scripts/deploy.sh lab-guestbook my-profile # dùng AWS profile khác
   ```

   Nếu dùng **Windows PowerShell / CMD** (không chạy được file `.sh`), mở terminal tại thư mục gốc của repo và chạy 1 dòng (đường dẫn phải là **tương đối**):

   ```
   aws cloudformation deploy --template-file cloudformation/template.yaml --stack-name lab-guestbook --parameter-overrides file://cloudformation/parameters.json --capabilities CAPABILITY_NAMED_IAM --region us-east-1
   ```

3. Chờ stack chuyển sang `CREATE_COMPLETE` (Console → CloudFormation → Events). NAT Gateway và Bastion là 2 tài nguyên tạo lâu nhất.
4. Ghi lại bảng Outputs mà script in ra cuối cùng — dùng cho các bước 02–06. Có thể lấy lại bất kỳ lúc nào:

   ```bash
   aws cloudformation describe-stacks \
     --stack-name lab-guestbook \
     --region us-east-1 \
     --query 'Stacks[0].Outputs' \
     --output table
   ```

5. Kiểm tra vào được Bastion qua **SSM Session Manager** (Console → EC2 → chọn Bastion → Connect → Session Manager). Không dùng SSH key pair.

## Tài nguyên trong template

### Networking (VPC 3-tier, 6 subnet, 2 AZ)

- 1 VPC
- 2 Public Subnet (tier ALB), 2 Private App Subnet (tier ứng dụng), 2 Private DB Subnet (tier database) — mỗi tier 1 subnet/AZ
- 1 Internet Gateway
- 1 NAT Gateway (đặt ở Public Subnet AZ-1) + Elastic IP
- Route Table cho từng tier (Public / App / DB) + associations
- DB Subnet Group (dùng cho RDS ở bước 03)

### Security Groups

| Security Group | Inbound |
|---|---|
| Bastion SG | Không mở inbound (truy cập qua SSM, không cần SSH) |
| ALB SG | 80/443 từ `0.0.0.0/0` |
| App SG | 80 chỉ từ ALB SG |
| DB SG | 3306 từ App SG **và** từ Bastion SG (Bastion là trạm trung chuyển cho SSM port-forwarding tunnel từ local, dùng chạy schema SQL ở bước 03) |

### IAM

| Role / Instance Profile | Policy |
|---|---|
| App Instance Role + Profile | Managed `AmazonSSMManagedInstanceCore`; inline `s3:GetObject`, `s3:PutObject` trên bucket của lab (sinh presigned URL) |
| Bastion Instance Role + Profile | Managed `AmazonSSMManagedInstanceCore`; inline `ec2:CreateImage`, `ec2:DescribeImages`, `ec2:DescribeInstances` (Bastion đóng vai trò AMI-builder) |

### S3 Bucket

- Tên: `lab-guestbook-s3-<account-id>` — hậu tố `AWS::AccountId` để không trùng tên giữa các học viên (mỗi học viên 1 AWS account riêng)
- Chỉ lưu ảnh upload từ Guestbook, không chứa code ứng dụng
- Versioning bật, mã hoá mặc định AES256, Block Public Access bật đủ
- CORS cho phép `PUT`/`GET` từ 3 origin:
  - `http://localhost:3000` (local dev)
  - `http://*.us-east-1.elb.amazonaws.com` (ALB DNS thô, dùng ở bước 07)
  - `http://<AppDomainName>` (domain riêng, gắn ở bước 08)

### Bastion Host

- 1 EC2 `t3.micro` trong Public Subnet AZ-1, gắn Instance Profile của Bastion
- Không có key pair — truy cập qua SSM Session Manager
- Dùng làm AMI-builder ở bước 02

## Output

Các giá trị được dùng lại ở các bước thủ công tiếp theo (02–06). Mỗi Output đều có Export dạng `<stack-name>-<OutputName>`.

| Output | Dùng ở bước |
|---|---|
| `VpcId` | 04 (Target Group) |
| `SubnetPublic1Id`, `SubnetPublic2Id` | 05 (ALB) |
| `SubnetApp1Id`, `SubnetApp2Id` | 06 (Auto Scaling Group) |
| `SubnetDb1Id`, `SubnetDb2Id` | 03 (RDS) |
| `SecurityGroupBastionId` | 02–03 |
| `SecurityGroupAlbId` | 05 (ALB) |
| `SecurityGroupAppId` | 06 (Launch Template / ASG) |
| `SecurityGroupDbId` | 03 (RDS) |
| `IamInstanceProfileAppName`, `IamInstanceProfileAppArn` | 06 (Launch Template) |
| `S3BucketGuestbookName` | 06 (User Data — biến `S3_BUCKET`) |
| `BastionInstanceId` | 02 (build AMI), 03 (SSM tunnel) |
| `DbSubnetGroupName` | 03 (RDS) |

## Checklist

- [ ] Stack CloudFormation ở trạng thái `CREATE_COMPLETE`
- [ ] Vào được Bastion qua SSM Session Manager (Console → EC2 → Connect → Session Manager)
- [ ] Xác nhận Bastion có Instance Profile đúng (chạy `aws sts get-caller-identity` trong session, kết quả chứa role `lab-guestbook-role-bastion`)
- [ ] Ghi lại các Output cần dùng cho bước 02–06 (copy vào file note hoặc dùng `aws cloudformation describe-stacks`)
