# Quy trình chơi thử

A: cùng scenario/revision/seed/state machine cố định, nhiều người thật; kiểm tra lựa chọn. B: cùng pack, AI tạo hành trình độc lập; tìm ý tưởng. C: AI mô phỏng người chơi, đánh dấu dữ liệu tổng hợp, không đánh đồng người thật.

Trước phiên: session ID ngẫu nhiên, consent chia sẻ log mặc định false (không cần hỏi để được chơi), human/AI, model nếu biết, phiên bản pack, scenario, revision, seed, mode, điều kiện. Không thu dữ liệu cá nhân hoặc lịch sử ngoài phạm vi chơi thử. Nếu AI dẫn khác nhau là biến gây nhiễu; mode A cần luật và replay cố định.

Mỗi lượt ghi danh sách lựa chọn thật sự đã hiện, input nguyên văn, hệ quả, state trước/sau, mốc thời gian game, feedback tự phát và lỗi. Không đoán cảm xúc, động cơ bỏ qua. Không hiện biên bản phân tích trong lúc chơi. Ghi số lượt/thời lượng tới combat, idle, thuật pháp đầu; chưa đạt dùng null. Ghi số lần sửa continuity, lựa chọn ngoài danh sách, sự kiện bỏ qua, NPC chủ động tiếp cận, điểm dừng và khảo sát nếu có.

Khi export, tạo SESSION_LOG.json, PLAYTEST_REPORT.md, checkpoint không spoiler; hồ sơ ẩn riêng nếu có. Đánh dấu chênh GDD, asset và chi phí tương đối, nội dung ứng viên. Chỉ Owner duyệt canon. Không tự tải log lên repo nếu chưa có đồng ý.

## Tiếp nhận công khai

Tuân AI/SUBMISSION_GUIDE.md. /export chỉ xuất tại chỗ. /submit tạo bản xem trước đã lọc; chỉ gửi Issue khi có xác nhận rõ ràng nội dung và đích công khai. Thiếu công cụ ghi thì người chơi tự gửi. Không suy diễn consent từ việc chơi hoặc /export. Không nhập canon tự động.
