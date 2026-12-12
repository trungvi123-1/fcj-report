---
title: "Worklog Tuần 2"
date: 2026-09-21
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Trọng tâm tuần

Hai chủ đề gắn với nhau: lớp mạng với Amazon VPC và lưu trữ đối tượng với Amazon S3. Tuần này cũng có một hoạt động ngoài chương trình — Buildrathon Kickoff vào thứ Bảy, lần đầu tôi tiếp xúc với công cụ AI agent và các khái niệm RAG đằng sau bài blog Bedrock của nhóm về sau.

### Nhật ký theo ngày

| Thứ | Công việc đã làm | Bắt đầu | Hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| T2 21/09 | Chia nhỏ VPC thành IPv4 CIDR, cách chia subnet và phân biệt public/private subnet; lần theo luồng Internet Gateway và route table để hiểu vì sao một subnet trở thành public. | 21/09/2026 | 21/09/2026 | <https://cloudjourney.awsstudygroup.com/> |
| T3 22/09 | Học NAT Gateway và NAT Instance, cấp phát Elastic IP, và vị trí Network ACL chặn lưu lượng so với security group. | 22/09/2026 | 22/09/2026 | <https://cloudjourney.awsstudygroup.com/> |
| T4 23/09 | Dựng VPC hai AZ gồm public/private subnet, Internet Gateway, NAT Gateway và route table riêng; kiểm tra EC2 trong private subnet vẫn ra được Internet nhưng không bị truy cập từ ngoài. | 23/09/2026 | 23/09/2026 | <https://cloudjourney.awsstudygroup.com/> |
| T5 24/09 | Học S3: mô hình lưu trữ đối tượng, quy tắc đặt tên bucket, các storage class và trường hợp sử dụng, cùng versioning, Object Lock và lifecycle. | 24/09/2026 | 24/09/2026 | <https://cloudjourney.awsstudygroup.com/> |
| T6 25/09 | Triển khai static website trên S3; viết bucket policy, cấu hình CORS cho tài nguyên và thêm lifecycle rule cho các phiên bản cũ. | 25/09/2026 | 25/09/2026 | <https://cloudjourney.awsstudygroup.com/> |
| T7 26/09 | Dự Buildrathon Kickoff (FCAJ × CMC Global) tại văn phòng AWS Việt Nam: thể lệ Buildathon, talkshow nghề nghiệp Cloud/AI và thử thách AI agent với prompt engineering, RAG và Knowledge Bases. | 26/09/2026 | 26/09/2026 | - |

### Kết quả và bài học

- Hiểu đường đi thực tế của gói tin từ private subnet: route table → NAT Gateway → Internet Gateway, và vì sao mỗi thành phần có cách tính phí khác nhau.
- Phân biệt NACL và security group trở nên rõ ràng: NACL áp luật stateless ở ranh giới subnet, security group áp luật stateful trên instance.
- S3 không chỉ là "một cái bucket": versioning, lifecycle và bucket policy mới là thứ làm nó dùng được trong dự án thật.
- Buổi Buildrathon giúp tôi làm quen với RAG và Knowledge Bases; vốn từ đó về sau khiến bài blog về Bedrock của nhóm dễ theo hơn nhiều.

### Chuyển sang tuần sau

Bài lab VPC và S3 đều đã hoàn thành; tuần sau chuyển sang phần cơ sở dữ liệu và tính sẵn sàng cao.
