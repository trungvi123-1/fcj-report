---
title: "Worklog Tuần 10"
date: 2026-11-16
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Mục tiêu tuần 10

- Cùng nhóm triển khai workshop ImageGuard từ tài nguyên nền tảng đến giám sát.
- Hoàn thiện tài liệu workshop song ngữ và rà soát kiến trúc trước khi nộp.

### Công việc triển khai trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | Cùng nhóm triển khai phần nền tảng: S3 bucket (block public access, lifecycle), DynamoDB table, SNS topic, SQS DLQ và IAM role least privilege cho Lambda `process-image`. | 16/11/2026 | 16/11/2026 | <https://workshop-sample.awsfcaj.com/> |
| 3 | Triển khai Lambda `process-image` với S3 event, cấu hình retry/DLQ, cập nhật biến môi trường và kiểm thử với ảnh mẫu. | 17/11/2026 | 17/11/2026 | <https://docs.aws.amazon.com/lambda/> |
| 4 | Tạo Cognito user pool, API Gateway HTTP API với JWT authorizer, web tĩnh trên S3 phân phối qua CloudFront (OAC). | 18/11/2026 | 18/11/2026 | <https://docs.aws.amazon.com/apigateway/> |
| 5 | Cấu hình CloudWatch log/metric/alarm/dashboard; viết tài liệu workshop song ngữ (từng bước, kiểm thử, chi phí, dọn dẹp) và chụp ảnh minh họa. | 19/11/2026 | 19/11/2026 | <https://docs.aws.amazon.com/cloudwatch/> |
| 6 | Rà soát kiến trúc, chuẩn bị câu trả lời mentor (chọn Region, không dùng VPC, least privilege, dự toán chi phí); sửa tài liệu theo góp ý. | 20/11/2026 | 20/11/2026 | - |

### Kết quả đạt được

- Pipeline ImageGuard chạy end-to-end: đăng nhập → upload ảnh → Rekognition kiểm duyệt/gắn nhãn → DynamoDB → hiển thị trên web.
- Email cảnh báo ảnh vi phạm và các alarm CloudWatch hoạt động; tài liệu workshop song ngữ hoàn thiện.
- Nắm được quy trình triển khai và các điểm cần lưu ý khi vận hành hệ thống serverless.
