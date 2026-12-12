---
title: "Tuần 1 – Bắt đầu bằng những chốt chặn"
date: 2026-09-14
weight: 1
chapter: false
pre: " <b> 1.1. </b> "
---

### Mục tiêu tuần

Tuần đầu tiên của tôi là xây một nền tảng an toàn. Tôi muốn có một tài khoản AWS để thử nghiệm mà không bất ngờ về chi phí, hiểu IAM đủ để không cấp quyền bừa, và làm quen với CLI để không phụ thuộc hoàn toàn vào console.

### Nhật ký công việc

| Thứ | Nội dung | Bắt đầu | Hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| T2 14/09 | Dự buổi định hướng FCAJ; gặp mentor và các bạn cùng khóa; ghi lại nội quy điểm danh và lịch làm việc trong tuần. | 14/09/2026 | 14/09/2026 | - |
| T3 15/09 | Tạo tài khoản Free Tier, bật MFA và đặt cảnh báo Budgets; dành phần còn lại của ngày để ôn khái niệm cloud và mô hình Region/AZ/Edge Location. | 15/09/2026 | 15/09/2026 | <https://cloudjourney.awsstudygroup.com/> |
| T4 16/09 | Học IAM user, group, role và policy; cài AWS CLI, tạo profile và kiểm tra bằng `aws sts get-caller-identity`. | 16/09/2026 | 16/09/2026 | <https://docs.aws.amazon.com/cli/latest/userguide/> |
| T5 17/09 | Tìm hiểu EC2 instance family, AMI, key pair, security group và Elastic IP; so sánh SSH, Instance Connect với Session Manager. | 17/09/2026 | 17/09/2026 | <https://docs.aws.amazon.com/ec2/> |
| T6 18/09 | Khởi tạo EC2 Linux, kết nối SSH, tạo và mount EBS volume, sau đó chụp snapshot. | 18/09/2026 | 18/09/2026 | <https://docs.aws.amazon.com/ebs/> |

### Kết quả

- Tài khoản đã có MFA, cảnh báo ngân sách và một profile CLI hoạt động được.
- Tôi phân biệt được EBS volume với snapshot và giải thích được vì sao security group là stateful.
- Bài lab chạy được từ đầu đến cuối; chỗ mất thời gian nhất là lần kết nối SSH đầu tiên.

### Ghi chú cho tuần sau

Tuần sau là mạng VPC và S3. Tôi muốn vẽ VPC ra giấy trước khi dựng để đọc route table cho dễ.
