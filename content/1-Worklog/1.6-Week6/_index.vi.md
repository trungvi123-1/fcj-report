---
title: "Worklog Tuần 6"
date: 2026-10-19
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Trọng tâm tuần

Trước hết là observability — CloudWatch, CloudTrail và Systems Manager — sau đó là serverless với AWS Lambda và Amazon API Gateway. Hai phần gặp nhau ở bài lab thứ Sáu: một API CRUD nhỏ phải được giám sát như một dịch vụ thật.

### Nhật ký theo ngày

| Thứ | Công việc đã làm | Bắt đầu | Hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| T2 19/10 | Học CloudWatch metric, alarm, metric filter và Logs Insights; sau đó CloudTrail như dấu vết kiểm toán hoạt động API. | 19/10/2026 | 19/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| T3 20/10 | Học Systems Manager: Session Manager, Patch Manager và Run Command, với mục tiêu quản lý cụm máy chủ mà không cần mở cổng 22. | 20/10/2026 | 20/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| T4 21/10 | Học Lambda: mô hình thực thi, trigger, execution role, memory và timeout, cold start và Lambda Layer. | 21/10/2026 | 21/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| T5 22/10 | Học API Gateway: REST API so với HTTP API, integration, Lambda proxy integration, CORS, throttling và usage plan. | 22/10/2026 | 22/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| T6 23/10 | Dựng API CRUD serverless với API Gateway, Lambda Python và DynamoDB; ghi log có cấu trúc lên CloudWatch, thêm cảnh báo SNS và kiểm thử endpoint bằng curl. | 23/10/2026 | 23/10/2026 | <https://cloudjourney.awsstudygroup.com/> |

### Kết quả và bài học

- CloudWatch trả lời câu hỏi "hệ thống có khỏe không?", CloudTrail trả lời "ai đã thay đổi?" — cần cả hai và không cái nào thay thế được nhau.
- Một alarm không dựa trên metric filter từ log thật thì chỉ để trang trí; mô hình hữu ích là log → metric → alarm → thông báo.
- Execution role và resource policy của Lambda là hai lớp quyền riêng biệt, giải thích vài lỗi 403 khó hiểu trong bài lab.
- Proxy integration của API Gateway là đường ngắn nhất từ request HTTP đến handler, nhưng cũng có nghĩa handler phải tự lo validation và ánh xạ lỗi.

### Chuyển sang tuần sau

Bài lab CRUD hoàn thành trong thứ Sáu; tuần sau chuyển sang kiến trúc hướng sự kiện và bản proposal đầu tiên.
