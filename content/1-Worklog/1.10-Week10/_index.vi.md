---
title: "Tuần 10 – Tuần build ImageGuard"
date: 2026-11-16
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Mục tiêu tuần

Biến proposal thành hệ thống chạy được và viết hướng dẫn workshop ngay trong lúc build, để các bước và ảnh chụp khớp với cấu hình thật.

### Nhật ký công việc

| Thứ | Nội dung | Bắt đầu | Hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| T2 16/11 | Tạo S3 bucket bật Block Public Access và lifecycle, bảng DynamoDB, SNS topic, SQS DLQ và IAM role least privilege cho `process-image`. | 16/11/2026 | 16/11/2026 | <https://docs.aws.amazon.com/s3/> |
| T3 17/11 | Triển khai `process-image` với trigger S3, retry và DLQ, đặt biến môi trường và kiểm thử với ảnh mẫu. | 17/11/2026 | 17/11/2026 | <https://docs.aws.amazon.com/lambda/> |
| T4 18/11 | Tạo Cognito user pool, API Gateway HTTP API với JWT authorizer và CloudFront đứng trước site S3 dùng OAC. | 18/11/2026 | 18/11/2026 | <https://docs.aws.amazon.com/cognito/> |
| T5 19/11 | Cấu hình CloudWatch log, metric, alarm và dashboard; viết phần kiểm thử, chi phí, dọn dẹp và chụp ảnh màn hình. | 19/11/2026 | 19/11/2026 | <https://docs.aws.amazon.com/cloudwatch/> |
| T6 20/11 | Rà soát kiến trúc với mentor: chọn Region, không dùng VPC, least privilege và chi phí. Áp dụng góp ý vào hướng dẫn. | 20/11/2026 | 20/11/2026 | - |

### Kết quả

- Luồng chạy end-to-end: đăng nhập, upload qua presigned URL, kiểm duyệt và gắn nhãn, lưu kết quả và hiển thị trên trang.
- Giữ upload ngoài API Gateway làm thiết kế đơn giản và rẻ hơn.
- Mỗi thành phần chỉ nhận đúng quyền cần thiết, nhờ đó buổi rà soát với mentor ngắn hơn.
- Hướng dẫn đã đủ để người khác làm theo.

### Ghi chú cho tuần sau

Tuần sau là chính báo cáo. Tôi cần tách phần dùng chung của nhóm khỏi các mục phải viết cá nhân.
