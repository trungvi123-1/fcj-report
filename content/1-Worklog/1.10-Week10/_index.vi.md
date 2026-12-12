---
title: "Worklog Tuần 10"
date: 2026-11-16
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Trọng tâm tuần

Tuần build. Nhóm biến proposal thành hệ thống chạy được và viết tài liệu workshop song song, để mọi bước cấu hình được ghi lại khi còn mới.

### Nhật ký theo ngày

| Thứ | Công việc đã làm | Bắt đầu | Hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| T2 16/11 | Dựng tài nguyên nền: S3 bucket bật Block Public Access và lifecycle, bảng DynamoDB, SNS topic, SQS DLQ và IAM role least privilege cho `process-image`. | 16/11/2026 | 16/11/2026 | <https://workshop-sample.awsfcaj.com/> |
| T3 17/11 | Triển khai Lambda `process-image` với trigger S3, cấu hình retry và DLQ, đặt biến môi trường và kiểm thử với ảnh mẫu. | 17/11/2026 | 17/11/2026 | <https://docs.aws.amazon.com/lambda/> |
| T4 18/11 | Tạo Cognito user pool, API Gateway HTTP API với JWT authorizer và static site trên S3 phân phối qua CloudFront dùng OAC. | 18/11/2026 | 18/11/2026 | <https://docs.aws.amazon.com/apigateway/> |
| T5 19/11 | Cấu hình CloudWatch log, metric, alarm và dashboard; viết hướng dẫn song ngữ cho phần kiểm thử, chi phí và dọn dẹp, chụp ảnh màn hình. | 19/11/2026 | 19/11/2026 | <https://docs.aws.amazon.com/cloudwatch/> |
| T6 20/11 | Rà soát kiến trúc với mentor — chọn Region, không dùng VPC, least privilege, chi phí — và áp dụng góp ý vào tài liệu. | 20/11/2026 | 20/11/2026 | - |

### Kết quả và bài học

- Luồng end-to-end chạy đúng thiết kế: đăng nhập, upload qua presigned URL, kiểm duyệt và gắn nhãn, lưu vào DynamoDB, hiển thị kết quả.
- Giữ upload ngoài API Gateway làm kiến trúc đơn giản và rẻ hơn bản phác thảo đầu tiên.
- Least privilege không phải một policy duy nhất: mỗi thành phần chỉ nhận đúng hành động cần thiết, nhờ đó việc rà soát quyền dễ hơn nhiều.
- Viết hướng dẫn ngay trong lúc build giúp bắt được vài thay đổi nhỏ trên giao diện mà sau đó sẽ khó nhớ.

### Chuyển sang tuần sau

Pipeline và tài liệu hướng dẫn đã hoàn chỉnh; tuần sau chuyển sang chính báo cáo cá nhân.
