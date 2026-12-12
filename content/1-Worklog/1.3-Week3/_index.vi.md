---
title: "Worklog Tuần 3"
date: 2026-09-28
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Trọng tâm tuần

Tuần này xoay quanh lớp dữ liệu — RDS, DynamoDB và ElastiCache — cùng các thành phần giữ ứng dụng luôn sẵn sàng: cân bằng tải và Auto Scaling. Thứ Ba tôi còn dự buổi xem chung AWS Cloud and AI Day Hanoi 2026 tại văn phòng AWS Việt Nam.

### Nhật ký theo ngày

| Thứ | Công việc đã làm | Bắt đầu | Hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| T2 28/09 | Học Amazon RDS: các engine hỗ trợ, triển khai Multi-AZ và failover, read replica, sao lưu tự động, snapshot và maintenance window. | 28/09/2026 | 28/09/2026 | <https://cloudjourney.awsstudygroup.com/> |
| T3 29/09 | Dành cả ngày tại buổi xem chung Cloud and AI Day, ghi chú về agentic AI, hiện đại hóa dữ liệu và các case study; buổi tối ôn lại DynamoDB — bảng, partition key/sort key, GSI/LSI và chế độ capacity. | 29/09/2026 | 29/09/2026 | <https://cloudjourney.awsstudygroup.com/> <br> <https://aws.amazon.com/vi/events/cloud-day-hanoi/> |
| T4 30/09 | Học Amazon ElastiCache với Redis và Memcached: cache-aside so với write-through, cách vô hiệu hóa cache và khi nào cache thực sự đem lại lợi ích. | 30/09/2026 | 30/09/2026 | <https://cloudjourney.awsstudygroup.com/> |
| T5 01/10 | Học ALB, NLB, target group, health check và routing rule; sau đó là Auto Scaling group, launch template và scaling policy. | 01/10/2026 | 01/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| T6 02/10 | Dựng bài lab ba lớp: ALB ở public subnet, EC2 Auto Scaling ở private subnet và RDS MySQL Multi-AZ; chạy thử tải nhỏ để quan sát hành vi scale và failover. | 02/10/2026 | 02/10/2026 | <https://cloudjourney.awsstudygroup.com/> |

### Kết quả và bài học

- Multi-AZ giải quyết tính sẵn sàng, còn read replica giải quyết băng thông đọc — hai bài toán khác nhau nhưng rất dễ nhầm.
- Thiết kế DynamoDB bắt đầu từ access pattern; chọn partition key và sort key quyết định về sau truy vấn nào rẻ.
- Bài keynote tại Cloud and AI Day nối các dịch vụ tôi đang học với quyết định kiến trúc thật: agentic AI và hiện đại hóa dữ liệu là hai chủ đề tôi ghi chú nhiều nhất.
- Cache không tự động là cải thiện — không có kế hoạch vô hiệu hóa thì chỉ chuyển vấn đề dữ liệu cũ sang chỗ khác.

### Chuyển sang tuần sau

Bài lab ba lớp hoàn thành trong thứ Sáu; tuần sau chuyển sang DNS, phân phối nội dung và bàn về đề tài workshop cuối kỳ.
