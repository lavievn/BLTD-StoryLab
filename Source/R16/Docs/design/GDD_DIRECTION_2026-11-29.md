# Bách Luyện Tiên Đồ — GDD định hướng mới

**Phiên bản:** 0.2 (Hợp nhất `R-01` trên PR `#436`) — 30/11/2026 (+07:00)
**Bổ sung sau v0.2:** Quy luật nền tảng Giai đoạn I (`02/12/2026`), Kiến tạo thế giới Giai đoạn II (`03/12/2026`), Cơ chế cốt lõi + Vertical Slice Giai đoạn III–IV (`04/12/2026`), Hòa giải 14/14 quyết định review & Chốt 4 quyết định giao cắt `Q-R02-01…04` (`05/12/2026`, +07:00)
**Trạng thái R-01:** CONSOLIDATED_DRAFT / WAITING_FOR_CHATGPT_INDEPENDENT_REVIEW_AND_OWNER_ACCEPTANCE
**DoD tài liệu:** IMPLEMENTED (docs-only, `neon-reviewed` cho v0.1 tại `#435 @ 9bbb337`); đã đồng bộ 6 quyết định `OPEN-01…06` của Owner; **chưa tự gán `OWNER_ACCEPTED` cho toàn bộ bản hợp nhất `R-01`**.
**Phạm vi:** Tầm nhìn, các quyết định định hướng, 63 quy tắc nền tảng (Giai đoạn I), 16 quy tắc kiến tạo thế giới (Giai đoạn II), 22 quy tắc cơ chế cốt lõi (Giai đoạn III) và 5 quy tắc Lát cắt dọc đầu tiên (Giai đoạn IV) đã được chủ dự án duyệt. Việc triển khai runtime cần ủy quyền riêng.

**Tra cứu:** [Định hướng](#2-định-hướng-đã-được-chủ-dự-án-xác-nhận) · [63 quy tắc Giai đoạn I](#12-quy-luật-nền-tảng-của-thế-giới--giai-đoạn-i) · [16 quy tắc Giai đoạn II](#13-kiến-tạo-thế-giới--giai-đoạn-ii) · [22 quy tắc Giai đoạn III](#14-cơ-chế-cốt-lõi-và-trải-nghiệm-chơi--giai-đoạn-iii) · [5 quy tắc Giai đoạn IV](#15-thiết-kế-lát-cắt-dọc-đầu-tiên-vertical-slice-và-đối-chiếu-hệ-thống--giai-đoạn-iv)

> Người chơi trải qua chính cuộc đời tu tiên của mình trong một thế giới rộng lớn, bất định và có đời sống riêng. Idle, chiến đấu và tu luyện giúp hành trình ấy diễn ra; tò mò, gặp gỡ, kỳ ngộ và nhân quả tạo lý do để tiếp tục.

## 1. Nguồn và hiệu lực

Nguồn trực tiếp là yêu cầu mới nhất của chủ dự án và cuộc trao đổi [Khắc phục chữ nhòe](chatgpt-conversation://6b0b0aac-75ec-83ec-a22f-3ae721e7230e), đã đọc lại khi soạn. Bản Markdown này tự chứa nội dung cần review; Neon không cần truy cập cuộc chat riêng.

Hai lựa chọn được chủ dự án xác nhận trực tiếp trong cuộc trao đổi:

- **A:** “mình muốn chọn A” — người chơi chính là tu sĩ.
- **A2 kèm ngoại lệ:** “A2, nhưng như định hướng trước đó, sẽ có những biến cố sẽ đợi tới khi người chơi lựa chọn”.

Bối cảnh đầu vào ban đầu (v0.1 tại `#435 @ 9bbb337`) tái xác nhận idle là phương tiện; trải nghiệm lữ hành, tò mò, kỳ ngộ, nhân quả; không kết cục chung bắt buộc — và khi đó để mở luật thời gian khi chờ lựa chọn, mở đầu và chơi lại. Tới bản hợp nhất **v0.2**, cả 6 nguyên tắc định hướng `OPEN-01…06` đã được Chủ dự án chốt ngày 29/11/2026 (xem Mục 7); chỉ các chi tiết đặc tả/hành vi biên còn chuyển sang `R-02` và `R-06`.

“Đã xác nhận định hướng” trong tài liệu nghĩa là chủ dự án đã chọn nguyên tắc đó. Nó không có nghĩa các hệ thống đã được viết, đã kiểm thử hoặc cả bản GDD đã được Neon đồng thuận. GDD chỉ trở thành bản định hướng hợp nhất chính thức sau review, giải quyết bất đồng và ghi nhận bước chốt của chủ dự án. Các mục mở được phép tiếp tục mở nếu phạm vi chưa phụ thuộc vào chúng.

**Thứ tự xử lý:** yêu cầu trực tiếp mới nhất của chủ dự án → quyết định được phê duyệt có nguồn → đối chiếu hiện trạng đúng nhánh/SHA. Tài liệu cũ được giữ để truy vết; các điểm xung đột nằm ở mục 9. Không dùng GDD nháp để thay hành vi runtime hay tự sửa Governance.

Các quy tắc Giai đoạn I ([Issue #437](https://github.com/lavievn/IdleGame/issues/437)), Giai đoạn II (`03/12/2026`), Giai đoạn III–IV (`04/12/2026`, Vấn đề 69–84) và 14 quyết định hòa giải review do chủ dự án trực tiếp chốt ngày `05/12/2026` ([PR #438 comment #7423992056](https://github.com/lavievn/IdleGame/pull/438#issuecomment-7423992056)) được tích hợp và đồng bộ xuyên suốt Mục 4, 7, 9, 12, 13, 14 và 15. Hiệu lực thiết kế của các quyết định này độc lập với trạng thái nghiệm thu toàn bộ bản hợp nhất `R-01`.

Kiểm kê trước khi soạn: [DOCUMENT_INVENTORY_2026-11-29.md](DOCUMENT_INVENTORY_2026-11-29.md). Nền kiểm kê và nhánh PR: `integration/idle-game-completion` tại `64014d4e880cf7529a72124d629907fe8fb4d3c1`. Không lấy `main` làm đại diện cho toàn bộ tiến độ.

## 2. Định hướng đã được chủ dự án xác nhận

| Mã trong GDD | Nguyên tắc | Ý nghĩa |
| --- | --- | --- |
| DIR-01 | Người chơi chính là tu sĩ — A | Người chơi sống cuộc đời của mình và quyết định ý chí, đạo lộ; cách thực hiện hành động thường ngày có thể tự động. |
| DIR-02 | Thế giới vận động độc lập — A2 | NPC, thế lực và biến cố không chỉ tồn tại để đợi Hero xuất hiện. Người chơi có thể đến trước, trong hoặc sau một biến cố, hay không gặp nó. |
| DIR-03 | Một số biến cố chờ lựa chọn | Bảo lưu quyền quyết định của người chơi ở những tình huống được thiết kế cần lựa chọn. Không suy từ im lặng/AFK rằng người chơi đã đồng ý hoặc từ chối. |
| DIR-04 | Idle là phương tiện trải nghiệm | Chiến đấu, tu luyện, tích lũy và sức mạnh phục vụ khả năng tiếp tục hành trình, tiếp cận nơi chốn và đối diện hoàn cảnh. |
| DIR-05 | Lữ hành và tò mò là động lực trung tâm | Người chơi muốn biết phía bên kia ngọn núi có gì, người mình từng gặp ra sao và lựa chọn cũ để lại điều gì. |
| DIR-06 | Kỳ ngộ, nhân duyên và nhân quả tạo dấu ấn cá nhân | Lựa chọn có hệ quả trong hoàn cảnh cụ thể; thành bại không chỉ là bảng thưởng/phạt ngẫu nhiên hoặc tăng chỉ số. |
| DIR-07 | Không có một kết cục chung bắt buộc | Có thể có kết cục cá nhân, hồi kết của quan hệ hoặc từng chương đời. Không ép mọi người tới cùng đích đến hay cùng một “true ending”. |

DIR-* là mã tham chiếu của bản nháp, không phải runtime ID hay BLTD-DEC mới. Không bổ sung số giờ, tỷ lệ, số lượng nội dung hay điều kiện chiến thắng từ các nguyên tắc trên.

## 3. Người chơi, tu sĩ và quyền quyết định

Người chơi làm chủ ý chí của tu sĩ nhưng không kiểm soát mọi kết quả. Một lựa chọn có thể mở quan hệ, đánh mất cơ hội, tạo ân oán hoặc thay đổi con đường về sau. Sức mạnh cho thêm khả năng hành động, không bảo đảm đúng đắn hay hạnh phúc.

**Phân vai đề xuất để Neon phản biện, chưa phải đặc tả điều khiển:**

| Người chơi định hướng | Hành động có thể tự thực hiện | Thế giới tạo hoàn cảnh |
| --- | --- | --- |
| Đi đâu, theo đuổi điều gì, tin ai, can thiệp hay rời đi | Di chuyển, chiến đấu, tu luyện, thu thập và sinh hoạt trong phạm vi đã chọn | Hành động NPC, biến động thế lực, cơ duyên và hệ quả ngoài tầm kiểm soát |

Không tự đặt thêm auto-choice cho quyết định lớn. Chi tiết tự động hóa, tần suất can thiệp và ranh giới hành động cần chủ động sẽ được đặc tả sau.

## 4. Thế giới độc lập và biến cố chờ lựa chọn

A2 là nguyên tắc về đời sống và quan hệ nhân quả độc lập của thế giới. **WORLD-038** (Mục 12) và **JOUR-003** (Mục 14) xác lập hiệu lực hiện tại cho phần đồng hồ & offline của **OPEN-02**: thế giới vận động khi game chạy (kể cả lúc treo máy) và dừng hoàn toàn tiến trình thế giới/NPC/biến cố/cốt truyện khi thoát game; khi mở lại tính khoản thu thập hợp lệ theo BLTD-DEC-137 và thưởng tích lũy cơ bản (tiền và tu vi có trần thời gian theo mức trung bình của map gần nhất đã vượt qua, không sinh loot hay mô phỏng chiến đấu offline). Các quyết định về biến cố chờ lựa chọn áp dụng theo **OPEN-01**, **OPEN-05** và được cụ thể hóa tại **JOUR-002** (phân biệt rõ *pending decision* đang dừng dòng sự kiện khi AFK tại chỗ với *đầu mối đã lưu* khi người chơi chủ động rời map).

**Phân loại đề xuất từ cuộc trao đổi, cần review:**

| Nhóm | Hướng thiết kế ứng viên | Ví dụ minh họa, không phải lore mới |
| --- | --- | --- |
| Biến cố thiên hạ | Có thể xảy ra độc lập với sự hiện diện của người chơi | Một môn phái phát sinh nội loạn |
| Đời sống chúng sinh | NPC có mục tiêu và hành trình riêng | Một lữ khách rời đi hoặc đổi nơi ở |
| Kỳ ngộ cá nhân | Điều kiện và khả năng chờ tùy tình huống | Gặp người cầu cứu trên đường |
| Quyết định cá nhân | Bảo lưu quyền chọn trong biến cố được thiết kế như vậy | Nhận lời giúp, tìm hiểu thêm hoặc rời đi |

**Ví dụ minh họa & ranh giới chuyển trạng thái đã chốt (`OPEN-01/05`, `JOUR-002`):** người chơi gặp đệ tử cầu cứu khi môn phái bị vây công rồi AFK tại chỗ. Quyền chọn được bảo lưu dưới dạng *pending decision* và **dòng sự kiện thế giới tạm thời dừng lại** trong khi vòng lặp idle tại chỗ vẫn tiếp tục. Nếu người chơi **chủ động rời sang map khác**, đồng hồ sự kiện thế giới tiếp tục vận động trở lại: với sự kiện Chính tuyến sẽ chuyển thành **đầu mối đã lưu** để quay lại giải quyết sau; với kỳ ngộ tức thời coi như đã bỏ qua và để lại nhân quả; với địa điểm/di tích tĩnh còn tồn tại thì vẫn có thể quay lại. Các chi tiết kỹ thuật khi đặc tả (`R-06`) gồm lưu/tải trạng thái sự kiện, chống kích hoạt trùng và đảm bảo tính hợp lý của cảnh thoại khi nhân vật đã farm mạnh lên trong lúc chờ.

Có thể nhận biết một sự việc đã bỏ lỡ qua lời đồn, di vật hoặc hậu quả tại địa điểm — đây là gợi ý biểu đạt cần review, chưa là danh mục nội dung. Thông tin nghe kể có thể thiếu hoặc mâu thuẫn; cần phân biệt điều đã quan sát với lời kể và suy đoán.

## 5. Vòng trải nghiệm đề xuất

1. Có một mối quan tâm, mục tiêu hoặc câu hỏi.
2. Chọn hướng đi và chuẩn bị khả năng đối diện rủi ro.
3. Lữ hành, quan sát và để các hoạt động idle diễn ra.
4. Gặp người, phát hiện dấu vết, chứng kiến biến cố hoặc thấy hệ quả.
5. Lựa chọn khi cần; chấp nhận rằng kết quả còn phụ thuộc hoàn cảnh.
6. Nhận ra điều đã thay đổi và quyết định điều mình muốn theo đuổi tiếp.

Đây là mô hình để review, không là danh sách tính năng đã duyệt. Combat, build, loot, võ học và tu luyện vẫn có giá trị khi giúp người chơi giải quyết thử thách, tiếp cận trải nghiệm khác hoặc thấy dấu ấn của đạo lộ. Cần đánh giá lại các hệ thống đang có sau khi chốt hướng; chưa kết luận hệ nào phải bỏ hay viết lại.

## 6. Kết cục và giá trị chơi lại

Không có kết cục chung bắt buộc không đồng nghĩa mọi câu chuyện phải kéo dài vô hạn. Một mối quan hệ, lời hứa hoặc giai đoạn đời có thể có hồi kết và tạo cảm giác trọn vẹn.

Mong muốn trải nghiệm những cuộc đời khác nhau là hướng giá trị chơi lại. Về nguyên tắc, **OPEN-04** (Mục 7) đã chốt: khi chết/thất bại ở một map giữ lựa chọn **Retry hoặc quay về map khả dụng gần nhất**, còn khi chủ động chọn **New Game** thì **bắt đầu lại hoàn toàn** (giữ nguyên hợp đồng `SaveManager` hiện hành). Các cơ chế mở rộng khác như **Luân Hồi, Hồi Tưởng, New Game+, chọn xuất thân, số mệnh hay kế thừa tri thức/tài nguyên** **chưa được chấp thuận** và không tự trở thành yêu cầu triển khai; chi tiết biến thiên mở đầu và cách giảm lặp sẽ được đặc tả tại `R-06` theo **OPEN-03**. Không mặc định tri thức người chơi là ký ức tiền kiếp của tu sĩ.

## 7. Sáu quyết định định hướng `OPEN-01` → `OPEN-06` (Owner chốt ngày 29/11/2026)

Toàn bộ 6 mục mở từ v0.1 đã được Chủ dự án chốt hướng trực tiếp qua luồng review trên PR `#436` (Neon ghi nhận tại `#7255558045`, `#7255667802`, `#7255803160`, `#7255848345`, `#7258147171`, `#7258209399`; ChatGPT đồng thuận tổng hợp tại `#7260270126`). Không mở lại các lựa chọn đã chốt; các chi tiết kỹ thuật/hành vi biên chưa chốt được tách thành **lưu ý đặc tả** cho bước `R-06`, không biến thành blocker giả cho `R-01`.

| Mã | Chủ đề | Quyết định định hướng đã được Owner chốt (29/11/2026) | Lưu ý đặc tả cho bước sau (`R-02 / R-06`), không tự suy diễn runtime |
| --- | --- | --- | --- |
| **OPEN-01** | Thời gian & trạng thái khi chờ lựa chọn | **Chốt:** Khi có lựa chọn quan trọng xảy ra lúc AFK, **toàn bộ các sự kiện khác tạm thời dừng lại**; người chơi vẫn **AFK farm quái, lên cấp, di chuyển tới các địa điểm trên map bình thường**; chỉ khi người chơi lựa chọn quyết định đó *(hoặc chủ động rời sang map khác theo ngoại lệ đã chốt tại `JOUR-002`)* thì thế giới mới tiếp tục. | Chỉ giữ **một pending decision** tại một thời điểm. Ranh giới rời map đã chốt tại `JOUR-002`: chủ động rời map làm đồng hồ sự kiện chạy tiếp (chính tuyến lưu đầu mối; kỳ ngộ tức thời tính bỏ qua có nhân quả; di tích tĩnh còn tồn tại thì quay lại được). Còn cần đặc tả lưu/tải & chống trùng ở `R-06`. |
| **OPEN-02** | Đồng hồ thế giới (`A2`) & AFK/offline | **Lịch sử 29/11:** Phương án C gắn tiến trình với bước ngoặt hành trình hoặc lựa chọn chủ động, không tự trôi khi AFK thông thường hoặc khi đóng ứng dụng. **Hiệu lực hiện tại:** áp dụng `WORLD-038` cho thời gian vận động của thế giới. | Hiệu lực thưởng offline đã chốt tại `WORLD-038` & `JOUR-003` (tiền + tu vi cơ bản có trần theo map gần nhất đã vượt qua, cộng thu thập hợp lệ theo BLTD-DEC-137; không trôi thế giới/loot chiến đấu). Đối chiếu `DEC-079/080` và khóa chống nhận lặp ở `R-02` / `R-06`. |
| **OPEN-03** | Phần mở đầu | **Chốt Phương án C + Biến đổi nhẹ:** Mở đầu chung + phân nhánh số phận sớm, **nhưng mỗi lần chơi vẫn có chút thay đổi ngay trong phần mở đầu** để không giống nhau hoàn toàn. | Biến thiên trong mở đầu phải giữ vững **điểm tựa cảm xúc chung**; không tự mặc định giữ nguyên xuất thân/tuyến Hàn Vụ cũ hay P00–P08 trước khi thiết kế ở `R-06`. |
| **OPEN-04** | Chơi lại & số mệnh | **Chốt:** Khi chết/thất bại ở một map giữ lựa chọn **tiếp tục đi lại map đó (Retry) hoặc quay về map khả dụng gần nhất**; khi người chơi chủ động chọn **Chơi Mới (New Game)** thì **bắt đầu lại hoàn toàn**. | Tách bạch Retry với New Game; không tự diễn giải thành xóa Manual Save hoặc phá hủy hợp đồng `SaveManager` hiện hành. |
| **OPEN-05** | Ranh giới biến cố chờ | **Chốt Phương án A:** Chỉ những **Biến cố Nhân Quả / Ngã rẽ Đạo Lộ** (làm thay đổi quan hệ NPC, đổi tuyến hành trình hoặc mở/đóng cơ duyên) mới tạm dừng dòng sự kiện chờ lựa chọn; sinh hoạt thường ngày, đánh quái, nhặt đồ, gặp gỡ thoáng qua tự diễn ra & ghi vào Ký sự. | Phối hợp với `OPEN-01`, phân biệt *pending decision* với *đầu mối đã lưu* (`JOUR-002`) và lớp phủ Visual Novel / nút Ký sự (`JOUR-004`, `JOUR-005`); chi tiết UI/state đặc tả tại `R-06`. |
| **OPEN-06** | Tổ chức nội dung & quy mô | **Chốt Phương án A:** Làm tinh một **Lát cắt dọc (Vertical Slice)** đầu tiên (1–2 vùng đất mở đầu) để kiểm chứng trải nghiệm thực tế rồi mới mở rộng dần. | Slice 1–2 vùng là **kiểm chứng trải nghiệm** (tò mò, nhịp idle, lựa chọn có hệ quả, biến thiên giữa lượt chơi, nhất quán mỹ thuật, kiểm thử người chơi thật), không chỉ là demo tính năng và không bắt buộc phủ 133 map. Không tự đặt KPI số phút/ngưỡng cứng khi chưa thảo luận. |

*(Các phương án ứng viên cũ A2.1 / A2.2 / A2.3 từ bản nháp v0.1 được lưu trong lịch sử commit `9bbb337` để truy vết; đã được thay thế bởi tổ hợp quyết định `OPEN-01 / OPEN-02 / OPEN-05` bên trên.)*

## 8. Tiêu chí review trải nghiệm

Các câu hỏi dưới là tiêu chí đọc thiết kế, chưa phải kết quả playtest:

- Người chơi có nói “tôi đã chọn…” và hiểu một phần vì sao hệ quả xảy ra?
- Có lý do để đi tiếp ngoài tăng Level/cảnh giới hoặc nhận thêm vật phẩm?
- NPC/thế lực có mục tiêu ngoài việc thưởng hoặc cản Hero?
- Một biến cố chờ có bảo lưu lựa chọn thực sự và không tự chọn khi AFK?
- Những điều người chơi bỏ lỡ có logic, có thể để lại dấu vết phù hợp và không khiến A2 thành hình phạt do vắng mặt chưa được duyệt?
- Có thể có những hành trình khác nhau và những chương đời khép lại mà không ép về một đích chung?
- Có giữ được nhịp idle nhẹ, tránh biến mỗi bước di chuyển thành một lần bắt bấm?

## 9. Đối chiếu tài liệu cũ và các điều khoản bị thay thế về mặt định hướng

| Nguồn hiện có | Điều khoản cũ cần hòa giải / bị thay thế về định hướng | Xử lý trong bản hợp nhất `R-01` (hòa giải chi tiết ở `R-02`) |
| --- | --- | --- |
| [Core loop 25/10](../CORE_GAMEPLAY_LOOP_DIRECTION_2026-10-25.md) | **Bị thay thế định hướng:** cách gọi nuôi dưỡng/quan sát/định hướng từ ngoài và vòng farm/map là trục chính. | Đặt lại dưới `DIR-01` (tôi là tu sĩ) và `DIR-04/05` (lữ hành & tò mò là trục chính); giữ nguồn cũ để truy vết ở `R-02`. |
| [Constitution](../Governance/01_GAME_CONSTITUTION.md) | **Bị thay thế định hướng:** cụm “đồng hành, quan sát” và mô tả trục truyện/Luân Hồi cũ. | Đánh dấu tại đầu file trong PR `#436`; lập bảng hòa giải từng điều khoản ở `R-02`, không xóa lịch sử. |
| [Baseline 12/11](../NARRATIVE_DESIGN_BASELINE_2026-11-12.md), [Decision Log](../Governance/10_DECISION_LOG.md) DEC-079/080 | **Cần hòa giải chi tiết:** ba đồng hồ cũ, quy tắc AFK, trạng thái chờ theo `OPEN-01/05` và thời gian vận động theo `WORLD-038`. | Tách tiến trình thế giới (`WORLD-038`) khỏi thưởng offline cơ bản (`JOUR-003`) và ranh giới rời map (`JOUR-002`) khi đối chiếu `R-02`; thông số trần tích lũy và kỹ thuật lưu/tải đặc tả ở `R-06`. |
| Decision Log DEC-077/082 và tài liệu Hàn Vụ/Prologue | **Bị thay thế định hướng mở đầu:** Hàn Vụ/P00–P08 không còn là mở đầu cố định bắt buộc. | Theo `OPEN-03` (mở đầu chung + biến đổi nhẹ + phân nhánh sớm); giữ save/nội dung cũ cho tới khi `R-06` được duyệt. |
| Decision Log DEC-081 | **Bị thay thế định hướng chơi lại:** Luân Hồi / kế thừa xuất thân ngẫu nhiên cũ không còn là mặc định. | Theo `OPEN-04` (Retry/quay về map khi chết; New Game bắt đầu lại hoàn toàn, không xóa manual save); hòa giải tại `R-02`. |
| [Product scope](../architecture/PRODUCT_SCOPE.md), [Prologue reconciliation](../story/PROLOGUE_RECONCILIATION.md), [Wave 16](../story/WAVE16_NARRATIVE_CONTENT_CONTRACT.md) | **Cần điều chỉnh ưu tiên quy mô:** phạm vi 133 map / mốc chương cũ không dùng để chứng nhận hướng mới. | Theo `OPEN-06` (Vertical Slice 1–2 vùng kiểm chứng trải nghiệm trước); không khởi động task code từ GDD. |

Luật kỹ thuật, tương thích Save, Git và cổng nghiệm thu không bị thay bằng tầm nhìn thiết kế. Nếu hướng mới đòi hỏi đổi hợp đồng, phải có quyết định cụ thể và tác vụ riêng sau này. Những mục cũ không xung đột vẫn là nguồn hiện hành trong phạm vi của chúng.

## 10. Luồng review bản hợp nhất v0.2 và điều kiện chốt `R-01`

Bản nháp v0.1 (`#435 @ 9bbb337`) đã được Neon review (`#435#issuecomment-7244169741`), 6 mục `OPEN-01…06` đã được Chủ dự án chốt định hướng ngày 29/11/2026 và tổng hợp đồng thuận với ChatGPT (`#436#issuecomment-7260270126`). Với bản hợp nhất **v0.2** do Neon thực hiện (Writer `docs-only` trên PR `#436`), mời **`[chatgpt supervisor]` review độc lập** theo commit SHA mới nhất để trình Chủ dự án nghiệm thu và chốt **`OWNER_ACCEPTED`** cho `R-01`.

Nội dung cần kiểm tra ở bước review độc lập v0.2:

1. Xác nhận `DIR-01…07` được bảo toàn và 6 quyết định `OPEN-01…06` (Mục 7) kèm 4 nhóm lưu ý đặc tả khớp đúng chỉ đạo Owner và `#436#issuecomment-7260270126`.
2. Xác nhận bảng đối chiếu điều khoản cũ bị thay thế/cần hòa giải (Mục 9) giữ nguyên nguồn/SHA truy vết cho `R-02`, không tự suy diễn sang runtime hay phá hợp đồng Save.
3. Chỉ ra mâu thuẫn nội tại hoặc thiếu sót còn lại (nếu có); tách rõ blocker khỏi góp ý và gắn với commit SHA đã đọc.

Mẫu comment review v0.2:

```text
[chatgpt supervisor] — Review độc lập GDD v0.2 (R-01)
Commit đã review: <SHA>
DIR-01…07 & OPEN-01…06: <khớp / cần chỉnh từng mục>
Blocker và nguồn liên quan: <... hoặc không có>
Kết luận: <PASS / ISSUES FOUND / đồng thuận có điều kiện>
```

**Trình tự hiện tại:** `v0.1 (#435 @ 9bbb337)` → Neon review & Owner chốt `OPEN-01…06` → Neon hợp nhất `v0.2` trên PR `#436` → **ChatGPT review độc lập SHA/diff** → **Owner nghiệm thu và chốt `OWNER_ACCEPTED` cho `R-01`** → chuyển sang `R-02` (Hòa giải nguồn cũ) và `R-03` (Audit runtime chỉ đọc) khi được giao.

Không tự gán `OWNER_ACCEPTED`; không merge PR này. Lời mời review không mở lại ca tự động, không giao tiếp tục phát triển và không cho phép thay code/kiến trúc/asset/save.

## 11. Trạng thái bàn giao (v0.2)

- GDD này (`v0.2`) và kiểm kê đi kèm ([DOCUMENT_INVENTORY_2026-11-29.md](DOCUMENT_INVENTORY_2026-11-29.md)) đã được hợp nhất từ `#435 @ 9bbb337` vào cùng nhánh PR `#436` với [BLTD_CONSTITUTION.md](../../BLTD_CONSTITUTION.md), [RESTART_READINESS.md](../Governance/RESTART_READINESS.md) và [AGENTS.md](../../AGENTS.md); tài liệu lịch sử cũ được giữ nguyên để truy vết.
- Bước Writer `docs-only` của Neon cho `R-01` đã hoàn tất; trạng thái hiện tại là **`CONSOLIDATED_DRAFT`** — chờ **ChatGPT review độc lập** và **Chủ dự án chốt `OWNER_ACCEPTED`**.
- Chỉ kiểm tra văn bản, liên kết và phạm vi diff (`git diff --check`); không chạy Unity/build/gameplay/Save I/O.
- Không khẳng định mô phỏng A2 hoặc các hệ thống nêu trên đã có trong runtime.
- Khi cần rút bản nháp, đóng Draft PR hoặc revert commit tài liệu trên nhánh được giao; không sửa lịch sử hay reset nhánh tích hợp.

## 12. Quy luật nền tảng của thế giới — Giai đoạn I

Chủ dự án đã duyệt 56 vấn đề thảo luận, được ghi thành 63 mã thiết kế. [Issue #437](https://github.com/lavievn/IdleGame/issues/437) lưu nguồn bàn giao. Mục này là nơi tra cứu chuẩn trong GDD. Các quy tắc có thẩm quyền về thiết kế trong phạm vi đã duyệt. Việc triển khai runtime cần ủy quyền riêng.

- [Vũ trụ và linh khí](#vu-tru-va-linh-khi) · `COS-001–012`
- [Sự sống, tu luyện và tinh cầu](#su-song-tu-luyen-va-tinh-cau) · `COS-013–023`
- [Thế giới, công pháp và đạo lộ](#the-gioi-cong-phap-va-dao-lo) · `WORLD-001–014`
- [Văn minh, quyền lực và lịch sử](#van-minh-quyen-luc-va-lich-su) · `WORLD-015–024`
- [Sinh linh, địa lý và tài nguyên](#sinh-linh-dia-ly-va-tai-nguyen) · `WORLD-025–034`
- [Thông tin, tín ngưỡng và mô phỏng](#thong-tin-tin-nguong-va-mo-phong) · `WORLD-035–040`

**Còn mở** — Nguyên Vi là tên làm việc. Điều kiện cụ thể để hình thành ý thức (`COS-008`) và các thông số triển khai như ngưỡng, nhịp cập nhật và cách biểu diễn mô phỏng cần đặc tả riêng.

<a id="vu-tru-va-linh-khi"></a>

### Vũ trụ và linh khí

#### COS-001 — Khởi nguyên vũ trụ

Vô số đơn vị sơ khai (Nguyên Vi) hội tụ, tương tác, phân hóa thành vật chất, năng lượng, tinh tú và thiên địa. Không thần sáng thế. Nguồn gốc tối hậu chưa xác định.

#### COS-002 — Các dạng tồn tại

Vật chất, linh khí, ý thức là các dạng tồn tại của Nguyên Vi.

#### COS-003 — Vận động của linh khí

Linh khí hội tụ, phân tán, lưu chuyển, chuyển hóa, có mật độ khác nhau.

#### COS-004 — Ý thức và linh khí

Ý thức cảm nhận và điều khiển linh khí.

#### COS-005 — Linh căn và khả năng tu luyện

Linh căn quyết định mức tương thích thuộc tính, không quyết định khả năng tu luyện. Vô linh căn vẫn tu luyện được.

#### COS-006 — Cảnh giới và năng lực nhận thức

Cảnh giới càng cao, khả năng cảm nhận, thấu hiểu và điều khiển linh khí càng lớn. Khả năng không đồng nghĩa hiểu biết thực tế.

#### COS-007 — Pháp thuật

Pháp thuật vận dụng quy luật tự nhiên, không phá vỡ chúng.

#### COS-008 — Hình thành ý thức

Ý thức hình thành từ một vật, thực thể hoặc sinh linh đã tồn tại khi hội đủ điều kiện đặc biệt, với nhiều mức hoàn thiện. Nguyên Vi rời rạc không tự hội tụ thành ý thức. Điều kiện cụ thể còn mở.

#### COS-009 — Ý thức sau khi vật chủ hủy diệt

Ý thức có thể tồn tại sau khi vật chủ hủy diệt. Yếu dần phân tán thành Nguyên Vi. Đủ mạnh duy trì độc lập lâu dài.

#### COS-010 — Bảo toàn Nguyên Vi

Tuyệt đối bảo toàn Nguyên Vi, không tự sinh/mất, chỉ đổi trạng thái/cấu trúc. Không ngoại lệ.

#### COS-011 — Thuộc tính linh khí

Nguyên Vi đồng nhất, cấu trúc/tương tác khác tạo thuộc tính linh khí. Có thể chuyển hóa. Không giới hạn Ngũ Hành.

#### COS-012 — Hưng suy linh khí

Mật độ linh khí biến động do cấu trúc thiên địa, lưu chuyển giữa các thiên địa, hoạt động sinh linh. Hưng suy không cố định.

<a id="su-song-tu-luyen-va-tinh-cau"></a>

### Sự sống, tu luyện và tinh cầu

#### COS-013 — Nguồn gốc sự sống

Sự sống có thể hình thành từ vật chất hoặc linh khí. Sự sống và ý thức không nhất thiết đồng thời.

#### COS-014 — Suy thoái và tu luyện

Thân thể và ý thức suy thoái độc lập. Phàm nhân chết, linh khí không được duy trì hòa vào thiên địa. Tu luyện củng cố ý thức, giữ/điều khiển linh khí, tác động ngoài thân thể lên vật chất, sinh linh, ý thức khác.

#### COS-015 — Phạm vi tác động của tu sĩ

Trình độ thấp tác động qua linh khí. Đủ cao có thể tác động trực tiếp lên vật chất và ý thức khác. Tuân bảo toàn.

#### COS-016 — Giới hạn cảnh giới

Không giới hạn cảnh giới tuyệt đối. Giới hạn cá thể do thân thể, ý thức, tài nguyên. Càng mạnh càng cần nhiều linh khí, ý thức phải đủ mạnh để nắm giữ/điều khiển. Tiết lộ dần trong game.

#### COS-017 — Ý thức tinh cầu và Thiên Kiếp

Tinh cầu có thể có ý thức, tư duy/cảm xúc ở mức nền móng. Thiên Kiếp do ý thức tinh cầu khảo nghiệm khả năng kiểm soát sức mạnh, ý thức, sức chịu đựng thân thể khi vượt ngưỡng tồn tại. Không chốt cứng tính cách/phương thức tinh cầu khác.

#### COS-018 — Cân bằng môi trường

Cân bằng vật chất, Nguyên Vi/linh khí và thuộc tính tạo môi trường ổn định. Vùng trù phú có thuộc tính cân bằng. Chênh lệch sinh dị biến, hiểm họa, hệ sinh thái đặc thù, sinh linh cần thích nghi. Cá thể quá mạnh có thể phá cân bằng tinh cầu.

#### COS-019 — Phi thăng và trục xuất

Phi thăng chính đáng là chủ động rời tinh cầu bảo toàn cân bằng, có thể trở lại ngắn hạn trước khi tinh cầu cảm nhận mất cân bằng. Trục xuất cưỡng chế do tinh cầu bài xích kẻ gây hại (ví dụ cuồng sát), vĩnh viễn không trở lại. Không gán thiện ác tuyệt đối theo tên trường phái.

#### COS-020 — Phán quyết của tinh cầu

Cân bằng là nền tảng phán quyết tinh cầu, tư duy/cảm xúc/trải nghiệm ảnh hưởng. Không chính nghĩa tuyệt đối, có thể sai.

#### COS-021 — Can thiệp của tinh cầu

Ý thức tinh cầu trực tiếp tác động sinh linh nhưng tiêu hao sức mạnh, chịu quy luật chung. Sinh linh đủ mạnh có thể chống lại.

#### COS-022 — Tiêu vong của tinh cầu

Vật chất và ý thức tinh cầu tiêu vong độc lập. Tinh cầu mất ý thức vẫn tồn tại nhưng không chủ động điều tiết/khảo nghiệm. Ý thức đủ mạnh có thể sống sau hủy diệt tinh cầu.

#### COS-023 — Nhận thức và khám phá chân lý

Cá thể, quốc gia, văn minh, trường phái nhận thức khác nhau, có thể sai. Người chơi khám phá chân lý qua trải nghiệm, liên hệ, tu luyện, nghiên cứu, không biết hết ngay.

<a id="the-gioi-cong-phap-va-dao-lo"></a>

### Thế giới, công pháp và đạo lộ

#### WORLD-001 — Thế giới độc lập

Thế giới tồn tại và vận động độc lập với nhân vật chính. Xây thế giới trước rồi đặt nhân vật vào.

#### WORLD-002 — Thời đại hiện tại

Thời đại hiện tại hưng thịnh, văn minh tu luyện lâu đời, nhiều chu kỳ hưng suy, không nhất thiết huy hoàng nhất.

#### WORLD-003 — Nguồn gốc chủng tộc

Chủng tộc tiến hóa bản địa, di cư liên tinh cầu hoặc biến đổi do linh khí. Không mặc định thiện ác.

#### WORLD-004 — Thiện ác và hệ quả

Thiện ác theo góc nhìn/hoàn cảnh/hệ giá trị. Ý định tốt có thể gây đại họa do phá cân bằng. Thế giới phản ứng với hệ quả thực tế, không phải ý định.

#### WORLD-005 — Nguyên nhân và kết quả của biến cố

Thế giới vận động độc lập. Biến cố có nguyên nhân/xu hướng, kết quả phụ thuộc tương tác cá thể/thế lực/môi trường.

#### WORLD-006 — Nguồn gốc công pháp

Công pháp từ bản năng, môi trường, nghiên cứu, giáo dục, truyền miệng, tích lũy/cải tiến tri thức. Người thiên nghiên cứu/truyền thừa, yêu thú thiên cạnh tranh sinh tồn, ma tộc có thể hút linh khí thiên địa/sinh linh. Đặc trưng phổ biến không tuyệt đối. Công pháp có thể sai, cải tiến được.

#### WORLD-007 — Hệ cảnh giới chung

Một hệ cảnh giới/level khách quan dùng cho mọi loài. Tên gọi/lý giải khác theo loài/vùng/văn minh.

#### WORLD-008 — Đại cảnh giới và thấu hiểu

Đại cảnh giới mở khả năng nhận thức, thấu hiểu phụ thuộc ngộ tính, tri thức, trải nghiệm. Mạnh không đồng nghĩa hiểu sâu.

#### WORLD-009 — Đạo

Đạo là lý tưởng, niềm tin và cách nhận thức thiên địa, kết hợp tri thức/trải nghiệm/thấu hiểu cá thể. Không đồng nhất linh căn/công pháp/cảnh giới.

#### WORLD-010 — Biến đổi của Đạo

Đạo phát triển, biến đổi, sụp đổ khi trải nghiệm thay đổi niềm tin.

#### WORLD-011 — Đạo Tâm và Tâm Ma

Đạo Tâm vững vàng/nhất quán giữa nhận thức, niềm tin và hành động; khi lay chuyển/tan vỡ sẽ làm tinh thần suy yếu, cảnh giới cao nhưng sức mạnh thực tế giảm sút. **Tâm Ma** là mâu thuẫn/dao động tâm cảnh và ý thức (không mặc định tà ác), tác động trực tiếp lên **tâm cảnh và Thần Thức**: làm suy yếu Thần Thức, giảm sức chống chịu Thần Thức và tăng sát thương nhận từ các chiêu thức Thần Thức/tâm linh (`CULT-007`). Bản thân Tâm Ma không sinh ảo giác và không làm biến đổi quái vật hay tỉ lệ rơi vật phẩm, dù có thể là một tác nhân dẫn tới Tẩu hỏa nhập ma (`WORLD-012`).

#### WORLD-012 — Tẩu hỏa nhập ma

**Tẩu hỏa nhập ma** là trạng thái riêng biệt với Tâm Ma (`WORLD-011`), bản chất là **mất kiểm soát linh khí/nội tức**: mức nhẹ gây suy giảm sức mạnh, mức nặng gây tổn thương thân thể/ý thức và rơi vào **ảo cảnh loạn khí** (biến đổi giao diện/hình ảnh game, quái vật xuất hiện mạnh hơn, giảm tỉ lệ đánh trúng và giảm tỉ lệ rớt đồ gần như bằng `0` theo `CULT-007`), mức cực đoan dẫn tới tụt cảnh giới, mất lý trí hoặc tử vong. Có thể khởi phát do Tâm Ma hoặc do cưỡng ép tu luyện/học bí tịch vượt khả năng kiểm soát (`WORLD-013`), nhưng hai trạng thái không đồng nhất.

#### WORLD-013 — Truyền thừa

Truyền thừa qua văn tự/giảng dạy/thực hành hoặc trực tiếp qua ý thức. Tiếp nhận không đồng nghĩa thấu hiểu. Cưỡng ép học võ học/bí tịch vượt khả năng nhận thức/kiểm soát có nguy cơ tẩu hỏa nhập ma.

#### WORLD-014 — Biến đổi linh căn

Linh căn có nền bẩm sinh nhưng biến đổi được qua tu luyện, môi trường, biến cố đặc biệt.

<a id="van-minh-quyen-luc-va-lich-su"></a>

### Văn minh, quyền lực và lịch sử

#### WORLD-015 — Hình thành văn minh

Văn minh hình thành từ môi trường, đặc điểm sinh linh, lịch sử. Văn hóa/tín ngưỡng/xã hội/công pháp phát triển từ đó.

#### WORLD-016 — Lựa chọn tu luyện

Tu luyện là lựa chọn sống. Phàm nhân có thể thiếu điều kiện, không muốn hoặc tránh rủi ro. Có giá trị/tri thức/thành tựu không thể thay thế bằng sức mạnh tu sĩ.

#### WORLD-017 — Nguồn quyền lực

Quyền lực từ sức mạnh cá nhân, luật pháp, thể chế, đồng thuận. Trật tự khác theo nền văn minh.

#### WORLD-018 — Hình thành thế lực

Thế lực hình thành do tự nguyện, phụ thuộc (tài nguyên/bảo hộ), cưỡng chế bởi cá nhân/nhóm. Hình thức chuyển hóa, mục đích thành viên/lãnh đạo/thế lực không nhất thiết đồng nhất.

#### WORLD-019 — Cân bằng quyền lực

Cân bằng quyền lực do kiềm chế, tài nguyên, địa lý, khả năng cai trị, tham vọng. Biến đổi theo thời gian.

#### WORLD-020 — Sự thật và ghi chép lịch sử

Lịch sử thực, lưu truyền, thất truyền. Xác định sự thật trước rồi ghi chép/góc nhìn. Người chơi không mặc định biết hết.

#### WORLD-021 — Chiều sâu lịch sử

Lịch sử liên tục rất xa xưa, nhiều thời đại/văn minh. Chỉ mô tả chi tiết vài thời đại ảnh hưởng hiện tại. Xa xưa qua nhân quả, pháp bảo, cổ vật, động phủ, di tích, ghi chép/truyền thuyết. Đủ hợp lý hiện tại, không thiết kế quá sâu.

#### WORLD-022 — Tri thức qua các thời đại

Mỗi thời đại có thành tựu riêng, tri thức phát triển/thất truyền/tái khám phá. Cổ vật không mặc định mạnh hơn hiện đại.

#### WORLD-023 — Phân bố chủng tộc

Chủng tộc tập trung hoặc đan xen tùy môi trường, lịch sử, quan hệ. Không mặc định đồng nhất quốc tịch/văn hóa/chính trị.

#### WORLD-024 — Nguồn gốc xung đột

Xung đột do bản năng, nhu cầu sinh tồn, tài nguyên/lãnh thổ/quyền lực, định kiến/thù hận lịch sử. Không cần kẻ ác mới xung đột.

<a id="sinh-linh-dia-ly-va-tai-nguyen"></a>

### Sinh linh, địa lý và tài nguyên

#### WORLD-025 — Sinh sản và lai giống

Sinh sản tự nhiên cần tương thích sinh học. Tu luyện/điều kiện đặc biệt có thể vượt giới hạn, tạo hậu duệ lai/huyết mạch mới.

#### WORLD-026 — Huyết mạch

Huyết mạch mang di truyền sinh học, cấu trúc thân thể, đặc tính linh khí tổ tiên. Phát huy phụ thuộc ý thức/tu luyện, lợi thế xuất phát không quyết định đích.

#### WORLD-027 — Sinh sản và cảnh giới

Sinh sản phụ thuộc chủng tộc, cấu trúc thân thể, biến đổi tu luyện. Không tỷ lệ nghịch tuyệt đối với cảnh giới.

#### WORLD-028 — Hệ sinh thái

Hệ sinh thái cạnh tranh, cộng sinh, tuần hoàn linh khí. Cá thể/loài quá phát triển có thể phá cân bằng/sụp đổ hệ sinh thái.

#### WORLD-029 — Phục hồi môi trường

Phục hồi tự nhiên và điều tiết tinh cầu. Tổn thương có thể vĩnh viễn đổi địa hình/hệ sinh thái.

#### WORLD-030 — Địa lý và linh khí

Địa lý và linh khí tác động hai chiều, biến đổi theo thời gian.

#### WORLD-031 — Nguồn gốc bí cảnh và phần thưởng

Bí cảnh tổ chức thử thách/bồi dưỡng thành viên, thưởng tâm pháp/võ học/trang bị môn phái. Bí cảnh truyền thừa cổ nhân thử người đủ sức, thưởng tâm đắc/tuyệt kỹ/bảo vật cá nhân. Bí cảnh tự nhiên theo địa hình, linh khí, tính chất vùng, thưởng nguyên liệu quý tự sinh. Có thể suy thoái/sụp đổ. Thưởng theo nguồn gốc, không bảng ngẫu nhiên chung.

#### WORLD-032 — Thiên tài địa bảo

Thiên tài địa bảo phẩm chất theo vật chất ban đầu, mật độ/thuộc tính linh khí, thời gian, điều kiện đặc biệt. Niên đại không quyết định tuyệt đối.

#### WORLD-033 — Tài nguyên và giao thương

Tài nguyên phân bố không đều, tái sinh/cạn kiệt theo khai thác/điều kiện. Giá theo khan hiếm, nhu cầu, công dụng chứ không chỉ phẩm cấp. Giao thương/xung đột là hệ quả.

#### Thu thập tài nguyên trong hành trình

**APPROVED · BLTD-DEC-137 · Owner, 11/12/2026**

> Tự động hóa hành động nhân vật, không tự động sinh phần thưởng vô căn cứ. Tài nguyên phải có nguồn gốc hợp lý trong thế giới, gắn với môi trường, hành động và năng lực nhân vật. Idle là phương thức chơi, không phải bản chất thế giới.

Thảo dược mọc thành cụm, quặng lộ thành vỉa trong môi trường. Khi lữ hành online, tu sĩ tự phát hiện điểm, tiếp cận, kiểm tra điều kiện, thực hiện động tác hái hoặc khai thác, nhận tài nguyên rồi đi tiếp. Tài nguyên thường không đòi bấm tay. Cấm dùng đồng hồ 24 giây cấp thảo dược hoặc quặng độc lập với hành động, kể cả ngoài vùng an toàn. Trong làng, điểm có thật và được phép vẫn có thể thu thập.

Chiến lợi phẩm có nguồn riêng theo đối tượng, như da xương hoặc yêu đan của yêu thú, đồ tu sĩ mang theo. Có thể có nguồn khác khi giải thích được bằng giao dịch, nhiệm vụ hoặc bối cảnh. Người chưa học nghề vẫn có thể thu thập cơ bản. Nghề nghiệp mở rộng khả năng phát hiện, hiệu suất và chất lượng. Niên đại dược liệu, sinh cảnh, yêu thú canh giữ, mạch ẩn, kỳ ngộ và lựa chọn là hướng mở rộng cho tài nguyên hiếm.

Offline tổng hợp hoạt động hợp lệ theo khu vực, mật độ, tốc độ, khả năng sinh tồn và thu thập cùng thời gian đủ điều kiện. Loại trừ tài nguyên chưa mở và khoảng thời gian đã trả. Có thể tái sử dụng ticker như một bước tính offline. Hệ thống không chạy lại các trận đánh hoặc sự kiện thế giới khi người chơi vắng mặt.

[Quyết định và phạm vi thay thế](../Governance/10_DECISION_LOG.md#bltd-dec-137--approved-owner--11122026--nguồn-gốc-tài-nguyên) · [FB28, nguồn hiện hành và slice PROPOSED](../r16/R16_RESOURCE_GATHERING_FB28.md)


#### WORLD-034 — Tiền tệ và trao đổi

Tiền phàm dùng trong dân gian và Linh thạch vừa là tiền tệ vừa là tài nguyên tiêu hao của giới tu sĩ. Tỷ giá quy đổi giữa các mệnh giá đơn vị tiền là **cố định** theo `ECON-006` (bao gồm `10 Vàng = 1 Linh thạch Hạ phẩm`); sự khác biệt kinh tế giữa các quốc gia, vùng đất và thời điểm thể hiện ở **giá cả hàng hóa biến động theo cung cầu địa phương**, không phải tỷ giá đổi tiền. Giao dịch cấp cao ưu tiên trao đổi trực tiếp pháp bảo, công pháp, tài nguyên hoặc cam kết nhân quả.

<a id="thong-tin-tin-nguong-va-mo-phong"></a>

### Thông tin, tín ngưỡng và mô phỏng

#### WORLD-035 — Truyền tin

Truyền tin hữu hạn tốc độ/phạm vi/độ chính xác, phàm thư tín/truyền miệng/thương nhân, tu sĩ truyền âm/phù/pháp bảo/thần thức, thế lực tình báo. Tin có thể sai/che giấu, cơ hội có thể bỏ lỡ. Thông tin là tài nguyên.

#### WORLD-036 — Thần linh và tín ngưỡng

Thần linh là danh xưng/vị thế nhận thức, có thể có thực hoặc không. Tín ngưỡng từ lịch sử/nhận thức/nhu cầu tinh thần. Không thực thể nào vượt quy luật.

#### WORLD-037 — Phạm vi mô phỏng

Mô phỏng ba tầng: hiện diện chi tiết, khu vực đã biết cập nhật biến động quan trọng, ngoài phạm vi chỉ biến cố lớn. Nhất quán nhân quả, không cần mô phỏng từng cá thể.

#### WORLD-038 — Thời gian vận động của thế giới

Thế giới chỉ vận động khi game đang chạy, kể cả khi người chơi treo máy AFK. Khi thoát game, toàn bộ tiến trình thế giới, NPC, biến cố và cốt truyện dừng hẳn; khi mở lại game quyết toán thu thập hợp lệ theo BLTD-DEC-137 và áp dụng cơ chế thưởng tích lũy cơ bản (tiền và tu vi có trần thời gian, tính theo mức trung bình của map gần nhất đã vượt qua) theo `JOUR-003`, hoàn toàn không sinh vật phẩm rơi (loot) và không mô phỏng chiến đấu offline.

#### WORLD-039 — Tính vĩnh viễn của biến cố

Biến cố tuần hoàn hoặc độc nhất. Hệ quả có thể vĩnh viễn, làm nguyên nhân biến cố mới. Bỏ lỡ cơ duyên không chấm dứt hành trình.

#### WORLD-040 — Quyền tự quyết của NPC

NPC quan trọng có động cơ, nhận thức, hoàn cảnh riêng. Hành động vì mục đích riêng, có thể đổi mục tiêu/từ chối/phản bội/rời đi, không mặc định phục vụ nhân vật chính.

## 13. Kiến tạo thế giới — Giai đoạn II

Chủ dự án đã chốt khung thế giới cụ thể của Giai đoạn II (Vấn đề 57 → 68, ghi thành 16 mã thiết kế dưới đây), đối chiếu trực tiếp với `WorldMapArtwork.png`, [tài liệu tích hợp bản đồ](../World_Map_Integration_0.0.54.md), [danh mục nháp 133 map](../World_Map_Monster_Draft_0.0.54.md) và [thiết kế cảnh giới](../Realm_Progression_Design_0.0.54.md). Các quy tắc có hiệu lực ở cấp thiết kế; việc sửa dữ liệu catalog, `WorldMapCountries.txt`, đồ thị cạnh hay mã nguồn runtime cần tác vụ được ủy quyền riêng.

- [Địa lý, đại khu và kết nối](#dia-ly-dai-khu-va-ket-noi) · `GEO-001–004`
- [Dòng lịch sử và trần cảnh giới đại lục](#dong-lich-su-va-tran-canh-gioi-dai-luc) · `HIST-001–004`
- [Chủng tộc và di tích bản địa](#chung-toc-va-di-tich-ban-dia) · `CIV-001–002`
- [Quốc gia, tông môn và thế lực](#quoc-gia-tong-mon-va-the-luc) · `POL-001–004`
- [Mâu thuẫn thời đại và vị trí nhân vật chính](#mau-thuan-thoi-dai-va-vi-tri-nhan-vat-chinh) · `CONFLICT-001`, `PROTAG-001`

**Ghi chú đối chiếu dữ liệu bản đồ chờ xử lý ở bước triển khai** — Trên `WorldMapArtwork.png`, rìa Nam của `HT` (Hoàng Thổ Nguyên Dã) tiếp giáp biển nhưng danh mục nháp `.54` của `HT` chưa có node mang địa hình `Biển`; đồ thị cạnh tạm thời và vị trí polygon/nhãn `WorldMapCountries.txt` sẽ được chuẩn hóa theo các quy tắc `GEO-*` và `POL-*` khi thực hiện task dữ liệu bản đồ.

<a id="dia-ly-dai-khu-va-ket-noi"></a>

### Địa lý, đại khu và kết nối

#### GEO-001 — Quy mô thế giới

Bản đồ 133 địa điểm hiện tại đại diện cho một đại lục trên tinh cầu. Ngoài đại lục này còn có những vùng đất, đại dương và nền văn minh khác tồn tại độc lập.

#### GEO-002 — Mạng lưới kết nối, vùng tách biệt và hải vực mạo hiểm

Phần lớn quốc gia, tông môn và thế lực trên đại lục (kể cả đường thủy và cụm đảo ven bờ) có liên hệ qua giao thương, hợp tác, xung khắc, tranh chấp hoặc chiến tranh. Một số bộ tộc, tiểu quốc hoặc thế lực nhỏ tách biệt hoàn toàn nằm sau các vùng/map rào cản môi trường nội địa mà phàm nhân và tu sĩ cảnh giới thấp–trung bình không thể vượt qua, nhờ đó bảo tồn hoặc phát triển công pháp cổ xưa, khác biệt hoặc rất mạnh ở hướng đặc thù (tuân `WORLD-022`, không mặc định áp đảo tuyệt đối mọi công pháp hiện đại). Với bên ngoài đại lục, đại dương xa bị màn che hoặc hải vực dị biến từ cổ sử phong tỏa khiến sinh linh thông thường không nhận biết và không vượt ra các lục địa khác được; tuy nhiên các tộc vùng biển và nhóm mạo hiểm giả vẫn liều mạng vào vùng biển nguy hiểm rìa ngoài săn bắt, tìm kiếm nguyên liệu và bảo vật hiếm (càng hiểm càng quý, đôi khi lẫn cổ vật hoặc dị vật nguồn gốc bất minh) để mang về bán tại các vùng ven biển (`WORLD-032`, `WORLD-033`).

#### GEO-003 — Cấu trúc 5 đại khu trên đại lục chính

Đại lục là một khối liền đa cực gồm 5 đại khu địa hình–linh khí khớp với `WorldMapArtwork.png` (5 đại khu không đồng nhất với 5 quốc gia): **Thương Lam Trung Vực (`TL`)** ở Bắc & Trung tâm (dãy tuyết sơn khổng lồ phía Bắc, sông lớn đổ xuống hồ trung tâm có đảo thành và vùng đồng bằng rộng); **Tử Vân Cổ Vực (`TV`)** ở Tây Bắc (núi cao phủ mây tím, rừng/đầm hiểm trở, sông lớn dọc sườn tây đổ ra biển Tây-Nam); **Xích Diễm Chi Địa (`XD`)** ở Đông Bắc (núi lửa, dung nham, đá đỏ khô nóng, giáp biển rìa Đông); **Hoàng Thổ Nguyên Dã (`HT`)** ở Trung-Nam (vùng đất vàng khô cằn, đồi đá sa mạc, ốc đảo, giáp biển phía Nam); **Thanh Mộc U Cảnh (`TM`)** ở Đông Nam (rừng rậm, thác tầng, ngăn bởi sông lớn chảy từ hồ trung tâm ra vịnh và cụm đảo ven biển Đông Nam).

#### GEO-004 — Danh xưng đại lục và tinh cầu

Người đương thời trên đại lục quen gọi thế giới mình biết là **Tê Vân Đại Lục**. Chỉ trong cổ thư và di tích từ trước Đại Biến cố mới ghi tên cổ thật của vùng đất này là **Đoạn Hải Châu**, thuộc tinh cầu **Vạn Tượng Tinh**.

<a id="dong-lich-su-va-tran-canh-gioi-dai-luc"></a>

### Dòng lịch sử và trần cảnh giới đại lục

#### HIST-001 — Ba lớp đại thời đại

Lịch sử ảnh hưởng trực tiếp tới hiện tại chia làm ba lớp (`WORLD-021`): (1) **Viễn Cổ** — thời kỳ của cư dân/sinh linh bản địa đầu tiên và biến cố tổ tiên Nhân Tộc từ ngoài di cư tới, lưu dấu qua di tích tối cổ và một số vùng tách biệt; (2) **Thượng / Trung Cổ** — thời kỳ giao thoa, xung đột và hợp tác giữa bản địa và các nhánh di cư, đạt trình độ tu luyện rất cao trước khi sụp đổ bởi Đại Biến cố; (3) **Cận Cổ → Hiện tại** — thời kỳ phục hồi và tái lập trật tự quốc gia, tông môn, thế lực đương đại, văn minh hưng thịnh ổn định (`WORLD-002`) nhưng trần tu luyện thu hẹp và bí mật ngoài đại lục trở thành truyền thuyết.

#### HIST-002 — Cuộc di cư cổ xưa của Nhân Tộc

Tổ tiên phần lớn Nhân Tộc hiện tại di cư tới đại lục từ nơi khác trên tinh cầu ở thuở xa xưa theo tâm thế tị nạn/khai hoang sau đại họa, chiến tranh hoặc suy kiệt linh khí ở chốn cũ. Quá trình chung sống với cư dân/sinh linh bản địa cũ tạo nên lịch sử đa chiều gồm cả xung đột lãnh thổ–linh mạch lẫn hợp tác, gắn bó tình cảm, giao thoa công pháp và huyết mạch lai (`WORLD-025`), trước khi màn che/dị biến khép kín đường liên lạc với thế giới bên ngoài.

#### HIST-003 — Đại Biến cố cuối Trung Cổ

Đại Biến cố kết thúc thời Trung Cổ là sự kết hợp giữa thiên tai/dị biến linh khí quy mô lớn và đại chiến cổ đại tranh đoạt sinh tồn, làm tổn thương linh mạch đại lục (`WORLD-029`), tạo nên các vùng địa hình khắc nghiệt (`XD`, `TV`, `HT`), chia cắt các vùng tách biệt và làm đứt gãy truyền thừa cảnh giới cao. Về phạm vi xây dựng lore (`WORLD-020`): trước khi viết manh mối liên quan cần xác định hồ sơ **sự thật cốt lõi nội bộ** về nguyên nhân Đại Biến cố, màn che đại lục và sự đứt gãy truyền thừa, tách bạch sự thật khách quan với các bản ghi chép/lời kể theo góc nhìn trong thế giới, đồng thời để mở các chi tiết chưa ảnh hưởng tới nội dung hiện tại *(quyết định này khóa phương pháp và phạm vi lore, **chưa chốt nguyên nhân cụ thể** — không tự suy diễn hay viết thêm canon mới khi chưa được duyệt)*.

#### HIST-004 — Hệ 10 đại cảnh giới song hành (Tu Sĩ & Võ Tu) và trần đại lục hiện tại

Áp dụng `WORLD-007` trên thang 10 bậc đại cảnh giới khách quan đối xứng 1–1 giữa hai con đường (`CULT-002`): **Tu Sĩ** (`1. Luyện Khí → 2. Trúc Cơ → 3. Kết Đan → 4. Nguyên Anh → 5. Hóa Thần → 6. Luyện Hư → 7. Hợp Thể → 8. Đại Thừa → 9. Độ Kiếp → 10. Chân Tiên`) và **Võ Tu** (`1. Tôi Thể → 2. Thông Mạch → 3. Ngưng Huyết → 4. Võ Hồn → 5. Hóa Cảnh → 6. Phá Hư → 7. Kim Thân → 8. Chí Tôn → 9. Nghịch Kiếp → 10. Võ Tiên`), cùng các tầng hậu-phi-thăng sau bậc `10`. Phân biệt sự thật khách quan với nhận thức đương thời (`WORLD-020`, `COS-023`): trên Tê Vân Đại Lục hiện nay, cao thủ lộ diện phổ biến dừng ở bậc 5 (**Hóa Thần / Hóa Cảnh**), cực ít ẩn thế lão quái hoặc vùng tách biệt chạm bậc 6 (**Luyện Hư / Phá Hư**), còn các bậc `7 → 10` chỉ lưu dấu trong cổ thư và tàn tích. Bậc `10` (**Chân Tiên / Võ Tiên**) là ngưỡng rời tinh cầu (`COS-019`), sau đó mở tiếp các tầng cao hơn (`COS-016`).

<a id="chung-toc-va-di-tich-ban-dia"></a>

### Chủng tộc và di tích bản địa

#### CIV-001 — Đa tộc song hành và góc nhìn nhận thức khởi đầu

Về khách quan (`WORLD-001`), cả **Nhân Tộc** (`NhanToc`), **Yêu Thú** (`YeuThu` khai mở linh trí/hóa hình) và **Ma Tộc** (`MaToc`, chủng tộc đặc thù, không mặc định phe ác theo `WORLD-004`) đều có xã hội và lãnh địa riêng; **Linh Thể** (`LinhThe`) tồn tại hiếm tại linh mạch/bí cảnh cổ; **Con Lai** (`ConLai`) sống đan xen trong cộng đồng đa tộc. Về trải nghiệm nhận thức (`COS-023`), nguồn thông tin và góc nhìn ban đầu phụ thuộc vào **xuất thân, môi trường sống, văn hóa địa phương và những người nhân vật từng tiếp xúc**; người chơi **tự hình thành và cập nhật nhận thức** về các chủng tộc qua lời kể lẫn trải nghiệm thực tế trên hành trình — hệ thống không áp đặt định kiến cố định hay ép sẵn lập trường thiện/ác.

#### CIV-002 — Di tích cư dân bản địa cổ

Các nhánh người và sinh linh bản địa tồn tại từ trước cuộc di cư `HIST-002` nay gần như đã tuyệt tích, chỉ còn lại cổ mộ, phế tích, di vật, truyền thừa đứt gãy và một phần huyết mạch lai rải rác — trở thành chuỗi manh mối bí ẩn dẫn tới chân tướng lịch sử và lý do đại lục bị che giấu khỏi tinh cầu.

<a id="quoc-gia-tong-mon-va-the-luc"></a>

### Quốc gia, tông môn và thế lực

#### POL-001 — Cấu trúc quyền lực đa tầng

Bản đồ chính trị Tê Vân Đại Lục vận hành theo thế chân vạc của 3 quốc gia Nhân Tộc vắt qua các ranh giới sông núi tự nhiên, đan xen với các Đại Tông môn và thương hội hoạt động xuyên biên giới (`WORLD-017`, `WORLD-019`), một thế lực ngầm vươn khắp các vùng, các lãnh địa Yêu/Ma đối trọng ở vùng sâu và các thế lực nhỏ tách biệt.

#### POL-002 — Ba Quốc gia Nhân Tộc

Ba quốc gia Nhân Tộc chủ đạo gồm: (1) **Đại Cảnh** (đồng bằng và hồ lớn trung tâm `TL` kéo lên các quan ải chân Tuyết Sơn Bắc và rìa đông `TV` — vương triều tập quyền lâu đời, đông dân, mặt Bắc đóng trọng binh trấn ải); (2) **Đông Minh Quốc** (hạ lưu sông lớn, vịnh đảo `TM` vắt sang bờ biển nam `XD` — quốc gia cảng thị giàu có, hoàng thất chia sẻ quyền lực với đại thương hội và các đoàn tàu mạo hiểm săn bảo vật biển xa); (3) **Kim Sa Quốc** (dải sa mạc vàng, ốc đảo, mỏ khoáng và bờ biển Nam `HT` sang rìa Tây-Nam `TV` — liên minh giữa vương đình và các thành chủ ốc đảo thiện chiến).

#### POL-003 — Thế lực ngầm xuyên vùng (Ám Lưu Hội)

**Ám Lưu Hội** là mạng lưới ẩn danh có chân rết khắp 3 quốc gia, các thị trấn biên thùy và thương cảng; nắm đường dây buôn tin tức/tình báo (`WORLD-035`), chợ đen và ủy thác ngầm. Bề ngoài tổ chức giữ thái độ trung lập thuần vì lợi ích, nhưng tầng chóp bu thực chất âm thầm thu gom cổ vật và truy tìm manh mối về Đại Biến cố cùng bí mật bên ngoài Đoạn Hải Châu.

#### POL-004 — Đại Tông môn, thế lực Yêu/Ma và vùng ẩn thế

Bốn Đại Tông môn độc lập của Nhân Tộc gồm: **Băng Ngọc Kiếm Tông** (`TL-04 Băng Ngọc Tiên Sơn`, kiếm đạo/công phạt), **Vạn Mộc Đan Cốc** (rìa rừng linh thảo `TM`, luyện đan/linh dược/linh tu), **Thiết Bích Thiên Công** (`HT-24 Nhai Thành Thiết Bích` giáp `XD`, luyện khí/pháp bảo/trận pháp/hộ thể) và **Tử Vân Huyền Tông** (`TV-12 Tử Vân Quan`, nửa chính nửa tà, thần thức/phù lục/thân pháp/khảo cổ). Bốn cực Yêu/Ma đối trọng gồm: **Thương Lâm Yêu Đình** (rừng sâu & đầm lầy `TM`), **Bắc Lĩnh Tuyết Yêu** (đỉnh sâu Tuyết Sơn `TL`), **Xích Diễm Ma Vực** (núi lửa & dung nham `XD`) và **U Minh Cổ Giáo** (thâm cốc mây tím chướng khí `TV`). Ngoài ra có 2–3 điểm ẩn thế không lộ trên bản đồ ban đầu nằm sau các map rào cản môi trường cực hạn (`GEO-002`).

<a id="mau-thuan-thoi-dai-va-vi-tri-nhan-vat-chinh"></a>

### Mâu thuẫn thời đại và vị trí nhân vật chính

#### CONFLICT-001 — Trục mâu thuẫn hiện tại và lớp bí mật ngoài đại lục

Mặt bằng thời đại hiện tại vận động quanh hai trục chính: (A) cạnh tranh linh mạch hữu hạn, di tích cổ mới lộ diện, nguồn bảo vật từ hải vực nguy hiểm và (B) sự rạn nứt cán cân quyền lực giữa triều đình – tông môn cùng va chạm biên giới với Yêu/Ma Tộc. Với trục (C) — những vết nứt của màn che đại lục và chân tướng về Vạn Tượng Tinh bên ngoài: **manh mối, tri thức và kỳ ngộ** quyết định **nhận thức** của người chơi (có thể biết tới sớm nếu gặp đúng cơ duyên nhưng chưa đủ sức chạm tới), còn **cảnh giới và năng lực thực tế** quyết định **khả năng tiếp cận, kiểm chứng hoặc vượt qua màn che**. Không khóa theo tỷ lệ `%` hoàn thành bản đồ hay nhiệm vụ, và giữ nguyên `DIR-07` không ép mọi hành trình về một kết cục duy nhất (`true ending`).

#### PROTAG-001 — Xuất phát điểm của nhân vật chính

Nhân vật chính không mang thân phận "thiên mệnh chi tử" định sẵn mà bước vào thế giới từ vị thế nhỏ bé với biến thiên nhẹ ngay trong phần mở đầu (`OPEN-03`): có thể là phàm nhân chưa biết võ học/tu tiên là gì, trẻ mồ côi, con của một tu sĩ, hoặc vô tình chạm một mảnh truyền thừa nhỏ — trải qua biến cố mở màn rồi bước ra hành trình riêng từ 5 vùng xuất thân (`TL-16`, `TV-20`, `XD-11`, `TM-12`, `HT-17`).
## 14. Cơ chế cốt lõi và trải nghiệm chơi — Giai đoạn III

Chủ dự án đã chốt các cơ chế gameplay và trải nghiệm cốt lõi của Giai đoạn III (Vấn đề 69 → 79, ghi thành 22 mã thiết kế dưới đây), cụ thể hóa các quy luật thế giới ở Giai đoạn I–II cùng các nguyên tắc định hướng `DIR-01…07` và `OPEN-01…06`. Các quy tắc có hiệu lực ở cấp thiết kế; thông số cân bằng chi tiết, tên thuật ngữ hiển thị cuối cùng và mã nguồn runtime cần tác vụ được ủy quyền riêng.

- [Tu luyện, linh căn, công pháp và đạo lộ](#tu-luyen-linh-can-cong-phap-va-dao-lo) · `CULT-001–007`
- [Lữ hành bản đồ, biến cố chờ, kỳ ngộ và đồng hành](#lu-hanh-ban-do-bien-co-cho-ky-ngo-va-dong-hanh) · `JOUR-001–006`
- [Chiến đấu tổ đội, pháp bảo, bí cảnh, nghề phụ và kinh tế](#chien-dau-to-doi-phap-bao-bi-canh-nghe-phu-va-kinh-te) · `ECON-001–006`
- [Phần mở đầu, giao diện và định hướng mỹ thuật – âm thanh](#phan-mo-dau-giao-dien-va-dinh-huong-my-thuat-am-thanh) · `PRES-001–003`

**Ghi chú phần còn mở chờ đặc tả (`#438#issuecomment-7423992056` & chốt `Q-R02-01…04` ngày `05/12/2026`)** — Đã chốt chính thức danh xưng **Võ Tu** cùng 10 bậc cảnh giới và cơ chế song tu (`CULT-002`), công thức phạt Thiên Quan tối đa `1` tiểu cảnh giới (`CULT-005`), gán cơ chế ảo cảnh/giảm loot vào **Tẩu Hỏa Nhập Ma** (`CULT-007`), mở Hòm đồ không tạm dừng game và trừ thời gian chế tạo theo thời gian offline (`ECON-005`). Các phần còn để mở cho bước đặc tả riêng gồm: nguyên nhân cụ thể của Đại Biến cố/màn che (`HIST-003`), con số trần thời gian tích lũy offline (`JOUR-003`), bảng số cân bằng Thiên Quan (`CULT-005`) và hợp đồng giao dịch Save/Load chống nhân đôi.

<a id="tu-luyen-linh-can-cong-phap-va-dao-lo"></a>

### Tu luyện, linh căn, công pháp và đạo lộ

#### CULT-001 — Khai mở linh căn và tính trung tính của Vô Linh Căn

Đầu game người chơi chưa biết linh căn của nhân vật và chưa dùng công pháp, tâm pháp hay võ học theo linh căn/ngũ hành, mà chỉ sử dụng các võ học cơ bản gắn với vũ khí sơ khởi. Chỉ khi gặp đúng địa điểm, nhân vật hoặc sự kiện kiểm tra/khai phá căn cốt, thiên hướng linh căn mới được hé lộ (`COS-023`). **Vô Linh Căn** (`COS-005`) đóng vai trò tương đương một **linh căn trung tính** trong vòng tương khắc: không được hưởng cộng hưởng/giảm nhẹ nhờ khắc chế thuộc tính nhưng cũng không bị khuếch đại bất lợi do bị khắc hệ (trong môi trường áp chế như Thiên Quan `CULT-005` vẫn chịu mức tác động cơ bản chứ không miễn nhiễm), không cản trở tu luyện hay lựa chọn võ đạo và vẫn có thể biến đổi về sau theo `WORLD-014`.

#### CULT-002 — Hai con đường song hành (Võ Tu & Tu Sĩ), cơ chế Song Tu và chỉ số Thần Thức

Phân tách rõ **Tâm Pháp / Công Pháp** với **Võ Học / Pháp Thuật** theo hai con đường có hệ 10 đại cảnh giới đối xứng riêng (`HIST-004`) và **cho phép nhân vật tu đơn lẻ hoặc song tu đồng thời cả hai đường** (mỗi đường có **thanh tu vi và mốc vượt Thiên Quan độc lập riêng**): (1) **Võ Tu** (`Tôi Thể → Thông Mạch → Ngưng Huyết → Võ Hồn → Hóa Cảnh → Phá Hư → Kim Thân → Chí Tôn → Nghịch Kiếp → Võ Tiên`) chuyên võ học vũ khí, sát thương vật lý (không cộng hưởng linh căn), xuyên giáp, phá phòng thủ, **không tốn linh lực** — **không thêm thanh thể lực riêng**, giới hạn nền là **thời gian hồi chiêu và nhịp vận chiêu**, chỉ một số võ học đặc thù mới kèm điều kiện kích hoạt/nối chiêu hoặc suy yếu sau sử dụng; (2) **Tu Sĩ** (`Luyện Khí → Trúc Cơ → … → Chân Tiên`) chuyên công pháp phép thuật và thần thông, **tốn linh lực**, cộng hưởng linh căn và dùng được các chiêu thức tác động lên **Thần Thức**. **Thần Thức** là **chỉ số nền tảng về sức mạnh và độ ổn định tinh thần** (không phải tên một chiêu thức): Võ Tu cảnh giới cao hoặc dùng trang bị/pháp bảo phù hợp vẫn đạt phòng thủ thần thức cao, và người chơi tự do học chéo/song tu tùy theo cách phân bổ thời gian, tài nguyên và ô kỹ năng.

#### CULT-003 — Bí tịch nhiều phần và tiến trình lĩnh hội

Tâm pháp và võ học có thể gồm **1 hoặc nhiều phần**; bắt buộc học và nắm phần trước mới tiếp nhận được phần sau (`WORLD-013`). Các bộ nhiều phần chia thành nhiều dạng: có dạng càng thu thập đầy đủ càng tăng sức mạnh/hiệu ứng, có dạng vận hành như chuỗi liên hoàn (**combo**, phổ biến ở tâm pháp/võ học vũ khí — mỗi phần mở thêm chiêu thức nối vào chuỗi). Cơ chế này cho phép đầu game nhân vật có thể sớm chạm tới bí tịch quý nhưng mới hiểu được phần đầu cơ bản, còn các phần sau phải thu thập và lĩnh hội dần qua kỳ ngộ, truyền thụ hoặc khám phá.

#### CULT-004 — Tự do kiêm tu và thành thạo qua thực hành

Người chơi được tự do học và làm bất cứ điều gì mình muốn miễn sẵn sàng dành thời gian cho hướng đó: muốn rèn đúc hoặc luyện đan/chế thuốc giỏi phải tự kiếm nguyên liệu và chế tạo đủ số lần để thăng cấp kỹ năng; muốn tinh thông võ học cũng phải sử dụng nhiều lần để tăng **độ thành thạo** kết hợp đi tìm các phần công pháp/công thức bậc cao hơn.

#### CULT-005 — Đột phá qua Map Thiên Quan độc chiến và hậu quả thất bại

Mỗi mốc đột phá cảnh giới là một **Map Thiên Quan có độ khó rất cao** (kể cả đầu game) và **bắt buộc đi một mình (độc chiến)** dù tổ đội đang có đồng đội hay không. Tại Thiên Quan, **mọi linh căn — kể cả Vô Linh Căn — đều chịu mức tác động cơ bản (base debuff)**; quan hệ tương khắc chỉ làm tăng hoặc giảm so với mức cơ bản chứ không miễn nhiễm hoàn toàn (ví dụ tại Thiên Quan hệ Hỏa: Vô Linh Căn chịu đúng mức cơ bản, không bị tăng nặng thêm như hệ Mộc nhưng cũng không được giảm nhẹ như hệ Thủy; *ví dụ minh họa, không lấy làm thông số cân bằng*). Các vật phẩm khắc chế giúp **giảm độ khó thực tế chứ không bắt buộc để được khiêu chiến**, kèm **cửa sổ nhắc nhở gợi ý** trước khi vào (không bắt buộc) và bảo đảm cả `Võ Tu`, `Tu Sĩ` (hoặc song tu, đột phá đường nào vào Thiên Quan độc chiến của đường đó) lẫn `Vô Linh Căn` đều có đường vượt qua. Khi đột phá thất bại, nhân vật chịu **debuff suy yếu tạm thời** (giảm công kích, máu tối đa, linh lực tối đa…) và **bị trừ tu vi theo lũy tiến có trần**: lần thất bại đầu trừ **`30%` tu vi của tiểu cảnh giới hiện tại** (phải đi tích lũy lại để thử tiếp); nếu thất bại liên tiếp ở cùng mốc, mỗi lần sau cộng thêm **`+50%` của số tu vi đã trừ ở lần liền trước** (`30%` → `45%` → `67.5%` → chạm trần `100%`), **mức phạt nặng nhất là tụt tối đa `1 tiểu cảnh giới`** trong cùng đại cảnh giới (không hạ đại cảnh giới).

#### CULT-006 — Thọ nguyên gắn với bước ngoặt hành trình

Thọ nguyên của nhân vật thay đổi **theo các bước ngoặt quan trọng của hành trình**; các tuyến ngoại truyện hoặc kỳ ngộ chỉ tác động tới thọ nguyên nếu có **ảnh hưởng đáng kể tới mạch cốt truyện chính**. Hoạt động sinh hoạt thường ngày, chiến đấu, tu luyện hay treo máy AFK **không trực tiếp tiêu hao thọ nguyên** (không xảy ra chết già do treo máy), đồng thời giữ nhịp hợp lý để chặng cốt truyện về sau gắn liền với yêu cầu cảnh giới và thọ nguyên cao hơn.

#### CULT-007 — Khai mở Đạo Tâm và tách bạch Tâm Ma với Tẩu Hỏa Nhập Ma

Các kỳ ngộ, sự kiện và cốt truyện cung cấp đủ lựa chọn phù hợp với nhiều hướng đi khác nhau để ngầm tích lũy dấu ấn hành trình. Đầu game chưa hiển thị Đạo Tâm; khi đạt cảnh giới bắt đầu rèn luyện Đạo Tâm mới xuất hiện kỳ ngộ để người chơi chọn hướng **Đạo Tâm** phù hợp dựa trên quá trình trước đó và mở thông tin Đạo Tâm (`WORLD-009–011`). **Tâm Ma** (`WORLD-011`) và **Tẩu Hỏa Nhập Ma** (`WORLD-012`) là **hai trạng thái khác nhau**: (1) **Tâm Ma** chỉ ảnh hưởng tâm cảnh/Thần Thức (suy yếu Thần Thức, giảm chống chịu Thần Thức, tăng sát thương nhận từ chiêu thức Thần Thức/tâm linh; **không gây ảo giác và không làm thay đổi quái vật hay tỉ lệ rơi vật phẩm**); (2) **Tẩu Hỏa Nhập Ma** là mất kiểm soát linh khí/nội tức (có thể khởi phát do Tâm Ma hoặc cưỡng ép luyện vượt tầm), kích hoạt trạng thái **ảo cảnh loạn khí**: **giao diện (UI) và hình ảnh game biến đổi**, **quái vật xuất hiện mạnh hơn**, **tỉ lệ đánh trúng của nhân vật giảm**, và **tỉ lệ rớt đồ giảm cực mạnh (gần như bằng `0`)**.

<a id="lu-hanh-ban-do-bien-co-cho-ky-ngo-va-dong-hanh"></a>

### Lữ hành bản đồ, biến cố chờ, kỳ ngộ và đồng hành

#### JOUR-001 — Di chuyển từng chặng, tầm nhìn bản đồ và trung tâm vùng

Không có cơ chế tự động di chuyển xuyên nhiều map; mặc định người chơi chọn map nào thì nhân vật đánh/lữ hành tiếp tại map đó *(ý tưởng AFK gộp các map lân cận đã vượt qua hoàn toàn chỉ giữ để cân nhắc về sau, chưa thuộc phạm vi hiện tại)*. Địa điểm mà người chơi đã có thông tin rõ vị trí sẽ hiện **điểm sáng** trên bản đồ để chọn hướng đi kế tiếp. Mỗi địa hình, quốc gia hoặc vùng đất có **một trung tâm sầm uất**, nơi có thể **mua bản đồ địa phương** để mở phần lớn tầm nhìn xung quanh; riêng các **địa điểm ẩn và bí cảnh không được đánh dấu trên bản đồ** dù đã mở tầm nhìn vùng đó, chỉ khi đi ngang qua mới xuất hiện lựa chọn có vào hay không.

#### JOUR-002 — Ranh giới Biến cố chờ khi AFK, khi rời map và Đầu mối đã lưu

Cụ thể hóa `OPEN-01`, `OPEN-05` và `WORLD-038`: khi phát sinh lựa chọn quan trọng lúc đang AFK tại chỗ (*pending decision*), dòng sự kiện thế giới tạm dừng trong khi vòng lặp idle vẫn tiếp tục. Nếu người chơi **chủ động rời sang map khác**, **đồng hồ sự kiện thế giới tiếp tục chạy lại** (không để một sự kiện treo khóa thế giới vô thời hạn), và kết quả xử lý phân theo bản chất sự việc — tách rõ **đầu mối đã lưu** với **pending decision**: (1) **Sự kiện Chính tuyến** chuyển thành **đầu mối Chính tuyến đã lưu**, hiển thị thông báo để người chơi biết quay lại map đó tiếp tục; (2) **Kỳ ngộ tức thời** (như gặp người bị cướp chặn đường) khi rời map hoặc chọn bỏ qua đều tính là đã bỏ mặc sự việc, không lặp lại cảnh cũ nhưng có thể sinh **nhân quả về sau**; (3) **Địa điểm / di tích tĩnh** (như cửa động phủ cổ) nếu còn tồn tại thì người chơi vẫn có thể quay lại thám hiểm sau.

#### JOUR-003 — Thưởng tích lũy cơ bản khi tắt ứng dụng

Hòa giải chính thức với `WORLD-038`: khi tắt game, toàn bộ tiến trình thế giới, NPC, biến cố và cốt truyện dừng lại; khi mở lại game, người chơi nhận **thưởng cơ bản gồm tiền và tu vi**, tính theo **mức trung bình của map gần nhất đã vượt qua (không tính theo map đang đứng)** và có **trần thời gian tích lũy** *(thông số cụ thể để cân bằng sau)*. BLTD-DEC-137 bổ sung khoản thu thập có căn cứ theo khu vực và hoạt động đủ điều kiện. Không tự bổ sung rơi vật phẩm chiến đấu (loot) và không mô phỏng chiến đấu offline; bước đặc tả kỹ thuật sẽ khóa cơ chế chống nhận lặp khi tải lại save, đổi slot hoặc thay đổi đồng hồ hệ thống.

#### JOUR-004 — Giao diện NPC và Kỳ ngộ dạng lớp phủ Visual Novel

Khi tương tác NPC hoặc diễn ra kỳ ngộ, nhân vật và khung thoại hiển thị theo dạng **layout Visual Novel đè lên trên và làm tối nhẹ màn hình hiện tại** để người chơi tập trung đọc và tự đưa ra lựa chọn (không tự trôi chữ), trong khi ở lớp nền bên dưới **gameplay AFK vẫn tiếp diễn bình thường**.

#### JOUR-005 — Tách riêng nút Ký sự hành trình và Tin đồn / Tình báo

Tách rõ các nút chức năng trên giao diện để người chơi dễ nhận biết: **Ký sự hành trình** (ghi nhận diễn biến AFK và các đầu mối Chính tuyến / Kỳ ngộ đang theo dõi) và **Tin đồn / Tình báo** tại trung tâm sầm uất (`WORLD-035`, `POL-003` — tin đồn nghe ngóng miễn phí có thể thật, giả hoặc trễ hạn; tình báo mua của **Ám Lưu Hội** chuẩn xác hơn).

#### JOUR-006 — Độc hành ngoài thế lực, cơ chế mời Đồng đội / Đạo lữ và biến cố Chia tay

Các tông môn, quốc gia và thế lực vẫn vận hành trên đại lục, nhưng **tạm thời người chơi không gia nhập vào thế lực nào**. Qua các **chuỗi kỳ ngộ dài**, cách phản ứng của người chơi tích lũy **Thiện cảm / Thù ghét** với NPC (`WORLD-040`). **Trước khi gia nhập:** khi được ngỏ lời mời vào tổ đội (nhân vật thứ 2 / thứ 3) hoặc kết Đạo lữ, NPC có thể **đồng ý hoặc từ chối** tùy theo thiện cảm, tính cách, hoàn cảnh và mục tiêu riêng. **Sau khi gia nhập:** NPC vẫn giữ tâm nguyện và quan điểm riêng; nếu nảy sinh mâu thuẫn lớn sẽ **kích hoạt biến cố hòa giải hoặc chia tay**, **không bao giờ tự ý bỏ đội ngầm khi đang AFK hay chỉ vì tụt ngưỡng thiện cảm**. Mọi sự **chia tay vĩnh viễn** phải đi qua **biến cố có lựa chọn của người chơi** (người chơi được thu hồi trang bị/pháp bảo đã cấp; cảnh giới, công pháp và năng lực đã lĩnh hội vẫn thuộc về NPC); sau chia tay hoặc khi không gia nhập, NPC tiếp tục cuộc đời độc lập trên đại lục và có thể tái ngộ.

<a id="chien-dau-to-doi-phap-bao-bi-canh-nghe-phu-va-kinh-te"></a>

### Chiến đấu tổ đội, pháp bảo, bí cảnh, nghề phụ và kinh tế

#### ECON-001 — Bồi dưỡng đồng đội tổ đội, quyền sở hữu khi chia tay và không phạt thua ở map thường

Các nhân vật phụ trong tổ đội (nhân vật thứ 2 / thứ 3) được trang bị, xếp kỹ năng và bồi dưỡng đầy đủ tương tự nhân vật chính từ mốc cảnh giới/cấp độ/công pháp lúc chiêu mộ (nhưng không được đi cùng vào Map Thiên Quan theo `CULT-005`). Nếu chia tay qua biến cố lựa chọn (`JOUR-006`), người chơi **được thu hồi lại trang bị và pháp bảo đã cấp**, trong khi **cảnh giới, công pháp và năng lực NPC đã lĩnh hội vẫn thuộc về NPC**. Khi thất bại ở **map thường**, người chơi **không chịu thiệt hại** gì (`OPEN-04`).

#### ECON-002 — Pháp bảo và vật phẩm đặc thù giới hạn lượt dùng

Ngoài các ô trang bị mặc trên người, hệ thống có lớp **vật phẩm giới hạn số lần sử dụng** (đặt chung nhóm cơ chế với bình máu, thuốc linh lực…) mang tác dụng đặc thù như tế luyện, công kích/phòng ngự Thần Thức (ví dụ: khiên kháng phép chống tấn công thần thức giới hạn 3 lần dùng). Khi dùng hết số lần quy định, vật phẩm hoặc **bị vô hiệu hóa (cần sửa chữa để dùng lại)**, hoặc **biến mất vĩnh viễn** đối với các bảo vật tiêu hao một chiều (đồ được tặng hộ thân, di vật truyền thừa…).

#### ECON-003 — Quy mô Bí cảnh, khả năng quay lại và quy tắc giữ/mất vật phẩm

Trải nghiệm bên trong Bí cảnh / Động phủ kết hợp theo quy mô (`WORLD-031`): nơi nhỏ gọn theo đợt quái + Boss + kỳ ngộ đầu/cuối; nơi lớn là hành trình nhiều chặng kết hợp chiến đấu và lựa chọn rẽ nhánh. Với **bí cảnh độc nhất** (không lặp theo chu kỳ), khả năng quay lại **tùy thuộc bản chất và trạng thái thực tế của từng nơi** (có nơi đóng/sụp đổ vĩnh viễn, có nơi cấu trúc còn tồn tại thì vẫn vào lại được — không quy chụp mọi bí cảnh độc nhất chỉ được bước vào đúng một lần); khi thất bại vẫn **giữ lại các vật phẩm đã thu được trước đó**, nhưng **các phần thưởng độc nhất đã lấy sẽ không tái tạo lại**. Với **bí cảnh tuần hoàn**, thất bại sẽ **mất toàn bộ vật phẩm thu được trong chuyến thất bại đó**.

#### ECON-004 — Rơi vật phẩm theo mức tiến hóa và linh trí của sinh vật

Các loài ác thú, dã thú cấp thấp / cảnh giới thấp chưa phát triển linh trí, chưa hóa hình người và chưa có trang bị thì **không rơi đồ trang bị** (chỉ rơi nguyên liệu cơ thể tự nhiên). Chỉ những yêu thú đã tu luyện lâu năm, khai mở linh trí, hóa hình tương tự con người (hoặc mang bảo vật) cùng kẻ địch Nhân/Ma mới có thể rơi trang bị, pháp bảo và công pháp (`WORLD-028`).

#### ECON-005 — Hòm đồ không tạm dừng game, mở khóa dần Nghề phụ và chế tạo tức thời / có thời gian

Việc **mở Hòm đồ, thao tác trang bị hay Chế tạo đều diễn ra bình thường mà không làm tạm dừng (pause) gameplay AFK**. Khởi đầu game người chơi chưa có các tính năng **rèn đúc, khảm nạm, luyện đan**; các cơ chế này sẽ **mở khóa dần sau phần mở đầu** vừa dẫn dắt cốt truyện vừa hướng dẫn cơ chế. Sau khi mở khóa, các mục chế tạo thông thường hoàn tất **tức thời**, riêng một số **đan dược, trang bị hoặc pháp bảo đặc biệt cần thời gian chế tạo** — thời gian chờ của các mẻ này **được khấu trừ cả theo thời gian nghỉ offline** (trong trần tích lũy của `JOUR-003`). Nguyên liệu được **tiêu hao ngay khi bắt đầu chế tạo**; xác suất thành công và phẩm chất đầu ra tỉ lệ thuận với **độ thành thạo** và **phẩm cấp nguyên liệu đầu vào** *(bước đặc tả kỹ thuật sẽ khóa giao dịch lưu/tải chống nhân đôi vật phẩm)*.

#### ECON-006 — Hai hệ tiền tệ tỷ giá cố định, biến động giá hàng hóa địa phương và Chợ Đen / Đấu Giá

Hệ thống kinh tế dùng 2 loại tiền tệ chính với **tỷ giá quy đổi đơn vị tiền cố định toàn cục** (`WORLD-034`): **Tiền phàm** (`100 Xu = 1 Bạc`, `100 Bạc = 1 Vàng`), **Linh thạch** (`100 Hạ phẩm = 1 Trung phẩm`, `100 Trung phẩm = 1 Thượng phẩm`) và cầu đổi qua lại cố định ở bậc **Vàng** (**`10 Vàng = 1 Linh thạch Hạ phẩm`**). Yếu tố biến động nằm ở **giá vật phẩm theo địa phương và cung cầu** chứ không phải tỷ giá đổi tiền (mỗi vật phẩm có giá gốc mặc định nhưng ví dụ cùng một thanh kiếm có thể giá `10 Xu` ở vùng A và `7 Xu` ở vùng B theo `WORLD-033`). Khi **đổi vật phẩm lấy vật phẩm**, xác suất NPC đồng ý/từ chối phụ thuộc tương quan giá trị quy đổi (ví dụ món `10 Vàng` rất dễ thành công khi đồ đưa ra `> 15 Vàng`, nhưng vẫn có xác suất nhỏ đồng ý ở mức `9 Vàng`). Hàng tại **Chợ Đen và Đấu Giá** tập trung đồ hiếm có chỉ số ngẫu nhiên **tiệm cận mức tối đa**.

<a id="phan-mo-dau-giao-dien-va-dinh-huong-my-thuat-am-thanh"></a>

### Phần mở đầu, giao diện và định hướng mỹ thuật – âm thanh

#### PRES-001 — Biến thiên mở đầu ngẫu nhiên nhẹ và mở khóa giao diện tuần tự

Cụ thể hóa `OPEN-03` và `PROTAG-001`: mỗi lượt `New Game` gieo ngẫu nhiên nhẹ một số chi tiết hoàn cảnh/kỷ vật/người gặp đầu tiên để không lần nào giống hệt lần nào, còn **ngã rẽ bước ra thế giới** do người chơi tự chọn trong biến cố mở màn; nội dung mở đầu cũ (như tuyến Hàn Vụ trước đây) cần sửa đổi lại để khớp với GDD mới. Giao diện áp dụng **mở khóa tuần tự (Progressive HUD)**: đầu game chỉ hiện những chức năng cơ bản đang có, các hệ thống chuyên sâu (Tu luyện/Linh căn, Rèn/Khảm/Đan, Tin tức/Tình báo, Tổ đội, Đạo Tâm…) ẩn đi và mở dần đúng lúc người chơi chạm tới cơ chế.

#### PRES-002 — Giao diện hai lớp và vai trò của Ngày/Đêm – Thời tiết

Hiển thị thông tin theo **hai lớp**: bề mặt giao diện chính dùng ngôn từ tu tiên tự nhiên, gọn sạch (không phơi biến số kỹ thuật thô kiểu dev), trong khi rê chuột xem tooltip hoặc mở bảng chi tiết vẫn cung cấp con số làm tròn rõ ràng để tính toán trang bị và kỹ năng. Chu kỳ **Ngày/Đêm, Pha trăng và Thời tiết** tạm thời đóng vai trò nền thẩm mỹ thư giãn, nhưng giữ sẵn khả năng kết nối điều kiện kích hoạt cốt truyện và kỳ ngộ cho các giai đoạn sau.

#### PRES-003 — Mỹ thuật Thủy mặc / Tranh cổ và Âm thanh cổ phong

Phong cách hình ảnh chủ đạo toàn dự án là **thủy mặc, mực nước, tranh cổ** thống nhất giữa cảnh nền, giao diện và tranh nhân vật Visual Novel (`JOUR-004`). Âm thanh lúc lữ hành/AFK ưu tiên tiếng động thiên nhiên kết hợp nhạc cụ cổ phong êm dịu để treo máy lâu không mệt tai, chỉ chuyển sang tiết tấu dồn dập kịch tính khi bước vào Boss, Map Thiên Quan (`CULT-005`), trạng thái Tẩu Hỏa Nhập Ma (`CULT-007`) hoặc biến cố nguy kịch.

## 15. Thiết kế Lát cắt dọc đầu tiên (Vertical Slice) và đối chiếu hệ thống — Giai đoạn IV

Chủ dự án đã chốt phạm vi kiểm chứng thực tế của Giai đoạn IV (Vấn đề 80 → 84, ghi thành 5 mã thiết kế dưới đây), khép lại khung GDD từ thế giới quan đến lát cắt dọc đầu tiên theo `OPEN-06`. Chi tiết kịch bản thoại cho từng biến thiên mở đầu sẽ được biên soạn riêng trong bước sản xuất nội dung sau khi được ủy quyền.

- `SLICE-001` — Phạm vi vùng đất và đích trải nghiệm
- `SLICE-002` — Khung chính tuyến và 3 mẫu kỳ ngộ kiểm chứng
- `SLICE-003` — Nhịp độ 3 chặng và mật độ kỳ ngộ
- `SLICE-004` — Danh mục nội dung tối thiểu (≥9 vũ khí khởi đầu)
- `SLICE-005` — Phân loại hệ thống hiện có và tiêu chí nghiệm thu

#### SLICE-001 — Phạm vi vùng đất và đích trải nghiệm của Vertical Slice đầu tiên

Chọn cụm **`TL-16 · Vọng Hồ Bình Xuyên` ↔ `TL-17 · Trung Tâm Thành`** cùng các node đồng bằng, hồ nước, rừng rậm lân cận thuộc Thương Lam Trung Vực (khoảng 6–10 node kết nối chặt) làm Lát cắt dọc đầu tiên (`OPEN-06`). Ngay trong khuôn khổ Slice, mỗi lượt `New Game` vẫn gieo **2–3 biến thiên hoàn cảnh/kỷ vật mở đầu** cùng lựa chọn ngã rẽ dẫn vào vùng `TL`. Đích trải nghiệm trọn vòng của Slice kéo dài từ **Phàm nhân dùng võ học vũ khí cơ bản → Khai mở Linh căn & mở khóa Chợ/Rèn/Đan/Tin tức tại `TL-17` → Kỳ ngộ / Tổ đội / Động phủ → Vượt Map Thiên Quan độc chiến đột phá lên đại cảnh giới bậc 2 (`Trúc Cơ` với Tu Sĩ hoặc `Thông Mạch` với Võ Tu, hoặc cả hai nếu song tu)**.

#### SLICE-002 — Khung chính tuyến và bộ 3 kỳ ngộ mẫu kiểm chứng

Khung thử nghiệm thế giới dẫn nhân vật từ biến cố mở đầu ở `TL-16` tới `TL-17` bước chân vào giới tu hành, khám phá các vùng quanh thành để gom công pháp cùng vật phẩm khắc chế debuff rồi chinh phục Thiên Quan Trúc Cơ; tin đồn tại `TL-17` và cổ vật trong động phủ chỉ gợi mở nhẹ bối cảnh thời đại (`CONFLICT-001`), chưa lộ sớm bí mật ngoài đại lục *(kịch bản chi tiết từng mở đầu chưa khóa cứng, sẽ soạn riêng)*. Trong Slice bố trí đủ **3 mẫu kỳ ngộ tiêu biểu** qua lớp Visual Novel (`JOUR-004`): (1) **1 chuỗi kỳ ngộ NPC nhiều chặng** đủ lựa chọn đạo tâm để kiểm chứng thiện cảm/thù ghét cùng cơ chế mời/từ chối gia nhập nhân vật thứ 2 vào tổ đội (`JOUR-006`); (2) **1 biến cố tức thời trên đường** mà bỏ qua là khép lại vĩnh viễn kèm nhân quả về sau (`JOUR-002`); (3) **1 động phủ/bí cảnh nhỏ ẩn** trên đường chứa phần tiếp theo của bí tịch nhiều phần (`CULT-003`) hoặc nguyên liệu khắc chế Thiên Quan.

#### SLICE-003 — Nhịp độ 3 chặng và mật độ kỳ ngộ khi treo máy

Nhịp trải nghiệm của Slice chia làm 3 chặng: **Chặng 1 (`TL-16 → TL-17`)** gọn gàng để dẫn người chơi tới thành trung tâm; **Chặng 2 (ngao du vùng `TL`)** thong thả mở Linh căn, định hình hướng `Võ Tu` / `Tu Sĩ` (hoặc song tu), mở nghề phụ, giao thương và đi kỳ ngộ; **Chặng 3 (`Map Thiên Quan` bậc 2 — `Trúc Cơ / Thông Mạch` độc chiến)** là ngưỡng thử thách rất khó (mọi linh căn kể cả Vô Linh Căn đều chịu tác động cơ bản theo `CULT-005`; vật phẩm khắc chế debuff và bảo vật dùng theo lượt `ECON-002` giúp giảm rõ rệt độ khó thực tế nhưng không khóa cứng điều kiện khiêu chiến). Các diễn biến nhỏ tự ghi vào **Ký sự**; các kỳ ngộ dừng chờ lựa chọn xuất hiện có chọn lọc, mang dấu ấn riêng từng vùng thay vì spam sự kiện ngẫu nhiên lặp lại.

#### SLICE-004 — Danh mục nội dung tối thiểu của Vertical Slice

Giai đoạn khởi đầu có **tối thiểu 9 loại vũ khí sơ khởi** gắn liền và tạo khác biệt thực tế theo từng hoàn cảnh xuất thân biến thiên của nhân vật (ví dụ minh họa cần sáng tạo thêm khi viết kịch bản: nhà bần nông có *mộc kiếm*, tiều phu/thợ săn trên núi có *cung gỗ*, học trò thầy võ nghèo có *thương cũ*, kẻ bước ra từ đám thổ phỉ có *đao nhỏ*…; *tách độ rộng danh mục vũ khí/xuất thân khỏi số bộ animation độc lập cần sản xuất ở bước đặc tả kỹ thuật–mỹ thuật*) đi kèm bộ võ học cơ bản phi hệ phái; tiếp nối bằng 1–2 bộ võ học nhiều phần của **Võ Tu** và 1–2 bộ công pháp thuộc tính nhiều phần + kỹ năng tác động **Thần Thức** sơ cấp của **Tu Sĩ** (hỗ trợ cả song tu), cùng cơ chế trạng thái **Tâm Ma** và **Tẩu Hỏa Nhập Ma** (`CULT-007`, triển khai ngay trong Slice). Hệ kẻ địch và vật phẩm mẫu gồm đủ 2 nhóm quái kiểm chứng luật rơi đồ (`ECON-004`: dã thú/yêu thú cấp thấp chỉ rơi nguyên liệu vs kẻ địch Nhân tộc rơi tiền/trang bị/tàn quyển), 1 Boss Động phủ, Map Thiên Quan bậc 2 (`Trúc Cơ / Thông Mạch`) độc chiến, bộ công thức Rèn/Khảm/Luyện đan sơ cấp (có mẫu tức thời và mẫu cần thời gian), vật phẩm khắc chế debuff Thiên Quan và 2–3 mẫu Pháp bảo giới hạn lượt dùng (`ECON-002`, cả loại sửa được lẫn loại tiêu hao vĩnh viễn).

#### SLICE-005 — Phân loại xử lý hệ thống hiện có và tiêu chí nghiệm thu Vertical Slice

Khi bước sang triển khai Slice (sau khi có ủy quyền mở lại phát triển): **(1) Giữ nguyên nền kỹ thuật** gồm khung chiến đấu/di chuyển 2D, Camera Multi-Zone, cảnh nền địa hình + thời tiết/ngày đêm, khung dữ liệu 133 node nền và Save/Load cô lập an toàn; **(2) Điều chỉnh theo GDD mới** gồm mở đầu biến thiên + ≥9 vũ khí xuất thân (`PRES-001`, `SLICE-004`), lớp phủ thoại Visual Novel làm tối nhẹ nền AFK (`JOUR-004`), Map Thiên Quan độc chiến có debuff linh căn & gợi ý khắc chế (`CULT-005`), HUD mở khóa tuần tự (`PRES-001`), UI hai lớp (`PRES-002`), tiền tệ 2 hệ 3 bậc (`ECON-006`), rơi đồ theo linh trí (`ECON-004`) và tổ đội chiêu mộ qua thiện cảm (`JOUR-006`, `ECON-001`); **(3) Tạm khóa ngoài phạm vi Slice** *(giữ nguyên dữ liệu nền, chưa mở đường cho người chơi)* gồm các vùng ngoài cụm `TL-16 / TL-17`, các cảnh giới sau `Trúc Cơ` và bảng Đạo Tâm bậc cao (`CULT-007` — trong Slice chỉ ngầm tích lũy dấu ấn lựa chọn). Bản Vertical Slice giữ nguyên phạm vi địa lý–hệ thống (không thêm map, hệ thống mới hay KPI thời lượng cứng) và đạt nghiệm thu khi kiểm chứng trọn vẹn: (1) cả nhánh `Võ Tu`, nhánh `Tu Sĩ` (kể cả song tu) và `Vô Linh Căn` đều vượt được Map Thiên Quan bậc 2 (`Thông Mạch / Trúc Cơ`) hợp lý; (2) `≥9` vũ khí khởi đầu và biến thiên xuất thân tạo khác biệt trải nghiệm thực tế; (3) bỏ qua kỳ ngộ hoặc từ chối/bị từ chối đồng hành vẫn tiếp tục hành trình bình thường; (4) có ít nhất một hệ quả nhân quả quan sát được ngoài bảng thưởng vật phẩm; (5) vận hành nhất quán giữa Hòm đồ/chế tạo không ngắt AFK (`ECON-005`), trạng thái `Tâm Ma` / `Tẩu Hỏa Nhập Ma` (`CULT-007`), thưởng & trừ thời gian chế tạo offline (`JOUR-003`, `ECON-005`), biến cố chờ / đầu mối đã lưu (`JOUR-002`) và Save/Load; (6) sau khi đạt `Trúc Cơ / Thông Mạch` vẫn còn động lực tò mò khám phá thế giới chứ không chỉ tăng bậc cảnh giới.
