# Danh sách thông tin còn thiếu cần bổ sung vào Báo cáo (`lockin-report`)

Tất cả các vị trí bên dưới đều đã được đánh dấu bằng `\todoBox` hoặc `\todoInline` trong mã nguồn LaTeX (có thể tìm nhanh bằng từ khóa `todo` trong thư mục `sections/`).

---

## 1. Trang bìa (`sections/00-cover.tex`)
- [ ] **Logo Trường ĐH Bách Khoa (HCMUT):** Lưu file PNG chính thức vào `figures/hcmut-logo.png` (mã LaTeX đã cài `\IfFileExists` nên sẽ tự động thay thế icon LockIn tạm).
- [ ] **Tên Giảng viên hướng dẫn.**
- [ ] **Học kỳ / Năm học** chính xác (hiện để mẫu `HK261 / Năm học 2026--2027`).
- [ ] **MSSV** của cả 4 thành viên (Đức Minh, Hùng, Minh Phan, Huy Nguyễn).

## 2. Trải nghiệm người dùng (`sections/03-ux-implementation.tex`)
- [ ] **Ảnh chụp màn hình thật từ APK `v1.0.0` trên điện thoại Android:** Chụp 4 màn hình chính (Chi tiết buổi học, Nhận lời mời, Đang học & Điểm danh, Tự báo kết quả — đã che email cá nhân) và chép đè lên `figures/screen-chi-tiet.png`, `screen-loi-moi.png`, `screen-dang-hoc.png`, `screen-ket-qua.png`. Sau khi thay xong thì xóa `\todoBox[ẢNH CHỤP MÀN HÌNH THẬT TRÊN ANDROID]`.

## 3. Thành viên & Khai báo AI (`sections/04-process-team.tex`)
- [ ] **Tỷ lệ % đóng góp** của 4 thành viên trong Bảng `tab:team-contrib` (tổng 100%).
- [ ] **Xác nhận công cụ AI cho `Lockin-FE`:** Nhờ `@Hungg101` điền tên công cụ AI cụ thể vào ô `\todoInline{Tool}` (Bảng `tab:ai-disclosure`) và trong `Lockin-FE/AI_ASSISTANCE.md`.

## 4. Kiểm thử Mobile (`sections/05-testing-deployment.tex`)
- [ ] **Số lượng test case cụ thể của `Lockin-FE`:** Chạy `npm test` trong `Lockin-FE`, ghi rõ số suite & số test passed (ví dụ `7/7 suites, XX/XX tests passed`) rồi xóa `\todoBox`.

## 5. Đánh giá sản phẩm, Monitoring & Cải tiến (`sections/06-evaluation-future.tex`) — *Quan trọng nhất (40% điểm)*
- [ ] **Kết quả User Testing ($\ge$ 5 người ngoài nhóm):** Điền Bảng `tab:user-testing-summary` (`P01..P05+`), điểm trung bình 1--5, tỷ lệ hoàn thành `T1..T6`, tổng hợp góp ý & chèn 1--2 ảnh bằng chứng ẩn danh.
- [ ] **Số liệu Monitoring & Phân tích:**
  - Chụp dashboard **Sentry** (số lỗi 5xx, độ trễ p50/p95) và chèn ảnh vào báo cáo.
  - Chạy `lockin-backend/docs/usage-metrics-queries.sql` trên DB production sau đợt test và điền số liệu Queries #1--#6.
  - Viết đoạn **phân tích & diễn giải** (nguyên nhân drop-off, độ trễ cold-start, hạn chế cỡ mẫu nhỏ).
- [ ] **Cải tiến sau đánh giá (`v1.0.1`) & GitHub Issues:**
  - Ghi rõ ít nhất **1 cải tiến thực tế** đã sửa và kiểm chứng sau khi nhận feedback (kèm link Issue/Commit/PR).
  - Liệt kê các **GitHub Issues** đã mở cho vấn đề tồn đọng.

## 6. Bảng liên kết nộp bài (`sections/07-deliverables.tex`)
- [ ] Link công khai **GitHub Project** của tổ chức `Lockin-4everyung`.
- [ ] Link công khai tải **Poster A0 PDF** (`LockIn_A0_Poster.pdf` — upload lên Google Drive `MobileAppp` hoặc GitHub).
- [ ] Link bằng chứng `npm test` của `Lockin-FE`.
- [ ] Link thư mục chứa ảnh chụp **Sentry dashboard & kết quả SQL**.
