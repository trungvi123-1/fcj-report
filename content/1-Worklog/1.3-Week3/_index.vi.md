---
title: "Tuần 3 – Dữ liệu, tải và một ngày ở Cloud Day"
date: 2026-09-28
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Mục tiêu tuần

Tuần này có hai nửa: lớp dữ liệu ở đầu tuần và tính sẵn sàng ở cuối tuần. Thứ Ba khác những ngày còn lại vì tôi dành cả ngày ở buổi xem chung AWS Cloud and AI Day Hanoi 2026.

### Nhật ký công việc

| Thứ | Nội dung | Bắt đầu | Hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| T2 28/09 | Đọc về RDS engine, failover Multi-AZ, read replica, sao lưu và maintenance window. | 28/09/2026 | 28/09/2026 | <https://docs.aws.amazon.com/rds/> |
| T3 29/09 | Dự buổi xem chung Cloud and AI Day cả ngày; ghi chú về agentic AI, hiện đại hóa dữ liệu và các case study. Buổi tối ôn lại DynamoDB key và capacity mode. | 29/09/2026 | 29/09/2026 | <https://aws.amazon.com/vi/events/cloud-day-hanoi/> |
| T4 30/09 | Học ElastiCache với Redis và Memcached; so sánh cache-aside với write-through và liệt kê trường hợp không nên dùng cache. | 30/09/2026 | 30/09/2026 | <https://docs.aws.amazon.com/elasticache/> |
| T5 01/10 | Học ALB, NLB, target group, health check, Auto Scaling group và scaling policy. | 01/10/2026 | 01/10/2026 | <https://docs.aws.amazon.com/elasticloadbalancing/> |
| T6 02/10 | Dựng bài lab ba lớp với ALB, Auto Scaling group và RDS MySQL Multi-AZ; chạy thử tải nhỏ và quan sát trạng thái target thay đổi. | 02/10/2026 | 02/10/2026 | <https://docs.aws.amazon.com/autoscaling/> |

### Kết quả

- Multi-AZ và read replica giải quyết hai bài toán khác nhau: một là failover, một là băng thông đọc.
- Thiết kế DynamoDB dễ hơn khi tôi viết access pattern trước rồi mới tạo bảng.
- Bài keynote ở Cloud Day nối các dịch vụ đang học với quyết định kiến trúc thật.
- Cache không có kế hoạch vô hiệu hóa thì chỉ chuyển dữ liệu cũ sang chỗ khác.

### Ghi chú cho tuần sau

Tuần sau là DNS và CloudFront. Nhóm cũng bắt đầu bàn đề tài workshop, nên tôi muốn giữ ghi chú ngắn để dễ so sánh các phương án.
