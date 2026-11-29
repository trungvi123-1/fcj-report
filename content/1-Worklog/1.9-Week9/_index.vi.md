---
title: "Worklog Tuần 9"
date: 2026-11-09
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Mục tiêu tuần 9

- Tìm dịch vụ AI thay thế Amazon Bedrock cho workshop.
- Thử Amazon Rekognition, vẽ sơ đồ kiến trúc và cập nhật Proposal lên v2.0.

### Công việc triển khai trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | Theo dõi yêu cầu tăng quota Bedrock (không được duyệt); xem lại toàn bộ ghi chú đã học. | 09/11/2026 | 09/11/2026 | - |
| 3 | Thử Amazon Rekognition trên Console: `DetectModerationLabels` với ảnh bia (Alcohol ~99,3%) và ảnh súng gỗ (Violence ~97,2% — false positive); thử thêm `DetectLabels`. | 10/11/2026 | 10/11/2026 | <https://docs.aws.amazon.com/rekognition/> |
| 4 | Vẽ sơ đồ kiến trúc ImageGuard bằng draw.io với bộ AWS Architecture Icons. | 11/11/2026 | 11/11/2026 | <https://aws.amazon.com/architecture/icons/> |
| 5 | Cập nhật Proposal lên v2.0: chuyển bước AI từ Bedrock sang Amazon Rekognition. | 12/11/2026 | 12/11/2026 | - |
| 6 | Hoàn thiện sơ đồ kiến trúc và Proposal v2.0 (bản dùng chung của nhóm), thống nhất với các thành viên. | 13/11/2026 | 13/11/2026 | - |

### Kết quả đạt được

- Xác định được Amazon Rekognition là phương án thay thế khả thi cho Bedrock.
- Có sơ đồ kiến trúc ImageGuard hoàn chỉnh bằng draw.io và Proposal v2.0 thống nhất trong nhóm.
- Hiểu rõ hơn về ưu, nhược điểm của các API kiểm duyệt nội dung có sẵn của AWS.
