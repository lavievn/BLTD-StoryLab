# R-06C — Đặc tả Hệ thống Kinh tế, Chế tạo, Pháp bảo & Bí cảnh (`Vertical Slice TL-16 / TL-17`)

---

## 1. Header Metadata, Bootstrap Receipt & Design Gate Traceability

### 1.1. Metadata & Bootstrap Receipt rút gọn

| Trường | Giá trị xác minh |
| --- | --- |
| **Mã công việc** | `R-06C` — Đặc tả Kinh tế, Chế tạo, Pháp bảo và Bí cảnh |
| **Ngày lập** | `05/12/2026` (+07:00) |
| **Vai trò / Agent thực hiện** | Subagent Đặc tả Kỹ thuật–Hệ thống (`docs-only`, luồng điều phối Neon / Antigravity) |
| **Worktree & Nhánh** | `D:\IdleGame\Worktrees\neon-r05-r07-specs` (`docs/r05-r07-design-specs-2026-12-05`) |
| **Base SHA (`R-02` / `R-03`, PR `#439`)** | `629bd344ba02320b1e158f6b4b785279c5afc5ae` (`docs/r02-r03-reconciliation-runtime-audit`) |
| **GDD Canonical SHA (PR `#438`)** | `1bdcb534ff3fd5b03994b9736c1639d7179f0e6c` (đã đồng bộ `Q-R02-01..04` tại `629bd344ba02320b1e158f6b4b785279c5afc5ae`) |
| **Runtime Audit SHA (chỉ đọc)** | `64014d4e880cf7529a72124d629907fe8fb4d3c1` (`integration/idle-game-completion`) |
| **Tài liệu & Skill đã đọc trực tiếp** | `SHARED_CANONICAL_CONTRACT.md`, `.agents/skills/idle-game-project-rules/SKILL.md`, `GDD_DIRECTION_2026-11-29.md`, `R02_LEGACY_RECONCILIATION_2026-12-05.md`, `R03_RUNTIME_SYSTEM_AUDIT_2026-12-05.md`, `Docs/Governance/04_SYSTEM_INTERACTION_MATRIX.md`, `05_PROGRESSION_BALANCE.md`, `06_CONTENT_RULES.md`, `Assets/Resources/WorldMapCatalog.txt` |
| **Mã nguồn C# đã kiểm tra tại `64014d4`** | `Assets/Script/InventoryStorage.cs`, `Assets/Script/InventoryQuickUse.cs`, `Assets/Script/InventoryPanelUI.cs`, `Assets/Script/EquipmentFoundation.cs`, `Assets/Script/EquipmentRuntime.cs`, `Assets/Script/EquipmentRefinement.cs`, `Assets/Script/CombatLootRewards.cs`, `Assets/Script/ProductionLootConfig.cs`, `Assets/Script/ItemEcologyCatalog.cs`, `Assets/Script/CombatManager.cs`, `Assets/Script/GameManager.cs`, `Assets/Script/UIManager.cs`, `Assets/Script/UIManager.HudW3.cs`, `Assets/Script/SaveManager.cs`, `Assets/Script/DevelopmentV13GameplayScenario.cs`, `Assets/DataScript/EntityDataSO.cs` |
| **Trạng thái DoD** | **`IMPLEMENTED` (docs-only — đã cập nhật theo `D-R06-01`, `D-R06-06`, `D-R06-07` & chỉ thị REWORK vòng 1 PR `#440`; phần schema/công thức phụ còn `PROPOSED` cho `P3`)** |

### 1.2. Design Gate Traceability

1. **Trải nghiệm người chơi mục tiêu:**
   - Người chơi quản lý tài sản, buôn bán vật–vật, mua bản đồ vùng và săn đồ hiếm tại trung tâm sầm uất **`TL-17 · Trung Tâm Thành`** mà **không bị ngắt nhịp treo máy AFK** khi mở Hòm đồ, đổi trang bị hay đặt mẻ chế tạo (`Q-R02-02`).
   - Chiến lợi phẩm phản ánh quy luật thế giới sống: thú hoang cấp thấp chỉ cho nguyên liệu cơ thể, kẻ có linh trí hoặc dạng người mới rơi trang bị/tiền/bí tịch (`ECON-004`); đi vào Bí cảnh/Động phủ ẩn mang lại cảm giác khám phá kèm đánh đổi rõ ràng giữa Bí cảnh độc nhất và Bí cảnh tuần hoàn (`ECON-003`); Pháp bảo giới hạn lượt dùng tạo giá trị chiến thuật thực thụ trước Map Thiên Quan độc chiến (`ECON-002`, `CULT-005`).
2. **Truy vết mã GDD & Quyết định Governance:**
   - **GDD Canonical:** `DIR-04`, `OPEN-01/02/04/06`, `WORLD-028`, `WORLD-031`, `WORLD-032`, `WORLD-033`, `WORLD-034`, `WORLD-035`, `WORLD-038`, `POL-002/003`, `CULT-002/004/005/007`, `JOUR-001/003/005/006`, `ECON-001..006`, `PRES-001/002`, `SLICE-001..005`.
   - **Giao cắt & Quyết định cũ:** `Q-R02-02` (Hòm đồ & Chế tạo không pause), `Q-R02-04` (ảo cảnh & loot ≈ 0 cho `Tẩu Hỏa Nhập Ma` + trừ thời gian chế tạo theo offline trần `JOUR-003`), `BLTD-DEC-032..050` (kho 20 ô, 3 Giới Chỉ, quick-use, nộp vật phẩm), `BLTD-DEC-069..074` (rơi đồ, phạt mặc thiếu điều kiện, phân rã, Giới Chỉ rỗng mới bán/đổi, không trùng nhóm quick-use), `BLTD-DEC-098` (tái sử dụng nguyên liệu bậc cũ), `BLTD-DEC-100..119` (ID `snake_case`, văn phong Hán-Việt, dữ liệu hóa, Save/Test/DoD).
3. **Hệ thống, Save, UI & Asset chịu ảnh hưởng:**
   - **Domain / Logic:** `InventoryStorage`, `InventoryQuickUse`, `CombatLootRewards`, `ProductionLootConfig`, `ItemEcologyCatalog`, `EquipmentFoundation`, `EquipmentRuntime`, `EquipmentRefinement`, `CombatManager`, `GameManager`, và các mô-đun mới (`CurrencyLedger`, `RegionalMarket`, `TimedCraftingQueue`, `ChargeArtifactRuntime`, `SecretRealmSession`).
   - **Save Schema (`EntityDataSO`):** Sở hữu schema thành phần mới **`economyCraftingJson`**; đọc dùng chung mốc thời gian của **`offlineSessionLedgerJson`** (của `R-06A`); tương tác với **`storageJson`**, **`companionRosterJson`** (thu hồi đồ cho mượn `ECON-001`), **`martialCultivationJson`** (cảnh giới Võ Tu & trạng thái `Tâm Ma` / `Tẩu Hỏa Nhập Ma`), **`worldEventStateJson`** (`WorldEventClock`, `discoveredSecretIds`, `purchasedRegionMaps`).
   - **UI (`R-07` đồng bộ):** `UIManager` / `InventoryPanelUI` (bỏ pause & bỏ chặn giữa wave), giao diện Thương điếm / Đổi vật–vật / Chợ Đen tại `TL-17`, bảng Nghề phụ (Rèn, Khảm, Luyện đan) có hàng đợi thời gian, tooltip Pháp bảo lượt dùng và Túi tạm Bí cảnh (`escrowLootBag`).
   - **Asset:** Icon tiền tệ 2 hệ 3 bậc (`Xu/Bạc/Vàng`, `Linh thạch Hạ/Trung/Thượng`), icon nguyên liệu sinh thái/đan dược/pháp bảo/túi tạm Bí cảnh (bàn giao nhu cầu sang `R-07` & `07_ASSET_MANIFEST.md`).
4. **Phân tách hiệu lực `CONFIRMED` vs `PROVISIONAL_BENCHMARK` vs `PROPOSED`:**
   - **`CONFIRMED`:** Toàn bộ luật chơi gốc từ GDD Canonical, `Q-R02-02/04`, `BLTD-DEC` giữ nguyên hiệu lực (`KEEP`/`ADAPT`), cùng các quyết định Owner đã chốt **`D-R06-01`** (trần offline `12h = 43.200s`), **`D-R06-06`** (migration một lần `1 legacy gold = 1 Vàng = 10.000 Xu` kèm kiểm tra overflow & không ghi đè `totalCopperCoins`; Chợ Đen / Đấu Giá roll `85–100%` theo phẩm cấp món hàng, làm mới `30–60 phút` `WorldEventClock`, lưu `nextRefreshWorldTicks` + hạt giống/trạng thái RNG), và **`D-R06-07`** (đường thoát chống softlock `Tẩu Hỏa Nhập Ma` không phụ thuộc loot; map thường mở Hòm đồ & thay trang bị không pause, Map Thiên Quan độc chiến khóa thay trang bị).
   - **`PROVISIONAL_BENCHMARK`:** Bộ thông số thử nghiệm có thể cấu hình của `Tẩu Hỏa Nhập Ma` (`D-R06-07`: giảm chính xác `15–25%`, quái mạnh hơn `25–40%`, tỷ lệ rơi nguyên liệu `5%` mức thường, tỷ lệ rơi trang bị `0`).
   - **`PROPOSED (Chờ chốt/chi tiết hóa ở `P3`):** Công thức số học, bảng tỷ lệ xác suất Barter, hệ số biến động giá địa phương, chi tiết phiên Đấu Giá, công thức chế tạo `rcp_*`, hệ số sửa Pháp bảo và cấu trúc chi tiết `economyCraftingJson`.
5. **Tiêu chí kiểm thử:**
   - **Kỹ thuật (Mono/UnityStub & EditMode/PlayMode cô lập Save qua `ConfigureSaveDirectoryBeforeAwake()`):**
     - Không sai số làm tròn khi cộng/trừ/quy đổi 2 hệ tiền (`Xu–Bạc–Vàng`, `Hạ–Trung–Thượng`, `10 Vàng = 1 Hạ phẩm`).
     - Migration `gold` cũ (`1 legacy gold = 1 Vàng = 10.000 Xu`) chạy đúng 1 lần (`legacyGoldMigrated = true`), chặn overflow `long` khi nhân `10.000` và không bao giờ ghi đè `totalCopperCoins` nếu đã tồn tại.
     - Chợ Đen / Đấu Giá giữ nguyên `offers[]`, `sessionSeed` và `nextRefreshWorldTicks` (`1.800–3.600s` `WorldEventClock`) qua Save/Load, không thể reroll bằng reload, và roll chỉ số nằm trong `[85%, 100%]` giới hạn của chính phẩm cấp món hàng đó.
     - Không thể đưa `StorageRing` còn đồ bên trong vào giao dịch đổi vật–vật (`BLTD-DEC-073`).
     - `BeastUnawakened` cho 0 lượt rơi `Equipment` và 0 tăng bộ đếm `tieredEquipmentDryKills`.
     - `Tẩu Hỏa Nhập Ma` giảm rơi nguyên liệu về `5%`, trang bị về `0` và giữ đường thoát không phụ thuộc loot (*Tĩnh Tâm Điều Tức* tại `TL-17` hoặc dùng `Xu` mua thuốc/dịch vụ Y quán thanh tâm); `Tâm Ma` giữ nguyên 100% tỷ lệ rơi.
     - Mở `InventoryPanelUI` / đổi vũ khí ở map thường giữa wave không đặt `Time.timeScale = 0f`, không hủy đạn đang bay, không hồi máu vượt tỷ lệ hay nhân đôi `CombatStatModifier`, ghi AutoSave an toàn qua `SaveManager.TryCommitChange`; riêng trong **phiên chiến đấu Map Thiên Quan độc chiến**, khóa thay trang bị.
     - `timedCraftJobs[]` trừ nguyên liệu ngay lúc bắt đầu, khấu trừ thời gian offline không vượt trần `12h = 43.200s` (`D-R06-01`, `JOUR-003`) và không khấu trừ lặp khi Load lại save hoặc đổi đồng hồ máy.
     - `ChargeArtifactInstance` ghi trừ `remainingCharges` thành công trước khi `Apply(actor)` (`BLTD-DEC-033..035`).
     - Bí cảnh `Unique` giữ đồ đã nhặt khi thua và không tái tạo phần thưởng trong `claimedUniqueRewardIds`; Bí cảnh `Recurring` xóa sạch `escrowLootBag` khi thua nhưng giữ nguyên 100% đồ gốc mang từ ngoài vào.
   - **Trải nghiệm (`Human Playtest`):** Người chơi cảm thấy quản lý đồ đạc, chế tạo, săn Bí cảnh và mặc cả tại `TL-17` liền mạch với nhịp treo máy AFK; lý do quay lại vùng cũ săn nguyên liệu rõ ràng, không ép farm mù quáng.
6. **Rủi ro & Rollback:**
   - **Rủi ro chính:** Race condition hoặc sai lệch số liệu khi vừa đổi trang bị vừa đánh trong `CombatManager`; khai thác lỗ hổng savescum ở cơ chế đổi vật–vật có xác suất, roll phẩm chất chế tạo, làm mới Chợ Đen hoặc trừ lặp thời gian offline; rò rỉ item khi thất bại Bí cảnh tuần hoàn hoặc chia tay đồng đội.
   - **Rollback:** Tài liệu đợt này là `docs-only` trên nhánh riêng (`PAUSED`). Khi triển khai runtime ở `R-08`, mọi thay đổi schema đều cô lập trong `economyCraftingJson` (chuỗi rỗng `""` ở save cũ tự fallback an toàn) nên có thể bật/tắt theo từng mô-đun mà không làm hỏng `storageJson`, `equipmentItems` hay save cũ của `64014d4`.

---

## 2. Hệ thống Tiền tệ Hai Hệ Ba Bậc, Biến động Giá Địa phương, Trao đổi Vật–Vật & Chợ Đen / Đấu Giá (`WORLD-033/034`, `ECON-006`)

### 2.1. Cấu trúc Tiền tệ Hai Hệ Ba Bậc & Tỷ giá Cố định Toàn cục

#### Quy tắc `CONFIRMED`
- Toàn thế giới vận hành đồng thời **2 hệ tiền tệ** với **tỷ giá quy đổi đơn vị tiền cố định toàn cục** (`WORLD-034`, `ECON-006`):
  1. **Tiền phàm (`MortalCurrency`):**
     - `100 Xu = 1 Bạc`
     - `100 Bạc = 1 Vàng = 10.000 Xu`
  2. **Linh thạch (`SpiritStoneCurrency`):** Vừa là tiền tệ giới tu sĩ vừa là tài nguyên tiêu hao đặc thù.
     - `100 Linh thạch Hạ phẩm = 1 Linh thạch Trung phẩm`
     - `100 Linh thạch Trung phẩm = 1 Linh thạch Thượng phẩm = 10.000 Linh thạch Hạ phẩm`
  3. **Cầu quy đổi cố định toàn cục:**
     - **`10 Vàng (100.000 Xu) = 1 Linh thạch Hạ phẩm`**.
- **Biểu diễn số nguyên tuyệt đối (`long`) chống sai số làm tròn (`SHARED_CANONICAL_CONTRACT.md` §4):**
  - Không dùng `float` hoặc `double` để lưu số dư tài khoản.
  - Mọi giao dịch Tiền phàm lưu bằng **`long totalCopperCoins`** (đơn vị `Xu`, không âm, trần an toàn `0 <= totalCopperCoins <= 9_000_000_000_000_000_000L`).
  - Mọi giao dịch Linh thạch lưu bằng **`long totalLowSpiritStones`** (đơn vị `Linh thạch Hạ phẩm`, không âm, trần an toàn `0 <= totalLowSpiritStones <= 9_000_000_000_000_000_000L`).
  - Khi hiển thị UI hai lớp (`PRES-002`), tách tự động thành 3 bậc (`Vàng / Bạc / Xu` và `Thượng / Trung / Hạ phẩm`):
    - `goldPart = totalCopperCoins / 10_000L`
    - `silverPart = (totalCopperCoins % 10_000L) / 100L`
    - `copperPart = totalCopperCoins % 100L`
    - `highStonePart = totalLowSpiritStones / 10_000L`
    - `midStonePart = (totalLowSpiritStones % 10_000L) / 100L`
    - `lowStonePart = totalLowSpiritStones % 100L`

#### Quy tắc Migration `gold` cũ (`CONFIRMED — D-R06-06`) & Tương thích hai ví (`PROPOSED`)
1. **Quy tắc migration một lần đối với trường `long gold` cũ (`CONFIRMED — D-R06-06`):**
   - Chốt tỷ lệ chuyển đổi chính thức: **`1 legacy gold = 1 Vàng = 10.000 Xu`**, chỉ thực hiện **đúng một lần** (`legacyGoldMigrated = true`).
   - **Kiểm tra chống tràn số (`overflow`) và bảo toàn số dư mới:**
     - Chỉ kích hoạt migration khi `legacyGoldMigrated == false` **và** số dư mới chưa được khởi tạo/ghi nhận (`totalCopperCoins == 0`); tuyệt đối **không ghi đè `totalCopperCoins`** nếu ví mới đã có số dư tồn tại.
     - Nếu `hero.gold > 0`: bắt buộc kiểm tra tràn số trước khi nhân `10_000L` trên kiểu `long` (ví dụ kiểm tra `hero.gold > MaxSafeCopperCoins / 10_000L` với `MaxSafeCopperCoins = 9_000_000_000_000_000_000L`, hoặc dùng `checked` kèm kẹp trần an toàn / báo lỗi biên thay vì để `hero.gold * 10_000L` bị wrap âm). Nếu `hero.gold < 0`, chuẩn hóa về `0L` trước khi quy đổi.
     - Đánh dấu `legacyGoldMigrated = true` trong `economyCraftingJson` ngay trong cùng giao dịch lưu để không bao giờ nhân/cộng lặp ở các lần tải sau.
   - **Danh sách đầy đủ các nguồn `gold` tại `64014d4` phải kiểm soát ở `P1/P3`:**
     - `Assets/DataScript/EntityDataSO.cs`: khai báo trường `public long gold;` trên dữ liệu nhân vật (giữ nguyên để không phá serialization/test cũ theo `BLTD-DEC-111`, đồng bộ hiển thị chỉ đọc `hero.gold = totalCopperCoins / 10_000L` nếu UI/test cũ còn đọc; mọi logic kinh tế mới đọc trực tiếp `totalCopperCoins`).
     - `Assets/Script/SaveManager.cs`: khởi tạo/reset mặc định `entityData.gold = 0L` khi tạo dữ liệu mới.
     - `Assets/Script/EquipmentRuntime.cs`: khởi tạo `hero.gold = 0L` và clamp `if (hero.gold < 0) hero.gold = 0`.
     - `Assets/Script/UIManager.HudW3.cs`: đọc `hero.gold` cho các điều kiện fallback mở khóa HUD/Forge (`hero.gold > 0`, `hero.gold >= ForgeFallbackGold`) và chuỗi hướng dẫn mốc tiếp theo — ở `P1/P3` phải đồng bộ đọc từ `totalCopperCoins` (hoặc quy đổi nhất quán) để không bị lệch ví mới.
     - `Assets/Script/InventoryPanelUI.cs`: hiển thị `"Vàng " + hero.gold` trên banner Hòm đồ — phải chuyển sang định dạng 3 bậc `Vàng / Bạc / Xu` từ `totalCopperCoins` (hoặc đồng bộ với `CurrencyLedger`).
     - `Assets/Script/DevelopmentV13GameplayScenario.cs`: tạo kịch bản test với `h.gold = 777` và `Bag` snapshot đọc `gold = h.gold` — cần đối chiếu/cập nhật trong `P1/P3` để bảo đảm test kịch bản phản ánh đúng `totalCopperCoins` sau migration.
     - *(Ghi nhận thêm khi rà soát `64014d4`: các file probe/verifier/test đọc-ghi `gold` như `MainGameFoundationProbe.cs`, `WindowsDevelopmentAcceptanceV10.cs`, `RealmIntegrationV06Verifier.cs` và bộ test trong `Assets/Tests/` cũng cần giữ tương thích hoặc cập nhật đồng bộ theo `P3`.)*
2. **Tách biệt hai ví & Quy đổi chủ động vs Quy đổi định giá (`PROPOSED — Chờ chi tiết ở P3`):**
   - **Hai ví tách biệt:** Phàm nhân / hàng quán bình dân chỉ thu – chi bằng `totalCopperCoins`; Chợ Đen, giao dịch tu sĩ hoặc chế tạo cao cấp thu – chi bằng `totalLowSpiritStones` (hoặc chấp nhận thanh toán bù từ `totalCopperCoins` theo đúng cầu `100.000 Xu = 1 Hạ phẩm` khi người chơi bật tùy chọn *"Tự quy đổi Vàng sang Linh thạch"*).
   - **Tiền vật phẩm trong `ItemEcologyCatalog.cs`:** Hiện tại `eco:silver` (*"Bạc vụn"*) và `eco:spirit_stone` (*"Linh thạch thô"*) là các `InventoryStack` nằm trong túi. Đề xuất:
     - `eco:silver` giữ vai trò chiến lợi phẩm hàng hóa có thể **bán đổi nhanh tại Thương điếm** lấy `totalCopperCoins` (ví dụ `1 eco:silver = 100 Xu = 1 Bạc` — `PROPOSED`).
     - `eco:spirit_stone` tiếp tục giữ vai trò nguyên liệu khảm nạm thô của `SpiritStoneCatalog.RawStoneId` (`EquipmentFoundation.cs`) và có thể quy đổi/bán tại Thương điếm tu sĩ (`PROPOSED`: `1 eco:spirit_stone = 1 Linh thạch Hạ phẩm` khi bán, hoặc tách rạch ròi `mat_linh_thach_tho` dùng cho khảm nạm khỏi tiền tệ `totalLowSpiritStones` để tránh người chơi bán nhầm nguyên liệu khảm).

### 2.2. Mô hình Biến động Giá Hàng hóa Địa phương (`localPriceMultiplier`)

#### Quy tắc `CONFIRMED`
- Tỷ giá quy đổi đơn vị tiền luôn bất biến (`100 Xu = 1 Bạc`, `100 Bạc = 1 Vàng`, `10 Vàng = 1 Hạ phẩm`).
- Sự chênh lệch kinh tế giữa vùng, quốc gia và thời điểm thể hiện hoàn toàn qua **giá của từng loại hàng hóa** dựa trên độ khan hiếm, nguồn gốc địa hình, nhu cầu và biến cố thế giới (`WORLD-033`, `WORLD-034`, `ECON-006`).

#### Mô hình tính giá địa phương (`PROPOSED — Chờ duyệt Cấp D`)
- Mỗi mặt hàng chuẩn (`wpn_*`, `eq_*`, `mat_*`, `art_*`, `ct_*`, `ma_*`) có trường **`long baseValueCopper`** (giá gốc quy đổi chuẩn theo `Xu`; nếu định giá theo Linh thạch thì nhân `100.000L`).
- Mỗi trung tâm giao thương (trong Slice là **`TL-17 · Trung Tâm Thành`**, thuộc **Đại Cảnh** `POL-002`) sở hữu trạng thái giá theo **Nhóm hàng hóa (`MarketItemCategory`)** thay vì sửa tay từng ID:
  - Nhóm ví dụ: `BeastMaterial` (da/xương/nanh thú), `ForestHerb` (linh thảo từ `TL-14`), `AquaticMaterial` (thủy sản/linh vật từ `TL-12/18`), `OreAndForge` (khoáng thạch/nguyên liệu rèn), `LowTierGear`, `PillAndTalisman`, `SecretManualAndArtifact`.
- Công thức tính giá mua vào (giá niêm yết của Thương điếm) và giá bán ra (giá NPC thu mua lại của người chơi):

```text
effectiveUnitPriceCopper = max(1L, round(baseValueCopper * localSupplyMultiplier * worldEventPriceMultiplier))
npcBuyBackPriceCopper    = max(1L, floor(effectiveUnitPriceCopper * merchantBuySpread))
```

- **Biên độ đề xuất (`PROPOSED`):**
  - `localSupplyMultiplier`: mặc định `1.00`, dao động trong khoảng `[0.65, 1.50]` tùy thuộc sản vật bản địa (ví dụ tại `TL-17` nằm giữa `Lam Tâm Hồ` và gần `Bách Mộc Thâm Lâm`, hàng thủy sinh/thảo mộc thường dồi dào `0.75–0.90`, trong khi khoáng thạch vùng núi lửa `XD` khan hiếm ở `TL` có hệ số `1.25–1.45`).
  - `worldEventPriceMultiplier`: mặc định `1.00`, biên độ `[0.80, 1.40]` phản ứng với `WorldEventClock` (của `R-06B`, ví dụ tin đồn thủy phỉ chặn đường sông `TL-12` khiến giá dược thảo/muối tăng `1.20`).
  - `merchantBuySpread`: mặc định `0.55` (`55%` giá bán niêm yết, có thể dịch lên `0.60–0.65` nếu thiện cảm thương nhân cao hoặc hạ còn `0.45` khi bị ghét), bảo đảm không bao giờ tạo vòng lặp mua đi bán lại sinh lời vô hạn (`npcBuyBackPriceCopper < effectiveUnitPriceCopper`).
  - Các mặt hàng lưu ở ví Linh thạch hiển thị bằng `ceil(effectiveUnitPriceCopper / 100_000.0)` hoặc `totalLowSpiritStones` nguyên cho các vật phẩm tu tiên chuyên biệt.

### 2.3. Trao đổi Vật phẩm lấy Vật phẩm (Barter) có Xác suất (`ECON-006`)

#### Quy tắc `CONFIRMED`
- Người chơi có thể dùng vật phẩm trong túi (hoặc vật phẩm + tiền bù) để đổi trực tiếp lấy vật phẩm NPC đang sở hữu (phổ biến với thương nhân lữ hành, tán tu, đệ tử hoặc giao dịch cấp cao theo `WORLD-034`, `ECON-006`).
- **Bảo toàn `BLTD-DEC-073`:** **Cấm tuyệt đối** đưa `StorageRing` (Giới Chỉ mở rộng kho) vẫn còn chứa vật phẩm hoặc trang bị bên trong (`ring.items.Count > 0 || ring.equipmentIds.Count > 0`) vào rổ vật phẩm đem đổi. Giao diện lọc mờ hoặc chặn chọn ngay từ bước lập rổ, đồng thời hàm giao dịch ở Domain bắt buộc kiểm tra lại trước khi commit.
- Xác suất NPC đồng ý phụ thuộc tương quan giá trị quy đổi giữa rổ đề nghị (`V_offer`) và giá trị mục tiêu (`V_target`): ví dụ món `10 Vàng` rất dễ thành công ở mức `> 15 Vàng`, nhưng vẫn có xác suất nhỏ đồng ý ở mức `9 Vàng` (`ECON-006`).

#### Công thức xác suất & Chống lạm dụng (`PROPOSED — Chờ duyệt Cấp D`)
1. **Tính giá trị quy đổi hai phía:**
   - $V_{\text{target}} = \text{round}(\text{target.baseValueCopper} \times \text{localPriceMultiplier} \times \text{npcNeedMultiplier})$
     *(với `npcNeedMultiplier` phản ánh khẩu vị NPC: `1.0` bình thường, `1.25` nếu NPC giữ vật kỷ niệm/đồ hiếm, `0.85` nếu NPC đang cần thanh lý).*
   - $V_{\text{offer}} = \text{offerCopperCoins} + \text{offerLowSpiritStones} \times 100{,}000 + \sum_{i} \text{round}(\text{item}_i.\text{baseValueCopper} \times \text{localPriceMultiplier} \times \text{npcPreference}(\text{item}_i))$
     *(trong đó `npcPreference` mặc định `1.0`, tăng lên `1.20–1.35` nếu đúng món/nhóm NPC đang cần hoặc có tin đồn liên quan).*
2. **Tỉ số giá trị hiệu chỉnh theo thiện cảm (`companionRosterJson.affinity`):**
   - Đặt $r = V_{\text{offer}} / \max(1, V_{\text{target}})$.
   - Hệ số thiện cảm $\alpha = \text{clamp}(\text{affinity} \times 0.002,\ -0.10,\ +0.10)$ (tối đa $\pm 10\%$ lợi thế/bất lợi).
   - Đặt tỷ lệ hiệu dụng $r_{\text{eff}} = r + \alpha$.
3. **Hàm xác suất đồng ý `P(accept)` theo từng ngưỡng (`PROPOSED`):**

| Khoảng $r_{\text{eff}}$ | Minh họa với món $V_{\text{target}} = 10\text{ Vàng}$ (khi $\alpha = 0$) | Xác suất đồng ý `P(accept)` | Ghi chú UX & Thiết kế |
| --- | --- | :---: | --- |
| $r_{\text{eff}} < 0.75$ | Đưa dưới `7.5 Vàng` | **`0%`** (Từ chối thẳng) | Chặn spam đồ rác rẻ mạt cầu may. |
| $0.75 \le r_{\text{eff}} < 0.90$ | `7.5 Vàng` $\rightarrow$ dưới `9 Vàng` | `0.02 + (r_eff - 0.75) * 0.60` $\rightarrow$ **`2% – 11%`** | Xác suất rất thấp, NPC tỏ thái độ miễn cưỡng. |
| $0.90 \le r_{\text{eff}} < 1.00$ | `9 Vàng` $\rightarrow$ dưới `10 Vàng` | `0.11 + (r_eff - 0.90) * 3.90` $\rightarrow$ **`11% – 50%`** | Khớp ví dụ `ECON-006` (*"mức 9 Vàng vẫn có xác suất nhỏ đồng ý"*). |
| $1.00 \le r_{\text{eff}} < 1.50$ | `10 Vàng` $\rightarrow$ dưới `15 Vàng` | `0.50 + (r_eff - 1.00) * 0.84` $\rightarrow$ **`50% – 92%`** | Ngang giá có cơ hội 50/50, tăng dần theo mức bù. |
| $1.50 \le r_{\text{eff}} < 1.80$ | `15 Vàng` $\rightarrow$ dưới `18 Vàng` | `0.92 + (r_eff - 1.50) * 0.266` $\rightarrow$ **`92% – 100%`** | Khớp ví dụ `ECON-006` (*"rất dễ thành công ở > 15 Vàng"*). |
| $r_{\text{eff}} \ge 1.80$ | Từ `18 Vàng` trở lên | **`100%`** | Chấp nhận ngay (trừ vật phẩm gắn cờ khóa cốt truyện `isStoryLocked`). |

4. **Hiển thị trực quan & Khóa chống spam thử vô hạn:**
   - **UI hai lớp (`PRES-002`):** Không hiện số `%` thô như `"14.32%"` trên thanh chính; bề mặt hiện mức đánh giá cảm tính (*"Hòa vốn"*, *"Khó xuôi"*, *"Rất hời — dễ gật đầu"*), còn tooltip chi tiết cho phép xem giá trị ước lượng quy đổi của hai bên.
   - **Chống spam thử vô hạn (Anti-Spam / Anti-Savescum):**
     - Khi đề nghị bị từ chối: lưu `barterCooldownUntilWorldTicks` trên mục hàng/NPC đó (mặc định khóa mặc cả lại với NPC/mặt hàng đó trong **180 giây `WorldEventClock`** hoặc tối đa **3 lần mặc cả/phiên**, quá 3 lần từ chối NPC đóng quầy tới chu kỳ làm mới sau — `PROPOSED`).
     - Giao dịch thực hiện nguyên tử qua `SaveManager.TryCommitChange`: cả kết quả **Thành công** (trừ rổ đưa + tiền, cộng vật phẩm nhận, ghi AutoSave) lẫn **Thất bại** (tăng `refusalStreak`, ghi `cooldownUntilWorldTicks`, ghi AutoSave) đều lưu xuống đĩa ngay lập tức để tránh spam hoàn tác bằng thoát game.

### 2.4. Chợ Đen & Đấu Giá tại Trung tâm Sầm uất (`TL-17`, `POL-003`, `ECON-006`, `D-R06-06`)

#### Quy tắc `CONFIRMED` (`ECON-006` & `D-R06-06`)
- Tại trung tâm sầm uất của vùng (trong Slice là **`TL-17 · Trung Tâm Thành`**), bên cạnh Thương điếm thông thường còn có **Chợ Đen** và **Phiên Đấu Giá** (gắn liền mạng lưới **Ám Lưu Hội** `POL-003` và tin đồn/tình báo `JOUR-005`).
- Hàng bán tại Chợ Đen và Đấu Giá tập trung vật phẩm hiếm (`eq_*`, `wpn_*`, `art_*`, `ct_*`, `ma_*`, nguyên liệu quý `mat_*`) với quy tắc chốt tại **`D-R06-06`**:
  1. **Chỉ số `Near-Max Roll` đúng theo phẩm cấp của món hàng:** Khi sinh vật phẩm/trang bị cho Chợ Đen và Đấu Giá, các chỉ số ngẫu nhiên đạt **`85–100%` giới hạn của phẩm cấp tương ứng của chính món hàng đó** (theo `EquipmentRarity { Common, Hoang, Huyen, Dia, Thien, Tien }` của `EquipmentFoundation.cs @ 64014d4`). **Tuyệt đối không mặc định ép mọi món đều là phẩm cấp cao nhất** — một món phẩm cấp `Hoang` hay `Huyen` chỉ roll trong `[85%, 100%]` trần chỉ số của bậc `Hoang` hay `Huyen` đó.
  2. **Chu kỳ làm mới `30–60 phút` `WorldEventClock`:** Hàng hóa tại Chợ Đen / Đấu Giá làm mới theo **khoảng ngẫu nhiên `30–60 phút` `WorldEventClock`** (tức **`1.800–3.600` giây** thời gian thế giới vận động; dừng hẳn khi tắt game hoặc khi có `pendingDecision` theo `WORLD-038`/`OPEN-01`).
  3. **Bắt buộc lưu lịch hẹn & trạng thái RNG qua Save/Load:** Khi khởi tạo hoặc làm mới một phiên, hệ thống **bắt buộc ghi vào Save** cả mốc thời gian làm mới tiếp theo (**`nextRefreshWorldTicks`**) lẫn **trạng thái/hạt giống RNG (`sessionSeed` / danh sách `offers[]` đã sinh)** để người chơi không thể reroll danh sách hàng bằng cách thoát game và tải lại Save (`Anti-Savescum`).

#### Chi tiết Triển khai Phiên Chợ Đen & Đấu Giá (`PROPOSED — Chờ chi tiết ở P3`)
1. **Phân bổ phẩm cấp & Áp dụng `85–100%` theo phẩm cấp món hàng:**
   - Tỉ lệ xuất hiện từng bậc `EquipmentRarity { Common, Hoang, Huyen, Dia, Thien, Tien }` trong Chợ Đen / Đấu Giá phụ thuộc bảng trọng số của trung tâm giao thương và cảnh giới/vùng hiện tại (ví dụ quanh `TL-17` chủ yếu xuất hiện `Common` / `Hoang` / `Huyen` chất lượng cao, rất hiếm `Dia` nếu có kỳ ngộ, không tự ép lên `Thien` / `Tien`).
   - Sau khi xác định `rarity` của từng món, bộ sinh `EquipmentInstance` roll `mainStats` và `extraStats` trong phân vị **`[85%, 100%]`** của ngưỡng tối đa thuộc **đúng bậc `rarity` đó** (so với đồ rơi từ quái thường roll toàn dải `[0%, 100%]`).
2. **Quản lý phiên Chợ Đen (`tl17_black_market`):**
   - Giữ danh sách cố định **`4–6` suất hàng** mỗi phiên. Mỗi lần làm mới, chọn ngẫu nhiên khoảng trễ `refreshIntervalSeconds` trong `[1800, 3600]` giây (tức `30–60` phút) rồi chốt cứng `nextRefreshWorldTicks = currentWorldTicks + refreshIntervalSeconds * TimeSpan.TicksPerSecond` cùng `sessionSeed` và `offers[]` vào `economyCraftingJson.regionalMarkets` qua `SaveManager.TryCommitChange`.
   - Người chơi mua **tình báo Ám Lưu Hội (`int_*`)** tại `TL-17` có thể biết trước giờ mở phiên đấu giá kế tiếp hoặc lộ thêm 1–2 món ẩn trong Chợ Đen.
3. **Cơ chế Phiên Đấu Giá (`AuctionSession`):**
   - Trong Slice đầu giữ quy mô gọn, dễ hiểu và hợp nhịp idle (`PROPOSED`): mỗi phiên tuân cùng kỷ luật chu kỳ làm mới ngẫu nhiên `30–60 phút` (`1.800–3.600` giây `WorldEventClock`, lưu `nextRefreshWorldTicks` và trạng thái/hạt giống RNG qua Save/Load) hoặc kích hoạt từ tin đồn đặc biệt, đưa lên **`1–2` lô hàng chủ chốt** (ví dụ tàn quyển bí tịch phần 2, Pháp bảo phòng ngự Thần Thức, hoặc nguyên liệu khắc chế Thiên Quan bậc 2) với chỉ số ngẫu nhiên đạt `85–100%` giới hạn của phẩm cấp tương ứng của món hàng đó.
   - Người chơi chọn đặt giá theo bước tăng (`+10%` giá hiện tại, thanh toán bằng `totalLowSpiritStones` hoặc `totalCopperCoins` quy đổi `10 Vàng = 1 Hạ phẩm`); tiền đặt giá được giữ tạm (`escrowBid`) trong phiên và hoàn trả 100% nếu bị NPC vượt giá hoặc phiên kết thúc không thắng; **tối đa 3–4 vòng trả giá nhanh** (không bắt chờ thụ động quá lâu hay bấm QTE theo thời gian thực).

---

## 3. Sinh thái Rơi Vật Phẩm theo Linh Trí & Trạng thái (`WORLD-028`, `ECON-004`, `CULT-007`)

### 3.1. Đối chiếu Hiện trạng `64014d4` & Lỗ hổng cần xử lý

Qua kiểm tra trực tiếp mã nguồn tại `64014d4`:
- `ItemEcologyCatalog.cs` đã tách `Select(RaceType race, int spawn)` thành 2 nhóm: `RaceType.YeuThu` rơi `eco:hide`, `eco:meat`, `eco:bone`, `eco:fang`, `eco:claw`; còn `RaceType.NhanToc` / `RaceType.ConLai` rơi `eco:silver`, `eco:spirit_stone`, `eco:empty_bottle`, `eco:paper_talisman`, `eco:cloth`, `eco:token`, `eco:jade`, `eco:manual_note`.
- **Lỗ hổng tại `CombatLootRewards.cs` & `ProductionLootConfig.cs`:**
  1. Trong `CompleteProductionUncommitted` / `CompleteSpeciesProduction`, luồng `equipment` (kể cả `ComputeTieredEquipmentEffectiveChance` soft/hard pity), `material` (`EquipmentRefinement.MaterialId`) và `consumable` (`ResolveMapConsumableDropId`) vẫn chạy chung cho mọi quái mà **chưa chặn theo mức độ linh trí / hóa hình** theo `ECON-004`.
  2. Chưa phân biệt giữa **Yêu thú chưa mở linh trí** (như Lang, Thố, Xà, Ưng ở `TL-16`) với **Yêu thú đã tu luyện lâu năm, khai mở linh trí / hóa hình người** (`AwakenedYaoOrHumanoid`).
  3. Chưa có hệ số lọc của trạng thái **`Tẩu Hỏa Nhập Ma` (`sts_tau_hoa_nhap_ma`)**.

### 3.2. Ma trận Phân loại Sinh vật & Quyền Rơi Vật Phẩm (`CONFIRMED` Quy tắc + `PROPOSED` Cấu trúc Cờ)

Đề xuất bổ sung thuộc tính cấu hình tĩnh cho mỗi mẫu quái/địch (`MonsterEcologyProfile` — `PROPOSED` trường `ecologyIntelligenceTier` trên cấu hình quái/map, tuyệt đối không suy đoán từ build của Hero theo đúng chú thích của `ItemEcologyCatalog.cs`):

| Nhóm Sinh vật (`EcologyIntelligenceTier`) | Định nghĩa sinh thái (`ECON-004`, `WORLD-028`) | Nguyên liệu cơ thể (`mat_*` / `eco:hide..claw`) | Trang bị (`eq_*`, `wpn_*`) & Pity trang bị | Tiền tệ (`Xu/Bạc`, `eco:silver`, Linh thạch) | Pháp bảo (`art_*`) & Tàn quyển (`ma_*`, `ct_*`) | Đan dược (`mat_*` hồi phục) |
| --- | --- | :---: | :---: | :---: | :---: | :---: |
| **`BeastUnawakened`** | Dã thú, ác thú cấp thấp / cảnh giới thấp chưa khai mở linh trí, chưa hóa hình người, không mang trang bị (ví dụ: *Thố, Lang, Ngưu, Khuyển, Xà, Ưng...* trên `TL-16`, `TL-11`, `TL-14`). | **Có** (`100%` bảng sinh thái cơ thể theo loài/vùng) | **CẤM TUYỆT ĐỐI (`0%`)** — Bỏ qua hoàn toàn luồng roll & **không tăng `tieredEquipmentDryKills`** | **CẤM (`0%`)** | **CẤM (`0%`)** | **CẤM (`0%`)** *(chỉ ngoại lệ nếu cấu hình Boss/kỳ ngộ nuốt bảo vật trong bụng — gắn cờ riêng `hasSwallowedTreasure`)* |
| **`AwakenedYaoOrHumanoid`** | Yêu thú đã tu luyện lâu năm, khai mở linh trí / hóa hình người (hoặc mang bảo vật), cùng toàn bộ kẻ địch **`NhanToc`**, **`MaToc`**, **`ConLai`** (ví dụ: *Tu sĩ lưu vong `TL-16`, Đạo tặc thương lộ `TL-11`, Thủy phỉ `TL-12/18`, Tán tu đoạt bảo `TL-13/17`, Lâm tặc `TL-14`, Tà tu `TL-15`*). | **Có** (chỉ rơi nguyên liệu đặc thù chủng tộc/đan dược/vật dụng mang theo — không rơi da/xương/thịt thú trừ Yêu thú nguyên hình có linh trí) | **Có** (theo bảng vùng/bậc + chống hạn `ProductionLootConfig` `Soft/Hard Pity` đã chuẩn hóa) | **Có** (rơi trực tiếp cộng vào `totalCopperCoins` / `totalLowSpiritStones` hoặc qua vật phẩm hàng hóa) | **Có** (tỉ lệ nhỏ tùy bậc địch, Boss hoặc tàn quyển `eco:manual_note` / `ma_*` / `ct_*`) | **Có** (theo bảng map/loại địch) |

> **Lưu ý kiểm toán kỹ thuật (`CONFIRMED` nguyên tắc `CombatLootRewards.cs`):** Với quái thuộc nhóm `BeastUnawakened`, `CombatLootRewards.CompleteProductionCore` phải bỏ qua bước tăng `tieredEquipmentDryKills` để tránh việc đánh 16 con sói dã thú làm đầy `HardPity` rồi ngay khi đánh 1 tên sơn tặc lại nhảy vọt xác suất rơi trang bị ngoài ý muốn; hoặc tách bộ đếm `tieredEquipmentDryKills` chỉ đếm trên các lần hạ `AwakenedYaoOrHumanoid`.

### 3.3. Tác động của `Tâm Ma` vs `Tẩu Hỏa Nhập Ma` lên Tỷ lệ Rơi Đồ & Đường thoát Chống Softlock (`Q-R02-04`, `CULT-007`, `D-R06-07`)

#### Quy tắc `CONFIRMED` (`Q-R02-04`, `CULT-007`, `D-R06-07`)
- **`Tâm Ma` (`sts_tam_ma`, `WORLD-011`):** Chỉ làm suy yếu Thần Thức, giảm kháng Thần Thức và tăng sát thương nhận từ đòn Thần Thức/tâm linh. **Hệ số ảnh hưởng lên tỷ lệ rơi vật phẩm = `1.00` (KHÔNG thay đổi loot, KHÔNG biến đổi quái).**
- **`Tẩu Hỏa Nhập Ma` (`sts_tau_hoa_nhap_ma`, `WORLD-012`, `CULT-007`, `Q-R02-04`, `D-R06-07`):**
  - Là trạng thái mất kiểm soát linh khí/nội tức gây ảo cảnh loạn khí (UI/hình ảnh biến đổi, giảm độ chính xác, quái mạnh hơn, tỷ lệ rơi nguyên liệu cực thấp và **tỷ lệ rơi trang bị bằng `0`**).
  - **Đường thoát trạng thái bắt buộc không phụ thuộc loot rơi (`CONFIRMED` chống softlock — `D-R06-07`):** Khi đang mắc `Tẩu Hỏa Nhập Ma` (lúc tỷ lệ rơi đồ ≈ 0 và túi đồ có thể đã cạn đan dược), người chơi **bắt buộc luôn có ít nhất 2 lối thoát chắc chắn không cần đánh quái rơi đồ**:
    1. **Tĩnh Tâm Điều Tức tại khu vực an toàn `TL-17`:** Rút về node an toàn `TL-17 · Trung Tâm Thành` để thực hiện thao tác *Tĩnh Tâm Điều Tức* (nghỉ ngơi/điều hòa khí tức thuần cơ chế, **không tốn loot rơi** và không bị chặn bởi tài nguyên hiếm) giúp giảm cấp hoặc giải trừ hoàn toàn `sts_tau_hoa_nhap_ma`.
    2. **Mua thuốc / dịch vụ thanh tâm bằng `Xu` (`totalCopperCoins`) tại Y quán `TL-17`:** Y quán/Thương điếm tại `TL-17` luôn niêm yết cố định thuốc thanh tâm hoặc dịch vụ ổn định kinh mạch mua trực tiếp bằng `Xu` hiện có (không phụ thuộc RNG Chợ Đen hay chiến lợi phẩm quái rơi).
    *(Đan dược giải trừ tự chế hoặc Pháp bảo `art_group:deviation_calming` đóng vai trò rút ngắn/tiện lợi bổ sung khi người chơi đã có sẵn trong túi, tuyệt đối không là điều kiện bắt buộc duy nhất để thoát trạng thái).*

#### Bộ Thông số Thử nghiệm Có thể Cấu hình (`PROVISIONAL_BENCHMARK — D-R06-07`)
Mọi hằng số cân bằng dưới đây được lưu trong bảng cấu hình có thể điều chỉnh (`PROVISIONAL_BENCHMARK`, không hardcode cứng):
- **Giảm độ chính xác của nhân vật:** **`15–25%`**.
- **Quái mạnh hơn (tăng chỉ số chiến đấu/sức ép ảo cảnh):** **`25–40%`**.
- **Hệ số rơi nguyên liệu (`deviationMaterialMultiplier`):** **`0.05d`** (**`5%` mức thường** — rơi lác đác gần bằng `0`; ở biến thể nặng `DeviationSevere` có thể xuống `0.00d` nếu cấu hình phân tầng).
- **Hệ số rơi trang bị (`deviationEquipmentMultiplier`):** **`0.00d`** (**tỷ lệ rơi trang bị = `0`**, áp dụng cho cả trang bị, pháp bảo và bí tịch rơi từ quái).
- Khi đang chịu `sts_tau_hoa_nhap_ma`, **tạm đóng băng bộ đếm pity** (`tieredEquipmentDryKills` không tăng thêm) và không sinh tiền rơi từ quái. Người chơi được nhắc nhở rõ bằng ngôn ngữ tu tiên (*"Khí tức hỗn loạn, thần thức mờ mịt — không thể nhận biết hay thu nhặt bảo vật xung quanh"*) kèm gợi ý quay về `TL-17` để *Tĩnh Tâm Điều Tức* hoặc ghé Y quán dùng `Xu` điều trị thay vì treo máy farm vô ích.

### 3.4. Bảo toàn Hợp đồng Hòm đồ 20 Ô & Tối đa 3 Giới Chỉ (`BLTD-DEC-038..045`, `072..073`)

- **Giữ nguyên 100% hằng số đã kiểm chứng tại `InventoryStorage.cs` (`64014d4`):**
  - `BagSlots = 20` ô túi mặc định.
  - `StackLimit = 20` đơn vị mỗi ô xếp chồng vật phẩm tiêu hao / nguyên liệu.
  - `WornRingSlots = 3` Giới Chỉ đeo mở rộng kho (cấp 1/2/3 có sức chứa `8 / 12 / 16` ô theo `EquipmentRefinement.cs`, kiểm tra theo cảnh giới thực `actualMajorRealmIndex`).
  - **Cấm lồng Giới Chỉ vào trong Giới Chỉ** (`IsRing(item)` không được đặt vào `StorageRing`).
  - Loot vượt sức chứa tiếp tục nằm ở hàng đợi **`InventoryGroundLoot`** trong phạm vi wave hiện tại và hết hạn khi kết thúc/sang wave mới (`ExpireWave()`, `BLTD-DEC-041`), trừ phần thưởng từ nhiệm vụ/chế tạo/Bí cảnh có chủ sở hữu giữ lại ở hàng đợi nhận riêng (`pendingClaimRewards` / `escrowLootBag`).
  - Tháo Giới Chỉ giữ nguyên đồ bên trong kho riêng của chiếc nhẫn đó; chỉ được phép bán, hủy hoặc đưa vào trao đổi vật–vật khi kho bên trong chiếc Giới Chỉ đó rỗng (`BLTD-DEC-072/073`).

---

## 4. Hòm đồ Không Tạm Dừng Game & Hệ thống Nghề Phụ: Rèn đúc, Khảm nạm, Luyện đan (`ECON-005`, `Q-R02-02`, `Q-R02-04`, `CULT-004`, `BLTD-DEC-098`)

### 4.1. Hợp đồng Mở Hòm đồ & Đổi Trang bị Không Tạm Dừng (`Q-R02-02`)

#### Thay thế trực tiếp `BLTD-DEC-032` (`CONFIRMED`)
Theo quyết định **`Q-R02-02`** (`ECON-005`):
- **Bỏ hoàn toàn** cơ chế chặn mở Hòm đồ khi đang giao tranh (`!gm.CanTravelBetweenWaves` tại `UIManager.OpenInventory()` và `InventoryPanelUI.Open()`) và **bỏ hoàn toàn** lệnh `SetPaused(true)` (`Time.timeScale = 0f`) khi mở Hòm đồ, xem trang bị hay mở giao diện Nghề phụ.
- Gameplay chiến đấu AFK (`CombatManager`, `EnvironmentManager`, `HeroController`, `MonsterController`), hồi chiêu, đồng hồ thế giới `WorldEventClock` và môi trường `EnvironmentClock` vẫn vận hành liên tục ở tốc độ thực (`Time.timeScale = 1f`) ở lớp nền bên dưới (trừ khi người chơi chủ động bấm nút Tạm dừng riêng của game).

#### Quy tắc An toàn khi Tháo/Đổi Vũ khí & Trang bị ngay giữa Nhịp đánh (`CONFIRMED` nguyên tắc + `PROPOSED` chi tiết đồng bộ)
Đối chiếu trực tiếp `GameManager.EquipGear/UnequipGear` và `CombatManager.RefreshWeaponAttack` / `RefreshRegisteredHeroStats` tại `64014d4`:

1. **Bỏ rào `!CanTravelBetweenWaves` ở `EquipGear` / `UnequipGear` / `EquipStorageRing` trên map thường (`CONFIRMED — Q-R02-02`):** Tại các map thường, người chơi được phép mở Hòm đồ, thay trang bị, đeo/tháo Giới Chỉ và gắn ô `QuickUseSlot` ngay cả khi wave đang giao tranh mà **không pause** (`Time.timeScale = 1f`); chỉ khóa riêng trong **phiên chiến đấu Map Thiên Quan độc chiến** theo quy tắc `D-R06-07` & `BLTD-DEC-092` (xem mục 5 bên dưới).
2. **Giao dịch Lưu Nguyên tử trước khi Đổi Trạng thái Trận:**
   - Mọi thao tác tháo/lắp/đổi vũ khí đều phải đi qua `saveManager.TryCommitChange(runtimeHeroData, candidate => EquipmentRuntime.Equip/Unequip(...))` (hoặc `PrepareEquip` + `RebuildModifiers`) **trước** khi cập nhật `CombatManager`.
   - Nếu `SaveTransactionPending` đang bận hoặc ghi AutoSave thất bại, thao tác đổi đồ trả về `false` và không làm thay đổi trạng thái chiến đấu trên `CombatManager`.
3. **Không hủy Đạn đang bay (`TickProjectiles`):**
   - Trong `CombatManager.Update()`, các đạn/phép đang bay trên màn hình đã chốt snapshot sát thương, thuộc tính và nguồn lúc phóng; việc đổi sang vũ khí mới **không xóa, không đổi đường bay và không tính lại sát thương** của các viên đạn đang bay đó.
4. **Áp dụng sạch ở Chu kỳ Đòn kế tiếp & Không nhân đôi Chỉ số:**
   - `EquipmentRuntime.RebuildModifiers(candidate)` luôn gỡ toàn bộ modifier có tiền tố `equipment:instance:` trước khi nạp lại danh sách trang bị đang mặc, bảo đảm **0% khả năng cộng dồn/nhân đôi chỉ số**.
   - Sau khi commit thành công:
     - **Nếu đổi/tháo slot khác ngoài `Weapon` (Mũ, Áo, Giày, Nhẫn, Dây chuyền, Pháp bảo tĩnh):** Gọi `combatManager.RefreshRegisteredHeroStats(heroController, resetAttack: false)` — giữ nguyên nhịp đòn đang đánh dở, chỉ cập nhật `MaxHP`, phòng thủ, tốc độ và clamp `CurrentHP = Mathf.Clamp(CurrentHP, 0, MaxHP)` (**tuyệt đối không tự hồi máu khi đổi đồ tăng MaxHP**).
     - **Nếu đổi/tháo `EquipmentSlot.Weapon`:** Gọi `combatManager.RefreshWeaponAttack(heroController)` — cập nhật presentation/hình ảnh vũ khí, `WeaponIdentity`, `MaxHP`, clamp `CurrentHP = Mathf.Min(hp, MaxHP)`. Để tránh exploit hủy animation đòn đánh nhanh liên tục (attack-cancel spam), áp dụng quy tắc **`PROPOSED`**: nếu đang giữa pha chuẩn bị đòn (`windup`), hủy pha vung dở và **đặt lại `AttackTimer` tối thiểu bằng `max(remainingTimer, newInterval)`** (hoặc chờ hết hồi chiêu cũ nếu dài hơn) thay vì cho phép bắn ngay lập tức ở khung hình tiếp theo, rồi áp dụng đòn của vũ khí mới ở chu kỳ kế tiếp.
5. **Khóa thay trang bị trong Phiên chiến đấu Map Thiên Quan Độc chiến (`CONFIRMED — D-R06-07` & `BLTD-DEC-092`):**
   - Tại **map thường**: mở Hòm đồ và thay trang bị **không pause** (`Q-R02-02`).
   - Tại **Map Thiên Quan độc chiến** (khi phiên `TribulationSaveTransaction` đang `Active`): **khóa hoàn toàn thao tác thay/tháo trang bị** (`EquipGear` / `UnequipGear` / `EquipStorageRing`) và giữ nguyên khóa chỉnh sửa `QuickUseSlot` thủ công (`BLTD-DEC-092` — chỉ dùng cấu hình đã chuẩn bị trước khi bước vào ải). Người chơi vẫn có thể mở Hòm đồ ở chế độ chỉ xem nếu cần quan sát vật phẩm; khi kết thúc hoặc rời Map Thiên Quan mới mở lại thao tác đổi trang bị bình thường.

### 4.2. Lộ trình Mở khóa Dần Nghề Phụ sau Mở đầu (`ECON-005`, `PRES-001`, `SLICE-001`)

#### Quy tắc `CONFIRMED`
- Đầu game tại `TL-16 · Vọng Hồ Bình Xuyên`, người chơi **chưa có** Rèn đúc, Khảm nạm và Luyện đan (`uiProgressionJson.hud_craft = false`).
- Ba nghề phụ mở khóa tuần tự sau phần mở đầu (tại trung tâm **`TL-17 · Trung Tâm Thành`**) gắn với hướng dẫn cốt truyện ngắn gọn qua `VisualNovelOverlayUI`.
- *(Đối chiếu chính xác enum thực tế từ `Assets/Script/EquipmentFoundation.cs @ 64014d4`: **`SupportProfession { Forging, Alchemy, Talisman, Enchantment }`** và **`EquipmentRarity { Common, Hoang, Huyen, Dia, Thien, Tien }`**. Trong Vertical Slice đầu tiên theo `ECON-005`, tập trung 3 nghề **Rèn đúc (`Forging`)**, **Khảm nạm (`Enchantment`)** và **Luyện đan (`Alchemy`)**; riêng **Chế phù (`Talisman`)** đánh dấu **`DEFER`** ngoài Slice; không tự đặt thêm giá trị enum ngoài danh sách gốc này nếu chưa nâng schema.)*

#### Lộ trình Mở khóa Đề xuất tại `TL-17` (`PROPOSED — Chờ duyệt Cấp D`)
1. **Bước 1 — Rèn đúc (`Forging`):** Mở khóa đầu tiên khi nhân vật đặt chân tới `TL-17` và ghé **Lò Rèn Trung Tâm Thành** (hoặc mang vật liệu thú/sắt vụn gặp Thợ Rèn). Hướng dẫn: rèn 1 trang bị/nguyên liệu cơ bản hoặc tinh luyện + phân rã đồ thừa theo luật bảo toàn `≤ 50%` (`EquipmentRefinement.CalculateSalvageReturn`). Mở nút *Nghề phụ* trên Progressive HUD (`hud_craft = true`, tab Rèn đúc).
2. **Bước 2 — Khảm nạm (`Enchantment` / `Socket`):** Mở khóa sau khi Rèn đúc đã mở và người chơi sở hữu `eco:spirit_stone` / `mat_*` linh thạch (hoặc hoàn thành chỉ dẫn kiểm tra Linh căn tại `TL-17`). Mở tab Khảm nạm trên trang bị có lỗ khảm (`socketedStoneId`).
3. **Bước 3 — Luyện đan (`Alchemy`):** Mở khóa khi người chơi tới Y quán / Đan thất tại `TL-17` hoặc mang về thảo dược đầu tiên từ `TL-14 · Bách Mộc Thâm Lâm` / `TL-18 · Thanh Giang Lưu Vực`. Mở tab Luyện đan tạo đan dược hồi phục, bổ trợ tu luyện hoặc đan dược khắc chế Thiên Quan.

### 4.3. Hai Chế độ Chế tạo, Công thức Thành công & Hàng đợi Offline (`ECON-005`, `Q-R02-04`, `CULT-004`, `BLTD-DEC-098`)

#### Hai chế độ chế tạo (`CONFIRMED`)
Mỗi công thức (`rcp_*`) trong bảng dữ liệu có trường `craftMode`:
1. **`Instant` (Chế tạo tức thời):**
   - Áp dụng cho vật phẩm thông thường: sơ chế nguyên liệu, đan dược hồi phục phổ thông, rèn trang bị/vũ khí cấp phổ thông, thao tác khảm nạm linh thạch thường.
   - Điều kiện bấm: đủ nghề đã mở, đủ độ thành thạo tối thiểu, đủ nguyên liệu + tiền, và túi đồ còn đủ chỗ nhận thành phẩm (nếu tạo trang bị mới hoặc stack mới).
   - Thực thi nguyên tử trong 1 lần `SaveManager.TryCommitChange`: trừ nguyên liệu & tiền → cộng thành phẩm → cộng điểm kinh nghiệm nghề phụ (`ProfessionProgress`, `CULT-004`).
2. **`Timed` (Hàng đợi chế tạo có thời gian — `timedCraftJobs[]`):**
   - Áp dụng cho **đan dược đặc biệt** (đan đột phá, đan giải/giảm trạng thái Thiên Quan hoặc Tẩu Hỏa Nhập Ma), **trang bị phẩm chất cao** hoặc **Pháp bảo (`art_*`)** có `craftDurationSeconds > 0`.
   - **Tiêu hao nguyên tử ngay lúc bấm bắt đầu (`CONFIRMED`):** Ngay khi người chơi xác nhận bắt đầu mẻ chế tạo, gọi `SaveManager.TryCommitChange` để **trừ toàn bộ nguyên liệu + tiền** và ghi bản ghi `TimedCraftJob` vào `economyCraftingJson.timedCraftJobs[]` trong cùng một giao dịch. Không giữ lại nguyên liệu trong túi trong lúc đang nung/luyện để chống dùng 1 nguyên liệu cho 2 mẻ.
   - **Hủy mẻ đang chạy (`PROPOSED`):** Không khuyến khích hoàn trả 100% ở các mẻ phẩm cao để giữ trọng lượng quyết định; nếu cho phép hủy, chỉ hoàn tối đa `50%` nguyên liệu thô (hoặc khóa không cho hủy một khi đã khai lò đối với đan/pháp bảo đặc biệt).
   - **Số ô hàng đợi đồng thời (`PROPOSED`):** Mặc định **`1` ô chế tạo có thời gian** khi mới mở khóa tại `TL-17`, có thể mở rộng tối đa **`2–3` ô** khi tăng cấp Thành thạo nghề hoặc mở công trình phụ trợ sau Slice.

#### Công thức Xác suất Thành công & Phẩm chất Đầu ra (`PROPOSED — Chờ duyệt Cấp D`)
Theo `CULT-004` và `ECON-005`, xác suất thành công và phẩm chất đầu ra tỉ lệ thuận với **độ thành thạo nghề phụ** và **phẩm cấp nguyên liệu đầu vào**, đồng thời hỗ trợ **tái sử dụng trực tiếp một phần nguyên liệu bậc cũ** (`BLTD-DEC-098`):

1. **Hệ số Nguyên liệu Đầu vào (`inputTierScore`):**
   - Mỗi công thức `rcp_*` cho phép chọn nguyên liệu chính đúng bậc yêu cầu (`tierDiff = 0`) hoặc nguyên liệu phẩm chất cao hơn (`tierDiff > 0`), và có thể yêu cầu một lượng nhỏ nguyên liệu bậc cũ đi kèm (`legacyMaterialCost`, `BLTD-DEC-098`).
   - Độ lệch bậc nguyên liệu $\Delta T = \text{clamp}(\text{avgInputMaterialTier} - \text{recipeBaseTier},\ -1,\ +2)$.
2. **Xác suất thành công (`successRate`):**
   - Công thức mẫu đề xuất (tính bằng số nguyên phần vạn `0..10000` để đồng bộ với tinh thần chính xác số nguyên của `EquipmentFoundation`):

```text
profBonus      = clamp((professionLevel - recipeReqLevel) * 0.04, -0.20, +0.25)
materialBonus  = deltaTier * 0.08
successRate    = clamp(recipeBaseSuccessRate + profBonus + materialBonus, 0.15, 0.98)
```

   *(Ghi chú: Với công thức thông thường `Instant` như rèn đồ thường hoặc đan hồi phục cơ bản, `recipeBaseSuccessRate = 1.00` — luôn thành công `100%` để không gây ức chế đầu game; xác suất `0.15..0.98` áp dụng cho công thức nâng cao/đặc biệt hoặc tinh luyện mạo hiểm.)*
   - Khi thất bại (`roll >= successRate`): tùy công thức (`recipeFailurePolicy`), giữ lại một phần phế liệu/xỉ đan (`salvageReturn`, tối đa `≤ 30%` chi phí) nhưng **vẫn cộng một phần nhỏ điểm thành thạo thực hành (`CULT-004`, ví dụ `25%` EXP nghề)** để nỗ lực rèn luyện không bị lãng phí hoàn toàn.
3. **Phẩm chất đầu ra (`OutputQualityTier` — Đan dược / Pháp bảo / Trang bị):**
   - Phẩm chất xác định bằng `qualityScore = clamp(0.35 + (professionLevel - recipeReqLevel) * 0.05 + deltaTier * 0.15 + random(0.00, 0.35), 0.0, 1.0)`.
   - Ánh xạ phân tầng đề xuất (`PROPOSED`):
     - `qualityScore < 0.45`: Phẩm thường / Hạ phẩm (giữ chỉ số cơ bản).
     - `0.45 <= qualityScore < 0.78`: Trung phẩm / Hoàng phẩm (`+15%` hiệu lực hoặc thêm 1 dòng mở).
     - `qualityScore >= 0.78`: Thượng phẩm / Huyền phẩm trở lên (`+30%` hiệu lực, hoặc `near-max` ở ngưỡng bậc).
4. **Cơ chế Chống Savescum khi Nhận Thành phẩm (`ReadyToClaim`):**
   - Với mẻ `Timed`: kết quả (`rolledSuccess`, `rolledOutputQuality`, `rolledSeedSnapshot`) được **chốt và lưu vào `TimedCraftJob.rolledOutcome` đúng một lần duy nhất** khi thời gian đếm về `0` (hoặc khi hoàn tất lúc đăng nhập offline), không roll lại mỗi lần người chơi bấm nút *"Nhận"* hoặc tắt mở lại game.

#### Đồng bộ Thời gian Chế tạo Offline với `offlineSessionLedgerJson` (`Q-R02-04`, `JOUR-003`)
- **Khi game đang chạy (kể cả lúc treo AFK hoặc mở túi/thoại VN):** Mỗi frame/tick hợp lệ trừ `remainingSeconds -= Time.unscaledDeltaTime`. Nếu một mẻ chạm `0`, đánh dấu `status = ReadyToClaim` (lưu ngay kết quả roll cố định một lần vào `rolledOutcome`), chờ người chơi tự bấm nhận vào túi để không làm rơi/mất đồ nếu túi đang đầy.
- **Khi tắt game và mở lại (`WORLD-038`, `JOUR-003`, `Q-R02-04`):**
  1. Hệ thống `offlineSessionLedgerJson` (do `R-06A` chủ trì giao dịch lưu) tính khoảng nghỉ hợp lệ:
     `rawOfflineSeconds = max(0, (currentUtcTicks - lastValidSaveUtcTicks) / TimeSpan.TicksPerSecond)`
     *(nếu `currentUtcTicks < lastValidSaveUtcTicks` do chỉnh lùi đồng hồ máy → ép `rawOfflineSeconds = 0`, đánh dấu nghi vấn đồng hồ).*
  2. Áp dụng **trần thời gian tích lũy offline (`MaxOfflineRewardCapSeconds`)** của `JOUR-003` (**`CONFIRMED — D-R06-01`**): khóa trần **`12 giờ = 43.200` giây** đưa vào cấu hình cân bằng (đồng bộ trực tiếp với `R-06A` và `R-06B`; mọi mẻ chế tạo chỉ được trừ tối đa đúng lượng `effectiveOfflineSeconds = min(rawOfflineSeconds, MaxOfflineRewardCapSeconds)`).
  3. Trong **cùng một giao dịch nguyên tử** khi quyết toán phiên offline (cấp tiền + tu vi cơ bản theo map đã vượt qua gần nhất + cập nhật `lastClaimedSessionNonce` / `lastValidSaveUtcTicks = currentUtcTicks`):
     - Duyệt toàn bộ `economyCraftingJson.timedCraftJobs[]` đang có `status == InProgress`.
     - Đặt `job.remainingSeconds = max(0, job.remainingSeconds - effectiveOfflineSeconds)`.
     - Nếu `job.remainingSeconds == 0`, chuyển `job.status = ReadyToClaim` và chốt `rolledOutcome` ngay trong giao dịch này.
  4. Vì `lastValidSaveUtcTicks` và `lastClaimedSessionNonce` được ghi đè ngay cùng lúc với `remainingSeconds` qua `SaveManager.TryCommitChange`, việc tải lại save cũ hay đổi slot không thể trừ thời gian hai lần cho cùng một khoảng nghỉ.

---

## 5. Pháp bảo & Bảo vật Giới hạn Lượt dùng (`ECON-002`, `CULT-002`, `CULT-005`)

### 5.1. Phân tách với Trang bị Ô `Artifact` & Cơ chế `ChargeArtifactInstance`

#### Quy tắc `CONFIRMED`
- Hệ thống trang bị hiện có 8 ô mặc tĩnh trên nhân vật (`EquipmentSlot.Weapon..RingRight`, trong đó có ô `EquipmentSlot.Artifact` cho Pháp bảo đeo cộng chỉ số thường trực).
- Theo `ECON-002`, ngoài các ô mặc trên người, hệ thống bổ sung **lớp Pháp bảo / Bảo vật giới hạn số lần sử dụng** (`art_*`):
  - Đặt chung cơ chế kích hoạt với nhóm bình máu, đan dược linh lực trong **`InventoryQuickUse`** (`QuickUseSlot`: thủ công hoặc tự động theo điều kiện, không gán trùng `effectGroup` theo `BLTD-DEC-074`, ghi tiêu hao thành công trước khi áp hiệu ứng theo `BLTD-DEC-033..035`).
  - Khác với đan dược xếp chồng `InventoryStack`, mỗi Pháp bảo có thể còn số lượt khác nhau (`remainingCharges`), nên **lưu thành từng thực thể riêng (`ChargeArtifactInstance`)** trong `economyCraftingJson.chargeArtifacts[]` và liên kết tới `QuickUseSlot` qua `instanceId` (hoặc ánh xạ `itemId = "charge_art:" + instanceId`).
  - **Không chiếm ô chồng đan dược sai logic**; mỗi thực thể Pháp bảo giới hạn lượt dùng chiếm **1 ô** trong Túi mặc định (`20` ô) hoặc Giới Chỉ (`8/12/16` ô) tương tự trang bị cá thể (`EquipmentInstance`) khi chưa gắn vào đồng đội khác.

### 5.2. Hai Chính sách Hết Lượt (`DisableUntilRepair` vs `DestroyPermanently`)

| Chính sách (`depletionPolicy`) | Đối tượng áp dụng (`ECON-002`) | Trạng thái khi `remainingCharges == 0` | Đường phục hồi / Số phận vật phẩm |
| --- | --- | --- | --- |
| **`DisableUntilRepair`** | Pháp bảo chế tác chuẩn, pháp bảo trấn phái, khiên/ấn phòng ngự có thể tế luyện lại (ví dụ: *Huyền Thiết Hộ Tâm Kính — 3 lượt*, *Thanh Linh Tịnh Tâm Châu — 5 lượt*). | Chuyển cờ `isDisabled = true`; **không thể kích hoạt** trong `InventoryQuickUse` (kể cả khi `automatic == true`), hiển thị lớp mờ/nứt trên icon nhưng **vẫn giữ nguyên trong túi & ô quick-use** để người chơi biết cần sửa. | Mang tới Lò Rèn / Thợ Khảm tại `TL-17` (hoặc công thức sửa `rcp_repair_*`), tiêu hao nguyên liệu sửa + tiền để đặt lại `remainingCharges = maxCharges` và `isDisabled = false`. |
| **`DestroyPermanently`** | Bảo vật tiêu hao một chiều: **đồ được tặng hộ thân** từ trưởng bối/NPC kỳ ngộ, **di vật truyền thừa cổ** đã cạn linh tính, phù bảo cổ dùng một vài lần (ví dụ: *Ngọc Bội Hộ Thân của Sư Huynh — 2 lượt*, *Tàn Ấn Phá Hồn — 1 lượt*). | Ngay trong giao dịch trừ lượt cuối (`remainingCharges` từ `1 -> 0`), xóa thực thể khỏi `chargeArtifacts[]`, xóa tham chiếu khỏi túi/Giới Chỉ và giải phóng ô `QuickUseSlot` liên kết. | **Biến mất vĩnh viễn**, phát thông báo Ký sự trang trọng cho người chơi biết bảo vật hộ thân đã vỡ nát sau khi hoàn thành sứ mệnh cứu chủ. |

### 5.3. Điều kiện Tự động Kích hoạt & An toàn Giao dịch trong `InventoryQuickUse`

#### Hợp đồng Tích hợp với `InventoryQuickUse.cs` (`CONFIRMED` nguyên tắc `BLTD-DEC-033..035` + `PROPOSED` điều kiện)
1. **Bảo toàn thứ tự `Ghi trừ lượt trước → Áp hiệu ứng sau` (`BLTD-DEC-033..035`):**
   - Trong `InventoryQuickUse.Use(index, automatic)`:
     - Kiểm tra `Bound()`, `Current()`, `definition.Eligible(actor)` và `instance.remainingCharges > 0 && !instance.isDisabled`.
     - Gọi `commit(hero, candidate => EconomyCraftingRuntime.ConsumeChargeArtifact(candidate, instanceId))` để **trừ `remainingCharges--` (và xử lý `DisableUntilRepair` / `DestroyPermanently` khi chạm `0`) + ghi AutoSave** trước khi gọi `definition.Apply(actor)`.
     - Nếu `SaveManager.TryCommitChange` trả về `false` (đang kẹt I/O hoặc `HasPendingReward`), hủy kích hoạt, không áp hiệu ứng và giữ nguyên `remainingCharges`.
2. **Các nhóm tác dụng (`effectGroup`) hỗ trợ cho Pháp bảo lượt dùng (`PROPOSED`):**
   - `art_group:spirit_sense_shield` (**Khiên Thần Thức**): Tự động kích hoạt khi nhân vật sắp nhận đòn/debuff **Thần Thức** hoặc khi chỉ số ổn định tinh thần xuống dưới ngưỡng (hấp thụ X sát thương Thần Thức hoặc giảm `50%` sát thương đòn Thần Thức kế tiếp).
   - `art_group:tribulation_mitigation` (**Pháp bảo Trợ Độ / Kháng Thiên Quan**, `CULT-005`): Khi bước vào **Map Thiên Quan độc chiến** (đang chịu `base debuff` của Thiên Quan), tự động kích hoạt ở đầu phiên hoặc trước đợt sét đánh mạnh để giảm tỷ lệ `base debuff` (ví dụ giảm từ `-25%` xuống `-10%`) trong phạm vi `attemptId` hiện tại — gắn chặt `consumedAttemptId` để crash/retry không kích hoạt miễn phí mà không trừ lượt (`04_SYSTEM_INTERACTION_MATRIX.md`).
   - `art_group:emergency_ward` (**Bảo vật Hộ Thân**): Tự động kích hoạt khi HP tụt dưới ngưỡng nguy hiểm (`<= 25% MaxHP`), tạo lớp hộ thuẫn tạm thời hoặc triệt tiêu 1 đòn kết liễu (nhấn mạnh: chỉ có từ bảo vật đặc thù có số lượt hữu hạn theo `ECON-002`, không biến thành nội tại bất tử miễn phí trái `06_CONTENT_RULES.md` §2.2).
   - `art_group:deviation_calming` (**Pháp bảo Trấn Tâm**): Hỗ trợ giảm bớt thời gian/cường độ `Tâm Ma` hoặc `Tẩu Hỏa Nhập Ma` (`CULT-007`).
3. **Chia tay Đồng đội (`ECON-001`, `JOUR-006`):**
   - Nếu người chơi cho đồng đội (slot 2 hoặc 3) mượn `ChargeArtifactInstance`, `instanceId` phải được ghi vào `companionRosterJson.loanedArtifactInstanceIds`. Khi xảy ra biến cố chia tay có lựa chọn, toàn bộ `ChargeArtifactInstance` còn lại (kể cả đã hỏng chờ sửa, trừ món đã vỡ `DestroyPermanently`) được thu hồi nguyên tử về túi người chơi với đúng `remainingCharges` hiện tại.

---

## 6. Hệ thống Bí cảnh & Động phủ (`WORLD-031`, `ECON-003`, `JOUR-001`)

### 6.1. Phân loại Kiến trúc Bí cảnh theo Quy mô & Nguồn gốc (`WORLD-031`, `ECON-003`)

#### Quy tắc `CONFIRMED`
Mỗi Bí cảnh / Động phủ (`srm_*`) phải khai báo đồng thời **2 trục phân loại độc lập** trong catalog dữ liệu:

1. **Trục 1 — Quy mô & Nhịp trải nghiệm (`scaleType`):**
   - **`SmallRealm` (Bí cảnh nhỏ / Động phủ):**
     - Cấu trúc gọn: `[Kỳ ngộ mở cửa (tùy chọn)]` → `1..3` đợt quái canh giữ → `1` Boss canh giữ → `[Kỳ ngộ / Bảo rương kết thúc]`.
     - Thời lượng ngắn gọn, phù hợp với lát cắt `SLICE-002` mẫu #3 (ví dụ Động phủ ẩn tại `TL-19 · Thạch Lâm Sơn Cốc`).
   - **`LargeRealm` (Bí cảnh lớn):**
     - Hành trình nhiều chặng (`stages[]`) dạng đồ thị tuyến/nhánh rẽ; mỗi chặng có thể là đợt chiến đấu, thử thách giải đố/kiểm tra điều kiện cảnh giới hoặc kỳ ngộ lựa chọn (`VisualNovelOverlayUI`).
     - Có **mốc dừng an toàn giữa chặng (`safeExtractionCheckpoints`)** để người chơi chọn đi tiếp (mạo hiểm lấy thưởng sâu hơn) hoặc **Rút lui an toàn (`Extract`)** bảo toàn chiến lợi phẩm đã gom được (`PROPOSED`).
2. **Trục 2 — Nguồn gốc Phần thưởng (`originType` — `WORLD-031`):**
   - **Cấm dùng bảng rơi đồ ngẫu nhiên chung (Global Generic Drop Table).** Mọi Bí cảnh phải gắn bảng phần thưởng khớp 1 trong 3 nguồn gốc:
     - **`SectTrial` (Bí cảnh Môn phái):** Tổ chức thử thách/bồi dưỡng thành viên → thưởng tâm pháp môn phái (`ct_*`), võ học đặc trưng (`ma_*`), trang bị/lệnh bài chế thức của môn phái đó.
     - **`AncientInheritance` (Bí cảnh Truyền thừa Cổ nhân):** Động phủ/di tích thử người đủ sức hoặc hợp duyên → thưởng tâm đắc, tàn quyển tuyệt kỹ, pháp bảo cá nhân (`art_*`), manh mối lịch sử cổ (`HIST-001..003`).
     - **`NaturalWonder` (Bí cảnh Tự nhiên):** Hình thành do địa hình, linh mạch, dị biến thuộc tính → thưởng thiên tài địa bảo (`WORLD-032`), linh thảo, khoáng thạch, nguyên liệu quý tự sinh (`mat_*`) khớp thuộc tính vùng.

### 6.2. Phát hiện trên Bản đồ & Giao diện Tiếp cận (`JOUR-001`, `SLICE-002`)

- **Ẩn với Bản đồ Vùng (`CONFIRMED`):** Khi người chơi mua bản đồ địa phương tại `TL-17 · Trung Tâm Thành` (`purchasedRegionMaps`), chỉ sương mù và các node đường đi bình thường được mở (`fogRevealed = true`). **Node Bí cảnh / Động phủ ẩn không tự hiện trên bản đồ dù đã mua bản đồ vùng.**
- **Điều kiện lộ diện:** Chỉ khi nhân vật trực tiếp lữ hành tại node chứa Bí cảnh (ví dụ `TL-19 · Thạch Lâm Sơn Cốc`) và thỏa điều kiện phát hiện (đi qua đủ quãng đường hoặc gặp sự kiện dẫn dấu), lớp phủ `VisualNovelOverlayUI` mới thông báo phát hiện cửa vào, hỏi người chơi **Bước vào ngay** hoặc **Ghi nhớ vị trí để quay lại sau** (lưu `srm_*` vào `discoveredSecretIds` của `worldEventStateJson` để từ lúc đó có thể nhìn thấy điểm vào trên node tương ứng).

### 6.3. Hai Hợp đồng Thưởng / Phạt Tách biệt Tuyệt đối (`ECON-003`)

Mỗi `srm_*` phải khai báo rõ **`recurrenceType`**: **`Unique`** (Độc nhất) hoặc **`Recurring`** (Tuần hoàn). Runtime tuyệt đối không gộp chung hai luồng lưu trữ sau:

| Tiêu chí Hợp đồng | Bí cảnh Độc nhất (`recurrenceType = Unique`) | Bí cảnh Tuần hoàn (`recurrenceType = Recurring`) |
| --- | --- | --- |
| **Luồng ghi vật phẩm nhặt được trong chuyến đi** | Vật phẩm thường (nguyên liệu, trang bị thường, tiền) thu được từ quái/đợt **ghi thẳng vào hành trang chính** (và `totalCopperCoins`/`totalLowSpiritStones`) qua `SaveManager` từng bước hợp lệ. | Toàn bộ vật phẩm, trang bị, tiền thu được trong chuyến đi **CHỈ ghi vào Túi tạm phiên Bí cảnh (`activeSecretRealmRun.escrowLootBag`)**, **KHÔNG** chạm vào hành trang chính hay ví tiền chính khi chưa thoát. |
| **Phần thưởng độc nhất (Rương truyền thừa / Tàn quyển / Pháp bảo cổ)** | Mỗi mục gắn một `uniqueRewardId` bất biến. Ngay khi nhận thành công, ghi `uniqueRewardId` vào **`claimedUniqueRewardIds[]`**. **Không bao giờ tái tạo lại ở các lần vào sau.** | Thường không dùng `claimedUniqueRewardIds[]` (trừ cờ mở đầu lần đầu vượt nếu có); phần thưởng chu kỳ nằm trong `escrowLootBag` của chuyến đó. |
| **Xử lý khi Thắng / Hoàn thành hoặc Rút lui an toàn** | Ghi cờ hoàn thành trạng thái Bí cảnh; cập nhật `structuralState` (`CollapsedClosed` nếu động phủ sụp đổ sau khi lấy truyền thừa, hoặc `IntactReenterable` nếu di tích vẫn còn nguyên vẹn). | Kích hoạt **Màn hình Quyết toán Thoát Bí cảnh**: chuyển toàn bộ tiền, nguyên liệu và trang bị trong `escrowLootBag` vào hành trang chính + Giới Chỉ; nếu túi chính đầy, **giữ màn hình quyết toán chờ người chơi sắp xếp/bỏ bớt đồ thừa** trước khi đóng phiên để không mất oan chiến lợi phẩm. |
| **Xử lý khi Thất bại (Toàn đội bị hạ trong Bí cảnh)** | **Giữ nguyên 100%** các vật phẩm và tiền đã thu thập & lưu trước đó trong chuyến đi (`ECON-003`). Thoát về node cửa vào ở trạng thái an toàn (giữ quy tắc hồi máu/giữ debuff đặc thù nếu có). | **Xóa sạch 100% `escrowLootBag`** của chuyến đi thất bại đó (`ECON-003`). **Tuyệt đối giữ nguyên 100%** trang bị đang mặc, Pháp bảo chưa vỡ và vật phẩm cũ mà người chơi đã mang từ bên ngoài vào (`ECON-001`). |
| **Điều kiện vào lại lần sau (`reentryPolicy`)** | Phụ thuộc bản chất & trạng thái cấu trúc thực tế của từng Bí cảnh (`structuralState`): **`IntactReenterable`** (vào lại được để đánh nốt phần chưa lấy hoặc khám phá tiếp) vs **`CollapsedClosed`** (đã đóng cửa / sụp đổ vĩnh viễn sau khi lấy truyền thừa cốt lõi). | Vào lại được theo chu kỳ hồi phục (`cooldownUntilWorldTicks` trên `WorldEventClock`, dừng khi game đóng theo `WORLD-038`) hoặc theo điều kiện chìa khóa / thời tiết / cảnh giới. |

> **An toàn Crash / Thoát game giữa chừng trong Bí cảnh (`PROPOSED`):**
> Nếu người chơi đóng game hoặc bị crash khi `activeSecretRealmRun.isActive == true`:
> - Với `Recurring`: khi tải lại Save, phiên giữ nguyên trạng thái đầu chặng đã lưu gần nhất hoặc đưa nhân vật ra cửa với `escrowLootBag` vẫn bị khóa an toàn ở trạng thái chưa quyết toán (không cho lợi dụng tắt game để "rút lui miễn phí" vượt Boss); muốn lấy đồ trong `escrowLootBag` bắt buộc phải thắng hoặc chạm mốc rút lui an toàn hợp lệ.
> - Với `Unique`: khôi phục tại đầu đợt/chặng chưa hoàn thành, `claimedUniqueRewardIds` đã ghi vẫn khóa vĩnh viễn để chống nhận 2 lần.

---

## 7. Schema JSON Đầy đủ cho `economyCraftingJson` (`PROPOSED` chi tiết trường cho `P3` — chứa các ràng buộc hành vi `CONFIRMED`)

### 7.1. Ràng buộc Kỹ thuật Unity `JsonUtility` & `SaveManager` (`CONFIRMED`)

- Toàn bộ `economyCraftingJson` là một trường `public string economyCraftingJson = "";` trên `EntityDataSO`, đồng bộ mẫu thành phần độc lập như `storageJson`, `tribulationJson`, `storyProgressJson`.
- **Chuỗi rỗng `""` = bản lưu cũ trước cập nhật (`0` breaking change):** Khi đọc save cũ, giữ nguyên mặc định tương thích ngược và thực hiện migration **đúng một lần** theo quy tắc `D-R06-06` (`1 legacy gold = 1 Vàng = 10.000 Xu`, kiểm tra chống overflow `long`, chỉ chạy khi `legacyGoldMigrated == false` và tuyệt đối không ghi đè `totalCopperCoins` nếu đã tồn tại).
- **Chống reroll Chợ Đen / Đấu Giá (`D-R06-06`):** `regionalMarkets[].blackMarketSession` và `auctionSession` bắt buộc lưu cả `nextRefreshWorldTicks` (lịch hẹn làm mới ngẫu nhiên `1.800–3.600` giây `WorldEventClock`) lẫn `sessionSeed` / danh sách `offers[]` đã sinh qua Save/Load.
- **Future-Version Guard (`BLTD-DEC-111`):** Bắt buộc có `public int version = 1;` và kiểm tra `CultivationSaveJson.TryObject` trước khi deserialize (tương tự `InventoryStorage.TryRead`). Nếu gặp `version > 1` từ bản build tương lai, **từ chối ghi đè và báo lỗi tải tương thích** thay vì làm mất dữ liệu.
- **Lưu ý `Unity JsonUtility`:** Tuyệt đối **không dùng `Dictionary<K, V>`** trong các lớp `[Serializable]` vì `JsonUtility` bỏ qua `Dictionary`; mọi bảng tra cứu theo khóa đều biểu diễn bằng `List<Entry>` rõ ràng.

### 7.2. Định nghĩa Cấu trúc Lớp C# & Mẫu JSON Chuẩn

```json
{
  "version": 1,
  "legacyGoldMigrated": true,
  "totalCopperCoins": 154250,
  "totalLowSpiritStones": 12,
  "unlockedProfessions": {
    "forging": true,
    "enchantment": true,
    "alchemy": false
  },
  "regionalMarkets": [
    {
      "regionCenterId": "TL-17",
      "categoryPriceModifiers": [
        { "category": "BeastMaterial", "supplyMultiplier": 0.90, "eventMultiplier": 1.00 },
        { "category": "AquaticMaterial", "supplyMultiplier": 0.80, "eventMultiplier": 1.15 },
        { "category": "OreAndForge", "supplyMultiplier": 1.20, "eventMultiplier": 1.00 }
      ],
      "blackMarketSession": {
        "sessionSeed": 84729103,
        "nextRefreshWorldTicks": 18000000000,
        "offers": [
          {
            "offerId": "bm_tl17_01",
            "itemPrefix": "art_",
            "catalogId": "art_khien_than_thuc_so_cap",
            "rarity": "Huyen",
            "nearMaxPercentile": 0.94,
            "priceCopper": 0,
            "priceLowSpiritStones": 8,
            "purchased": false
          }
        ]
      },
      "auctionSession": {
        "auctionId": "auc_tl17_001",
        "sessionSeed": 19283746,
        "nextRefreshWorldTicks": 21600000000,
        "active": false,
        "catalogId": "",
        "currentBidLowStones": 0,
        "playerEscrowLowStones": 0,
        "roundIndex": 0,
        "closesAtWorldTicks": 0
      }
    }
  ],
  "barterCooldowns": [
    {
      "npcId": "npc_thuong_nhan_tl17",
      "targetItemId": "mat_huyen_thiet_tinh",
      "refusalStreak": 1,
      "cooldownUntilWorldTicks": 12050000000
    }
  ],
  "timedCraftJobs": [
    {
      "jobId": "craft_20261205_001",
      "recipeId": "rcp_dan_hoan_hon_truc_co",
      "profession": "Alchemy",
      "totalDurationSeconds": 1200,
      "remainingSeconds": 420.5,
      "status": "InProgress",
      "inputQualityTier": 2,
      "claimNonce": "cn_99182a",
      "rolledOutcome": {
        "isRolled": false,
        "succeeded": false,
        "outputCategory": "",
        "outputCatalogId": "",
        "outputQuantity": 0,
        "outputQualityTier": 0
      }
    }
  ],
  "chargeArtifacts": [
    {
      "instanceId": "art_inst_0001",
      "artifactId": "art_ngoc_boi_ho_than_tl16",
      "effectGroup": "art_group:emergency_ward",
      "maxCharges": 2,
      "remainingCharges": 1,
      "depletionPolicy": "DestroyPermanently",
      "isDisabled": false,
      "quickUseBoundSlot": 3
    },
    {
      "instanceId": "art_inst_0002",
      "artifactId": "art_thanh_linh_kinh",
      "effectGroup": "art_group:spirit_sense_shield",
      "maxCharges": 3,
      "remainingCharges": 3,
      "depletionPolicy": "DisableUntilRepair",
      "isDisabled": false,
      "quickUseBoundSlot": 4
    }
  ],
  "claimedUniqueRewardIds": [
    "srm_tl19_dong_phu_ruong_co_01"
  ],
  "secretRealmStates": [
    {
      "realmId": "srm_tl19_thach_lam_co_dong",
      "recurrenceType": "Unique",
      "structuralState": "CollapsedClosed",
      "clearCount": 1,
      "cooldownUntilWorldTicks": 0
    },
    {
      "realmId": "srm_tl14_bach_moc_linh_coc",
      "recurrenceType": "Recurring",
      "structuralState": "IntactReenterable",
      "clearCount": 2,
      "cooldownUntilWorldTicks": 19500000000
    }
  ],
  "activeSecretRealmRun": {
    "isActive": false,
    "runId": "",
    "realmId": "",
    "recurrenceType": "Recurring",
    "currentStageIndex": 0,
    "escrowLootBag": {
      "copperEarned": 0,
      "lowSpiritStonesEarned": 0,
      "stacks": [],
      "equipmentInstancesJson": [],
      "chargeArtifacts": []
    }
  }
}
```

### 7.3. Bảng Bất biến Xác thực (`Validate()` Contract)

Khi `EconomyCraftingStorage.TryRead(hero.economyCraftingJson, out state)` chạy trong `SaveManager`:
1. `version == 1` (khác `1` và không rỗng $\rightarrow$ từ chối theo Future-Version Guard).
2. `totalCopperCoins >= 0 && totalLowSpiritStones >= 0`.
3. Mọi `TimedCraftJob` có `totalDurationSeconds > 0`, `0 <= remainingSeconds <= totalDurationSeconds`; nếu `status == "ReadyToClaim"` thì bắt buộc `remainingSeconds == 0 && rolledOutcome.isRolled == true`.
4. Mọi `ChargeArtifactInstance` có `maxCharges > 0`, `0 <= remainingCharges <= maxCharges`; nếu `depletionPolicy == "DestroyPermanently"` thì không tồn tại bản ghi có `remainingCharges == 0` còn nằm trong danh sách; nếu `depletionPolicy == "DisableUntilRepair"` và `remainingCharges == 0` thì bắt buộc `isDisabled == true`.
5. Nếu `activeSecretRealmRun.isActive == false` thì `escrowLootBag` bắt buộc rỗng (không chứa tài sản treo ma ngoài phiên Bí cảnh).
6. Không có `instanceId` trùng nhau giữa `chargeArtifacts[]` và `activeSecretRealmRun.escrowLootBag.chargeArtifacts[]`.

---

## 8. Phân loại Trạng thái Quyết định (`CONFIRMED` / `PROVISIONAL_BENCHMARK` / `PROPOSED` cho `P3`)

### 8.1. Các hạng mục đã chốt bởi Owner (`CONFIRMED`)

| Mã Quyết định | Nội dung đã chốt hiệu lực trong `R-06C` | Ghi chú thực thi cho `P1 / P3 / R-08` |
| :-: | --- | --- |
| **`D-R06-01`** | Khóa trần offline **`12h = 43.200s`** đưa vào cấu hình cân bằng (đồng bộ `R-06A`, `R-06B` và `timedCraftJobs[]`). | Cấu hình qua hằng số/config cân bằng `MaxOfflineRewardCapSeconds = 43200`. |
| **`D-R06-06`** | Migration `gold` cũ một lần theo tỷ lệ **`1 legacy gold = 1 Vàng = 10.000 Xu`** (`legacyGoldMigrated = true`), **bắt buộc kiểm tra overflow `long` khi nhân `10.000`** và **không ghi đè `totalCopperCoins` mới** nếu đã tồn tại; kiểm soát đủ 6 nguồn `gold` tại `64014d4` (`EntityDataSO.cs`, `SaveManager.cs`, `EquipmentRuntime.cs`, `UIManager.HudW3.cs`, `InventoryPanelUI.cs`, `DevelopmentV13GameplayScenario.cs`). | Chặn overflow trước khi nhân `10_000L`; đối chiếu đồng bộ hiển thị/fallback ở `P1/P3`. |
| **`D-R06-06`** | **Chợ Đen / Đấu Giá:** Chỉ số ngẫu nhiên đạt **`85–100%` giới hạn của phẩm cấp tương ứng của chính món hàng đó** (tuyệt đối không mặc định ép mọi món lên phẩm cấp cao nhất); làm mới ngẫu nhiên **`30–60 phút` `WorldEventClock`** (`1.800–3.600s`); **bắt buộc lưu `nextRefreshWorldTicks` + trạng thái/hạt giống RNG qua Save/Load** chống reroll. | Kiểm tra `EquipmentRarity { Common, Hoang, Huyen, Dia, Thien, Tien }` từ `EquipmentFoundation.cs @ 64014d4`. |
| **`D-R06-07`** | **Đường thoát chống softlock `Tẩu Hỏa Nhập Ma`:** Bắt buộc có lối thoát không phụ thuộc loot rơi (*Tĩnh Tâm Điều Tức* tại khu vực an toàn `TL-17` hoặc dùng `Xu` mua thuốc/dịch vụ Y quán thanh tâm không cần đánh quái rơi đồ). | Thiết kế giao diện/tương tác Y quán & nút Tĩnh Tâm ở `R-07`/`R-08`. |
| **`D-R06-07`** | **Hòm đồ & khóa trang bị Thiên Quan:** Map thường mở Hòm đồ & thay trang bị **không pause** (`Q-R02-02`); riêng trong **phiên chiến đấu Map Thiên Quan độc chiến** khóa thay trang bị (cùng khóa `QuickUseSlot` theo `BLTD-DEC-092`). | Đặt gate trên `EquipGear` / `UnequipGear` / `EquipStorageRing` khi `TribulationSaveTransaction` active. |

### 8.2. Thông số thử nghiệm có thể cấu hình (`PROVISIONAL_BENCHMARK`)

| Mã Quyết định | Bộ thông số thử nghiệm trong `R-06C` | Ghi chú tinh chỉnh |
| :-: | --- | --- |
| **`D-R06-07`** | Trạng thái **`Tẩu Hỏa Nhập Ma`**: giảm chính xác **`15–25%`**, quái mạnh hơn **`25–40%`**, tỷ lệ rơi nguyên liệu bằng **`5%` mức thường**, tỷ lệ rơi trang bị **`0`**. | Đưa vào bảng cấu hình cân bằng chỉnh được khi playtest; không hardcode. |

### 8.3. Phần Schema & Công thức phụ còn `PROPOSED` cho `P3`

| STT | Hạng mục còn `PROPOSED` cho `P3` | Phạm vi ảnh hưởng |
| :-: | --- | --- |
| 1 | Dải hệ số biến động giá địa phương `[0.65, 1.50]`, tỷ lệ thu mua lại `merchantBuySpread = 0.55`, và quy đổi `eco:silver` / `eco:spirit_stone`. | Bảng hằng số/catalog cân bằng kinh tế, không đổi hành vi cốt lõi. |
| 2 | Đường cong xác suất Barter (`0%` dưới `0.75`, `11%–50%` ở `0.90–1.00`, `92%–100%` ở `1.50–1.80`) & cooldown `180s` `WorldEventClock`. | Thông số công thức `BarterPricing`. |
| 3 | Chi tiết thể thức Phiên Đấu Giá (`1–2` lô, bước giá `+10%`, `3–4` vòng trả giá nhanh, trọng số phân bổ bậc hiếm quanh `TL-17`). | Thông số cấu hình Chợ Đen / Đấu Giá (vẫn phải tuân thủ `85–100%` & `30–60 phút` đã chốt ở `D-R06-06`). |
| 4 | Công thức xác suất chế tạo (`successRate`), phân tầng phẩm chất (`qualityScore`), giới hạn `1` ô hàng đợi `Timed` ban đầu, và tỷ lệ hoàn khi hủy mẻ. | Bảng công thức `rcp_*` & cấu hình nghề phụ (`SupportProfession { Forging, Alchemy, Talisman, Enchantment }`). |
| 5 | Cấu trúc tên trường JSON chi tiết của `economyCraftingJson` (`version = 1`) và danh sách `effectGroup` cho `ChargeArtifactInstance`. | Khóa hợp đồng Save cụ thể tại `P3` trước khi triển khai C# ở `R-08`. |

### 8.4. Bổ sung Thực thi Giao dịch Khu vực & Đan Dược Cơ Bản (`R11 — CONFIRMED`)

1. **Mặt hàng Cố định Ngang Giá 1:1 trong `Mua` / `Bán`:**
   - Hai đan dược cơ bản **`consumable:hp_pill_tier1`** (Đan hồi huyết / Kim Sáng Tán) và **`consumable:energy_pill_tier1`** (Tụ linh đan / Tĩnh Tâm Đan) luôn niêm yết cố định tại quầy `Mua` với **giá Mua = giá Bán lại đúng `1:1` (`60 Xu` mỗi viên)**, miễn trừ mức chênh `merchantBuySpread = 0.55` để người chơi chủ động chuẩn bị trước khi rời khu an toàn với quỹ khởi đầu `250 Xu`.
2. **Xoay tua Hàng hóa Địa phương theo Chu kỳ `30 phút` (`1.800s` `WorldEventClock`):**
   - Tồn kho động ngoài đan dược cơ bản ở **`Mua`** (nguyên liệu/tiếp tế vùng) và **`Trao đổi`** (trang bị/linh thạch/đan phẩm hiếm hơn) được sinh theo mã vùng/lãnh thổ (`WorldMapCatalog` / `POL-002`) và làm mới mỗi **`1.800s` trên `WorldEventClock`**.
   - Danh mục phiên (`buyStock[]`, `barterOffers[]`, `sessionSeed`, `nextRefreshWorldTicks`) được lưu bền vững trong `economyCraftingJson.regionalMerchantSessions[]` để đóng/mở UI hoặc Save/Load không reroll.
3. **Phạm vi Thương nhân Địa phương & Giao diện Hòm đồ Thương nhân:**
   - Cho phép giao dịch khi ở khu thương hội định cư (`TL-17`, `TV-20`) hoặc khi đang có sự kiện **Thương nhân du hành** (`wanderingMerchantEncounter`) hoạt động tại đúng bản đồ hiện tại (ví dụ `TV-16` Cô Hồn Lâm); khóa hoàn toàn giao dịch từ xa tại Domain.
   - Mỗi ô trong `Mua`, `Bán`, `Trao đổi` hiển thị nút **`-` / `+`** bên dưới (giới hạn theo tồn kho/sức chứa túi tối đa `20` slot × `20` stack) cùng chân trang **`Tổng chi:`** / **`Tổng thu:`** trước khi bấm **`Mua`** / **`Bán`** / **`Trao đổi`** nguyên tử; tab **`Đấu giá`** giữ nguyên luật Chợ Đen `D-R06-06`.
