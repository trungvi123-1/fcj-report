---
title: "Worklog Tuần 1"
date: 2026-09-14
weight: 1
chapter: false
pre: " <b> 1.1. </b> "
---

### Trọng tâm tuần

Tuần đầu tiên ở FCAJ là khoảng thời gian để ổn định nếp làm việc và ôn lại nền tảng. Tôi dành thời gian tìm hiểu cách AWS tổ chức hạ tầng và cách làm việc an toàn ngay từ đầu — bảo mật tài khoản, kiểm soát chi phí và CLI — thay vì chạy qua thật nhiều dịch vụ.

### Nhật ký theo ngày

| Thứ | Công việc đã làm | Bắt đầu | Hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| T2 14/09 | Dự buổi định hướng FCAJ, gặp mentor và các bạn cùng khóa; nắm nội quy, quy trình điểm danh và nhịp làm việc hằng tuần. | 14/09/2026 | 14/09/2026 | - |
| T3 15/09 | Ôn lại khái niệm điện toán đám mây và hạ tầng toàn cầu của AWS (Region, Availability Zone, Edge Location); tạo tài khoản Free Tier, bật MFA và đặt cảnh báo Budgets trước khi dùng dịch vụ. | 15/09/2026 | 15/09/2026 | <https://cloudjourney.awsstudygroup.com/> |
| T4 16/09 | Học IAM: user, group, role, policy và nguyên tắc least privilege; cài AWS CLI, cấu hình access key và Region mặc định, sau đó kiểm tra danh tính bằng `aws sts get-caller-identity`. | 16/09/2026 | 16/09/2026 | <https://cloudjourney.awsstudygroup.com/> |
| T5 17/09 | Tìm hiểu các thành phần của EC2 — instance family, AMI, key pair, security group, Elastic IP — và so sánh SSH, EC2 Instance Connect với Session Manager khi cần truy cập máy chủ. | 17/09/2026 | 17/09/2026 | <https://cloudjourney.awsstudygroup.com/> |
| T6 18/09 | Thực hành: khởi tạo EC2 Linux, kết nối SSH, tạo EBS volume, gắn và mount volume, cuối cùng chụp snapshot. | 18/09/2026 | 18/09/2026 | <https://cloudjourney.awsstudygroup.com/> |

### Kết quả và bài học

- Tài khoản AWS đã có MFA, cảnh báo ngân sách và CLI được cấu hình — nền tảng tôi dùng xuyên suốt kỳ thực tập.
- Hiểu rõ mô hình Region/AZ/Edge Location và vai trò của IAM như lớp bảo mật đầu tiên của mọi hệ thống.
- Phân biệt được EBS volume với snapshot, và hiểu vì sao security group là stateful còn NACL là stateless.
- Một thói quen đáng giữ: thao tác nào làm trên console cũng cố gắng lặp lại bằng lệnh CLI để có thể tái lập và ghi chép lại dễ dàng.

### Chuyển sang tuần sau

Bài lab EC2 và EBS đã hoàn thành trong thứ Sáu; tuần sau tôi chuyển sang mạng VPC và Amazon S3.
