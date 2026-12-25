# Đối chiếu tỷ lệ bản đồ 3D Tà Lùng

> **Ghi chú bàn giao (25/12/2026):** Tài liệu mô tả bản đồ 3D ở nhánh `staging`/WIP 3D của frontend (không có trên `origin/main`). Các liên kết dạng `3D-maps/...` trỏ tới hồ sơ PDF lưu **ngoài Git**; chủ dự án cung cấp thư mục này riêng khi cần đối chiếu, không đưa hồ sơ nguồn vào repo.
>
> Các số liệu/kết quả đo bên dưới là ghi nhận từ đợt phát triển 3D; cần đo lại nếu code thay đổi đáng kể.

## Hệ đo

Một mét trong mô hình kiến trúc bằng **0,30 đơn vị cảnh**. Thước đo, diện tích nền, chiều dài hàng rào, khoảng cách nhân bản và chuyển động của nhân vật dùng cùng hệ quy đổi. Khoảng cách trên bản đồ là khoảng cách chiếu bằng trong mô hình. Các số liệu này phục vụ tham quan và biên tập trực quan.

| Công trình | Mốc đối chiếu | Kích thước tham chiếu | Nguồn |
|---|---|---|---|
| Nhà Sang Tải | Trục dọc, bề rộng mái, đỉnh mái | 17 × 15,4 = 261,8 m dài, 42 m rộng, 13 m cao | Bản A1-04, trang PDF 9. [Hồ sơ kiến trúc 2026](<3D-maps/PhuAnh-Transfer-building/1 KIEN TRUC.pdf>) |
| Nhà Sang Container | Trục dọc và ngang, cao độ mái | 6 × 7,7 = 46,2 m dài, 10,5 m rộng, 12,5 m cao | Bản A1-04, trang PDF 9. [Hồ sơ kiến trúc 2025](<3D-maps/PhuAnh-Container-building/1 KIEN TRUC.pdf>) |
| Khách sạn Phú Anh | Trục 1–8, trục F–A, cao độ mái so với ±0,000 | 30 m ngang, 28,87 m sâu, mái +35,60 m | Bản KT-07 và KT-08, trang PDF 10–11. [Hồ sơ trong thư mục khách sạn](<3D-maps/TaLungQuangMinh-Hotel/00. HS TKCS khách sạn Phú Anh PDF.pdf>) |
| Cổng chào kho bãi Phú Anh | Bề ngang và chiều cao kiến trúc cổng chào | 24,15 m ngang, 6,50 m cao | Trang 13 của [hồ sơ ý tưởng](<3D-maps/PhuAnh-Gate/260210 CONCEPT CONG TA LUNG.pdf>) |

Tên **Khách sạn Phú Anh** theo danh mục hiện tại của bản đồ và thư mục nguồn. Khung tên KT-07/08 ghi **Trung tâm thương mại, siêu thị và văn phòng cho thuê**. Hai mặt đứng được dùng để đối chiếu hình khối bên ngoài.

## Bố cục đã kiểm tra

Tệp `talung-3d-map-layout (1).json` chứa 25 đối tượng, một vùng nền và hai tuyến rào. Nhà Sang Tải trong tệp có **6 nhịp** và tỷ lệ 1×. Sau khi nhập, khoảng cách giữa hai trục đầu–cuối trên hình học WebGL đo được **92,40 m**, chiều cao đỉnh mái so với sàn **13,00 m**. Mẫu 17 nhịp có chiều dài **261,80 m**. Sân, xe và phần cảnh quan nằm ngoài kích thước theo trục.

Trong **Cấu hình Map → Nhập**, có thể chọn tệp JSON hoặc dán nội dung rồi bấm **Áp dụng JSON**. Thẻ công trình hiển thị kích thước của bố cục hiện tại. Nút **Dùng tỷ lệ bản vẽ** khôi phục kích thước thiết kế của đối tượng đang chọn và hỗ trợ Undo. Với các vật thể chưa có kích thước bản vẽ trong bộ hồ sơ, trình chỉnh sửa hiển thị kích thước bao mô hình theo các trục cục bộ.

## Người, xe và thư viện

Chiều cao đo trên mesh nhân viên ở tư thế gốc là **1,819 m**, tính đến mũ. Camera mắt đứng dùng mốc **1,65 m**. Thư viện cho phép bật hoặc tắt nhân vật tham chiếu **1,82 m** cạnh vật thể để đối chiếu trực quan.

Xe đầu kéo mẫu dài xấp xỉ **20 m**. Xe ngoài đường, xe đỗ bãi và xe tại Nhà Sang Tải dùng cùng phép đổi từ mét sang đơn vị cảnh khi tỷ lệ đối tượng là 1×. Các bản dựng theo khoảng cách giảm dần chi tiết của bánh, gương và vật liệu. Bản xa nhất dùng 633 tam giác và một vật liệu.

Danh mục dùng 40 ảnh WebP dựng sẵn, tổng cộng khoảng **119 KiB**. WebGL phục vụ mẫu tương tác đang chọn. Kiểm tra giao diện ở 390 × 844 đã bao gồm chọn vật thể, đổi số nhịp, đối chiếu kích thước và tiếp cận nút đặt vật thể.

## Kết quả chạy trên máy kiểm thử

Edge, Intel UHD, khung nhìn 1280 × 824. Mỗi lượt đo lấy 100 khung hình sau khi ổn định góc máy. Hai lượt đều dùng bố cục 25 đối tượng trong tệp đính kèm. P95 là thời gian mà 95% số khung hình hoàn tất trong giới hạn đó.

| Góc nhìn | FPS trung bình trước → sau | P95 trước → sau |
|---|---:|---:|
| Toàn cảnh | 47 → 55 | 30 → 24 ms |
| Trước cửa kho | 33 → 33 | 55 → 43 ms |
| Đi bộ | 97 → 82 | 18 → 18 ms |

Trong lượt đo đi bộ, FPS trung bình giảm và P95 giữ ở 18 ms. Các số liệu trên là phép đo cục bộ. Khi mở thư viện trên desktop, ảnh danh mục đầu tiên xuất hiện sau khoảng **1,7–2,1 giây**, so với **6,4 giây** khi phải dựng ảnh trực tiếp.

Bản build frontend đã mở và dựng được WebGL ở cả ba tuyến tiếng Việt, Anh và Trung. Cảnh mẫu cửa kho cũng đã kiểm tra phát và tạm dừng. CMS cục bộ không chạy trong phép thử build. Các kiểm tra ở đây tập trung vào trải nghiệm 3D.
