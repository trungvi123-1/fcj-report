---
title: "Worklog Tuần 5"
date: 2026-10-12
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Trọng tâm tuần

Trụ cột Security của AWS Well-Architected Framework: danh tính, mã hóa, phát hiện mối đe dọa và kết nối riêng tư. Song song đó, tôi bắt đầu thu thập tư liệu cho bài blog kỹ thuật đầu tiên.

### Nhật ký theo ngày

| Thứ | Công việc đã làm | Bắt đầu | Hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| T2 12/10 | Học IAM nâng cao: permission boundary, Service Control Policy, điều kiện trong policy và IAM Identity Center. | 12/10/2026 | 12/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| T3 13/10 | Học KMS — CMK đối xứng và bất đối xứng, envelope encryption, key policy — cùng Secrets Manager và SSM Parameter Store. | 13/10/2026 | 13/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| T4 14/10 | Học AWS WAF với managed rule và rate limiting, AWS Shield và Amazon GuardDuty như lớp phát hiện mối đe dọa. | 14/10/2026 | 14/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| T5 15/10 | Học VPC gateway endpoint cho S3 và DynamoDB, interface endpoint qua PrivateLink và endpoint policy. | 15/10/2026 | 15/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| T6 16/10 | Đọc tài liệu tham khảo và gom các đề tài tiềm năng cho bài blog kỹ thuật đầu tiên. | 16/10/2026 | 16/10/2026 | <https://workshop-sample.awsfcaj.com/> |

### Kết quả và bài học

- Permission boundary và SCP trả lời hai câu hỏi khác nhau: một principal được phép làm gì, và một tài khoản được phép làm gì trong tổ chức.
- Envelope encryption giải thích vì sao khóa KMS không rời khỏi dịch vụ trong khi data key vẫn đi theo đối tượng.
- WAF, Shield và GuardDuty là các lớp bổ trợ: lọc ở vành đai, hấp thụ DDoS và phát hiện hành vi bất thường.
- Gateway endpoint không giống interface endpoint; chọn đúng loại sẽ thay đổi cả route table lẫn chi phí.

### Chuyển sang tuần sau

Tuần này không có bài lab, nên các ghi chú được đưa thẳng vào phần bảo mật của bản nháp proposal; tuần sau chuyển sang observability và serverless.
