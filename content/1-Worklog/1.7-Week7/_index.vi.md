---
title: "Worklog Tuần 7"
date: 2026-10-26
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Trọng tâm tuần

Kiến trúc hướng sự kiện — SQS, SNS, EventBridge và Step Functions — cùng bản nháp đầy đủ đầu tiên của proposal workshop với nhóm.

### Nhật ký theo ngày

| Thứ | Công việc đã làm | Bắt đầu | Hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| T2 26/10 | Học Amazon SQS: queue standard và FIFO, visibility timeout, long polling, Dead-Letter Queue; sau đó là SNS topic, fan-out và các loại subscription. | 26/10/2026 | 26/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| T3 27/10 | Học EventBridge event bus, event pattern và rule; sau đó Step Functions với state machine, retry và xử lý lỗi. | 27/10/2026 | 27/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| T4 28/10 | Làm Proposal v1.0 cùng nhóm: problem statement, mục tiêu, kiến trúc sơ bộ, ước lượng chi phí và các rủi ro chính. | 28/10/2026 | 28/10/2026 | <https://workshop-sample.awsfcaj.com/> |
| T5 29/10 | Đọc lại ghi chú về messaging và liệt kê những gì có thể hỏng trong pipeline xử lý ảnh: retry, sự kiện trùng lặp, message đầu độc. | 29/10/2026 | 29/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| T6 30/10 | Hoàn thiện các mục proposal được giao, ghi lại câu hỏi mở cho mentor và bắt đầu thu thập tài liệu cho Blog 1. | 30/10/2026 | 30/10/2026 | <https://workshop-sample.awsfcaj.com/> |

### Kết quả và bài học

- Visibility timeout quá ngắn biến consumer chậm thành công việc trùng lặp; DLQ là cách để queue thừa nhận nó không xử lý được một message.
- SNS dùng để phát sóng, SQS dùng để đệm — thiết kế fan-out thường cần cả hai.
- Step Functions làm retry và nhánh lỗi trở nên hữu hình thay vì ẩn trong code.
- Viết proposal buộc nhóm thống nhất phạm vi trước kiến trúc, nhờ đó tránh phải làm lại về sau.

### Chuyển sang tuần sau

Proposal v1.0 đã nộp; tuần sau bổ sung Infrastructure as Code, dựng site báo cáo Hugo, thử Bedrock và đăng ba bài blog của nhóm.
