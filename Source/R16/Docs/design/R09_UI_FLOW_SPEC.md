# R-09 — Đặc tả Luồng UI Hợp nhất (`Bách Luyện Tiên Đồ`)

- **Tài liệu chuẩn duy nhất cho R-09 UI Flow** (theo chỉ thị Issue `#470` và Sổ quyết định Owner Issue `#468`).
- **Nhánh & Mốc nền R-09:** `feat/r09-ui-flow-implementation` tách từ `feat/r08-p5-04-ui-asset-rework` @ `c8bbd61d7dad2ec7f6339c8be4d434f3e0736b46` *(bao gồm đầy đủ `feat/r08-p5-02-slice-integration` @ `90f1ad3ce8626c4553c1c752e55074ed4eb81404` và sửa lỗi Playtest vòng 1–2; 25/25 static audits, 1886/1886 EditMode, 389/389 PlayMode, Windows Player smoke PASS)*.
- **Trạng thái thẩm quyền:**
  - `UI-00` .. `UI-11` & `UI-01 Journal Subflow`: **`OWNER_APPROVED_DESIGN`** (chốt tại Issue `#468`, ngày `06/12/2026`).
  - `UI-12` .. `UI-20`: **`DELEGATED_PROVISIONAL`** (Owner ủy quyền ChatGPT chốt đặc tả UX tạm và Neon/agents triển khai trên nhánh R-09 cô lập để nghiệm thu trực tiếp qua Windows build; mọi chỉnh sửa hậu playtest thực hiện trong track này, không tự đổi luật GDD/gameplay hay đụng save thật).

---

## 1. Sơ đồ Luồng Tổng thể (`UI-00` → `UI-20`)

```mermaid
flowchart TD
    T["UI-00 Title (StartMenuUI)"] -->|Tiếp tục hành trình / valid save| R["Load Validation"]
    T -->|Bắt đầu hành trình| N["UI-15 New Journey"]
    T -->|Tải hành trình| S["UI-16 Save Selection"]
    T -->|Cài đặt| C["UI-17 Settings"]
    T -->|Thoát game + confirm| QAPP["Exit App"]

    N -->|Confirm + Reset AutoSave| G["UI-01 HUD"]
    S -->|Select valid slot + Load| R
    R -->|Success + offline settlement exists| O["UI-18 Offline Summary"]
    O -->|Đã hiểu / × / Esc| G
    R -->|Success without offline summary| G
    R -->|Corrupt/Future/Locked error| T

    G -->|Click Portrait| P["UI-02 Character"]
    G -->|Hòm đồ| B["UI-03 Bag"]
    G -->|Võ học| V["UI-04 Skills"]
    G -->|Tu luyện| U["UI-05 Cultivation"]
    G -->|Click Location Name Badge| M["UI-06 World Map"]
    G -->|Nhấn [!] Hub| Q["UI-07 Quests & Encounters"]
    G -->|Nhật ký| J["UI-08 Journal (Story / Combat)"]
    G -->|Đồng hành| D["UI-09 Party"]
    G -->|Lò Rèn| F["UI-10 Forge & Socket"]
    G -->|Luyện Đan| A["UI-11 Alchemy"]
    B -->|Chọn vật phẩm → Trao đổi| E["UI-12 Trade"]
    G -->|Known eligible site / Map node| X["UI-13 Secret Realm"]
    G -->|Actionable NPC / Event| H["UI-14 Dialogue & Choice"]
    G -->|Hệ thống / Menu| Y["UI-16 System Menu"]

    P -->|Slot trang bị → Hòm đồ| B
    P -->|Võ học| V
    P -->|Tu luyện| U

    D -->|Thông tin (NPC context)| P
    D -->|Trang bị cho mượn| B
    D -->|Xem Võ học (NPC context)| V

    Q -->|Địa điểm đã biết (focus, no travel)| M
    J -->|Địa điểm đã biết (focus, no travel)| M
    M -->|Confirm eligible travel| G

    U -->|Chuẩn bị Thiên Quan| K["UI-05A / UI-20 Heavenly Gate"]
    K -->|Confirm Trial| L["Trial Combat Runtime"]
    L -->|Result| U

    Y -->|Cài đặt| C
    Y -->|Lưu / Tải| S
    Y -->|Về màn hình chính + confirm| T
    Y -->|Thoát + confirm| QAPP

    H -->|Commit choice / permitted defer| G
    X -->|Confirm enter / extract / settle| G
```

---

## 2. Sơ đồ Phân hệ Điều hướng & Back Stack (`UiNavigationStack`)

```mermaid
stateDiagram-v2
    [*] --> UI_00_Title
    UI_00_Title --> UI_15_NewJourney: Click Bắt đầu
    UI_00_Title --> UI_16_SaveSelect: Click Tải
    UI_00_Title --> UI_17_Settings: Click Cài đặt
    UI_15_NewJourney --> UI_00_Title: Esc / Hủy
    UI_16_SaveSelect --> UI_00_Title: Esc / Quay lại
    UI_17_Settings --> UI_00_Title: Esc / Quay lại

    UI_00_Title --> UI_01_HUD: Continue / Start New Run
    UI_01_HUD --> RightPrimaryPanel: Open any single right panel (replaces or pushes caller)
    RightPrimaryPanel --> SubPanel: Drill-down (e.g. Party -> Character -> Bag)
    SubPanel --> RightPrimaryPanel: Esc / × / Back (restores contextNpcId / tab / selection)
    RightPrimaryPanel --> UI_01_HUD: Esc / × / Back
    ModalConfirm --> InvokingLayer: Esc / Cancel closes Modal FIRST (no click-through)
```

### Quy tắc bất biến Navigation & Input (`UI-19`)
1. **Một panel quản lý chính cùng lúc:** Mở `UI-02/03/04/05/07/08/09/10/11/12/13` hoặc `UI-16` tự động đóng panel chính đang hiển thị trước đó hoặc đẩy vào `UiNavigationStack` khi là drill-down từ caller (`Party -> Character -> Bag`, `Character -> Skills`, `Quests -> Map`, `Cultivation -> HeavenlyGate`), đảm bảo không bao giờ chồng 2 cửa sổ chính lên nhau.
2. **Đóng Modal trước, trả về đúng màn gọi (`Exact Caller`):** Nhấn `Esc`, nút `×` hoặc `Quay lại` đóng `Confirm/Error Modal` trước tiên; sau đó mới pop `UiNavigationStack` về màn gọi trực tiếp và phục hồi `ContextNpcId`, `SelectedTab`, `SelectedItemKey`, `SelectedMapId`.
3. **Chặn xuyên click (`No Click-Through`) & `TransparentWindow`:** Mọi backdrop của panel/modal gắn hitbox chặn xuyên click và đồng bộ danh sách tương tác cho `TransparentWindow`.
4. **Chính sách Pause nhất quán:** Các panel thường (`Hòm đồ`, `Võ học`, `Tu luyện`, `Nhân vật`, `Nhiệm vụ`, `Nhật ký`, `Đồng hành`, `Rèn đúc`, `Luyện đan`, `Giao dịch`, `Bí cảnh`, `Bản đồ toàn màn hình UI-06`, `Cài đặt`) **không tự ép pause mặc định** — bảo toàn trạng thái `Manual Pause`, `Pending Decision Freeze`, và khóa `Solo Thiên Quan`.

---

## 3. Hợp đồng Chi tiết Từng Màn hình (`UI-00` → `UI-20`)

| Screen ID | Tên màn hình | Entry / Exit & Guard | Authoritative Domain Binding | Pause Policy |
| --- | --- | --- | --- | --- |
| **`UI-00`** | Màn hình khởi đầu (`StartMenuUI`) | Entry: Boot / Return title. 5 nút (`OpeningContinue`, `OpeningNewGame`, `OpeningLoadJourney`, `OpeningSettings`, `OpeningExit`). Continue/Load mờ & khóa khi `!CanContinue && !HasAnyValidSave`. Esc đóng subpage trước. | `GameManager.CanContinue`, `TryGetContinuePreview`, `SaveSlotDiagnosticsModel` | Pre-game |
| **`UI-01`** | HUD Gameplay (`UIManager.HudW3`) | Entry: Deploy. Cạnh trái: Location Name / Map Badge (`WorldMapButton`, mở `UI-06` khi mở khóa `hud_map`), `Tạm dừng`, `F8`, `[!]` Hub (mở `UI-07` sau Mở đầu), `Nhật ký` (`hud_chronicle`). Cạnh phải: Hero Card 0 (`hud_status_card`, Avatar mở `UI-02`, HP/MP, Đan, **250 Xu khởi đầu sau Mở đầu**) + nút **`Thu gọn / Mở rộng`** + các nút đã mở khóa (**đã gỡ `Bản đồ`, `Nhiệm vụ`, `Giao dịch` khỏi menu phải**). Tự ẩn toàn bộ HUD/Status/Log khi `UI-14` hội thoại mở; thoát hội thoại chỉ khôi phục nút đã mở khóa. `showCompactLog` mặc định `false`. | `UiProgressionStorage`, `UiFeatureUnlock`, `CurrencyLedger`, `HudW3View` | Giữ `IsPaused` do người chơi chọn |
| **`UI-02`** | Thông tin nhân vật (`UIManager.CharacterSheet`) | Entry: Click Portrait / từ `UI-09` (`contextNpcId`). Exit: `×` / `Esc` -> pop về caller. Chỉ số cơ bản / chi tiết + phân bổ tiềm năng (`AllocateHero*`) + ô trang bị xem chi tiết & nút `Hòm đồ` / `Võ học` / `Tu luyện`. | `EntityDataSO`, `GameManager`, `CompanionRosterService` (nếu xem NPC) | Non-pause mặc định |
| **`UI-03`** | Hòm đồ (`InventoryPanelUI`) | Entry: HUD `Hòm đồ` / `UI-02` / `UI-09`. Lưới **`4×5` (20 ô)** giữ nguyên vị trí vật phẩm khi loot; Filter `Tất cả / Trang bị / Vật phẩm`; Tooltip chi tiết & so sánh delta khi hover; **3 cách mặc/dùng nhanh** (Nút `Trang bị`, **Chuột phải** thay cho nhấp đúp theo chỉ thị trực tiếp của Owner 2026-12-06 — mặc/tháo trang bị hoặc dùng/gán nhanh vật phẩm, **Kéo thả** vào ô slot tương thích) cùng gọi `EquipGear` / `InventoryQuickUse` với guard Thiên Quan; nút **`Sắp xếp`** thủ công & kéo thả đổi ô; Ô nhanh + Tự dùng + Vứt bỏ có xác nhận. | `EquipmentRuntime`, `InventoryStorage`, `InventoryQuickUse`, `GameManager.IsEquipmentChangeLockedByHeavenlyGate` | Non-pause mặc định |
| **`UI-04`** | Võ học (`UIManager.WeaponSkills`) | Entry: HUD `Võ học` / `UI-02` / `UI-09`. Chuyển chế độ **Lưới / Danh sách**, lọc `Đang dùng / Đã học / Bí tịch`, phân biệt **tầng đang xem** và **tầng đang thi triển**, xem trước sát thương/linh lực/hồi chiêu/thuần thục trước khi áp dụng. Khi mở từ `UI-09` (`contextNpcId != ""`), panel ở **chế độ chỉ xem tham chiếu** (khóa nút chỉnh sửa hàng thi triển của Nhân vật chính). | `WeaponSkillRegistry`, `CombatSkillProgress`, `SkillLoadoutProgressionModel` | Non-pause mặc định |
| **`UI-05`** | Tu luyện (`UIManager.CultivationPanel`) | Entry: HUD `Tu luyện` / `UI-02`. Hai lộ trình `Tu Sĩ` / `Võ Tu`, chỉ hiện cảnh giới đã qua, hiện tại và kế tiếp đã biết; hiển thị linh khí khu vực, căn cơ, thọ nguyên, Tâm Ma, Tẩu Hỏa, dự trữ EXP, nút tĩnh tọa & nút mở chuẩn bị Thiên Quan (`UI-05A`). | `CultivationEngine`, `DualPathExperiencePolicy`, `MentalAndDeviationService`, `CultivationBreakthroughPreview` | Non-pause mặc định |
| **`UI-05A` / `UI-20`** | Chuẩn bị Thiên Quan (`UIManager.Tribulation` / `HeavenlyTrialView`) | Entry: Từ `UI-05`. Kiểm tra điều kiện còn thiếu theo đúng đạo (Tu Sĩ / Võ Tu), hiển thị khóa độc chiến (standby đồng hành, khóa đổi đồ), xác nhận tham gia phiên khảo nghiệm -> trả kết quả về `UI-05`. | `HeavenlyTribulation`, `TribulationSaveTransaction`, `HeavenlyGatePenalty` | Theo luật Thiên Quan |
| **`UI-06`** | Bản đồ thế giới (`WorldMapPanelUI`) | Entry: Location Name / Map Badge (`WorldMapButton` mở khóa ngay sau khi trang bị vũ khí khởi đầu) hoặc link `Mở bản đồ` từ `UI-07`/`UI-08`. Không tự pause mặc định; xác nhận trước khi Travel (`TryTravelToWorldMap`). | `WorldMapCatalog`, `WorldMapFogMask`, `WorldMapNavigationModel`, `GameManager.TryTravelToWorldMap` | Giữ nguyên `IsPaused` của HUD |
| **`UI-07`** | Trung tâm `[!]` Nhiệm vụ & Kỳ ngộ (`UIManager.JournalAndQuestPanel`) | Entry: Nút `[!]` góc trái (đã bỏ nút `Nhiệm vụ` menu phải). **2 nhóm mục chính**: `Nhiệm vụ` & `Kỳ ngộ`, xếp theo thứ tự thời gian & gom trạng thái (`Đang làm / Hoạt động`, `Chờ trả / Có thể chọn`, `Đã xong`), tách biệt hoàn toàn khỏi kho lưu trữ `UI-08 Nhật ký`. `!` chỉ nhấp nháy khi có mục chưa xem hoặc trigger hợp lệ, tắt ngay sau khi mở/xử lý. | `StoryOrigin`, `HanVuEncounters`, `NarrativeChapterEngine`, `StoryChapterChecklistModel`, `GameManager.TryClaimStoryChapterReward` | Non-pause mặc định |
| **`UI-08`** | Nhật ký (`UIManager.JournalAndQuestPanel`) | Entry: HUD `Nhật ký` (`hud_chronicle`). Kho lưu trữ lịch sử 2 tab `Cốt truyện` & `Chiến đấu` (tách biệt với `[!]` Hub), bookmark, mở địa điểm đã biết. | `ChronicleAndIntelService`, `StoryMilestoneJournalModel`, `CombatSessionTelemetry`, `GameManager.FullEventHistory` | Non-pause mặc định |
| **`UI-09`** | Đồng hành (`UIManager.CompanionPanel`) | Entry: HUD `Đồng hành`. Panel phải: roster NPC đã gia nhập, **mô tả quan hệ định tính** (không lộ điểm số thô), trạng thái khóa độc chiến Thiên Quan, Hòa giải / Cáo biệt (`TryResolveCompanionDecision`), nút mở `Thông tin` (`UI-02`), `Trang bị cho mượn` (`UI-03`), `Võ học` (`UI-04` chỉ xem) đúng ngữ cảnh `npcId`. *(Khoảng trống domain: đổi đội hình xuất chiến/nghỉ chiến tự do chỉ mở khi domain nối slot chiến đấu nhiều NPC).* | `CompanionRosterService`, `CompanionRosterStorage`, `CompanionGearReclaimTransaction` | Non-pause mặc định |
| **`UI-10`** | Rèn đúc & Khảm (`UIManager.CraftingAndAlchemyPanel`) | Entry: HUD `Lò Rèn` (mở khóa qua kỳ ngộ `Thiết Sư Hoàng` sau khi bắt đầu Chương 1 và đi sang bản đồ khác lần đầu, nhận 10 `material:refinement`) / `UI-03` (`Rèn` trên trang bị). Dùng chung UI component chọn nguyên liệu, preview, claim an toàn dù túi đầy. | `TimedCraftingService`, `EquipmentRefinement`, `EquipmentForgePreviewModel`, `SliceContentCatalog` | Non-pause mặc định |
| **`UI-11`** | Luyện đan (`UIManager.CraftingAndAlchemyPanel`) | Entry: HUD `Luyện Đan` (khi mở khóa). Kế thừa toàn bộ component `UI-10` + chuyển **Lưới / Danh sách** đan phương, bộ lọc hiệu quả, chọn số lượng giới hạn theo nguyên liệu thực có & domain, lịch sử luyện đan gần đây. | `TimedCraftingService`, `SliceContentCatalog.Economy.craftingRecipes` | Non-pause mặc định |
| **`UI-12`** | Giao dịch (`UIManager.TradePanel`) | Entry: **Mở từ `Hòm đồ` (`UI-03` -> chọn vật phẩm -> nút `Trao đổi`)** sau kỳ ngộ `Thương nhân lang bạt` khi quay lại `Cô Hồn Lâm` hậu `Sắc thuốc` (`hud_trade_barter`, đã gỡ nút `Giao dịch` menu phải). Tabs `Mua / Bán / Trao đổi / Đấu giá`. | `RegionalMarketService`, `BarterService`, `BlackMarketAuctionService`, `CurrencyLedger`, `UiFeatureUnlock` | Non-pause mặc định |
| **`UI-13`** | Bí cảnh (`UIManager.SecretRealmPanel`) | Entry: Node `UI-06` có bí cảnh đã mở hoặc đang chạy phiên bí cảnh. Panel phải hiển thị phân loại (`Tĩnh Hà Cổ Phủ` / `Thiên Quan`), tính chất duy nhất/lặp lại, điều kiện, rủi ro/phần thưởng đã biết, xác nhận tiến nhập, tiến độ ải & đồ ký gửi escrow, rút lui điểm an toàn / quyết toán thắng thua (`SecretRealmSessionService`). | `SecretRealmSessionService`, `GameManager.TryEnterSecretSiteAtCurrentNode` | Non-pause mặc định |
| **`UI-14`** | Hội thoại & Sự kiện (`VisualNovelOverlayUI` + `UIManager.StoryOrigin`) | **Quy tắc che HUD khi thoại:** Khi `UI-14` mở, toàn bộ HUD dưới (`Status Card`, menu phải, `WorldMapButton`, `Event Log`) tự ẩn, chỉ giữ hộp thoại + điều khiển thoại (`Esc`/`Thu gọn`/`Đóng`/`Tiếp`/`Lựa chọn`); khi thoát chỉ khôi phục đúng các UI có trạng thái `Unlocked`. Luôn hiển thị chân dung NPC thực tế (`Bà ...` -> `npc_han_vu_lam_vi`, `Ông ...` -> `npc_han_vu_to_tu_nhien`, `Thương nhân lang bạt`, `Thiết Sư Hoàng`, `Tiều phu`). | `VisualNovelOverlayUI`, `PendingDecisionStateMachine`, `HanVuNarrative`, `HanVuEncounters`, `EntityVisualCatalog` | Giữ non-pause trừ pending freeze |
| **`UI-15`** | Bắt đầu hành trình (`StartMenuUI`) | Từ `UI-00` -> chọn biến thể nhân vật khởi đầu (`HeroVariantCatalog`), xác nhận đặt lại `AutoSave` (giữ nguyên `Ô 1`, `Ô 2`), quay lại trước khi commit không ghi save. *(Khoảng trống domain: game hiện chưa có chọn chủng tộc/nguyên quán tự do — dùng đúng 4 biến thể hợp lệ sẵn có).* | `GameManager.OnNewGameClicked`, `SelectNewHeroVariant`, `HeroVariantCatalog`, `OnConfirmResetClicked` | Pre-game |
| **`UI-16`** | Hệ thống & Lưu/Tải (`UIManager` + `StartMenuUI` + `SaveMenuUI`) | Menu hệ thống: `Tiếp tục`, `Lưu`, `Tải`, `Cài đặt`, `Về màn hình chính` (xác nhận, autosave an toàn), `Thoát game`. Danh sách slot `Tự động`, `Ô 1`, `Ô 2` phân biệt Trống / Hợp lệ / Lỗi / Sai phiên bản / Khóa Thiên Kiếp; cảnh báo ghi đè chỉ khi ô đích đã có save, cảnh báo mất tiến trình khi Tải giữa trận. | `SaveManager`, `SaveSlotDiagnosticsModel`, `GameManager.TryManualSave`, `LoadAndContinue`, `ReturnToMainMenu` | Giữ `IsPaused` |
| **`UI-17`** | Cài đặt (`StartMenuUI` + `UIManager`) | Chia sẻ cấu hình Âm thanh (`BGM/SFX/Môi trường` + Preset), Hiển thị (`600/800/1150`, `Nền desktop trong suốt`, `Ghim cửa sổ`, `Phong cách UI`), Accessibility (`Giảm chớp sét`), `Khôi phục mặc định`. `Esc` / `Quay lại` về đúng màn gọi. *(Khoảng trống domain: chưa hỗ trợ rebind phím tự do hay slider đồ họa riêng — không bịa UI).* | `AudioVolumeSettings`, `UIManager.ExecuteScale`, `TransparentWindow`, `StartMenuUxModel` | Giữ `IsPaused` |
| **`UI-18`** | Tóm tắt tu luyện Offline (`OfflineCultivationSummaryPanelUI`) | Tự mở 1 lần sau Load nếu có quyết toán offline hợp lệ (`OfflineSessionLedger`); hiển thị thời gian thực & phần được tính, map gần nhất, tiền/tu vi/EXP/lò rèn hoàn thành riêng biệt; đóng không thưởng lại lần 2. | `OfflineSessionLedger`, `OfflineCultivationSummaryModel` | Modal on HUD |

---

## 4. Kiểm kê Tính năng Runtime (`WIRED` / `IMPLEMENTED_R09` / `PARTIAL` / `PLANNED`)

| Tính năng | Trạng thái | Nguồn mã & Khoảng trống domain (nếu có) |
| --- | --- | --- |
| Title 5 nút + Load List + Esc Back | `IMPLEMENTED_R09` | `StartMenuUI.cs`, `UiNavigationStack.cs` |
| HUD Thu gọn/Mở rộng + Ẩn nút khóa + Tắt log thường trực mặc định | `IMPLEMENTED_R09` | `UIManager.HudW3.cs` |
| Navigation Stack thống nhất & Esc/Back toàn cục | `IMPLEMENTED_R09` | `UiNavigationStack.cs`, `UIManager.NavigationHost.cs` |
| Hòm đồ: Chuột phải mặc/dùng nhanh, kéo thả, nút Sắp xếp thủ công | `IMPLEMENTED_R09` | `InventoryPanelUI.cs` |
| Võ học: Lưới/Danh sách, lọc Đang dùng/Đã học/Bí tịch, xem vs thi triển tầng | `IMPLEMENTED_R09` | `UIManager.WeaponSkills.cs` |
| Tu luyện (`UI-05`) riêng & nối Thiên Quan (`UI-05A`) | `IMPLEMENTED_R09` | `UIManager.CultivationPanel.cs`, `UIManager.Tribulation.cs` |
| Bản đồ: Không tự pause, xác nhận trước khi Travel, nhãn theo zoom | `IMPLEMENTED_R09` | `WorldMapPanelUI.cs` |
| Nhiệm vụ (`UI-07`) & Nhật ký 2 tab (`UI-08` Cốt truyện/Chiến đấu + bookmark) | `IMPLEMENTED_R09` | `UIManager.JournalAndQuestPanel.cs` |
| Đồng hành (`UI-09`) context link sang `UI-02/03/04` | `IMPLEMENTED_R09` | `UIManager.CompanionPanel.cs` |
| Rèn đúc (`UI-10`) & Luyện đan (`UI-11`) chia sẻ component chế tạo timed/instant | `IMPLEMENTED_R09` | `UIManager.CraftingAndAlchemyPanel.cs`, `TimedCraftingService.cs` |
| Giao dịch (`UI-12`) Mua/Bán/Trao đổi/Đấu giá theo khu vực | `IMPLEMENTED_R09` | `UIManager.TradePanel.cs`, `RegionalMarketService.cs`, `BarterService.cs`, `BlackMarketAuctionService.cs` |
| Bí cảnh (`UI-13`) panel chi tiết & phiên escrow | `IMPLEMENTED_R09` | `UIManager.SecretRealmPanel.cs`, `SecretRealmSessionService.cs` |
| Offline Summary (`UI-18`) | `WIRED` | `OfflineCultivationSummaryPanelUI.cs`, `OfflineSessionLedger.cs` |
---

## 5. Mô hình Mở khóa Tiến trình (`UiUnlockState` & Trình tự FTUE R-11)

- **Trạng thái chuẩn hóa tập trung (`UiProgressionStorage` + `UiFeatureUnlock`):**
  - `Undiscovered`: ẩn hoàn toàn khỏi HUD/túi trên New Game cho tới khi đạt điều kiện mở khóa.
  - `Unlocked`: hiển thị và cho phép tương tác đầy đủ (save đã tiến triển cũ tự migrate sạch sang `Unlocked`; giữ guard phiên bản tương lai).
  - `TemporarilyUnavailable`: tạm khóa do bối cảnh (vd: đang khóa Thiên Quan), giữ nhận diện rõ ràng nhưng không cho dùng.
- **Trình tự mở khóa FTUE chuẩn:**
  1. **Trong hội thoại Mở đầu:** Toàn bộ HUD/Status/Hòm đồ/Bản đồ/Log ẩn, chỉ hiển thị `UI-14`.
  2. **Kết thúc Mở đầu:** Mở **Status Card** (`hud_status_card`), **Hòm đồ** (`hud_bag`), trung tâm **`[!]`** (`hud_quest_hub`) và cấp **250 Xu (`2 Bạc 50 Xu`)** một lần duy nhất (idempotent).
  3. **Trang bị vũ khí khởi đầu:** Mở **Location Name / Map Badge** (`WorldMapButton`, `hud_map`) dẫn sang `UI-06`.
  4. **Nhận trang bị / bí tịch mang kỹ năng `Võ học`:** Mở nút **`Võ học`** (`hud_martial`) + banner hướng dẫn ngắn.
  5. **Quay lại `Cô Hồn Lâm` sau `Sắc thuốc`:** Mở kỳ ngộ **`Thương nhân lang bạt`** -> mở khóa **`Trao đổi`** (`hud_trade_barter`) truy cập trực tiếp từ đáy `Hòm đồ`.
  6. **Bắt đầu Chương 1 (`Rễ trắng`) và sang bản đồ khác lần đầu:** Mở kỳ ngộ **`Thiết Sư Hoàng`** -> tặng **10 Đá rèn (`material:refinement`)** + mở khóa **`Lò Rèn`** (`hud_craft`).
- **Tích hợp & Kiểm thử:** `IMPLEMENTED` / `AUTOMATED_TESTED` (chi tiết đối chiếu theo bản build sau cùng).
