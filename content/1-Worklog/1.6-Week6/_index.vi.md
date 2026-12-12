---
title: "Tuần 6 – Làm hệ thống tự kể chuyện"
date: 2026-10-19
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Mục tiêu tuần

Hai mục tiêu: học cách nhìn thấy hệ thống đang làm gì, rồi xây một thứ serverless và quan sát nó. CloudWatch, CloudTrail và Systems Manager đến trước; Lambda và API Gateway đến sau.

### Nhật ký công việc

| Thứ | Nội dung | Bắt đầu | Hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| T2 19/10 | Học CloudWatch metric, alarm, metric filter và Logs Insights; sau đó CloudTrail và khác biệt giữa giám sát với kiểm toán. | 19/10/2026 | 19/10/2026 | <https://docs.aws.amazon.com/cloudwatch/> |
| T3 20/10 | Học Session Manager, Patch Manager và Run Command; thử một phiên shell mà không mở cổng 22. | 20/10/2026 | 20/10/2026 | <https://docs.aws.amazon.com/systems-manager/> |
| T4 21/10 | Học mô hình thực thi Lambda, trigger, execution role, memory, timeout, cold start và Layer. | 21/10/2026 | 21/10/2026 | <https://docs.aws.amazon.com/lambda/> |
| T5 22/10 | Học REST API và HTTP API, Lambda proxy integration, CORS, throttling và usage plan. | 22/10/2026 | 22/10/2026 | <https://docs.aws.amazon.com/apigateway/> |
| T6 23/10 | Dựng API CRUD với API Gateway, Lambda Python và DynamoDB; ghi log có cấu trúc, thêm alarm SNS và kiểm thử bằng curl. | 23/10/2026 | 23/10/2026 | <https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api.html> |

### Kết quả

- CloudWatch cho biết dịch vụ có khỏe không; CloudTrail cho biết ai đã thay đổi nó.
- Alarm phải dựa trên tín hiệu thật. Chuỗi hữu ích là log event → metric filter → alarm → thông báo.
- Execution role và resource policy của Lambda là hai lớp quyền riêng, giải thích lỗi 403 tôi gặp trong bài lab.
- Session Manager trở thành cách truy cập instance ưa thích khi không cần SSH.

### Ghi chú cho tuần sau

Tuần sau là kiến trúc hướng sự kiện và proposal đầu tiên. Tôi muốn đưa ý tưởng retry/DLQ vào thiết kế workshop.
