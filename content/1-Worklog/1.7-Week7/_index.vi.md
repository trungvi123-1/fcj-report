---
title: "Tuần 7 – Hàng đợi, sự kiện và bản proposal đầu tiên"
date: 2026-10-26
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Mục tiêu tuần

Hiểu cách các dịch vụ nói chuyện với nhau mà không phải chờ, sau đó biến ý tưởng workshop thành một proposal mà nhóm có thể làm theo.

### Nhật ký công việc

| Thứ | Nội dung | Bắt đầu | Hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| T2 26/10 | Học SQS queue standard và FIFO, visibility timeout, long polling, DLQ; sau đó SNS topic, fan-out và subscription. | 26/10/2026 | 26/10/2026 | <https://docs.aws.amazon.com/sqs/> |
| T3 27/10 | Học EventBridge event bus, pattern, rule; sau đó Step Functions state machine với retry và nhánh lỗi. | 27/10/2026 | 27/10/2026 | <https://docs.aws.amazon.com/step-functions/> |
| T4 28/10 | Viết Proposal v1.0 cùng nhóm: bài toán, mục tiêu, kiến trúc đầu tiên, giả định chi phí và rủi ro. | 28/10/2026 | 28/10/2026 | <https://workshop-sample.awsfcaj.com/> |
| T5 29/10 | Liệt kê các trường hợp lỗi của pipeline ảnh: sự kiện trùng, retry, message đầu độc và khi nào đẩy vào DLQ. | 29/10/2026 | 29/10/2026 | <https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html> |
| T6 30/10 | Hoàn thiện phần proposal được giao, ghi câu hỏi mở cho mentor và bắt đầu thu thập tài liệu cho Blog 1. | 30/10/2026 | 30/10/2026 | <https://workshop-sample.awsfcaj.com/> |

### Kết quả

- Visibility timeout quá ngắn có thể biến consumer chậm thành công việc trùng; DLQ làm điều đó hiện ra.
- SNS phát sóng, SQS đệm. Thiết kế fan-out thường cần cả hai.
- Step Functions hữu ích khi logic retry cần nhìn thấy được bên ngoài code.
- Viết proposal trước buộc nhóm thống nhất phạm vi trước khi tranh luận về dịch vụ.

### Ghi chú cho tuần sau

Tuần sau có CloudFormation, SAM, dựng site báo cáo và đăng ba blog. Bedrock cũng nằm trong kế hoạch, nhưng quota có thể là vấn đề.
