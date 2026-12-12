---
title: "Worklog Tuần 4"
date: 2026-10-05
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Trọng tâm tuần

DNS với Amazon Route 53 và phân phối nội dung với Amazon CloudFront, cùng buổi bàn đầu tiên của nhóm về đề tài workshop cuối kỳ.

### Nhật ký theo ngày

| Thứ | Công việc đã làm | Bắt đầu | Hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| T2 05/10 | Học Route 53: đăng ký tên miền, hosted zone public/private, bản ghi A/AAAA/CNAME/Alias và các routing policy Simple, Weighted, Latency, Failover, Geolocation. | 05/10/2026 | 05/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| T3 06/10 | Học CloudFront: edge location, regional edge cache, distribution với origin S3 và HTTP, Origin Access Control, chứng chỉ qua ACM. | 06/10/2026 | 06/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| T4 07/10 | Tìm hiểu Lambda@Edge và CloudFront Functions, sau đó là cache behavior và nén nội dung như các công cụ tinh chỉnh phân phối. | 07/10/2026 | 07/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| T5 08/10 | Tổng hợp trong tuần: lập bảng so sánh các routing policy của Route 53 và vẽ lại đường đi của một request CloudFront đến origin S3 qua OAC. | 08/10/2026 | 08/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| T6 09/10 | Đọc yêu cầu workshop cùng nhóm và so sánh vài hướng đề tài; kiểm duyệt ảnh nổi bật vì Rekognition cung cấp sẵn khả năng moderation và labeling mà không cần huấn luyện mô hình, phạm vi cũng vừa với thời gian còn lại. | 09/10/2026 | 09/10/2026 | <https://workshop-sample.awsfcaj.com/> |

### Kết quả và bài học

- Alias record và hosted zone là chỗ Route 53 vượt ra khỏi "chỉ là DNS" và gắn với tài nguyên AWS.
- OAC là thứ giúp bucket vẫn private trong khi CloudFront vẫn phân phối được — chi tiết làm nên tính bảo mật của mô hình static site.
- Phân biệt giữa điều hướng lưu lượng ở tầng DNS và cache nó ở edge.
- Chọn đề tài workshop chủ yếu là bài toán thu hẹp phạm vi: đủ nhỏ để hoàn thành, đủ giàu để thể hiện các dịch vụ đã học.

### Chuyển sang tuần sau

Nhóm chốt hướng kiểm duyệt ảnh cho workshop; tuần sau là trụ cột Security và chuẩn bị cho bài blog đầu tiên.
