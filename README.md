# Phàm Nhân Đấu Pháp

Lát chơi đơn web tĩnh tiếng Việt, đội hình tối đa **6 thẻ**, trận tự động theo Thân pháp. Chuẩn bị đội khắc hệ và nâng cấp tại màn Nhân Vật; không có nút kỹ năng trong trận.

- **Chơi:** https://wiisaymem.github.io/pham-nhan-dau-phap/
- **Duyệt 4 Đỏ + 2 Niên Thiếu:** https://wiisaymem.github.io/pham-nhan-dau-phap/#art
- [Thiết kế đầy đủ, bảng47 bộ chiêu và nguồn](DESIGN.md)

## Đã tích hợp

2 chương/16 ải, quái/boss/sóng, Khí Thế/tuyệt kỹ, Linh Khí, ngũ hành khắc+25%, x1/x2; 47 thẻ dữ liệu gồm45 nhân vật/linh thú và2 biến thể tuổi trẻ; 5 phẩm chất, 5 sao, nội tại3★/5★, triệu hồi1/10, thẻ trùng thành tinh anh; localStorage lưu sau trận và nâng cấp.

Một khung điện thoại cho mọi màn. HTML/CSS/JS thuần, không build, không backend, không CDN. Mã gameplay/khung/VFX tự viết. Chân dung là ảnh donghua có dẫn nguồn; Đại Diễn Thần Quân dùng ảnh Boba tạo theo hướng đã duyệt, không phải ảnh phim.

## Trạng thái art

Hiện nhập **6 ảnh ưu tiên**, đang duyệt trước khi mở rộng41 ảnh còn lại. Thẻ chưa có ảnh hiển thị chờ ảnh, không dùng ảnh nhầm người hay tranh code thay thế. Không tuyên bố art47 đã hoàn thành. Một số nguồn chỉ có chân dung đầu/vai độ phân giải thấp; cần chủ duyệt hoặc thay ảnh nửa người tốt hơn.

## Chạy và kiểm tra

Mở bằng web server tĩnh hoặc GitHub Pages. Không cần npm. Trình duyệt giữ save tại key pn-dau-phap-v1; không xóa localStorage nếu muốn giữ tiến độ. Save cũ tự bổ sung bản ghi thẻ và hai quà tuổi trẻ mà giữ đội hình đã chọn.

Màn Hành trình có mục kiểm thử tự động cô lập: mô phỏng16 ải và47 tuyệt kỹ, kiểm triệu hồi/cap sao/save, rồi phục hồi save trước kiểm thử. Đó là kiểm thử logic, không thay cho kiểm ảnh và thao tác giao diện. Tình trạng kiểm thử chi tiết trong DESIGN.md.

## Lát sau

Firebase/tài khoản/cloud save, chat thế giới, bảng xếp hạng, PvP; chương/thẻ/sự kiện hằng ngày. Chưa có các tính năng online này.

Dự án hâm mộ, không liên kết nhà xuất bản/phim. Dẫn nguồn không đồng nghĩa có giấy phép thương mại; nguồn từng chân dung và phân biệt chiêu tự thiết kế nằm trong DESIGN.md.
