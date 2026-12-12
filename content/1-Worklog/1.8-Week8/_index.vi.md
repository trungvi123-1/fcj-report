---
title: "Tuần 8 – Từ click chuột sang code"
date: 2026-11-02
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Mục tiêu tuần

Học cách mô tả hạ tầng bằng code, chạy được site báo cáo cá nhân, thử Bedrock cho workshop và đăng ba bài blog kỹ thuật của nhóm.

### Nhật ký công việc

| Thứ | Nội dung | Bắt đầu | Hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| T2 02/11 | Học CloudFormation template, parameter, resource, output và stack; so sánh stack với một thư mục tài nguyên tạo tay. | 02/11/2026 | 02/11/2026 | <https://docs.aws.amazon.com/cloudformation/> |
| T3 03/11 | Học resource `AWS::Serverless::Function` của SAM và quy trình `sam build` / `sam deploy`. | 03/11/2026 | 03/11/2026 | <https://docs.aws.amazon.com/serverless-application-model/> |
| T4 04/11 | Dựng site báo cáo từ template fcj-workshop, cấu hình hai ngôn ngữ, điền thông tin sinh viên và chạy local. | 04/11/2026 | 04/11/2026 | <https://github.com/thienluhoan/fcj-workshop-template> |
| T5 05/11 | Thử Amazon Nova Lite trên Bedrock cho workshop. Quota dịch vụ của tôi là 0 và yêu cầu tăng bị từ chối, nên tôi bắt đầu tìm phương án khác. | 05/11/2026 | 05/11/2026 | <https://docs.aws.amazon.com/bedrock/> |
| T6 06/11 | Hoàn thiện và đăng ba bài blog của nhóm trên nhóm Facebook AWS Study Group VN: Bedrock AgentCore, vector store cho Knowledge Bases và giới hạn payload 1 MB của Lambda/SQS/EventBridge. | 06/11/2026 | 06/11/2026 | <https://www.facebook.com/groups/awsstudygroupfcj/> |

### Kết quả

- Stack CloudFormation là đơn vị thay đổi và rollback, không chỉ là một file template.
- SAM là lớp dễ đọc bọc quanh CloudFormation cho tài nguyên serverless.
- Service quota có thể thay đổi quyết định kiến trúc; kiểm tra sớm rẻ hơn.
- Site báo cáo chạy được ở cả hai ngôn ngữ và ba bài blog đã được đăng cùng nhóm.

### Ghi chú cho tuần sau

Quota Bedrock là rào cản chính. Tuần sau tôi cần thử một dịch vụ AI khác và cập nhật proposal.
