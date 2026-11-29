---
title: "Worklog Tuần 4"
date: 2026-10-05
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Mục tiêu tuần 4

- Hiểu cách quản lý DNS với Amazon Route 53 và phân phối nội dung với Amazon CloudFront.
- Bắt đầu tìm hiểu yêu cầu và phạm vi đề tài workshop cuối kỳ.

### Công việc triển khai trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | Học Route 53: đăng ký tên miền, hosted zone public/private, bản ghi A/AAAA/CNAME/Alias và các routing policy (Simple, Weighted, Latency, Failover, Geolocation). | 05/10/2026 | 05/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 3 | Học CloudFront: edge location, regional edge cache, distribution với S3/HTTP origin, Origin Access Control (OAC) và chứng chỉ SSL/TLS qua ACM. | 06/10/2026 | 06/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 4 | Tìm hiểu Lambda@Edge và CloudFront Functions; cách tối ưu caching behavior và nén nội dung. | 07/10/2026 | 07/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 5 | Ôn tập Route 53 và CloudFront; ghi chú so sánh các routing policy và vai trò của OAC trong việc bảo vệ S3 origin. | 08/10/2026 | 08/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 6 | Cùng nhóm đọc yêu cầu workshop cuối kỳ, thảo luận và phác thảo đề tài. | 09/10/2026 | Đang thực hiện | <https://workshop-sample.awsfcaj.com/> |

### Kết quả đạt được

- Nắm được cách Route 53 định tuyến DNS theo từng routing policy và cách CloudFront phân phối nội dung qua edge location.
- Hiểu OAC giúp giữ bucket S3 private mà vẫn phục vụ web qua CloudFront.
- Đã có danh sách ý tưởng ban đầu cho đề tài workshop của nhóm.
