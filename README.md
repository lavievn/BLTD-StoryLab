# Bách Luyện Tiên Đồ — StoryLab

Phòng nghiên cứu công khai cốt truyện, kỳ ngộ và hành vi người chơi của dự án Idle RPG tu tiên. Không chứa mã nguồn Unity; nội dung mới không mặc nhiên thành chính sử.

## Chọn bộ tài liệu

- **[Lite — khuyến nghị cho Free/Go hoặc AI hạn chế](Lite/README.md):** chỉ một [tệp PLAY.md](Lite/PLAY.md) để bắt đầu, có thể đính kèm hoặc dán nguyên văn không cần web. [Prompt ngắn Lite](Lite/PLAYER_PROMPT.md).
- **Full:** toàn bộ tài liệu nguồn và đặc tả, dành cho AI đọc đủ dữ liệu. Hai bộ cùng quy luật; ghi profile và phiên bản trong báo cáo.

## Chơi thử với AI của bạn (Full)

1. Sao chép [prompt khởi tạo](AI/PLAYER_PROMPT.md) vào một cuộc trò chuyện mới.
2. AI đọc [START_HERE](START_HERE.md), [VERSION](VERSION.json) và tài liệu được chỉ định. Nếu AI không đọc được web, tải [ZIP tài liệu](https://github.com/lavievn/BLTD-StoryLab/archive/refs/heads/main.zip), giải nén và đính kèm tệp bắt buộc.
3. Chơi tự nhiên, không cần biết GDD trước.
4. Dùng /export để nhận báo cáo; /submit để chuẩn bị gửi kết quả nếu muốn. [Gửi Issue chơi thử](https://github.com/lavievn/BLTD-StoryLab/issues/new/choose).

## Chế độ

A: kịch bản cố định, nhiều người chơi. B: hành trình độc lập cùng quy luật (mặc định). C: AI mô phỏng người chơi, không phải dữ liệu người thật.

## Nguồn và phạm vi

- [Quy tắc cốt lõi](Canon/CORE_RULES.md)
- [Khả năng sản xuất](GameCapabilities/CAPABILITIES.md)
- [Quy trình chơi thử](AI/PLAYTEST_PROTOCOL.md)
- [Gửi báo cáo](AI/SUBMISSION_GUIDE.md)

Nguồn R16: commit 66b25416c89e314eb9aa0517aba528a7bdfc1ce3. GDD hợp nhất chưa OWNER_ACCEPTED toàn bộ. Không đồng nhất tài liệu với runtime R5.8/2.5D chưa audit. Source có thể chứa spoiler; người chơi không nên tự đọc nếu muốn giữ bất ngờ.

## Quyền và riêng tư

Repo công khai; người có tài khoản GitHub có thể mở Issue khi được GitHub cho phép. AI chỉ ghi qua công cụ được xác thực của người dùng. Không cần cấp quyền ghi main cho người chơi. Không yêu cầu token hoặc quyền vào IdleGame. Issue, bình luận và username đăng đều công khai; chỉ gửi dữ liệu khi người chơi đồng ý rõ ràng. Owner duyệt trước khi nhập canon, không tự đồng bộ ngược.

Phiên bản: 0.3-public-playtest.
