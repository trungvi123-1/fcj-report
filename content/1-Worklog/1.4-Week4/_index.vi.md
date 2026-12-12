---
title: "Tuần 4 – DNS, CDN và câu hỏi workshop"
date: 2026-10-05
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Mục tiêu tuần

Tôi muốn hiểu một request tìm đúng chỗ như thế nào (Route 53) và đi đến đó nhanh ra sao (CloudFront). Mục tiêu thứ hai ít kỹ thuật hơn: bắt đầu thu hẹp đề tài cho workshop cuối kỳ.

### Nhật ký công việc

| Thứ | Nội dung | Bắt đầu | Hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| T2 05/10 | Học Route 53 hosted zone, các loại bản ghi và năm routing policy; lập một bảng so sánh nhỏ. | 05/10/2026 | 05/10/2026 | <https://docs.aws.amazon.com/route53/> |
| T3 06/10 | Học CloudFront distribution, origin, Origin Access Control và chứng chỉ ACM. | 06/10/2026 | 06/10/2026 | <https://docs.aws.amazon.com/cloudfront/> |
| T4 07/10 | Tìm hiểu Lambda@Edge, CloudFront Functions, cache behavior và nén nội dung. | 07/10/2026 | 07/10/2026 | <https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/lambda-at-the-edge.html> |
| T5 08/10 | Lần lại đường đi của một request CloudFront từ edge đến origin S3 private qua OAC; ghi rõ khác biệt giữa OAC và bucket policy public. | 08/10/2026 | 08/10/2026 | <https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html> |
| T6 09/10 | Đọc yêu cầu workshop cùng nhóm và so sánh vài hướng; kiểm duyệt ảnh có triển vọng vì Rekognition đã có sẵn moderation và labeling. | 09/10/2026 | 09/10/2026 | <https://workshop-sample.awsfcaj.com/> |

### Kết quả

- Alias record là chỗ Route 53 bắt đầu gắn với tài nguyên AWS thay vì chỉ là DNS thuần.
- OAC giữ bucket private trong khi CloudFront vẫn phân phối được nội dung.
- Buổi bàn workshop chủ yếu là về phạm vi: nhóm cần một đề tài làm kịp và demo được, không phải hệ thống lớn nhất có thể.
- Nhóm rời buổi họp với kiểm duyệt ảnh là hướng chính.

### Ghi chú cho tuần sau

Tuần sau là trụ cột Security. Tôi muốn nối nó với đề tài workshop sớm, vì proposal sẽ cần phần IAM và bảo vệ dữ liệu.
