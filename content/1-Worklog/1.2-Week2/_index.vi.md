---
title: "Tuần 2 – Vẽ mạng trước khi xây"
date: 2026-09-21
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Mục tiêu tuần

Tôi muốn thôi nhìn VPC như một danh sách thành phần và hiểu nó như một sơ đồ: lưu lượng đi vào, route quyết định đi đâu, còn rule quyết định có được phép hay không. Sau đó chuyển sang S3, và kết thúc tuần bằng Buildrathon Kickoff vào thứ Bảy.

### Nhật ký công việc

| Thứ | Nội dung | Bắt đầu | Hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| T2 21/09 | Chia VPC thành CIDR, subnet và route table trên giấy trước; sau đó kiểm tra lại cùng bố cục đó trên console. | 21/09/2026 | 21/09/2026 | <https://docs.aws.amazon.com/vpc/latest/userguide/> |
| T3 22/09 | So sánh NAT Gateway với NAT Instance, cấp phát Elastic IP và ghi lại vị trí của NACL, security group trên đường đi của gói tin. | 22/09/2026 | 22/09/2026 | <https://docs.aws.amazon.com/vpc/latest/userguide/vpc-nacl.html> |
| T4 23/09 | Dựng VPC hai AZ với public/private subnet, Internet Gateway, NAT Gateway và route table riêng; kiểm tra EC2 private vẫn ra được Internet. | 23/09/2026 | 23/09/2026 | <https://docs.aws.amazon.com/vpc/latest/userguide/vpc-nat-gateway.html> |
| T5 24/09 | Học S3 storage class, quy tắc đặt tên bucket, versioning, Object Lock và lifecycle. | 24/09/2026 | 24/09/2026 | <https://docs.aws.amazon.com/s3/> |
| T6 25/09 | Triển khai static site trên S3, viết bucket policy, cấu hình CORS và thêm lifecycle rule cho các phiên bản cũ. | 25/09/2026 | 25/09/2026 | <https://docs.aws.amazon.com/AmazonS3/latest/userguide/WebsiteHosting.html> |
| T7 26/09 | Dự Buildrathon Kickoff (FCAJ × CMC Global): thể lệ Buildathon, talkshow nghề nghiệp và thử thách AI agent với prompt engineering, RAG và Knowledge Bases. | 26/09/2026 | 26/09/2026 | - |

### Kết quả

- Sơ đồ VPC cuối cùng đã khớp với console: tôi lần được đường đi của gói tin từ private instance ra Internet và quay về.
- NAT Gateway tiện nhưng tính phí theo giờ; tôi ghi chú điều này trước khi để bài lab chạy qua đêm.
- Bài S3 tạo ra một trang tĩnh chạy được, còn bucket vẫn private ngoài policy tôi viết.
- Buildrathon là lần đầu tôi làm thử với RAG và Knowledge Bases.

### Ghi chú cho tuần sau

Tuần sau là cơ sở dữ liệu và cân bằng tải. Tôi muốn giữ một bảng so sánh nhỏ giữa Multi-AZ và read replica.
