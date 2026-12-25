# Tà Lùng Quang Minh Logistics — Tài liệu bàn giao

Đây là repo tổng (outer repo) của dự án **Tà Lùng Quang Minh Logistics / Smart Border**. Repo này dùng để:

- Tổng hợp tài liệu bàn giao cho dev mới.
- Lưu cấu trúc repo, tài liệu thiết kế và ghi chú vận hành.
- Tham chiếu (submodule pointer) tới 3 repo code chính.

> **Đọc trước khi làm việc:** [HANDOVER.md](./HANDOVER.md) là tài liệu bàn giao chính, gồm trạng thái nhánh, kiến trúc, cách chạy local, phân quyền và danh sách việc còn tồn đọng.

## Bản đồ repo

| Thành phần | Repo | Vai trò |
|---|---|---|
| Tài liệu tổng / outer | [phuanh-border-landing-page](https://github.com/thanhngx12-qnh/phuanh-border-landing-page) | Tài liệu bàn giao, submodule pointer, ghi chú dự án |
| Website công khai | [quangminh-smartborder-frontend-](https://github.com/thanhngx12-qnh/quangminh-smartborder-frontend-) | Next.js, đa ngôn ngữ `vi` / `en` / `zh` |
| Admin Panel | [phuanh-admin-panel-frontend](https://github.com/thanhngx12-qnh/phuanh-admin-panel-frontend) | Next.js + Ant Design, quản trị CMS/nghiệp vụ |
| Backend API | [quangminh-smartborder-backend](https://github.com/thanhngx12-qnh/quangminh-smartborder-backend) | NestJS + PostgreSQL + TypeORM + Cloudinary |

Mỗi repo code có `README.md` và `HANDOVER.md` riêng. Nên đọc theo thứ tự:

1. `HANDOVER.md` của repo này.
2. `README.md` + `HANDOVER.md` của repo bạn sẽ làm việc.
3. `docs/admin-panel-p1-plan.md` trong repo admin nếu làm về Page Studio/CMS.

## Trạng thái quan trọng

Tài liệu bàn giao này được thêm lên nhánh `main` của 4 repo từ snapshot ngày **25/12/2026**. Tại thời điểm đó:

- `origin/main` của các repo code **chưa phải** bản mới nhất đang chạy production/staging.
- Các commit audit/hardening và tính năng 3D đang nằm trên `staging` hoặc working tree local chưa push.
- `main` của outer repo đang trỏ tới các commit submodule rất cũ.

Chi tiết commit, khác biệt giữa các nhánh và cảnh báo chọn base branch nằm trong [HANDOVER.md](./HANDOVER.md). **Không tự ý merge/push `main` hoặc `staging`; chủ dự án là người review, merge và deploy production.**

## Tài liệu trong repo này

- [HANDOVER.md](./HANDOVER.md) — tài liệu bàn giao tổng: trạng thái nhánh, kiến trúc, quyền hạn, chạy local, bảo mật, backlog.
- [docs/DESIGN-SYSTEM-COLORS.md](./docs/DESIGN-SYSTEM-COLORS.md) — bảng màu/token thực tế theo `frontend/src/styles/theme.ts` và lưu ý accessibility.
- [docs/DOI-CHIEU-TY-LE-3D.md](./docs/DOI-CHIEU-TY-LE-3D.md) — đối chiếu tỷ lệ bản đồ 3D Tà Lùng; hồ sơ nguồn `3D-maps/` được chủ dự án lưu ngoài Git.

Các tài liệu cũ như `PROJECT_HANDOFF.md` (09/2026) và `docs/DESIGN_SYSTEM_SPECIFICATION.md` chỉ nên xem để tham khảo lịch sử. Màu sắc thực tế lấy theo `frontend/src/styles/theme.ts`; tài liệu thiết kế cũ dùng palette khác và không còn là chuẩn.

## Bắt đầu nhanh

- Cài Node.js 20 LTS hoặc 22 LTS, npm, Git, Docker/PostgreSQL 15.
- Clone riêng từng repo code (không dựa vào submodule của outer `main`).
- Chạy backend local tại `http://localhost:3005`, website tại `http://localhost:3000`, admin tại `http://localhost:3002`.
- Không dùng `docker-compose.yml` ở root vì đã lỗi thời (port API không khớp mặc định hiện tại và thiếu service admin).
- Không có sẵn secrets, `.env` production hay DB dump production trong repo. Database local dùng dump đã làm sạch do chủ dự án cấp riêng, hoặc chạy migration trên DB trống.

Hướng dẫn chi tiết: xem [HANDOVER.md](./HANDOVER.md) (mục 4. Chạy local).

## Nguyên tắc bàn giao

- Dev mới chỉ làm code và kiểm thử local; **không có quyền deploy production**.
- Chủ dự án giữ toàn bộ quyền với Vercel, backend/cPanel, database production, Cloudinary và domain.
- Không commit `.env`, secrets, token, mật khẩu, dữ liệu khách hàng/ứng viên, CV, DB dump hoặc thông tin hạ tầng nội bộ.
- Làm việc qua branch `feat/...` hoặc `fix/...`, mở Pull Request, không push trực tiếp `main`/`staging`.
