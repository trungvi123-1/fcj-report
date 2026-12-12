---
title: "Tuần 5 – Bảo mật không chỉ để đối phó"
date: 2026-10-12
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Mục tiêu tuần

Chủ đề là bảo mật, nhưng tôi không muốn học thuộc danh sách dịch vụ. Tôi muốn thấy các lớp: ai được làm gì, dữ liệu được bảo vệ ra sao, lưu lượng xấu bị lọc thế nào và lưu lượng riêng tư được giữ kín bằng cách nào. Tôi cũng bắt đầu tìm đề tài cho bài blog đầu tiên.

### Nhật ký công việc

| Thứ | Nội dung | Bắt đầu | Hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| T2 12/10 | Học permission boundary, SCP, condition key và IAM Identity Center; ghi chú khi nào dùng công cụ nào. | 12/10/2026 | 12/10/2026 | <https://docs.aws.amazon.com/IAM/latest/UserGuide/> |
| T3 13/10 | Học KMS key type, envelope encryption, key policy, Secrets Manager và SSM Parameter Store. | 13/10/2026 | 13/10/2026 | <https://docs.aws.amazon.com/kms/> |
| T4 14/10 | Học WAF managed rule và rate limiting, Shield, GuardDuty; vẽ lại khác biệt giữa ngăn chặn và phát hiện. | 14/10/2026 | 14/10/2026 | <https://docs.aws.amazon.com/waf/> |
| T5 15/10 | Học VPC gateway endpoint cho S3 và DynamoDB, interface endpoint qua PrivateLink và endpoint policy. | 15/10/2026 | 15/10/2026 | <https://docs.aws.amazon.com/privatelink/> |
| T6 16/10 | Thu thập tài liệu và góc viết cho bài blog đầu tiên; giữ lại ghi chú bảo mật để dùng cho proposal workshop. | 16/10/2026 | 16/10/2026 | <https://aws.amazon.com/blogs/security/> |

### Kết quả

- Permission boundary giới hạn một principal; SCP giới hạn một tài khoản trong tổ chức. Hai thứ không thay thế nhau.
- Envelope encryption làm rõ mô hình KMS: data key làm việc, CMK bảo vệ data key.
- WAF và GuardDuty trả lời hai câu hỏi khác nhau: "request này có nên đến không?" và "có gì đó đang hành xử lạ không?"
- Gateway endpoint không giống interface endpoint; lựa chọn ảnh hưởng cả route lẫn chi phí.

### Ghi chú cho tuần sau

Tuần sau là observability và serverless. Tôi muốn làm bài CRUD có log và alarm ngay từ đầu, không thêm vào cuối.
