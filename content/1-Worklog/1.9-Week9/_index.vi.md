---
title: "Worklog Tuần 9"
date: 2026-11-09
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Trọng tâm tuần

Tìm dịch vụ thay thế Bedrock, đánh giá Amazon Rekognition trực tiếp, vẽ sơ đồ kiến trúc và chuyển proposal sang v2.0.

### Nhật ký theo ngày

| Thứ | Công việc đã làm | Bắt đầu | Hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| T2 09/11 | Theo dõi yêu cầu quota Bedrock và rà lại các ghi chú đã có để xem phần nào của thiết kế phụ thuộc vào dịch vụ này. | 09/11/2026 | 09/11/2026 | - |
| T3 10/11 | Thử Rekognition trên console: `DetectModerationLabels` trả về Alcohol khoảng 99,3% với ảnh bia và Violence khoảng 97,2% với khẩu súng đồ chơi bằng gỗ — một false positive rõ ràng; sau đó thử `DetectLabels` với ảnh thông thường. | 10/11/2026 | 10/11/2026 | <https://docs.aws.amazon.com/rekognition/> |
| T4 11/11 | Vẽ kiến trúc ImageGuard trên draw.io bằng bộ AWS Architecture Icons chính thức, từ luồng upload đến kết quả trong DynamoDB và cảnh báo SNS. | 11/11/2026 | 11/11/2026 | <https://aws.amazon.com/architecture/icons/> |
| T5 12/11 | Cập nhật proposal lên v2.0, thay bước Bedrock bằng Amazon Rekognition và điều chỉnh ước lượng chi phí cùng các rủi ro. | 12/11/2026 | 12/11/2026 | - |
| T6 13/11 | Hoàn thiện sơ đồ và Proposal v2.0 cùng nhóm, thống nhất các đầu việc còn lại cho tuần build. | 13/11/2026 | 13/11/2026 | - |

### Kết quả và bài học

- API kiểm duyệt dựng sẵn trả về điểm tin cậy, không phải phán quyết; hệ thống thật vẫn cần ngưỡng và chính sách rà soát.
- Ca false positive với khẩu súng đồ chơi là thử nghiệm hữu ích nhất trong tuần — nó cho thấy quy tắc "chặn mọi nhãn" sẽ quá tay.
- Sơ đồ kiến trúc là công cụ thiết kế chứ không phải trang trí: vẽ ra mới phát hiện retry path còn thiếu một mắt.
- Có phương án dự phòng rất quan trọng: quota dịch vụ chặn một thiết kế, Rekognition giúp dự án tiếp tục chạy.

### Chuyển sang tuần sau

Proposal v2.0 đã được nhóm thống nhất; tuần sau là build ImageGuard và viết tài liệu workshop song ngữ.
