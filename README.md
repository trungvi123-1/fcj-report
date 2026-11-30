# Báo cáo thực tập FCAJ — Phan Trung Vĩ

Báo cáo thực tập chương trình **Workforce Bootcamp – First Cloud AI Journey (FCAJ)** tại Công ty TNHH Amazon Web Services Việt Nam (14/09/2026 – 14/12/2026). Site viết bằng [Hugo](https://gohugo.io/) với theme `hugo-theme-learn`, có cả Tiếng Việt và English.

**Xem báo cáo:** https://trungvi123-1.github.io/fcj-report/

## Nội dung

| Mục | Nội dung |
| --- | --- |
| [1. Worklog](content/1-Worklog) | Nhật ký công việc 12 tuần |
| [2. Proposal](content/2-Proposal) | Đề xuất giải pháp ImageGuard |
| [3. Blogs](content/3-BlogsPosted) | 3 bài blog: Amazon Bedrock AgentCore, vector store cho Bedrock Knowledge Bases, payload 1 MB cho Lambda/SQS/EventBridge |
| [4. Events](content/4-EventParticipated) | 2 sự kiện: Buildrathon Kickoff với CMC Global, AWS Cloud and AI Day Hanoi 2026 (watch party tại HCMC) |
| [5. Workshop](content/5-Workshop) | **ImageGuard** – kiểm duyệt và gắn nhãn ảnh tự động trên AWS Serverless: tổng quan, chuẩn bị, kiến trúc, hướng dẫn từng bước, kiểm thử, chi phí, dọn dẹp, video demo |
| [6. Tự đánh giá](content/6-Self-evaluation) | Tự đánh giá quá trình thực tập |
| [7. Feedback](content/7-Feedback) | Chia sẻ, đóng góp ý kiến cho chương trình |

Mỗi trang có 2 bản: `_index.vi.md` (Tiếng Việt) và `_index.md` (English).

Mã nguồn của workshop ImageGuard (Lambda, script, web) nằm trong [`static/code/imageguard`](static/code/imageguard), sơ đồ kiến trúc draw.io nằm trong [`static/diagrams`](static/diagrams).

## Chạy local

Cần **Hugo extended 0.134.3** (cùng phiên bản với GitHub Actions):

```powershell
winget install Hugo.Hugo.Extended --version 0.134.3
git clone https://github.com/trungvi123-1/fcj-report.git
cd fcj-report
hugo server --baseURL http://localhost:1313/
```

Mở http://localhost:1313. Theme đã nằm sẵn trong `themes/hugo-theme-learn`, không cần tải thêm.

## Deploy

Mỗi lần push lên nhánh `main`, workflow [`.github/workflows/hugo.yml`](.github/workflows/hugo.yml) sẽ build site với `baseURL = https://<owner>.github.io/<repo>/` rồi đẩy kết quả sang nhánh `gh-pages`. GitHub Pages phục vụ site từ nhánh `gh-pages`, thư mục `/ (root)`. Cài đặt này nằm ở **Settings → Pages → Deploy from a branch** và chỉ cần làm một lần.

- **Fork hoặc đổi tên repo:** không cần sửa gì, workflow tự lấy owner và tên repo.
- **Repo tên `<username>.github.io`** (site chạy ở root): sửa `--baseURL` trong workflow thành `https://<username>.github.io/`.
- **Custom domain:** sửa `--baseURL` trong workflow thành `https://your-domain/`, thêm file `static/CNAME` chứa domain, rồi cấu hình domain trong **Settings → Pages**.
- **Build thủ công bằng `hugo --minify`:** sửa `baseURL` trong `config.toml` thành URL thật trước khi build.

## Nguồn

Dựng từ template [fcj-workshop-template](https://github.com/thienluhoan/fcj-workshop-template).
