# LockIn — Assignment 3 Final Report (LaTeX · HCMUT Format)

Báo cáo Bài tập lớn môn **Phát triển Ứng dụng trên Thiết bị Di động (CO3043)** — Trường Đại học Bách Khoa, ĐHQG-HCM (HCMUT), Nhóm **L02\_4everYung**.

Dự án được cấu hình dùng `\usepackage{iftex}` để biên dịch mượt mà bằng **cả hai trình biên dịch `pdflatex` và `tectonic`** (cũng như `xelatex`, `lualatex`, Overleaf) mà không cần `--shell-escape`.

---

## Cấu trúc thư mục

```text
lockin-report/
├── main.tex                       # File gốc gọi toàn bộ các chương
├── preamble.tex                   # Cấu hình chuẩn HCMUT + dual-engine (pdfLaTeX & Tectonic)
├── MISSING_INFO.md                # Danh sách toàn bộ mục [TODO] cần điền trước khi nộp
├── figures/                       # Hình ảnh & logo (thêm hcmut-logo.png và ảnh app thật tại đây)
└── sections/
    ├── 00-cover.tex               # Trang bìa khung đôi chuẩn HCMUT
    ├── 01-product-overview.tex    # Mục 2.1 — Tổng quan sản phẩm & MVP
    ├── 02-architecture.tex        # Mục 2.2 — Kiến trúc hệ thống (kèm sơ đồ TikZ) & Tech Stack
    ├── 03-ux-implementation.tex   # Mục 2.3 — Trải nghiệm người dùng & Đặc thù di động
    ├── 04-process-team.tex        # Mục 2.4 & 5.2 — Quy trình, Thành viên & Khai báo AI
    ├── 05-testing-deployment.tex  # Mục 2.5 — Kiểm thử, CI/CD, Triển khai & Hạn chế
    ├── 06-evaluation-future.tex   # Mục 2.6 & 4 — Phát hành, User Testing, Monitoring & Cải tiến
    └── 07-deliverables.tex        # Mục 7 — Bảng 10 liên kết nộp bài bắt buộc
```

---

## Cách biên dịch ra PDF (`L02_4everYung_report.pdf`)

### Cách 1: Dùng `tectonic` (Khuyên dùng — tự tải gói & chỉ cần 1 lệnh)
```powershell
tectonic -X compile main.tex
Copy-Item main.pdf L02_4everYung_report.pdf
```
*(hoặc lệnh ngắn: `tectonic main.tex`)*

### Cách 2: Dùng `pdflatex` (MiKTeX / TeX Live)
Chạy 2 lần để cập nhật đầy đủ Mục lục, Danh mục hình/bảng và tổng số trang (`LastPage`):
```powershell
pdflatex -interaction=nonstopmode main.tex
pdflatex -interaction=nonstopmode main.tex
Copy-Item main.pdf L02_4everYung_report.pdf
```

### Cách 3: Dùng `latexmk`
```powershell
latexmk -pdf -interaction=nonstopmode main.tex
```

---

## Hoàn thiện các mục còn thiếu
Mọi chỗ chưa có dữ liệu thực tế đều được đánh dấu nổi bật bằng hộp màu vàng `\todoBox{...}` hoặc `\todoInline{...}` trong PDF. Xem danh sách đầy đủ tại [`MISSING_INFO.md`](./MISSING_INFO.md).
