---
title: "Tuần 9 – Tuần Bedrock nói không"
date: 2026-11-09
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Mục tiêu tuần

Tìm một dịch vụ AI chạy được cho workshop, thử với ảnh thật, vẽ kiến trúc và cập nhật proposal.

### Nhật ký công việc

| Thứ | Nội dung | Bắt đầu | Hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| T2 09/11 | Theo dõi yêu cầu quota Bedrock và rà lại phần nào của proposal phụ thuộc vào dịch vụ này. | 09/11/2026 | 09/11/2026 | <https://docs.aws.amazon.com/servicequotas/> |
| T3 10/11 | Thử Rekognition trên console. `DetectModerationLabels` cho Alcohol khoảng 99,3% với ảnh bia và Violence khoảng 97,2% với khẩu súng đồ chơi bằng gỗ — một false positive đáng ghi lại. `DetectLabels` hoạt động bình thường với ảnh khác. | 10/11/2026 | 10/11/2026 | <https://docs.aws.amazon.com/rekognition/> |
| T4 11/11 | Vẽ kiến trúc ImageGuard trên draw.io bằng icon AWS chính thức: upload, S3 event, Lambda, Rekognition, DynamoDB và SNS. | 11/11/2026 | 11/11/2026 | <https://aws.amazon.com/architecture/icons/> |
| T5 12/11 | Cập nhật proposal lên v2.0, thay Bedrock bằng Rekognition và chỉnh phần chi phí, rủi ro. | 12/11/2026 | 12/11/2026 | - |
| T6 13/11 | Hoàn thiện sơ đồ và v2.0 cùng nhóm; thống nhất đầu việc cho tuần build. | 13/11/2026 | 13/11/2026 | - |

### Kết quả

- Rekognition có thể đảm nhận bước AI mà không cần huấn luyện mô hình.
- Kết quả khẩu súng đồ chơi cho thấy cần ngưỡng tin cậy và một đường rà soát thủ công.
- Vẽ kiến trúc làm lộ một nhánh retry còn thiếu trước khi bắt tay build.
- Proposal đi từ "một ý tưởng với Bedrock" thành thiết kế nhóm có thể triển khai.

### Ghi chú cho tuần sau

Tuần build. Tôi muốn chụp ảnh màn hình ngay trong lúc cấu hình từng dịch vụ, không phải sau, vì tài liệu sẽ cần.
