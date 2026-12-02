# PHÀM NHÂN ĐẤU PHÁP — thiết kế lát chơi đơn

Cập nhật 02/12/2026. Web tĩnh HTML/CSS/JavaScript, không build, không máy chủ, không CDN. Mã gameplay và hiệu ứng tự viết; chân dung chuyển sang ảnh donghua theo yêu cầu mới. Không sao chép mã game/repo. Tác phẩm hâm mộ phi thương mại, không liên kết chủ sở hữu tiểu thuyết/phim. Việc dẫn nguồn ảnh không đồng nghĩa được cấp phép; cần xử lý quyền sử dụng trước khi phát hành thương mại.

## 1. Phạm vi và giao diện

- Khung điện thoại duy nhất. Desktop căn giữa, tỷ lệ 9:16, tự thu vừa chiều cao; điện thoại lấp đầy viewport, không cuộn trang ngoài. Nội dung dài cuộn trong khung. Mọi popup, HUD, thông báo và VFX thuộc khung.
- Màn Hành trình, Bản đồ, Đội hình 6 slot, Chiến đấu, Nhân Vật/Kho Thẻ 47 ô, Chi tiết nâng cấp, Mở Thẻ và bản duyệt #art.
- Nhân Vật chi tiết là nơi xem đánh thường, hai kỹ năng, tuyệt kỹ, nội tại; lên cấp, sao, kỹ năng. Trận không có nút chiêu hoặc nút AUTO: mặc định tự đánh.
- Chân dung nằm giữa; HUD máu và Linh Khí mỏng sát mép trong; đầy Khí Thế phát sáng, trạng thái hiển thị icon. Phẩm chất tách biệt ngũ hành và sao.

## 2. Vòng chiến đấu

Đội tối đa 6 thẻ đã sở hữu. Tân thủ khởi đầu 4 thẻ rồi bổ sung dần. Thân pháp sắp thứ tự ra chiêu. Đánh thường hồi 18 Linh Khí; kỹ năng tốn 18, tối đa 60. Khí Thế tối đa 100, tích khi tấn công/chịu đòn, đầy tự dùng tuyệt kỹ. AI ưu tiên khắc hệ và mục tiêu yếu, hồi máu khi đồng minh thấp máu, dùng khống chế/buff theo trạng thái. Có tốc độ x1/x2/x3 và âm thanh Web Audio khởi tạo bởi thao tác người chơi. Không chọn chiêu tay trong trận.

Khắc vòng: Kim → Mộc → Thổ → Thủy → Hoả → Kim, cộng 25% sát thương khi đúng chiều; hiện KHẮC trên mục tiêu. VFX Canvas: kiếm xanh, lửa tím, quỷ hoả lam, trăng, huyết vụ, đá đất; số bay, rung/chớp chí mạng. Nội tại mở ở 3★, cường hóa 5★. Toàn bộ số liệu, nguyên tố, độ hiếm, cơ chế kỹ năng và biến thể chiến đấu là thiết kế game, không phải khẳng định cảnh giới truyện.

Quái: sơn tặc, dã thú, cương thi, huyết lang, tà tu mặc y, yêu thú; tầng thường/tinh anh/boss. Ải có 1–3 sóng. Mặc Đại Phu boss mỗi 3 vòng gọi cương thi, dưới 50% máu hút máu cả đội. Hắc Vân Lão Quái mất máu tăng sức mạnh, là boss HƯ CẤU do thiết kế đặt, không nằm trong 45 nhân vật chính sử.

## 3. Hai chương, 16 ải

1. Thất Huyền Môn — Xã Thất Huyền
2. Thất Huyền Môn — Đường lên núi
3. Thất Huyền Môn — Sơn tặc mai phục
4. Thất Huyền Môn — Dã thú trong rừng
5. Thất Huyền Môn — Huyết lang cốc
6. Thất Huyền Môn — Dấu tích cương thi
7. Thất Huyền Môn — Thạch thất bí mật
8. Thất Huyền Môn — Mặc phủ quyết chiến
9. Hoàng Phong Cốc — Cửa Hoàng Phong Cốc
10. Hoàng Phong Cốc — Rừng yêu thú
11. Hoàng Phong Cốc — Khe sâu linh mạch
12. Hoàng Phong Cốc — Tà tu mặc y
13. Hoàng Phong Cốc — Huyết trận phong ấn
14. Hoàng Phong Cốc — Quỷ hoả động
15. Hoàng Phong Cốc — Hắc vân áp đỉnh
16. Hoàng Phong Cốc — Hắc Vân Lão Quái

Qua ải nhận 1–3 sao theo số thẻ còn sống. Rơi linh thạch, đan, bí kíp và Linh Ngọc; lần đầu thêm Linh Ngọc. 60 Linh Ngọc mỗi thắng +80 lần đầu. Thành tựu qua 1/4/8/12/16 ải: mỗi mốc 300; quà khai mở một lần 500, không phải sự kiện hằng ngày.

### Lộ trình mở thẻ

- Ngay lúc vào: Hàn Lập trưởng thành + Trương Thiết.
- Trước ải đầu: tặng Hàn Lập - Niên Thiếu và Nam Cung Uyển - Niên Thiếu, cả hai Tím, có trong kho triệu hồi để kiếm trùng.
- Qua ải 1: Nam Cung Uyển; ải 3: Tử Linh; ải 5: Lý Hoa Nguyên.
- Các thẻ khác lấy từ Mở Thẻ. Đây là ghi đè lộ trình 11 thẻ/16 ải cũ: yêu cầu mới chọn triệu hồi làm nguồn chính. Không tuyên bố mọi thẻ đều có quà ải cố định.

## 4. Phẩm chất, triệu hồi, sao

45 thẻ chính: 7 Trắng /10 Xanh /12 Tím /12 Vàng /4 Đỏ; hai phúc lợi thêm 2 Tím thành 47. Điều chỉnh phân bổ gợi ý để phù hợp các nhân vật đã chọn, không đổi xác suất theo bậc. Bốn Đỏ cố định: Hàn Lập, Nam Cung Uyển, Đại Diễn Thần Quân, Ngân Nguyệt.

Mở 1 giá 100, mở 10 giá 1000 Linh Ngọc. Xác suất mỗi lượt: Trắng 45%, Xanh 30%, Tím 15%, Vàng 8%, Đỏ 2%; thẻ trong cùng bậc đồng xác suất, không pity/bảo hiểm. Thẻ trùng chuyển 3×(chỉ số bậc+1) tinh anh riêng thẻ, bậc Trắng chỉ số0. Hiệu ứng lật và quang theo bậc. Chưa sở hữu là silhouette; chạm vẫn xem thông tin.

Sao tối đa5: 1 Luyện Khí /2 Trúc Cơ /3 Kết Đan /4 Nguyên Anh /5 Hóa Thần. Đây là nhãn tiến triển game cho cả phàm nhân/linh thú/khôi lỗi, không sửa tiểu sử. Hệ số chỉ số (1+0.14×(cấp−1))×(1+0.48×(sao−1)), một số nội tại thêm hiệu chỉnh. Đột phá tốn 150×sao hiện tại linh thạch và 2×(bậc+1)×sao tinh anh riêng thẻ. Cấp tối đa30, giá lên cấp 35×cấp +1 đan. Kỹ năng tối đa10, giá nâng cả bộ 2×cấp kỹ năng bí kíp.

## 5. Hướng mỹ thuật và trạng thái

Chỉ thị mới nhất: ảnh nửa người đầy đủ từ ngực/bụng/hông lên đầu, có trang phục/tay và NỀN ẢNH GỐC. Không phóng riêng mặt, không ghép đầu lên nền màu hoặc nền vẽ. Ảnh chuẩn360×492, phủ ô300×410 cùng tỷ lệ, không xóa nền. Khung, sao, ngọc, HUD, VFX tự viết; code nền chỉ còn trang trí ngoài ảnh. Đỏ lấp lánh/hào quang/shimmer riêng, Vàng nhẹ hơn và không sao bay, các bậc dưới giảm dần. #art minh họa5 sao không đổi save.

Bốn nguồn mới đã nhập: Hàn Lập trưởng thành (poster 3D có toàn thân), Nam Cung Uyển trưởng thành (cảnh3D tới eo), bản thiếu nữ (poster3D có tay), Đại Diễn Thần Quân (ảnh Boba tạo theo hướng thiết kế đã duyệt, không phải ảnh phim). Hàn Lập Niên Thiếu và Ngân Nguyệt đang chờ mở rộng ảnh gốc cho đủ thân. Hai file mở rộng đầu tiên nhận được bị khác gương mặt nên đã báo làm lại, CHƯA gắn. Tạm hiện thông báo chờ thay vì ảnh cắt đầu. Các file đầu/vai cũ còn trong lịch sử/assets để đối chiếu, không là nguồn hiển thị chính.

Chưa quét41 ảnh còn lại trước checkpoint duyệt6 mẫu mới. Không tuyên bố art47 hoàn tất. Khi nhận bản mở rộng đúng nhận diện sẽ ghi rõ “ảnh phim gốc do Boba mở rộng phần thân và nền”, không gán là ảnh nguyên bản. Canvas trong suốt toàn khung xử lý lỗi compositor làm ảnh tĩnh đen trong browser kiểm thử; không vẽ che chân dung.

## 6. Nguồn nghiên cứu và phân biệt sáng tạo

Đã đọc hồ sơ tiếng Việt tại https://rmji.wiki/vi/characters/, đối chiếu phần tiếng Trung (https://rmji.wiki/zh/characters/han-li/ ; https://rmji.wiki/zh/creatures/weeping-soul-beast/), bảng nhân vật bách khoa https://zh.wikipedia.org/wiki/凡人修仙传 và danh mục donghua https://map.selfmate.cn/people/. Đây gồm các nguồn cộng đồng, không tự coi là nguồn chính thức nhà xuất bản. Hồ sơ dưới đây ghi nguồn cụ thể. Cảnh giới là mô tả từng giai đoạn, không phải mọi nhân vật cùng thời điểm.

Tên Việt có dị bản: Viên Dao/Nguyên Dao; Lý Hoa Nguyên/Lý Hóa Nguyên; Thực Kim Trùng/Phệ Kim Trùng. Giữ tên brief trong UI. Mặc Đại Phu là phàm nhân; huyết ma/chưởng/hút máu của bộ brief là phóng tác game. Trương Thiết và hai bản Niên Thiếu cũng phải đọc như biến thể game, không phải nhân vật mới độc lập trong truyện.

Trong bảng, cột tên theo nguồn chỉ xác nhận tên năng lực/chiêu có trong hồ sơ đối chiếu. Mọi tên không liệt kê ở cột đó là TỰ THIẾT KẾ hoặc phóng tác từ năng lực; toàn bộ chỉ số/hiệu ứng luôn do game thiết kế. Đặc biệt cả bộ hỗ trợ Nam Cung Uyển và biến thể Niên Thiếu là thiết kế cân bằng, không gán là bộ chiêu nguyên tác.

## 7. Bảng đủ 47 thẻ

|#|Thẻ|Phẩm chất|Hệ|Thế lực; cảnh giới theo hồ sơ|Năng lực truyện tham chiếu|K1 / K2 / Tuyệt kỹ / Nội tại|Tên chiêu theo nguồn; còn lại tự thiết kế|Nguồn nhân vật|
|---|---|---|---|---|---|---|---|---|
|1|Hàn Lập|Đỏ · Truyền Thuyết|Kim|Thất Huyền Môn → Hoàng Phong Cốc → Lạc Vân Tông; Luyện Khí tới Đại Thừa, phi thăng|Thanh Trúc Phong Vân Kiếm, Phong Lôi Sí, Đại Diễn Quyết|Thanh Trúc Kiếm Vũ / Phong Lôi Sí / Thanh Trúc Phong Vân Trận / Đại Diễn Quyết|Phong Lôi Sí; Đại Diễn Quyết|https://rmji.wiki/vi/characters/han-li/|
|2|Nam Cung Uyển|Đỏ · Truyền Thuyết|Mộc|Yểm Nguyệt Tông; Kết Đan → Nguyên Anh hậu kỳ|Chu Tước Hoàn, Tố Nữ Luân Hồi Công|Nguyệt Hoa Trữ Linh / Băng Tâm Khiết / Nguyệt Ảnh Trợ Linh / Linh Tuyền|Không: cả 4 tên tự thiết kế|https://rmji.wiki/vi/characters/nangong-wan/|
|3|Ngân Nguyệt|Đỏ · Truyền Thuyết|Thủy|Ngân Nguyệt Lang tộc, khí linh Hàn Lập; Hợp Thể → Đại Thừa về sau|Tứ Đồng Linh Hồ, thổ độn, khí linh|Vạn Ảo / Hồ Ảnh / Cửu Chuyển Hồ Ảo / Hồ Tâm|Không: cả 4 tên tự thiết kế|https://rmji.wiki/vi/characters/silvermoon/|
|4|Tử Linh|Vàng|Hoả|Diệu Âm Môn → môn hạ Lục Cực; Trúc Cơ → Luyện Hư hậu kỳ ở Ma Giới|Mộc Long Bi, ma công về sau|Tử Diễm / Tử Lôi Phá / Tử Hà Mãn Thiên / Tử Hoả|Không: cả 4 tên tự thiết kế|https://rmji.wiki/vi/characters/violet-spirit/|
|5|Viên Dao|Vàng|Thủy|Tán tu Loạn Tinh Hải → Thanh Nguyên Tử; Kết Đan → Hóa Thần → Hợp Thể|Thanh Hỏa Lôi, Âm Dương Luân Hồi Quyết|Cửu U Quỷ Hoả / U Minh Khí / Quỷ Hoả Liêu Nguyên / U Hồn|Không: cả 4 tên tự thiết kế|https://rmji.wiki/vi/characters/yuan-yao/|
|6|Mặc Đại Phu|Trắng|Kim|Thất Huyền Môn, Thần Thủ Cốc; Võ giả phàm nhân, không gán tu vi người tu tiên|Ma Ngân Thủ, luyện thi với Dư Tử Đồng|Huyết Ma Chưởng / Cương Thi Triệu Hoán / Huyết Ma Đại Pháp / Đoạt Mệnh|Không: cả 4 tên tự thiết kế|https://rmji.wiki/vi/characters/doctor-mo/|
|7|Trương Thiết|Trắng|Thổ|Thất Huyền Môn; Võ giả Tượng Giáp Công tầng3 trước khi bị luyện thi|Tượng Giáp Công; thân thể về sau là Khúc Hồn|Thiết Đầu Công / Khiên Trợ / Bất Bại Kim Thân / Thiết Cốt|Không: cả 4 tên tự thiết kế|https://rmji.wiki/vi/characters/zhang-tie/|
|8|Lý Hoa Nguyên|Tím|Hoả|Hoàng Phong Cốc; Kết Đan|Chân Dương Quyết, Ngân Giáp Giác Mãng|Liệt Hoả Thuật / Hoả Liên Trấn Ma / Thiên Hoả Phần Dã / Hoả Đạo|Không: cả 4 tên tự thiết kế|https://rmji.wiki/vi/characters/li-huayuan/|
|9|Đại Diễn Thần Quân|Đỏ · Truyền Thuyết|Thổ|Thiên Trúc Giáo, tổ sư; Nguyên Anh hậu kỳ trước kia, hồn trong khôi lỗi|Sáng tạo Đại Diễn Quyết, thuật khôi lỗi|Càn Khôn Trận / Cửu Cung Trấn Trận / Đại Diễn Vạn Trận / Thần Niệm|Không: cả 4 tên tự thiết kế|https://rmji.wiki/vi/characters/monarch-soul-divergence/|
|10|Đề Hồn Thú|Vàng|Thủy|Linh thú của Viên Dao rồi Hàn Lập; Linh thú, về sau phi thăng Tiên Giới; không gán tầng người|Nuốt quỷ vật và hồn phách, ánh sáng nhiếp hồn|Đề Hồn Khiếu / Phệ Hồn / Phệ Hồn Đại Khiếu / Tịnh Hồn|Không: cả 4 tên tự thiết kế|https://rmji.wiki/vi/creatures/weeping-soul-beast/|
|11|Thực Kim Trùng|Vàng|Kim|Đàn linh trùng của Hàn Lập; Linh trùng tiến hóa bạc tới vàng; không gán cảnh giới người|Nuốt kim loại và linh khí, hóa trùng giáp|Kim Trùng Vũ / Trùng Giáp Hộ Chủ / Vạn Trùng Thực Kim / Thực Kim|Không: cả 4 tên tự thiết kế|https://rmji.wiki/vi/creatures/gold-devouring-beetles/|
|12|Lệ Phi Vũ|Xanh|Thổ|Thất Huyền Môn; Võ giả phàm nhân|Phong Lôi Đao Pháp, Trừu Tủy Hoàn|Phong Lôi Đao Pháp / Trừu Tủy Hoàn / Ngoại Nhận Phong Lôi / Bất Khuất|Phong Lôi Đao Pháp; Trừu Tủy Hoàn|https://rmji.wiki/vi/characters/li-feiyu/|
|13|Mặc Thải Hoàn|Trắng|Mộc|Mặc phủ, Gia Nguyên Thành; Phàm nhân, không linh căn|Oanh Hương Hoàn; không có pháp lực trong nguyên tác|Mặc Phủ Y Thuật / Oanh Hương Hoàn / Gia Nguyên Hương Ảnh / Phàm Tâm|Oanh Hương Hoàn|https://rmji.wiki/vi/characters/mo-caihuan/|
|14|Trần Xảo Thiến|Xanh|Kim|Hoàng Phong Cốc, Trần gia; Không nêu rõ trong sự kiện Việt Kinh; không kết đan|Phù bảo đỏ, pháp khí hình đĩa|Hồng Phù / Trần Gia Kiếm Khí / Xảo Ảnh Liên Phù / Đồng Môn|Không: cả 4 tên tự thiết kế|https://rmji.wiki/vi/characters/chen-qiaoqian/|
|15|Đổng Huyên Nhi|Xanh|Hoả|Hoàng Phong Cốc → Hợp Hoan Tông; Trúc Cơ → Kết Đan|Hóa Xuân Quyết, Hỏa Phượng Cân|Hóa Xuân Quyết / Hỏa Phượng Cân / Hoa Xuân Mê Trận / Huyền Mị|Hóa Xuân Quyết; Hỏa Phượng Cân|https://rmji.wiki/vi/characters/dong-xuaner/|
|16|Hồng Phất|Tím|Hoả|Hoàng Phong Cốc; Kết Đan|Trưởng lão mạnh; nguồn không đặt tên công pháp|Hồng Lăng Pháp Ấn / Hộ Tông Linh Thuẫn / Hồng Hà Diệt Tà / Trưởng Lão Uy|Không: cả 4 tên tự thiết kế|https://rmji.wiki/vi/characters/hong-fu/|
|17|Lôi Vạn Hạc|Tím|Kim|Hoàng Phong Cốc; Kết Đan|Linh căn lôi biến dị, công pháp lôi|Lôi Cầu / Điện Quang Hộ Thể / Vạn Hạc Kinh Lôi / Biến Dị Lôi Căn|Không: cả 4 tên tự thiết kế|https://rmji.wiki/vi/characters/lei-wanhe/|
|18|Lệnh Hồ Lão Tổ|Tím|Thổ|Hoàng Phong Cốc; Nguyên Anh trung kỳ về sau|Minh Dương Hoàn|Minh Dương Hoàn / Thiên Cốc Hộ Trận / Hồ Ảnh Quang Hoàn / Nguyên Anh Uy Áp|Minh Dương Hoàn|https://rmji.wiki/vi/characters/ancestor-linghu/|
|19|Hướng Chi Lễ|Vàng|Thổ|Hoàng Phong Cốc; ẩn tu Thiên Nam; Ẩn Luyện Khí, thực lực Hóa Thần|Phá Giới Phù, che giấu tu vi|Phá Giới Phù / Liễm Khí Hộ Tâm / Hóa Thần Trấn Thế / Ẩn Tu|Phá Giới Phù|https://rmji.wiki/vi/characters/xiang-zhili/|
|20|Tân Như Âm|Tím|Thổ|Trận pháp sư tại Nguyên Vũ Quốc; Tu vi không chốt trên hồ sơ; Long Ngâm Chi Thể|Điên Đảo Ngũ Hành Trận, tu sửa truyền tống trận|Điên Đảo Ngũ Hành Trận / Cổ Trận Dẫn Linh / Ngũ Hành Nghịch Chuyển / Long Ngâm Chi Thể|Điên Đảo Ngũ Hành Trận; Long Ngâm Chi Thể|https://rmji.wiki/vi/characters/xin-ruyin/|
|21|Tề Vân Tiêu|Trắng|Kim|Nhánh ngoài Tề gia, hậu duệ Thần Binh Môn; Luyện Khí tầng9|Luyện khí, Vân Tiêu Tâm Đắc, bộ pháp khí bố trận|Vân Tiêu Tâm Đắc / Luyện Khí Hộ Giáp / Ngũ Hành Khí Trận / Luyện Khí Sư|Vân Tiêu Tâm Đắc|https://rmji.wiki/vi/characters/qi-yunxiao/|
|22|Hạm Vân Chi|Xanh|Mộc|Linh Thú Sơn → Ngự Linh Tông; Kết Đan trung kỳ đại viên mãn về sau|Tiểu kiếm đen, khăn lụa vàng, ngự linh|Hắc Kiếm / Kim Cân Hộ Thân / Vạn Linh Hợp Kích / Ngự Linh|Không: cả 4 tên tự thiết kế|https://rmji.wiki/vi/characters/han-yunzhi/|
|23|Vương Thiền|Tím|Thủy|Quỷ Linh Môn; Trúc Cơ thời Yến Linh Bảo; Kết Đan về sau|Huyết Linh Đại Pháp, Thanh Âm Xoa, mặt nạ bạc|Huyết Linh Đại Pháp / Thanh Âm Xoa / Huyết Hải Phong Hồn / Quỷ Linh Thiếu Chủ|Huyết Linh Đại Pháp; Thanh Âm Xoa|https://rmji.wiki/vi/characters/wang-chan/|
|24|Yến Như Yên|Tím|Hoả|Yến gia, Quỷ Linh Môn; Nguyên Anh về sau|Thiên linh căn, Tử Vân Kỳ|Tử Vân Kỳ / Thiên Linh Hộ Tâm / Tử Vân Phong Giới / Thiên Linh Căn|Tử Vân Kỳ; Thiên Linh Căn|https://rmji.wiki/vi/characters/yan-ruyan/|
|25|Cực Âm Tổ Sư|Vàng|Thủy|Cực Âm Đảo, Nghịch Tinh Minh; Nguyên Anh sơ kỳ|Phụ Thân Đại Pháp, Thiên Đô Thi Hỏa|Thiên Đô Thi Hỏa / Phụ Thân Đại Pháp / Thiên Đô Thi Trận / Cực Âm|Thiên Đô Thi Hỏa; Phụ Thân Đại Pháp|https://rmji.wiki/vi/characters/zenith-yin/|
|26|Huyền Cốt Thượng Nhân|Tím|Thủy|Ma đạo Loạn Tinh Hải; sư phụ cũ Cực Âm; Tán Nguyên Anh thành Huyền Hồn Chi Thể|Kim Lôi Trúc tiễn, Huyền Hồn Luyện Yêu Đại Pháp|Kim Lôi Trúc Tiễn / Huyền Hồn Luyện Yêu / Tu La U Diễm / Huyền Hồn Chi Thể|Kim Lôi Trúc Tiễn; Huyền Hồn Luyện Yêu; Huyền Hồn Chi Thể|https://rmji.wiki/vi/characters/bone-sage/|
|27|Man Hồ Tử|Tím|Thổ|Ma đạo Loạn Tinh Hải; Nguyên Anh trung kỳ|Thác Thiên Ma Công, Hoàng Lân Giáp|Thác Thiên Ma Công / Hoàng Lân Giáp / Thác Thiên Chấn Địa / Man Lực|Thác Thiên Ma Công; Hoàng Lân Giáp|https://rmji.wiki/vi/characters/man-huzi/|
|28|Ô Sửu|Xanh|Thủy|Thiếu đảo chủ Cực Âm Đảo; Kết Đan sơ kỳ khi xuất hiện|Huyền Âm Đại Pháp, tiểu kiếm đen|Huyền Âm Đại Pháp / Hắc Kiếm Âm Sát / Cực Âm Kiếm Vực / Âm Khí|Huyền Âm Đại Pháp|https://rmji.wiki/vi/characters/wu-chou/|
|29|Lăng Ngọc Linh|Tím|Kim|Tinh Cung; Nguyên Anh → Hóa Thần|Cung chủ Tinh Cung; xe thú, cơ duyên Nguyên Từ Thần Quang|Tinh Quang Pháp Lệnh / Tinh Cung Hộ Trận / Tinh Hải Quang Luân / Thiếu Cung Chủ|Không: cả 4 tên tự thiết kế|https://rmji.wiki/vi/characters/ling-yuling/|
|30|Nghiên Lệ|Vàng|Thủy|Tán tu Loạn Tinh Hải → môn hạ Thanh Nguyên Tử; Hóa Thần → Luyện Hư|Âm Dương Luân Hồi Quyết, quạt đen|Âm Dương Luân Hồi Quyết / Hắc Phiến U Phong / U Minh Luân Hồi / Quỷ Tu Đồng Tâm|Âm Dương Luân Hồi Quyết|https://rmji.wiki/vi/characters/yan-li/|
|31|Văn Tư Nguyệt|Xanh|Mộc|Diệu Âm Môn; Trúc Cơ → Kết Đan|Tu sĩ Diệu Âm; hồ sơ không nêu bộ chiêu riêng|Diệu Âm Dưỡng Linh / Nguyệt Khúc Hộ Thân / Tinh Hải Hòa Ca / Dư Âm|Không: cả 4 tên tự thiết kế|https://rmji.wiki/vi/characters/wen-siyue/|
|32|Mai Ngưng|Xanh|Mộc|Tán tu Loạn Tinh Hải; Trúc Cơ trung kỳ ở Thiên Nam|Thông Ngọc Phượng Tủy Chi Thể, Thông Linh Khí|Thông Linh Khí / Ngọc Tủy Dưỡng Tâm / Phượng Tủy Linh Triều / Thông Ngọc Phượng Tủy|Thông Linh Khí|https://rmji.wiki/vi/characters/mei-ning/|
|33|Mộ Phái Linh|Xanh|Mộc|Lạc Vân Tông, Mộ gia; Kết Đan hậu kỳ về sau|Luyện đan, dược viên, Linh Tâm Bội|Linh Đan Dưỡng Nguyên / Linh Tâm Bội / Dược Hương Linh Vũ / Đan Tâm|Linh Tâm Bội|https://rmji.wiki/vi/characters/mu-peiling/|
|34|Trình Thiên Khôn|Xanh|Thổ|Lạc Vân Tông; Nguyên Anh|Trưởng lão tóc bạc; không đặt tên công pháp trên hồ sơ|Lạc Vân Chưởng / Hộ Tông Linh Trận / Thiên Khôn Trấn Nhạc / Lão Thành|Không: cả 4 tên tự thiết kế|https://rmji.wiki/vi/characters/cheng-tiankun/|
|35|Lữ Lạc|Xanh|Mộc|Lạc Vân Tông; Nguyên Anh|Khôi lỗi Nguyên Anh do Hàn Lập giao phó|Lạc Vân Kiếm Khí / Khôi Lỗi Hộ Tông / Vân Hải Kiếm Trận / Đồng Tông|Không: cả 4 tên tự thiết kế|https://rmji.wiki/vi/characters/lu-luo/|
|36|Ngụy Vô Nhai|Vàng|Mộc|Hóa Ý Môn, Cửu Quốc Minh; Nguyên Anh hậu kỳ|Sở trường độc công|Vô Nhai Độc Chưởng / Bích Độc Xâm Mạch / Vạn Độc Vô Nhai / Độc Đạo|Không: cả 4 tên tự thiết kế|https://rmji.wiki/vi/characters/wei-wuya/|
|37|Long Hàm|Tím|Kim|Loan Minh Tông, Thiên Đạo Minh; Nguyên Anh trung kỳ đỉnh phong|Song tu với Phượng Băng, chỉ huy chống Mộ Lan|Long Ngâm Kiếm / Song Tu Hộ Trận / Long Phượng Hợp Minh / Đồng Tâm Long Phượng|Không: cả 4 tên tự thiết kế|https://rmji.wiki/vi/characters/long-han/|
|38|Phượng Băng|Tím|Hoả|Loan Minh Tông, Thiên Đạo Minh; Nguyên Anh trung kỳ đỉnh phong|Hỏa Linh Bình, song tu với Long Hàm|Hỏa Linh Bình / Phượng Vũ Hộ Linh / Long Phượng Thiên Hỏa / Song Tu Đồng Tâm|Hỏa Linh Bình|https://rmji.wiki/vi/characters/feng-bing/|
|39|Băng Phượng|Vàng|Thủy|Băng Uyên Đảo, Băng Hải; Yêu thú cấp10 → Hóa Thần → Luyện Hư|Băng hàn và không gian, Động Thiên Chu|Hàn Phượng Linh Vũ / Động Thiên Chu / Băng Hải Phượng Minh / Băng Phượng Huyết Mạch|Động Thiên Chu|https://rmji.wiki/vi/characters/ice-phoenix/|
|40|Bảo Hoa|Vàng|Mộc|Một trong ba thủy tổ Ma tộc; Đại Thừa|Đóa hoa hồng khổng lồ, sức mạnh thánh tổ|Bảo Hoa Linh Vực / Hồng Hoa Hộ Thể / Nhất Hoa Nhất Giới / Thủy Tổ Chi Uy|Không: cả 4 tên tự thiết kế|https://rmji.wiki/vi/characters/bao-hua/|
|41|Thanh Nguyên Tử|Vàng|Kim|Phi thăng nhân tộc, Minh Hà Chi Địa; Đại Thừa|Thanh Nguyên Kiếm Quyết, Thanh Bàn Kiếm Trận|Thanh Nguyên Kiếm Quyết / Thanh Bàn Kiếm Trận / Thanh Nguyên Vạn Kiếm / Kiếm Đạo Tông Sư|Thanh Nguyên Kiếm Quyết; Thanh Bàn Kiếm Trận|https://rmji.wiki/vi/characters/qing-yuanzi/|
|42|Giải Đạo Nhân|Vàng|Kim|Hoàng Kim Thánh Giải; khế ước Hàn Lập; Khôi lỗi, chiến lực cỡ Đại Thừa|Lôi điện, pháp tắc chi lực, không chịu thần thức công kích|Hoàng Kim Lôi Kích / Thánh Giải Kim Giáp / Pháp Tắc Kinh Lôi / Khôi Lỗi Chi Thân|Không: cả 4 tên tự thiết kế|https://rmji.wiki/vi/characters/daoist-xie/|
|43|Kim Quang Thượng Nhân|Trắng|Kim|Kim Quang Quán; được Dã Lang Bang thuê; Tu sĩ Luyện Khí bậc thấp; nguồn không chốt tầng|Phù kim quang hộ thể, phù kiếm xám|Kim Quang Phù / Phù Kiếm / Kim Quang Kiếm Ấn / Hộ Thể|Không: cả 4 tên tự thiết kế|https://rmji.wiki/vi/characters/monk-golden-light/|
|44|Dư Tử Đồng|Trắng|Mộc|Gia tộc tu tiên, đồng mưu Mặc đại phu; Trường Xuân Công tầng7; còn nguyên thần|Đoạt xá, truyền công pháp luyện thi|Trường Xuân Công / Nguyên Thần Đoạt Xá / Luyện Thi U Hồn / Tàn Hồn|Trường Xuân Công|https://rmji.wiki/vi/characters/yu-zitong/|
|45|Vạn Tiểu Sơn|Trắng|Thổ|Vạn gia ở Khô Nhai Sơn; Thiếu niên tu tiên; hồ sơ không nêu cảnh giới|Dẫn đường Thái Nam; áo tím trong phim, trắng trong truyện|Thái Nam Dẫn Lộ / Vạn Gia Linh Phù / Sơn Lộ Hộ Linh / Nhiệt Tâm|Không: cả 4 tên tự thiết kế|https://rmji.wiki/vi/characters/wan-xiaoshan/|
|46|Hàn Lập - Niên Thiếu|Tím|Mộc|Thất Huyền Môn, Thần Thủ Cốc; Luyện Khí giai đoạn Trường Xuân Công|Trường Xuân Công, y dược và độc giai đoạn đầu|Trường Xuân Công / Dược Độc Thần Thủ / Thanh Dược Hồi Nguyên / Dược Tâm Kháng Độc|Trường Xuân Công|https://rmji.wiki/vi/characters/han-li/|
|47|Nam Cung Uyển - Niên Thiếu|Tím|Mộc|Yểm Nguyệt Tông; biến thể tuổi trẻ do game thiết kế; Không phải dòng thời gian canon riêng; chỉ là ngoại hình trẻ|Tuổi trẻ gợi Tố Nữ Luân Hồi Công; bộ hỗ trợ tự thiết kế|Nguyệt Hoa Sơ Chiếu / Linh Hoa Hộ Tâm / Trăng Non Dưỡng Linh / Thanh Tâm|Không: cả 4 tên tự thiết kế|https://rmji.wiki/vi/characters/nangong-wan/|

## 8. Nguồn từng chân dung đang hiển thị

|Thẻ|File nội bộ đang dùng|Nguồn và xử lý|
|---|---|---|
|Hàn Lập|assets/han-lap-half-body.jpg|https://map.selfmate.cn/people/hanli/ — poster 3D có thân và tay: https://map.selfmate.cn/assets/hanli-2-C-BQ6klD.webp|
|Nam Cung Uyển|assets/nam-cung-uyen-half-body.jpg|https://rmji.fandom.com/wiki/Nangong_Wan — gallery 3D TV Series: https://static.wikia.nocookie.net/rmji/images/c/cb/Nangong-wan-3d-tv-02.png/revision/latest?cb=20200825020653|
|Ngân Nguyệt|Chưa gắn ảnh đủ thân|Ảnh mặt gốc https://map.selfmate.cn/assets/yinyue-ClOYslTs.webp chỉ làm tham chiếu; chờ ảnh mở rộng giữ nguyên nhận diện, chưa gắn bản khác mặt.|
|Tử Linh|Chưa gắn ảnh đủ thân|Chờ checkpoint duyệt nhóm ưu tiên trước khi quét ảnh.|
|Viên Dao|Chưa gắn ảnh đủ thân|Chờ checkpoint duyệt nhóm ưu tiên trước khi quét ảnh.|
|Mặc Đại Phu|Chưa gắn ảnh đủ thân|Chờ checkpoint duyệt nhóm ưu tiên trước khi quét ảnh.|
|Trương Thiết|Chưa gắn ảnh đủ thân|Chờ checkpoint duyệt nhóm ưu tiên trước khi quét ảnh.|
|Lý Hoa Nguyên|Chưa gắn ảnh đủ thân|Chờ checkpoint duyệt nhóm ưu tiên trước khi quét ảnh.|
|Đại Diễn Thần Quân|assets/dai-dien-than-quan-half-body.jpg|ảnh do Boba tạo theo hướng thiết kế đã duyệt (không phải ảnh phim), xuất lại từ file gốc để giữ thân/tay/nền|
|Đề Hồn Thú|Chưa gắn ảnh đủ thân|Chờ checkpoint duyệt nhóm ưu tiên trước khi quét ảnh.|
|Thực Kim Trùng|Chưa gắn ảnh đủ thân|Chờ checkpoint duyệt nhóm ưu tiên trước khi quét ảnh.|
|Lệ Phi Vũ|Chưa gắn ảnh đủ thân|Chờ checkpoint duyệt nhóm ưu tiên trước khi quét ảnh.|
|Mặc Thải Hoàn|Chưa gắn ảnh đủ thân|Chờ checkpoint duyệt nhóm ưu tiên trước khi quét ảnh.|
|Trần Xảo Thiến|Chưa gắn ảnh đủ thân|Chờ checkpoint duyệt nhóm ưu tiên trước khi quét ảnh.|
|Đổng Huyên Nhi|Chưa gắn ảnh đủ thân|Chờ checkpoint duyệt nhóm ưu tiên trước khi quét ảnh.|
|Hồng Phất|Chưa gắn ảnh đủ thân|Chờ checkpoint duyệt nhóm ưu tiên trước khi quét ảnh.|
|Lôi Vạn Hạc|Chưa gắn ảnh đủ thân|Chờ checkpoint duyệt nhóm ưu tiên trước khi quét ảnh.|
|Lệnh Hồ Lão Tổ|Chưa gắn ảnh đủ thân|Chờ checkpoint duyệt nhóm ưu tiên trước khi quét ảnh.|
|Hướng Chi Lễ|Chưa gắn ảnh đủ thân|Chờ checkpoint duyệt nhóm ưu tiên trước khi quét ảnh.|
|Tân Như Âm|Chưa gắn ảnh đủ thân|Chờ checkpoint duyệt nhóm ưu tiên trước khi quét ảnh.|
|Tề Vân Tiêu|Chưa gắn ảnh đủ thân|Chờ checkpoint duyệt nhóm ưu tiên trước khi quét ảnh.|
|Hạm Vân Chi|Chưa gắn ảnh đủ thân|Chờ checkpoint duyệt nhóm ưu tiên trước khi quét ảnh.|
|Vương Thiền|Chưa gắn ảnh đủ thân|Chờ checkpoint duyệt nhóm ưu tiên trước khi quét ảnh.|
|Yến Như Yên|Chưa gắn ảnh đủ thân|Chờ checkpoint duyệt nhóm ưu tiên trước khi quét ảnh.|
|Cực Âm Tổ Sư|Chưa gắn ảnh đủ thân|Chờ checkpoint duyệt nhóm ưu tiên trước khi quét ảnh.|
|Huyền Cốt Thượng Nhân|Chưa gắn ảnh đủ thân|Chờ checkpoint duyệt nhóm ưu tiên trước khi quét ảnh.|
|Man Hồ Tử|Chưa gắn ảnh đủ thân|Chờ checkpoint duyệt nhóm ưu tiên trước khi quét ảnh.|
|Ô Sửu|Chưa gắn ảnh đủ thân|Chờ checkpoint duyệt nhóm ưu tiên trước khi quét ảnh.|
|Lăng Ngọc Linh|Chưa gắn ảnh đủ thân|Chờ checkpoint duyệt nhóm ưu tiên trước khi quét ảnh.|
|Nghiên Lệ|Chưa gắn ảnh đủ thân|Chờ checkpoint duyệt nhóm ưu tiên trước khi quét ảnh.|
|Văn Tư Nguyệt|Chưa gắn ảnh đủ thân|Chờ checkpoint duyệt nhóm ưu tiên trước khi quét ảnh.|
|Mai Ngưng|Chưa gắn ảnh đủ thân|Chờ checkpoint duyệt nhóm ưu tiên trước khi quét ảnh.|
|Mộ Phái Linh|Chưa gắn ảnh đủ thân|Chờ checkpoint duyệt nhóm ưu tiên trước khi quét ảnh.|
|Trình Thiên Khôn|Chưa gắn ảnh đủ thân|Chờ checkpoint duyệt nhóm ưu tiên trước khi quét ảnh.|
|Lữ Lạc|Chưa gắn ảnh đủ thân|Chờ checkpoint duyệt nhóm ưu tiên trước khi quét ảnh.|
|Ngụy Vô Nhai|Chưa gắn ảnh đủ thân|Chờ checkpoint duyệt nhóm ưu tiên trước khi quét ảnh.|
|Long Hàm|Chưa gắn ảnh đủ thân|Chờ checkpoint duyệt nhóm ưu tiên trước khi quét ảnh.|
|Phượng Băng|Chưa gắn ảnh đủ thân|Chờ checkpoint duyệt nhóm ưu tiên trước khi quét ảnh.|
|Băng Phượng|Chưa gắn ảnh đủ thân|Chờ checkpoint duyệt nhóm ưu tiên trước khi quét ảnh.|
|Bảo Hoa|Chưa gắn ảnh đủ thân|Chờ checkpoint duyệt nhóm ưu tiên trước khi quét ảnh.|
|Thanh Nguyên Tử|Chưa gắn ảnh đủ thân|Chờ checkpoint duyệt nhóm ưu tiên trước khi quét ảnh.|
|Giải Đạo Nhân|Chưa gắn ảnh đủ thân|Chờ checkpoint duyệt nhóm ưu tiên trước khi quét ảnh.|
|Kim Quang Thượng Nhân|Chưa gắn ảnh đủ thân|Chờ checkpoint duyệt nhóm ưu tiên trước khi quét ảnh.|
|Dư Tử Đồng|Chưa gắn ảnh đủ thân|Chờ checkpoint duyệt nhóm ưu tiên trước khi quét ảnh.|
|Vạn Tiểu Sơn|Chưa gắn ảnh đủ thân|Chờ checkpoint duyệt nhóm ưu tiên trước khi quét ảnh.|
|Hàn Lập - Niên Thiếu|Chưa gắn ảnh đủ thân|Ảnh mặt gốc https://rmji.fandom.com/wiki/Han_Li/Appearance chỉ làm tham chiếu; chờ ảnh mở rộng giữ nguyên nhận diện, chưa gắn bản khác mặt.|
|Nam Cung Uyển - Niên Thiếu|assets/nam-cung-uyen-nien-thieu-half-body.jpg|https://map.selfmate.cn/people/nangongwan/ — poster thiếu nữ có thân/tay: https://map.selfmate.cn/assets/nangongwan-0-ta2jBuj2.webp|

Bốn ảnh hoạt động mới đều JPEG360×492,24–75KB, giữ nguồn nền, xuất tỷ lệ ô thẻ. Không dùng cách crop tâm phóng mặt cũ. Poster có chữ/logo nguồn được giữ, không coi là hình tự sáng tác. Hai ảnh mở rộng chưa chốt không có trong mapping PHOTO.

## 9. Tài nguyên repo được phép đọc

Đã kiểm kê READ-ONLY https://github.com/wiisaymem/tu-tien-cuon-ngang tại snapshot edd9c62d442b402931d9a8aa426ef95c18e277e1: assets/items có tinh-thach.png, sach-ky-nang.png, linh-duoc.png; assets/ui có ui_split.png, Interface.png và icon; assets/nen nền parallax; assets/quai quái; assets/skills và assets/vfx/pvfx/1 các sprite kiếm/lửa/băng/độc/hồi phục; terrain/props. Ba ứng viên đã xem: tinh-thach, sach-ky-nang, ui_split. CHƯA sao chép file nào từ repo này vào game; icon hiện dùng ký tự/Canvas, quái và VFX tự vẽ. Không sửa, commit, tạo nhánh hoặc đổi cài đặt repo nguồn. Quyền cho phép dùng không đồng nghĩa đã dùng; khi nhập sẽ bổ sung đường dẫn và vị trí sử dụng chính xác.

## 10. Save và kiểm thử

localStorage key pn-dau-phap-v1. Ghi sau trận, nâng cấp, đội hình, triệu hồi/quà. Save cũ mở rộng47 bản ghi và nhận hai thẻ tuổi trẻ nhưng giữ đội đang chọn. Chỉ lưu thiết bị, chưa cloud/account.

02/12/2026: bản Pages47 chạy QA trong viewport browser390×844 PASS16 ải/47 tuyệt kỹ; home/map/team/collection/summon/detail/battle không tràn trang,47 ô sưu tập,3 nút nâng cấp trong detail, không nút chiêu/AUTO trong trận. Đây là viewport điện thoại trong browser desktop, chưa phải thiết bị cảm ứng vật lý. Đã chơi trận thật tớiải3 với5 thẻ và nhận Tử Linh. Đã chỉnh đội thật thành6 thẻ [Hàn Lập, Trương Thiết, Nam Cung Uyển, hai thẻ Niên Thiếu, Tử Linh], thắng ải4 đạt3★. Save trước/sau tải lại trang bằng JSON bằng nhau (đội6, tiến độ3ải trước trận4). Trong trận6 thẻ, viewport390×844 không tràn trang, không nút chiêu/AUTO.

Bản cục bộ và Pages thật1366×633 sau sửa AI và Khí Thế: PASS16 ải,47 tuyệt kỹ,2 đột phá bằng tài nguyên chiến dịch. Fixture bổ sung141 lần dùng kỹ năng (K1/K2/tuyệt kỹ của47 thẻ) đều tạo thay đổi trạng thái; kiểm riêng đánh cột đúng3 cột, giải cả suy nhược, khắc hệ+25%, miễn khống chế có khóa sao, boss Mặc triệu hồi/hút máu. Sửa tích Khí Thế mỗi hành động tấn công một nhịp, không nạp theo từng mục tiêu AOE; tuyệt kỹ không tự nạp lại từ chính sát thương. Đây là fixture cô lập, không khẳng định đã xem chậm mọi hiệu ứng hoặc đủ ảnh.

QA kiểm summon10/trừ1000, không tiêu âm, cap5, nội tại, localStorage ghi/đọc; phục hồi save trước QA. canvasInitialization chỉ xác nhận tạo canvas, không xác nhận ảnh. allSkillEffects là kiểm hiệu ứng trạng thái, không thay cho kiểm chi tiết mọi nội tại/độ đẹp VFX. Save reload thật đã xác minh như trên; kiểm ảnh/màn hình bản cuối còn tiếp tục. Bốn ảnh đủ thân đã chụp trực tiếp trong #art; hai ảnh mở rộng sửa mặt còn chờ, chưa quét41 chân dung tiếp theo.

## 11. Giai đoạn và lát sau

(a) Core11 đã commit và báo link thử, SHA f6bd2902c3474b709da79c1df0ad6afaf4859b96. (b) Phẩm chất/5 sao/triệu hồi đã commit. (c) Roster45+2 và nguồn đã tích hợp; ảnh/kiểm thử cuối còn tiếp tục. Các bản sửa giữ nguyên repo mới.

Chưa có Firebase, đăng nhập, cloud save, chat thế giới, bảng xếp hạng, PvP; chưa thêm chương sau16, thẻ mới sau47, sự kiện hằng ngày/lịch máy chủ. Quà khai mở hiện là một lần. Không mô phỏng là tính năng online đã hoạt động.

## 12. Bố cục hai phe và chuyển động thẻ

Phe địch ở trên, phe ta ở dưới; mỗi bên tối đa6 thẻ trong khung điện thoại. Đòn đơn bay tới mục tiêu, chiêu cả sóng bay ra giữa, hỗ trợ bay tới đồng đội; trở về ô gốc sau đòn. Vệt sáng theo hệ, VFX và số sát thương tại mục tiêu, recoil lật nhẹ khi nhận hiệu ứng. Chặn tâm đích theo kích thước thẻ bay để không cắt ở mép arena. Thời gian toàn hành trình x1/x2/x3 lần lượt900/450/300ms. Không có nút kỹ năng trong trận.

Kiểm browser bản sửa: fixture6v6 viewport390×844 lấy71 mẫu chuyển động,0 mẫu ra ngoài arena; desktop1366×633 lấy49 mẫu,0 ra ngoài. Quan sát đủ single/support/area và ba thời gian900/450/300ms bằng Web Animations API; ảnh chụp engine có hai phe. Fixture mở ải15 tạm trong bộ nhớ, đã khôi phục localStorage nguyên trạng sau test. Pages bản trước sửa clamp chạy QA390×844 PASS16ải/47tuyệt kỹ; clamp mới kiểm ở fixture, không coi là toàn bộ thử trên thiết bị cảm ứng thật. Hai ảnh ghép vòng2 vẫn chưa đạt mép tóc/cổ, chưa nhập game; đã báo PNG và soi200%, chờ xử lý nối bằng công cụ khác. Checkpoint41 chân dung giữ nguyên.
