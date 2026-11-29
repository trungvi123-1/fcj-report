---
title: "Worklog Tuần 2"
date: 2026-09-21
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Mục tiêu tuần 2

- Nắm kiến trúc mạng Amazon VPC và các thành phần bảo mật mạng.
- Hiểu Amazon S3 và cách dùng bucket để lưu trữ, host website tĩnh.

### Công việc triển khai trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | Tìm hiểu VPC: dải CIDR IPv4, cách chia subnet, public/private subnet, Internet Gateway và route table. | 21/09/2026 | 21/09/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 3 | Tìm hiểu NAT Gateway/NAT Instance, Elastic IP; phân biệt Network ACL (stateless) và Security Group (stateful). | 22/09/2026 | 22/09/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 4 | Thực hành dựng VPC 2 tầng trên 2 AZ: cấu hình IGW, NAT Gateway, route table; kiểm tra EC2 trong private subnet ra Internet. | 23/09/2026 | Đang thực hiện | <https://cloudjourney.awsstudygroup.com/> |
| 5 | Học S3: mô hình object storage, quy tắc đặt tên bucket, storage class (Standard, Intelligent-Tiering, Standard-IA, Glacier); versioning, Object Lock, lifecycle. | 24/09/2026 | 24/09/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 6 | Thực hành host website tĩnh trên S3, cấu hình bucket policy, CORS và lifecycle rule. | 25/09/2026 | Đang thực hiện | <https://cloudjourney.awsstudygroup.com/> |
| 7 | Tham gia **Buildrathon Kickoff: Code the Future with CMC Global** (FCAJ × CMC Global) tại văn phòng AWS Việt Nam: thể lệ Buildathon, talkshow nghề nghiệp Cloud/AI và hands-on AI Agent với prompt engineering, RAG, Knowledge Bases. | 26/09/2026 | 26/09/2026 | - |

### Kết quả đạt được

- Hiểu cách hoạt động của VPC: subnet, route table, Internet Gateway, NAT Gateway và sự khác nhau giữa NACL với Security Group.
- Hình dung được mô hình VPC 2 tầng và luồng đi ra Internet của private subnet.
- Nắm các storage class, versioning và lifecycle policy của S3; biết cách host website tĩnh bằng bucket policy và CORS.
- Đã tham gia Buildrathon Kickoff (FCAJ × CMC Global) ngày 26/09/2026, thực hành prompt engineering, RAG và Knowledge Bases.
