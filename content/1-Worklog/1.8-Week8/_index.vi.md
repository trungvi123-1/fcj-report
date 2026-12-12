---
title: "Worklog Tuần 8"
date: 2026-11-02
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Trọng tâm tuần

Infrastructure as Code với CloudFormation và SAM, phiên bản đầu của website báo cáo cá nhân, thử dùng Amazon Bedrock cho workshop và đăng ba bài blog kỹ thuật của nhóm.

### Nhật ký theo ngày

| Thứ | Công việc đã làm | Bắt đầu | Hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| T2 02/11 | Học CloudFormation: cấu trúc template YAML/JSON, parameter, resource, output và stack. | 02/11/2026 | 02/11/2026 | <https://cloudjourney.awsstudygroup.com/> |
| T3 03/11 | Học SAM: resource `AWS::Serverless::Function` và quy trình `sam build` / `sam deploy`. | 03/11/2026 | 03/11/2026 | <https://cloudjourney.awsstudygroup.com/> |
| T4 04/11 | Dựng website báo cáo cá nhân từ template fcj-workshop: cấu hình song ngữ, điền thông tin sinh viên và chạy site local bằng Hugo. | 04/11/2026 | 04/11/2026 | <https://github.com/thienluhoan/fcj-workshop-template> |
| T5 05/11 | Thử Amazon Nova Lite trên Bedrock cho workshop; quota dịch vụ của tôi là 0 và yêu cầu tăng bị từ chối, nên nhóm phải tìm dịch vụ AI khác. | 05/11/2026 | 05/11/2026 | <https://docs.aws.amazon.com/bedrock/> |
| T6 06/11 | Hoàn thiện và đăng ba bài blog kỹ thuật của nhóm trên nhóm Facebook AWS Study Group VN: Bedrock AgentCore, vector store cho Knowledge Bases và giới hạn payload 1 MB của Lambda/SQS/EventBridge. | 06/11/2026 | 06/11/2026 | <https://www.facebook.com/groups/awsstudygroupfcj/> |

### Kết quả và bài học

- Đọc template CloudFormation thì dễ; điều cốt lõi là hiểu stack chính là đơn vị thay đổi và rollback.
- SAM là lớp mỏng, dễ đọc bọc quanh CloudFormation, chuyên cho tài nguyên serverless.
- Service quota có thể chặn cả một quyết định kiến trúc — kiểm tra quota sớm rẻ hơn phát hiện giữa lúc build.
- Site Hugo cần vòng kiểm tra riêng: nội dung song ngữ, đường dẫn ảnh và thứ tự menu rất dễ sai khi tài liệu phình ra.

### Chuyển sang tuần sau

Ba bài blog đã đăng và bộ khung báo cáo đã chạy; tuần sau là việc thay Bedrock và hoàn thiện proposal.
