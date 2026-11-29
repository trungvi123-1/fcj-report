# Báo cáo thực tập FCAJ — Phan Trung Vĩ

Repo này dựng từ [fcj-workshop-template](https://github.com/thienluhoan/fcj-workshop-template) và đã được làm sạch (xóa toàn bộ nội dung mẫu và warning).

## Chạy local

Cần **Hugo extended 0.134.3**:

```powershell
winget install Hugo.Hugo.Extended
cd D:\aws\fcj-report
hugo server --baseURL http://localhost:1313/
```

Mở http://localhost:1313

## Cấu trúc

| Thư mục | Nội dung | Ai viết |
| --- | --- | --- |
| `content/1-Worklog` | 12 tuần | Cá nhân |
| `content/2-Proposal` | Đề xuất giải pháp | Nhóm (dùng chung được) |
| `content/3-BlogsPosted` | 3 blog | Nhóm (dùng chung được) |
| `content/4-EventParticipated` | 3 event | Cá nhân |
| `content/5-Workshop` | Workshop kỹ thuật | Nhóm (dùng chung được) |
| `content/6-Self-evaluation` | Tự đánh giá | Cá nhân |
| `content/7-Feedback` | Chia sẻ ý kiến | Cá nhân |

Mỗi trang có 2 bản: `_index.vi.md` (Tiếng Việt) và `_index.md` (English).

## Việc cần làm

Tìm các chỗ `*(cập nhật)*`, `*(to be updated)*`, `*(dán link)*` và điền nội dung thật.

### Bắt buộc trước khi nộp

- [ ] Điền đủ thông tin sinh viên ở `content/_index.vi.md` và `content/_index.md`
- [ ] Nếu **build/deploy thủ công** (không qua GitHub Actions): đổi `baseURL` trong `config.toml` thành URL thật
- [ ] Thay `static/images/avatar.png` bằng ảnh thật
- [ ] Đủ 12 tuần worklog, có references
- [ ] Đủ 3 event, **ảnh check-in rõ mặt**
- [ ] Đủ 3 blog + link bài đăng nhóm
- [ ] Workshop có **Cost** (AWS Pricing Calculator), **Demo** (video/link), Cleanup
- [ ] Architecture tự vẽ bằng draw.io + AWS icons mới nhất
- [ ] Cả 2 ngôn ngữ vi/en đầy đủ

## Deploy

Push lên nhánh `main` → GitHub Actions tự build với `baseURL = https://<owner>.github.io/<repo>/` → vào **Settings → Pages** chọn source `gh-pages`.

- **Repo tên `fcj-report`** (mặc định): không cần sửa gì, workflow tự lấy đúng URL.
- **Repo tên `<username>.github.io`** (user site, chạy ở root): sửa `--baseURL` trong workflow thành `https://<username>.github.io/`.
- **Custom domain**: sửa dòng `--baseURL` trong `.github/workflows/hugo.yml` thành `https://your-domain/`, thêm file `static/CNAME` chứa domain, rồi cấu hình domain trong **Settings → Pages**.
- **Deploy thủ công bằng `hugo --minify`**: phải sửa `baseURL` trong `config.toml` thành URL thật trước khi build.
