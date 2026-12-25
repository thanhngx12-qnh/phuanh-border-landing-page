# Tài liệu bàn giao — Tà Lùng Quang Minh Logistics / Smart Border

**Ngày lập:** 25/12/2026

**Phạm vi:** bàn giao code và tài liệu cho dev mới làm việc local, mở Pull Request; chủ dự án giữ toàn bộ quyền merge và deploy production.

**Tài liệu liên quan trong repo này:** [README.md](./README.md), [docs/DESIGN-SYSTEM-COLORS.md](./docs/DESIGN-SYSTEM-COLORS.md), [docs/DOI-CHIEU-TY-LE-3D.md](./docs/DOI-CHIEU-TY-LE-3D.md).

> **Cảnh báo quan trọng:** 4 repo đang có `main` và `staging` lệch nhau đáng kể. `origin/main` của các repo code **chưa chứa các bản vá audit/hardening** và tính năng mới nhất. Trước khi bắt đầu code, dev phải đọc mục [Trạng thái nhánh](#1-trạng-thái-nguồn-và-nhánh) và xác nhận base branch với chủ dự án.

---

## 1. Trạng thái nguồn và nhánh

Snapshot kiểm tra ngày **25/12/2026** (trước commit bổ sung tài liệu bàn giao):

| Repo | `origin/main` | `origin/staging` | Production đã xác minh (21/11/2026) | Ghi chú local |
|---|---|---|---|---|
| Outer (`phuanh-border-landing-page`) | `ebd9986` | `58d6076` | Không deploy trực tiếp | Local `staging` = `f145bb9`, **ahead 16 commit chưa push** + untracked `docs/`, `design/`, `docs/3D-maps/`... |
| Website (`quangminh-smartborder-frontend-`) | `dd4f857` | `470acd8` (17/12) | `b54843b` (21/11) | Local `staging` = `e0c13ec`, **ahead 16 commit chưa push** + khoảng 176 file dirty/untracked (3D tour mới) |
| Admin (`phuanh-admin-panel-frontend`) | `e00edcb` | `287f60b` | `287f60b` (21/11) | Local `staging` sạch, bằng `origin/staging` |
| Backend (`quangminh-smartborder-backend`) | `361c763` | `cd2eed9` | `cd2eed9` (21/11) | Local `staging` sạch, bằng `origin/staging` |

Lưu ý:

- Mốc production là kết quả xác minh ngày 21/11/2026. Chủ dự án cần xác nhận lại bản đang chạy trước khi dùng thông tin này để release.
- `origin/staging` của frontend hiện đã đi xa hơn production 21/11: có audit commit `b54843b`, sau đó là 3D tour/CCTV và các bản sửa hotel 3D tới `470acd8`.
- Local `staging` của frontend và outer còn nhiều commit + file chưa push. **Phần này chưa có trên GitHub**, nên dev mới chưa thể tiếp nhận cho tới khi chủ dự án quyết định commit/push hoặc tách nhánh.
- `main` và `staging` của outer đã phân kỳ, không phải quan hệ ancestor đơn giản.

### Chọn base branch khi nhận việc

1. **Không mặc định** `main` là bản production hiện tại.
2. Với frontend: `main` (`dd4f857`) không chứa commit audit `b54843b`; thiếu `sanitizeHtml`, allowlist host ảnh, security headers, `.env.example`, 3D/CCTV. `origin/staging` (`470acd8`) là bản gần production nhất đang có trên GitHub.
3. Với admin: `main` (`e00edcb`) là trạng thái BFF nửa vời, login có thể lỗi; `origin/staging` (`287f60b`) mới là bản hoàn thiện httpOnly BFF.
4. Với backend: `main` (`361c763`) là bản pre-audit, còn `POST /auth/register`, còn file snapshot DB cũ trong `scripts/` (và vẫn còn trong lịch sử Git); `origin/staging` (`cd2eed9`) là bản đã hardening.
5. Dev phải hỏi chủ dự án chốt base branch cho từng task. Khuyến nghị kỹ thuật: dùng `staging` cho backend/admin, và dùng `staging` (hoặc nhánh được chủ dự án tách từ WIP 3D) cho frontend sau khi chủ dự án đồng ý.

### Cảnh báo submodule ở outer repo

`origin/main` của outer đang pin các commit submodule **rất cũ**:

| Submodule | Outer `origin/main` pin | Outer `origin/staging` pin |
|---|---|---|
| `frontend` | `0758cc7` | `470acd8` |
| `admin-panel-frontend` | `29f9c66` | `287f60b` |
| `backend` | `22ada20` | `cd2eed9` |

Không chạy `git submodule update --init --recursive` trên outer `main` rồi coi đó là code hiện tại. Cách làm việc khuyến nghị là clone từng repo code riêng (hoặc dùng outer `staging` khi chủ dự án xác nhận). `docker-compose.yml` ở outer cũng đã lỗi thời: map API `3001:3000` trong khi backend hiện chạy mặc định `3005`, và không có service admin.

---

## 2. Kiến trúc hệ thống

```
Người dùng cuối
   │
   ▼
[Frontend công khai — Next.js :3000]
   │  gọi API công khai (quotes, careers, news, services, cms settings...)
   ▼
[Backend API — NestJS :3005] ──────► [PostgreSQL]
   ▲                                   (TypeORM, migrations)
   │  JWT qua BFF nội bộ
[Admin Panel — Next.js :3002] ──► Cloudinary (ảnh/media; CV ứng viên)
```

### Thành phần chính

- **Frontend công khai:** Next.js 15.5.9 (App Router), React 19.1.0, `next-intl` 4.3.12, styled-components 6, Three.js (`three` 0.185.1), framer-motion, zustand, react-hook-form + zod, axios.
  - 3 ngôn ngữ: `vi` (mặc định), `en`, `zh`; `localePrefix: 'as-needed'`, `localeDetection: false`.
  - Nội dung động lấy từ backend CMS; các trang có metadata/SEO và `sitemap.ts`, `robots.ts`.
  - Form liên hệ báo giá (`/contact`) gửi quote; trang tuyển dụng gửi CV qua backend.
- **Admin Panel:** Next.js 16, React 18, Ant Design 5.11.5, TanStack Query, zustand, react-hook-form + zod, TinyMCE.
  - Quản trị các module: dashboard, audit logs, branches, careers, categories, certificates, consignments, media, news, partners, quotes, services, settings (Page Studio/CMS), sliders, users.
  - Auth theo mô hình BFF: trình duyệt gọi `/api/auth/login`, Next server gọi backend, token backend được giữ trong cookie `httpOnly`; gọi API nghiệp vụ qua `/api-backend/*`.
- **Backend:** NestJS 11, TypeORM 0.3, PostgreSQL, JWT + bcrypt, Cloudinary.
  - 19 entity, 7 migration; không dùng `synchronize`.
  - Vai trò người dùng: `ADMIN`, `CONTENT_MANAGER`, `SALES`, `OPS`.
  - Healthcheck công khai: `GET /health`.
  - Swagger bị tắt mặc định ở bản staging/production (`ENABLE_SWAGGER=false`).
- **Hạ tầng production (chủ dự án quản lý):** Vercel cho frontend/admin, backend trên cPanel, PostgreSQL production, Cloudinary, domain. Dev không có quyền truy cập các hệ thống này.

---

## 3. Phân quyền và quy trình làm việc

### Dev mới được phép

- Clone/pull code từ GitHub bằng tài khoản được cấp.
- Chạy local với DB/PostgreSQL local, Cloudinary dev riêng (hoặc dummy local), dữ liệu mẫu tự tạo.
- Tạo branch `feat/<mô-tả>` hoặc `fix/<mô-tả>`, commit nhỏ, rõ ràng, push branch cá nhân và mở Pull Request.
- Cập nhật tài liệu trong cùng PR nếu thay đổi hành vi, cấu hình hoặc schema.

### Dev mới không được phép

- Push trực tiếp vào `main` hoặc `staging` (kể cả khi có quyền kỹ thuật).
- Tự merge PR hoặc deploy production (Vercel, cPanel, DB production, Cloudinary production, domain).
- Chạy migration, script maintenance hoặc thay đổi cấu hình trên production.
- Đưa secrets, `.env`, DB dump, CV, dữ liệu khách hàng/ứng viên hoặc thông tin hạ tầng nội bộ vào repo, issue, PR, ảnh chụp màn hình.

### Quy trình đề xuất

1. Chủ dự án chốt base branch và giao task.
2. Dev tạo branch từ base đó, làm thay đổi nhỏ, tự kiểm tra local.
3. Dev mở PR mô tả: mục tiêu, phạm vi, cách test, ảnh hưởng DB/API/env, rollback nếu có migration.
4. Chủ dự án review, merge và deploy production.
5. Nếu task cần migration: dev viết migration + phương án rollback, hướng dẫn backup DB trước khi chạy; **chủ dự án** là người chạy trên production.

---

## 4. Chạy local

### Điều kiện tiên quyết

- Node.js **20 LTS hoặc 22 LTS** (khuyến nghị; backend NestJS 11 không hỗ trợ Node 18).
- npm, Git.
- PostgreSQL 15 (Docker `postgres:15-alpine` hoặc cài trực tiếp).
- Tùy chọn: Cloudinary dev riêng nếu cần test upload/media.

### Tạo PostgreSQL local

```bash
docker run --name qm-postgres \
  -e POSTGRES_USER=qm_dev \
  -e POSTGRES_PASSWORD=qm_dev_local \
  -e POSTGRES_DB=quangminh_local \
  -p 5432:5432 \
  -d postgres:15-alpine
```

Các giá trị trên chỉ là mẫu local, không dùng cho production.

### Clone code

Clone riêng từng repo (đặt cạnh nhau để dễ làm việc):

```bash
git clone https://github.com/thanhngx12-qnh/phuanh-border-landing-page.git
git clone https://github.com/thanhngx12-qnh/quangminh-smartborder-frontend-.git frontend
git clone https://github.com/thanhngx12-qnh/phuanh-admin-panel-frontend.git admin-panel-frontend
git clone https://github.com/thanhngx12-qnh/quangminh-smartborder-backend.git backend
```

Sau khi chủ dự án chốt base branch, checkout đúng branch/commit trước khi cài dependencies.

### 4.1. Backend (`http://localhost:3005`)

```bash
cd backend
npm ci        # hoặc npm install
```

Tạo file `.env` local (không commit). Đây là cấu hình theo bản `staging` đã hardening; `main` cũ có thể không đọc hết các biến như `TRUST_PROXY`, `ENABLE_SWAGGER`:

```env
PORT=3005
NODE_ENV=development

DATABASE_URL=postgresql://qm_dev:qm_dev_local@localhost:5432/quangminh_local
DATABASE_SSL=false

JWT_SECRET=local-only-change-me-to-a-long-random-string
JWT_EXPIRATION_TIME=3600s

CLOUDINARY_CLOUD_NAME=
CLOUDINARY_API_KEY=
CLOUDINARY_API_SECRET=

FRONTEND_URL=http://localhost:3000
ADMIN_URL=http://localhost:3002
CORS_EXTRA_ORIGINS=
TRUST_PROXY=1
ENABLE_SWAGGER=false
```

Ghi chú cấu hình:

- `NODE_ENV=development` để `data-source.ts` dùng file migration `.ts` khi chạy lệnh migration.
- `DATABASE_SSL=false` cho PostgreSQL local.
- `JWT_SECRET` phải tự sinh chuỗi dài cho local; tuyệt đối không dùng giá trị production.
- Cloudinary: dùng tài khoản dev riêng. Nếu chỉ làm phần không upload, có thể điền dummy local theo đúng cấu trúc biến; không dùng credential production.
- Không có file `.env.example` trên `main` của backend; mẫu trên là đủ để chạy local.

Chuẩn bị database — chọn **một** trong hai cách:

- **Có dump đã làm sạch do chủ dự án cấp riêng:** restore bằng `psql`, ví dụ:
  ```bash
  psql "postgresql://qm_dev:qm_dev_local@localhost:5432/quangminh_local" -f /duong-dan/dump-sanitized.sql
  ```
  Không commit file dump vào Git.
- **DB trống, tự tạo schema:** chạy migration:
  ```bash
  npm run migration:run
  ```

7 migration hiện có:

1. `1760505175987-CreateInitialDatabase`
2. `1760511822677-AddUserToTrackingEvent`
3. `1776567806531-AddCategoryAndSeo`
4. `1777086180013-MakeCategoryTranslatable`
5. `1778000000000-AddCmsModulesAndAuditLogs`
6. `1779000000000-AddServiceB2BSpecsAndWorkflow`
7. `1779100000000-AddOpenDynamicBlocksToServiceTranslations`

Backend staging đã bỏ `POST /auth/register`; để tạo admin local, sinh hash bcrypt rồi insert trực tiếp:

```bash
node -e "console.log(require('bcrypt').hashSync('DevLocalPassword123!', 10))"
```

```sql
INSERT INTO users (email, "fullName", password, role)
VALUES ('dev-admin@local.test', 'Dev Admin', '<bcrypt_hash>', 'ADMIN')
ON CONFLICT (email) DO NOTHING;
```

Dùng email/mật khẩu local riêng, không trùng thông tin production. Enum role nhận `ADMIN`, `CONTENT_MANAGER`, `SALES`, `OPS`.

Chạy backend:

```bash
npm run start:dev
curl http://localhost:3005/health
```

### 4.2. Frontend công khai (`http://localhost:3000`)

```bash
cd frontend
npm ci        # hoặc npm install
```

Tạo `.env.local`:

```env
NEXT_PUBLIC_API_URL=http://localhost:3005
NEXT_PUBLIC_BASE_URL=http://localhost:3000

# Chỉ cần cho bản staging/có hỗ trợ allowlist next/image:
NEXT_IMAGE_HOSTS=res.cloudinary.com,images.unsplash.com,www.talunglogistics.com,talunglogistics.com
```

- `NEXT_PUBLIC_API_URL` là bắt buộc: `src/lib/api.ts` sẽ throw nếu thiếu.
- Trên `main` hiện chỉ đọc `NEXT_PUBLIC_API_URL`, `NEXT_PUBLIC_BASE_URL`; các biến khác thuộc bản staging.
- Chạy:
  ```bash
  npm run dev
  ```
- Scripts: `dev`, `build`, `start`, `lint`. Không có test script trong `package.json`.

### 4.3. Admin Panel (`http://localhost:3002`)

```bash
cd admin-panel-frontend
npm ci        # hoặc npm install
```

Tạo `.env.local`:

```env
BACKEND_INTERNAL_URL=http://localhost:3005
NEXT_PUBLIC_API_URL=http://localhost:3005
NEXT_PUBLIC_SITE_URL=http://localhost:3000

# Tùy chọn:
NEXT_PUBLIC_TINYMCE_API_KEY=
# Chỉ cần với bản staging/có allowlist ảnh:
NEXT_IMAGE_HOSTS=res.cloudinary.com,images.unsplash.com,www.talunglogistics.com,talunglogistics.com
```

- Trên `main`, axios dùng trực tiếp `NEXT_PUBLIC_API_URL`; BFF dùng `BACKEND_INTERNAL_URL` (fallback sang `NEXT_PUBLIC_API_URL`).
- Trên `staging`, axios đi qua `/api-backend` và ưu tiên `BACKEND_INTERNAL_URL` ở phía server. Xem `.env.example` của nhánh bạn dùng.
- Chạy:
  ```bash
  npm run dev     # next dev -p 3002
  ```
- Scripts: `dev`, `build`, `start`, `lint`. Chưa có test script.

### Không dùng `docker-compose.yml` ở root

File này đã lỗi thời (port API không khớp, thiếu admin, cấu hình cũ). Hãy chạy từng service như trên.

---

## 5. Tóm tắt từng repo code

| Repo | Tài liệu | Điểm cần nhớ |
|---|---|---|
| Frontend | `README.md`, `HANDOVER.md` | `main` thiếu audit + 3D; staging có 3D/CCTV; local staging còn WIP chưa push |
| Admin | `README.md`, `HANDOVER.md`, `docs/admin-panel-p1-plan.md` | `main` login/BFF lỗi; staging là bản httpOnly BFF hoàn chỉnh |
| Backend | `README.md`, `HANDOVER.md` | `main` pre-audit, còn register + snapshot DB lịch sử; staging hardened |

Chi tiết route, env, auth và backlog của từng repo nằm trong `HANDOVER.md` tương ứng.

---

## 6. Các bản vá audit/hardening đã có (chủ yếu trên `staging`)

Không làm lại các hạng mục này; hãy kiểm tra base branch có chứa chúng không trước khi code.

### Frontend — commit `b54843b` (21/11/2026) và sau đó

- Sanitize HTML từ CMS trước khi render (`src/lib/sanitizeHtml.ts`).
- Allowlist host ảnh cho `next/image` qua `NEXT_IMAGE_HOSTS`; thêm security headers trong `next.config.mjs`.
- Cải thiện accessibility các trang công khai; thêm `.env.example`.
- Sửa lỗi liên quan `cmsSettings`/SEO.
- Từ `9f0bb59` (01/12) tới `470acd8` (17/12): bổ sung 3D tour/CCTV, PBR textures, hotel 3D, nhiều bản sửa lỗi.

### Admin — commit `287f60b` (21/11/2026)

- Hoàn thiện BFF auth: server đọc `access_token` từ backend, gọi `/auth/profile`, set cookie `httpOnly` 60 phút; token không đi vào JS; logout xoá cookie.
- Sửa audit log; cải thiện accessibility; thêm security headers; thêm `.env.example`; bỏ `next.config.js` trùng lặp.

### Backend — commit `cd2eed9` (21/11/2026)

- Bỏ `POST /auth/register`; throttle login 5 lần/phút; bỏ log token/email.
- Thêm audit interceptor cho mutation `/admin/*`; CORS allowlist; security headers; `trust proxy`; giới hạn body 5 MB; gate Swagger.
- Public consignment lookup chỉ trả status/events an toàn; news public chỉ trả bản published.
- Dashboard có `RolesGuard`; chặn user tự gán role; mật khẩu tạm dùng CSPRNG; xoá các file snapshot DB khỏi đầu nhánh (vẫn còn trong lịch sử Git — xem mục 8).

---

## 7. Kiểm thử và chất lượng

| Repo | Kiểm tra hiện có | Hạn chế |
|---|---|---|
| Frontend | `npm run lint`, `npm run build` | Không có test script trên `main`; staging có một số test `.mjs` cho 3D |
| Admin | `npm run lint`, `npm run build` | Chưa có test tự động |
| Backend | `npm run build`, `npm run lint` | `npm test` đang lỗi cấu hình jest/ts-jest |

Chưa có CI cho cả 4 repo. Trước khi mở PR, dev cần tự chạy lint/build, kiểm tra thủ công các luồng chính (đăng nhập admin, tạo/sửa nội dung CMS, gửi form liên hệ/ứng tuyển, hiển thị 3 ngôn ngữ nếu có) và ghi rõ trong PR những gì đã test.

---

## 8. Bảo mật, dữ liệu và lịch sử Git

### Quy tắc bắt buộc

- Không đưa vào Git: `.env`, secrets, API key, token, mật khẩu, connection string production, dữ liệu cá nhân khách hàng/ứng viên, CV, DB dump, ảnh chụp thông tin nội bộ.
- Cloudinary: dùng tài khoản dev riêng hoặc dummy local. Không upload dữ liệu thật lên môi trường production.
- CV ứng viên hiện đang lưu Cloudinary URL công khai — đây là **backlog bảo mật** cần chuyển sang private upload + signed URL và migrate dữ liệu cũ (chủ dự án quyết định triển khai).
- Không gửi secrets qua issue, PR, chat nhóm hay commit message. Nếu cần cấu hình, chủ dự án cấp qua kênh riêng.

### Lịch sử Git và tài liệu legacy

- Lịch sử Git của backend (đặc biệt nhánh `main`) còn chứa các file snapshot/backup DB cũ trong `scripts/` và có thể còn credential cũ. Việc purge lịch sử Git và rotate credential là **việc riêng của chủ dự án**; dev không tự xử lý, không trích xuất hay chia sẻ nội dung các file này.
- Các tài liệu legacy nhạy cảm (lịch sử phát triển nội bộ, nguồn nội dung, hướng dẫn deploy cPanel có thông tin nội bộ) đã được chủ dự án giữ riêng, không đưa lên GitHub.
- Thư mục `3D-maps/`, `design/`, `scratch/` và các file `.env` không nằm trong tài liệu bàn giao; hồ sơ 3D được chủ dự án cung cấp riêng khi cần.
- Chưa có DB dump sanitized đính kèm repo. Khi có, chủ dự án gửi riêng cho dev; không commit dump.

### Việc cần chủ dự án xử lý riêng

- Rotate các credential cũ từng xuất hiện trong lịch sử Git và cân nhắc purge lịch sử (owner-only).
- Rà soát quyền truy cập GitHub của tài khoản dev mới; chỉ cấp quyền cần thiết.
- Xác nhận lại bản production hiện tại và chốt base branch cho từng repo.

---

## 9. Việc còn tồn đọng (backlog)

1. **CV ứng viên:** đang lưu Cloudinary URL công khai; cần private upload + signed URL + migrate dữ liệu cũ.
2. **MFA / refresh token / session:** chưa chốt; admin cookie hiện 60 phút trên staging.
3. **Lịch sử Git:** còn credential cũ / snapshot DB; owner-only rotate + purge; không đưa tài liệu legacy nhạy cảm cho dev.
4. **Màu xanh thương hiệu:** `#0B9547` trên trắng chỉ đạt 3.89:1, chưa đạt AA cho text thường; cân nhắc `#077A39` hoặc giảm phạm vi dùng cho text nhỏ.
5. **Admin `/settings`:** Ant Design Tabs còn lỗi accessibility `aria-required-children`.
6. **Nội dung CMS tiếng Trung:** còn 12 keys, 2 tiêu đề tin, 33 lần dịch vụ cần rà soát; chủ dự án duyệt cập nhật CMS/DB.
7. **Hạ tầng production:** DB phiên bản cũ/EOL, backup định kỳ, CI, observability cần chủ dự án xác nhận và xử lý; không tự chạy migration production.
8. **`/tra-cuu` (tracking):** frontend vẫn redirect về `/`; backend tracking DTO đã sẵn sàng; cần quyết định sản phẩm.
9. **Kiểm thử:** backend `npm test` lỗi cấu hình jest/ts-jest; frontend/admin chưa có test/CI.
10. **3D WIP chưa push:** frontend/outer local `staging` còn 16 commit + nhiều file dirty; chủ dự án cần chốt hướng bàn giao.
11. **Page Studio P2:** các hạng mục deferred (page-scoped API, draft storage, phân quyền ADMIN publish / CONTENT_MANAGER draft, SSR/ISR revalidation...).
12. **Tài liệu cũ:** `PROJECT_HANDOFF.md` (09/2026) đã lỗi thời; `docs/DESIGN_SYSTEM_SPECIFICATION.md` dùng palette cũ (`#233871/#0c9344`), không còn là chuẩn so với `theme.ts`.

---

## 10. Checklist tiếp nhận cho dev mới

- [ ] Đọc kỹ tài liệu này và `HANDOVER.md` của repo sắp làm.
- [ ] Nhận quyền GitHub từ chủ dự án; xác nhận không có quyền push `main`/`staging`.
- [ ] Hỏi chủ dự án chốt base branch (đặc biệt frontend).
- [ ] Cài Node 20/22, PostgreSQL 15, clone 3 repo code.
- [ ] Chạy backend local, tạo admin local, chạy frontend + admin local.
- [ ] Nhận DB dump sanitized (nếu cần) qua kênh riêng của chủ dự án.
- [ ] Dùng Cloudinary dev riêng; không dùng secrets production.
- [ ] Tạo branch `feat/...` hoặc `fix/...`, mở PR nhỏ để làm quen quy trình.

---

## 11. Phụ lục

### Màu sắc / design system

- Nguồn chuẩn là `frontend/src/styles/theme.ts`: navy `#003366` (primary), xanh lá `#0B9547` (accent), hover `#077A39`.
- File [docs/DESIGN-SYSTEM-COLORS.md](./docs/DESIGN-SYSTEM-COLORS.md) tổng hợp token, gradient, shadow, typography và lưu ý accessibility.
- `docs/DESIGN_SYSTEM_SPECIFICATION.md` là spec cũ (palette `#233871/#0c9344`) — chỉ tham khảo lịch sử; nếu mâu thuẫn, dùng `theme.ts`.

### 3D Tà Lùng

- File [docs/DOI-CHIEU-TY-LE-3D.md](./docs/DOI-CHIEU-TY-LE-3D.md) ghi hệ đo, kích thước tham chiếu và kết quả đo hiệu năng của bản đồ 3D.
- Các link hồ sơ nguồn dạng `3D-maps/...` trỏ tới thư mục lưu ngoài Git; dev cần xin chủ dự án khi muốn mở PDF nguồn.
- Trên `origin/main` của frontend **chưa có** 3D/CCTV; tính năng này nằm ở `origin/staging` (`9f0bb59` trở đi) và local WIP chưa push.

### Liên hệ

Mọi trao đổi về quyền truy cập, base branch, dữ liệu mẫu và deploy: liên hệ trực tiếp chủ dự án qua kênh riêng. Không gửi thông tin nhạy cảm vào issue/PR công khai.
