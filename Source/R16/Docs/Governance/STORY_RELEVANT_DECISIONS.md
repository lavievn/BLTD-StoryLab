# Trích quyết định liên quan đến StoryLab

Trích nguyên văn các mục được chọn từ 10_DECISION_LOG.md, commit 66b25416c89e314eb9aa0517aba528a7bdfc1ce3. Không phải toàn bộ nhật ký. Các nội dung provisional giữ nguyên trạng thái.

## BLTD-DEC-120 · CONFIRMED · 09/12/2026

Chủ dự án xác nhận D1: *"Vì sau này sẽ random xuất thân, nên hiện tại random luôn về tên địa điểm cũng được."*

- **Quy tắc:** Cho phép random **tên hiển thị (display name)** của làng/địa điểm khởi đầu theo xuất thân từ catalog hợp lệ.
- **Ranh giới bảo toàn:** Tách biệt hoàn toàn tên hiển thị với định danh dữ liệu theo `BLTD-DEC-100` — **không phá vỡ** ID node bản đồ canonical (`TL-16`, `TL-17`…), quest ID hay tương thích Save/Load (`BLTD-DEC-111`). Giữ nguyên xuất thân **Hàn Vụ** trong danh sách xuất thân chính thức (`BLTD-DEC-077`, `BLTD-DEC-082`) và bảo toàn giá trị trải nghiệm Vertical Slice (`OPEN-03`, `SLICE-001`).


## BLTD-DEC-121 · CONFIRMED · 09/12/2026

Chủ dự án xác nhận D2: *"Exp của tu sĩ là linh khí, exp của võ si, luyện khí sĩ là exp/cấp độ thông thường, mình nghĩ trước tiên nhân vật là người bình thường, chưa tu luyện gì, sẽ không có cột linh khí, chỉ sau khi có kỳ ngộ, lựa chọn tu tiên mới biết cách hít thở, hấp thụ linh khí"*; *"Offline tăng cả hai"*; *"Dựa theo logic bên trên."*

- **Chuẩn hóa thuật ngữ theo GDD (không tạo thêm class mới):** Giữ đúng hệ 2 đạo lộ song hành đã chốt trong GDD (`HIST-004`, `CULT-002`, `Q-R02-03`, `BLTD-DEC-067`) là **`Tu Sĩ`** và **`Võ Tu`**, khởi đầu từ trạng thái **`Phàm Nhân`** (`realm_mortal`). Không tách thêm class riêng cho *"võ sĩ"* hay *"luyện khí sĩ"* (ánh xạ *"võ sĩ"* vào nhánh **`Võ Tu`** và tiến trình chiến đấu thông thường; *"luyện khí sĩ"* không là đạo lộ thứ 3).
- **Khởi đầu & Mở khóa cột Linh khí:** Nhân vật khởi đầu là **`Phàm Nhân`** chưa tu luyện nên **chưa hiển thị và chưa có cột Linh khí** (khớp `PRES-001` Progressive HUD). Chỉ sau khi gặp kỳ ngộ và chủ động lựa chọn bước vào con đường tu tiên (**`Tu Sĩ`**), nhân vật mới học cách hít thở, hấp thụ Linh khí và mở cột Linh khí.
- **Phân tách nguồn tiến trình:** Tiến trình của **`Tu Sĩ`** là **Linh khí** (hấp thụ và luyện hóa); tiến trình của nhánh **`Võ Tu`** và chiến đấu thông thường dùng **EXP / cấp độ thông thường**. Không dùng một pool EXP chung cho hai đường.
- **Tiến triển Offline (cập nhật `BLTD-DEC-003` và đồng bộ `WORLD-038` / `JOUR-003`):** Khi tắt game, thế giới/NPC/biến cố/cốt truyện vẫn dừng hẳn và không sinh loot hay mô phỏng chiến đấu offline; khi mở lại game, thưởng tích lũy cơ bản **tăng cả hai** (Linh khí cho `Tu Sĩ` chỉ khi đã mở hấp thụ Linh khí + EXP/cấp độ thông thường; tuyệt đối không tự mở tu tiên hoặc cấp Linh khí cho Phàm Nhân chưa học hấp thụ), giữ pilot trần 12h và tính theo `lastClearedMapId`.
- **4 ca biên `ExperienceReserve`:** Suy ra theo hai đường độc lập, không giam hoặc nhân đôi tiến trình, không reset reserve khi mở đường thứ hai; các mức trần số cụ thể giữ ở cấu hình `PROVISIONAL` có kiểm thử, không tự nâng `CONFIRMED`.


## BLTD-DEC-122 · CONFIRMED · 09/12/2026

Chủ dự án xác nhận D3 (`OK`): chốt quy tắc cho nhóm **bình hồi phục cơ bản** (basic recovery potions).

- **Hiệu ứng:** Hồi **20% trong 10 giây** (hồi dần theo thời gian, **không cộng dồn / non-stacking**).
- **Hồi chiêu:** Dùng chung thời gian hồi chiêu **10 giây** (`shared 10s cooldown`).
- **Phạm vi áp dụng:** Áp dụng đồng nhất cho cả **dùng tay (manual)** và **tự dùng (auto)**. Tiếp tục tuân thủ luật ghi tiêu hao trước khi áp hiệu ứng (`BLTD-DEC-034`, `BLTD-DEC-035`), luật không gán trùng nhóm tác dụng vào nhiều ô dùng nhanh (`BLTD-DEC-074`) và khóa dùng tay trong Thiên Kiếp (`BLTD-DEC-092`).


## BLTD-DEC-123 · CONFIRMED · 09/12/2026

Chủ dự án xác nhận D4 (`OK`): khóa cổng phê duyệt mockup UI trước khi chốt Art Bible hoặc sản xuất hàng loạt.

- **Cổng bắt buộc:** Chờ chủ dự án duyệt trực tiếp các phương án **mockup UI** gồm **Character Profile**, **Inventory** và **Trading 4×4** trước khi phê duyệt **Art Bible** chính thức hoặc triển khai hàng loạt (**bulk rollout**).
- **Tuân thủ Asset Governance:** Tiếp tục giữ quy chuẩn tài nguyên, provenance và chống đánh tráo nghiệm thu tại `BLTD-DEC-105` → `109` và `BLTD-DEC-119`.


## BLTD-DEC-124 · CONFIRMED · 09/12/2026

Chủ dự án xác nhận D5 (`OK`): tách rạch ròi nội dung thế giới với dữ liệu cân bằng và xây dựng bộ nội dung Vertical Slice tạm.

- **Tách lớp dữ liệu:** Tách nội dung thế giới (world content) khỏi bảng thông số cân bằng (balance tables) theo `BLTD-DEC-102`.
- **Bộ Vertical Slice tạm:** Xây dựng trọn bộ mẫu cho Slice gồm **3 xuất thân, 3 kỳ ngộ, 5 tin đồn, 3 tình báo và các bảng cân bằng**, bắt buộc gắn nhãn **`PROVISIONAL`** rõ ràng.
- **Ranh giới phân quyền Cấp D:** AI tuyệt đối **không tự nâng** nội dung/bảng số `PROVISIONAL` thành `CONFIRMED` hoặc đưa thẳng vào pool production khi chưa có phê duyệt của chủ dự án (`02_AI_AUTHORITY.md`, `BLTD-DEC-103`, `BLTD-DEC-104`).


## BLTD-DEC-125 · CONFIRMED · 09/12/2026

Chủ dự án xác nhận D6 (`OK`): chốt thứ tự ưu tiên cho lộ trình các tính năng mở rộng sau lõi Vertical Slice.

- **Ưu tiên Cao (High):** Tông môn / Thế lực (**Sect/Factions**) và Thu thập tài nguyên (**Gathering**).
- **Ưu tiên Trung bình (Medium):** Phân rã trang bị (**Equipment Disassembly** — phù hợp định hướng `BLTD-DEC-071`).
- **Thiết kế trước (Design-first):** Kinh mạch / Đan điền (**Meridian/Dantian**) và Linh thú (**Spirit Beast**) — lập đặc tả thiết kế trình duyệt trước khi triển khai mã.
- **Ưu tiên Thấp (Low):** Lưu đám mây (**Cloud Save**).
- **Tiếp tục hoãn (Deferred):** Luân Hồi / Chơi lại nâng cao (**Reincarnation / NG+**) — giữ nguyên trạng thái hoãn theo `BLTD-DEC-081` và `OPEN-04`.


## BLTD-DEC-123-ADDENDUM · CONFIRMED (FOUR-THEME UI PRODUCTION APPROVED) · 10/12/2026

Chủ dự án đã duyệt cả 3 phương án UI Mockup (`Option A`, `Option B`, `Option C`) và nâng cấp D4 thành **`FOUR-THEME UI PRODUCTION APPROVED`**: phát triển đồng thời **4 UI Theme độc lập** cho người chơi tự chọn ngay trong gameplay qua nút chuyển tuần tự **`A → B → C → D → A`** (lưu cục bộ độc lập với slot save, chia sẻ 100% logic gameplay & không mất trạng thái khi chuyển):

- **Theme A:** Option A nguyên bản — Đồng cổ, cổ phong, giấy tuyên.
- **Theme B:** Option B nguyên bản — Huyền ngọc, nền tối, kim sắc.
- **Theme C:** Option C nguyên bản — Thanh trúc, giấy sáng, thủy mặc & chu sa.
- **Theme D:** A+ kết hợp ưu điểm của A, B và C (khung tối viền vàng mảnh + thẻ đọc giấy tuyên + điểm nhấn ngọc bích/chu sa).

Toàn bộ sprite khung/nút/tab/slot/thanh tiến trình được tách mô-đun (9-slice) và render chữ/số liệu động trong Unity; áp dụng thống nhất trên toàn bộ hệ thống UI (không để sót màn hình dùng giao diện R15 cũ). Nghiệm thu chất lượng hiển thị trong Unity vẫn thuộc Chủ dự án.


## Lô Quyết định D6-Q01 → D6-Q06 (Định hướng Canonical Design-First: Kinh Mạch / Đan Điền & Linh Thú) · 10/12/2026

**Nguồn:** Phê duyệt trực tiếp của chủ dự án ngày `10/12/2026` cho 6 câu hỏi định hướng `D6-Q01..D6-Q06` trong [R16_D6_ROADMAP_AND_SYSTEM_SPECS.md](../r16/R16_D6_ROADMAP_AND_SYSTEM_SPECS.md) (truy vết: AI Office task `e8776fb2`, baseline `c22fb1a7` / milestone `c1bbe498`, tiếp nối `BLTD-DEC-121` và `BLTD-DEC-125`).

**Ranh giới `PROVISIONAL` bắt buộc cho cả lô `126–131`:** Lô quyết định này chốt **định hướng thiết kế canonical (Cấp D)** cho Kinh Mạch / Đan Điền và Linh Thú. Toàn bộ thông số định lượng cụ thể — gồm số lượng huyệt vị (ví dụ 6–8 huyệt), ngưỡng mở khóa, tốc độ tiến triển, tỷ lệ % thất bại/rủi ro, cơ chế cho ăn/nuôi dưỡng chi tiết, đường cong sức mạnh, trần sở hữu (cap), chi phí tài nguyên và thời điểm mở khóa chính xác — **tiếp tục giữ trạng thái `PROVISIONAL` (chưa `CONFIRMED`)**.


## BLTD-DEC-126 · CONFIRMED (Định hướng D6-Q01) · 10/12/2026

Chủ dự án chọn **A — Sơ đồ kinh mạch** cho `D6-Q01` (AI Office task `e8776fb2`, baseline `c22fb1a7` / milestone `c1bbe498`).

- **Quy tắc:** Hệ thống Kinh Mạch được thể hiện theo **sơ đồ thân thể và dòng vận chuyển nội năng/khí mạch** (anatomical body & energy-flow diagram), tạo khác biệt thực sự về hướng tu luyện/vận khí thay vì biến thành cây kỹ năng cộng chỉ số rập khuôn (`stat-clone skill tree`).
- **Ranh giới `PROVISIONAL`:** Số lượng huyệt vị cụ thể (như mốc nháp `6–8 huyệt`), tên từng huyệt, cấu trúc nhánh vận khí chi tiết và thông số cộng thêm chưa khóa cứng (`PROVISIONAL`).


## BLTD-DEC-127 · CONFIRMED (Định hướng D6-Q02) · 10/12/2026

Chủ dự án chọn **C — Cùng cấu trúc, khác cách khai thác** cho `D6-Q02` (AI Office task `e8776fb2`, baseline `c22fb1a7` / milestone `c1bbe498`).

- **Quy tắc:** `Võ Tu` và `Tu Sĩ` **dùng chung cấu trúc sinh lý Kinh Mạch / Đan Điền**, nhưng **khác nhau ở phương thức khai thác, vận chuyển và phát triển** theo từng đạo lộ.
- **Bảo toàn đạo lộ `Võ Tu` & khóa D2 (`BLTD-DEC-121`):**
  - Nhánh `Võ Tu` thuần **không bị chặn** phía sau điều kiện phải bước vào con đường Tu Tiên (`Tu Sĩ`).
  - Giữ nguyên khóa `Phàm Nhân` của D2 (`BLTD-DEC-121`): nhân vật tuyệt đối **không hấp thụ Linh khí** trước khi có kỳ ngộ và mở khóa hấp thụ Linh khí (`Tu Sĩ`).
  - **Tách biệt tồn tại cấu trúc sinh lý với thời điểm mở khóa UI:** Cấu trúc Kinh Mạch / Đan Điền tồn tại nội tại trong cơ thể nhân vật, nhưng giao diện (`Progressive HUD` theo `PRES-001`) chỉ hiển thị/mở khóa tương ứng khi nhân vật đạt mốc nhận thức/khai thác phù hợp với đạo lộ đang đi.
- **Ranh giới `PROVISIONAL`:** Mốc mở khóa UI chính xác, cơ chế quy đổi/khai thác cụ thể giữa `Võ Tu` và `Tu Sĩ`, đường cong chỉ số và chi phí giữ ở `PROVISIONAL`.


## BLTD-DEC-128 · CONFIRMED (Định hướng D6-Q03) · 10/12/2026

Chủ dự án chọn **C — An toàn hoặc chủ động mạo hiểm** cho `D6-Q03` (AI Office task `e8776fb2`, baseline `c22fb1a7` / milestone `c1bbe498`).

- **Quy tắc:**
  - Khi nhân vật **đáp ứng đủ điều kiện**, thao tác đả thông/đột phá bình thường diễn ra **an toàn**; **không ép RNG thất bại** lên mọi lần thử bình thường đã đủ điều kiện.
  - Người chơi có quyền **chủ động cưỡng ép sớm** khi chưa đủ điều kiện và tự chấp nhận rủi ro **Tẩu Hỏa Nhập Ma / thương tổn** theo đúng tinh thần canon.
- **Ranh giới `PROVISIONAL`:** Điều kiện đủ cụ thể, tỷ lệ % thất bại khi cưỡng ép, mức độ/thời lượng thương tổn và cách hóa giải Tẩu Hỏa Nhập Ma giữ ở `PROVISIONAL`.


## BLTD-DEC-129 · CONFIRMED (Định hướng D6-Q04) · 10/12/2026

Chủ dự án chọn **C — Tùy chủng loài và năng lực** cho `D6-Q04` (AI Office task `e8776fb2`, baseline `c22fb1a7` / milestone `c1bbe498`).

- **Quy tắc:** Vai trò của **Linh Thú** phụ thuộc trực tiếp vào **chủng loài và năng lực đặc trưng** — có loài thiên về **hỗ trợ hành trình** (như tìm thảo dược, cảm ứng cơ duyên/tầm bảo, tiện ích di chuyển/tu luyện) và có loài **tham chiến trực tiếp**.
- **Chống đội lốt trang bị:** Tuyệt đối **không thiết kế Linh Thú thành một ô trang bị cộng chỉ số đội lốt thú** (`reskinned equipment buff`).
- **Ranh giới `PROVISIONAL`:** Danh sách chủng loài, bảng năng lực, tỷ trọng đóng góp chiến đấu/hành trình và đường cong sức mạnh giữ ở `PROVISIONAL`.


## BLTD-DEC-130 · CONFIRMED (Định hướng D6-Q05) · 10/12/2026

Chủ dự án chọn **B — Sở hữu nhiều, mang theo một** cho `D6-Q05` (AI Office task `e8776fb2`, baseline `c22fb1a7` / milestone `c1bbe498`).

- **Quy tắc:**
  - Người chơi có thể **sở hữu nhiều Linh Thú**, nhưng tại một thời điểm chỉ **mang theo 1 Linh Thú đồng hành chủ động**.
  - Vị trí Linh Thú **tách biệt hoàn toàn** với `2–3` vị trí **Đồng hành nhân loại** (human companion slots).
  - **Bảo toàn Thiên Quan độc chiến (`CULT-005`):** Khi nhân vật bước vào độ kiếp Thiên Quan, Linh Thú tự động đứng ngoài và không can thiệp vào thử thách độc chiến.
  - **Không phạt chết đói khi AFK:** Tuyệt đối không áp dụng cơ chế chết đói hay suy giảm phạt do người chơi treo máy AFK / không tương tác liên tục.
- **Ranh giới `PROVISIONAL`:** Trần số lượng Linh Thú sở hữu tối đa (`cap`), điều kiện đổi Linh Thú mang theo, cơ chế nuôi dưỡng/cho ăn/thân mật và chi phí tiến cấp giữ ở `PROVISIONAL`.


## BLTD-DEC-131 · CONFIRMED (Định hướng D6-Q06) · 10/12/2026

Chủ dự án chọn **C — Nhiều phương thức có điều kiện** cho `D6-Q06` (AI Office task `e8776fb2`, baseline `c22fb1a7` / milestone `c1bbe498`).

- **Quy tắc:**
  - Linh Thú được thu nhận qua **nhiều phương thức có điều kiện** phù hợp bối cảnh: **kỳ ngộ (encounter), cứu trợ (rescue), ấp trứng (egg), thuần hóa (taming), lập khế ước (contract) và bí cảnh (secret realm)**.
  - **Không bắt đại trà mọi quái thường** (`NOT every mob catchable`); Linh Thú là **sinh linh có linh tính và nhân quả** (sentient beings with karma).
  - **Không khóa cứng theo đạo lộ Tu Tiên (`Tu Sĩ`)** khi không có cơ sở canon cho trường hợp cụ thể.
- **Ranh giới `PROVISIONAL`:** Tỷ lệ gặp, điều kiện nhân quả/thuần hóa chi tiết, thời gian ấp trứng, chi phí khế ước và bảng phân bố theo vùng/bí cảnh giữ ở `PROVISIONAL`.


## BLTD-DEC-133 · CONFIRMED (FB27 DEC-UI-01 — Hòm đồ, độ bền, giao dịch) · 11/12/2026

Chủ dự án chốt (Claude Desktop chat, task `1a72ba81`).

- **Sức chứa túi:** tăng từ 20 lên **60 ô**. 20 ô chỉ là dữ liệu thử nghiệm.
- **Tab lọc:** thêm **Đan Dược / Nguyên Liệu / Nhiệm Vụ**, với điều kiện không tốn nhiều chi phí và giúp tìm đồ dễ hơn.
- **Độ bền trang bị:**
  - Vũ khí hỏng sau **300 lần tấn công**. Trang bị phòng thủ (áo, mũ, giày…) có cơ chế hao mòn tương ứng.
  - Đồ hỏng **vẫn được trang bị**, nhưng chỉ còn **một nửa** công (vũ khí) hoặc phòng thủ (giáp), kèm một nửa chỉ số cộng thêm.
  - Mỗi lần sửa tốn **5 nguyên liệu rèn**, cùng loại với nguyên liệu rèn đúc và nâng cấp.
  - Có công tắc **tự động sửa**, mở sau kỳ ngộ NPC rèn đúc.
  - Kỳ ngộ rèn đúc được dời **sớm hơn** nhiệm vụ đột phá để người chơi học rèn và sửa đồ.
- **Giao dịch bằng bí thuật:** trong kỳ ngộ giao dịch, người bán truyền cho nhân vật một **bí thuật**. Từ đó người chơi giao dịch, buôn bán ở **mọi lúc, mọi nơi** thông qua bí thuật này.
- **Nút Tối đa:** thêm vào giao dịch.
- **Bố cục:** chưa chốt giảm ô trang bị 8→6. Số ô trang bị và số cột lưới trong một cửa sổ Hòm đồ phải được **kiểm tra trực tiếp trên cửa sổ thật** của game, vì mockup không đúng kích thước thật.
- **Ranh giới `PROVISIONAL`:** số lần hao mòn của giáp, loại nguyên liệu sửa cụ thể và vị trí chính xác của kỳ ngộ rèn đúc.


## BLTD-DEC-134 · CONFIRMED (P0 DEC-P0-02 — túi đầy khi nhận thưởng) · 11/12/2026

- **Ưu tiên 1:** nâng giới hạn stack (50, 100 hoặc 999 tùy loại) cùng với túi 60 ô.
- **Ưu tiên 2:** nếu túi vẫn đầy, hiện thông báo "Túi đầy" và giữ phần thưởng ở trạng thái chờ nhận. Không được làm mất phần thưởng.


## BLTD-DEC-137 · APPROVED (Owner) · 11/12/2026 · Nguồn gốc tài nguyên

> Tự động hóa hành động nhân vật, không tự động sinh phần thưởng vô căn cứ. Tài nguyên phải có nguồn gốc hợp lý trong thế giới, gắn với môi trường, hành động và năng lực nhân vật. Idle là phương thức chơi, không phải bản chất thế giới.

Owner chốt qua AI Office `a131a6b5`, Phase 1 giao lại cho Codex qua `8f16dbba`. Áp dụng cho toàn hành trình. Online, tu sĩ tự tìm và đến điểm tài nguyên, kiểm tra điều kiện và thực hiện động tác trước khi nhận vật phẩm. Vùng an toàn vẫn có thể có nguồn hợp lệ. Chiến lợi phẩm phải phù hợp với đối tượng. Nghề nghiệp nâng khả năng phát hiện, hiệu suất và chất lượng. Offline được tổng hợp hoạt động thu thập đủ điều kiện, có giới hạn và chống nhận lặp.

**Điều khoản bị thay thế.** D6 §2 quy định thu hoạch chạy nền song song combat và dùng chu kỳ để cấp đồ. WORLD-038/JOUR-003 và OPEN-02 giới hạn mọi khoản tích lũy ở tiền và tu vi. DEC này thay phần giới hạn đó riêng cho thu thập có căn cứ. Đồng hồ thế giới, NPC và cốt truyện vẫn dừng khi đóng game. Quy tắc tiền/tu vi theo map đã vượt, cấm roll loot chiến đấu offline và trừ thời gian mẻ chế tạo vẫn áp dụng.

FB28 (`7c437407`, commit `b78681b6527f`) là chốt tạm bảo vệ đầu game. Quyết định thiết kế có hiệu lực ngay. Slice và thông số còn chờ triển khai, kiểm chứng Player và Owner quyết định. [GDD](../design/GDD_DIRECTION_2026-11-29.md#thu-thập-tài-nguyên-trong-hành-trình) · [Ma trận và đề xuất](../r16/R16_RESOURCE_GATHERING_FB28.md) · [Backlog](../Quality/R16_QUALITY_BACKLOG.md)
