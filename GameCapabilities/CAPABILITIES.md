# Khả năng thể hiện

Nguồn: GDD mục 15, R16 milestone delivery report tại Source/R16/Docs/r16. R16 được báo cáo BUILD_VERIFIED nhưng chưa MANUAL_PLAYTESTED/OWNER_ACCEPTED toàn bộ; không dùng báo cáo này để chứng nhận build R5.8 hoặc 2.5D hiện tại. Chưa kiểm kê runtime/asset mới.

| Hạng mục | Trạng thái bằng chứng | Cách thể hiện |
|---|---|---|
| Chiến đấu/di chuyển ngang, camera, nền, map node, save | R16 baseline; tra GDD và báo cáo | Sử dụng loop hiện có |
| Mở linh khí, Võ Tu/Tu Sĩ, offline 12h | R16 báo cáo build verified | Mở theo kỳ ngộ, không hiển thị từ đầu |
| Nhân quả, tin đồn, đồng hành, bí cảnh | R16 báo cáo nối dây runtime; nội dung mẫu PROVISIONAL | Hội thoại + lựa chọn + state |
| Chân dung VN, HUD tuần tự, phong cách thủy mặc | GDD/thiết kế | Nền + chân dung + thoại; không giả định asset đủ |
| Rèn/sửa, giao dịch bí thuật, túi 60 ô | DEC-133/134; cần xác minh build đích | Dùng quy tắc thiết kế, không khẳng định đã chạy |
| Kinh mạch, linh thú, tông môn mở rộng | DESIGN-FIRST/ROADMAP | Không bắt buộc gameplay hiện tại |
| Mặt phẳng chiến trường 3D, bộ ảnh hero/biểu cảm R5.8 | UNKNOWN | Không mặc định sẵn |
| Thế giới mở 3D, hệ sinh thái tổng quát, đói khát | EXPERIMENT / ngoài mặc định | Dùng sự kiện dữ liệu thay thế |

Mỗi phân cảnh ghi asset tái sử dụng/mới, cơ chế cần thiết, phương án tối giản, chi phí tương đối thấp/vừa/cao; không tự đoán giờ công. Ưu tiên node hiện có, nền thủy mặc, chân dung, VFX/SFX, sprite chiến đấu ngang hoặc mặt phẳng 2.5D nếu đã xác minh. Không yêu cầu một map mới cho mỗi hành động.
