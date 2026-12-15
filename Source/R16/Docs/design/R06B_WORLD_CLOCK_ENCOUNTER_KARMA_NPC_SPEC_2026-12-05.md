# R-06B — Đặc tả Đồng hồ Thế giới, Kỳ ngộ, Nhân quả và NPC / Tổ đội

## 1. Header Metadata, Bootstrap Receipt & Design Gate Traceability

### 1.1. Metadata & Bootstrap Receipt Rút gọn

| Hạng mục | Giá trị đối chiếu chuẩn |
| --- | --- |
| **Mã công việc** | `R-06B` (thuộc cụm đặc tả song song `R-05`, `R-06A..D`, `R-07` theo [RESTART_READINESS.md](../Governance/RESTART_READINESS.md)) |
| **Ngày lập** | `05/12/2026` (+07:00) |
| **Vai trò / Agent thực hiện** | Subagent Đặc tả Hệ thống `R-06B` (Writer `docs-only`, dưới sự điều phối của Neon / Antigravity) |
| **Worktree & Nhánh làm việc** | `D:\IdleGame\Worktrees\neon-r05-r07-specs` · nhánh `docs/r05-r07-design-specs-2026-12-05` |
| **Base tài liệu (`R-02/R-03`, PR `#439`)** | `629bd344ba02320b1e158f6b4b785279c5afc5ae` |
| **GDD Canonical (`PR #438`)** | `1bdcb534ff3fd5b03994b9736c1639d7179f0e6c` (đồng bộ `Q-R02-01..04` tại `629bd344ba02320b1e158f6b4b785279c5afc5ae`) |
| **Runtime Baseline (chỉ đọc)** | `integration/idle-game-completion @ 64014d4e880cf7529a72124d629907fe8fb4d3c1` |
| **Governance Baseline (`BLTD-GOV-001`)** | `3359430` (`BLTD-DEC-001..119`) + `PR #436 @ 5d36db62106cf23276561a7855358244af001e02` |
| **Chế độ dự án & Trạng thái DoD** | **`PAUSED` (`docs-only` / `read-only audit`)** · **`IMPLEMENTED` (docs-only — đã cập nhật theo quyết định Owner `05/12/2026` `D-R06-01/04/05` & REWORK vòng 1 PR `#440`)** |

```text
Agent / client / version / OS: Antigravity Subagent (R-06B Writer) / Windows (pwsh)
Vai trò / task / ủy quyền Owner: Soạn thảo đặc tả hệ thống R-06B (docs-only, 1 file duy nhất)
Code baseline SHA / governance SHA / doc base SHA: 64014d4e880cf7529a72124d629907fe8fb4d3c1 / 5d36db62106cf23276561a7855358244af001e02 / 629bd344ba02320b1e158f6b4b785279c5afc5ae
Đã đọc (path @ blob-SHA):
  - .agents/skills/idle-game-project-rules/SKILL.md @ 9be8e8ac6155b42b3e072c4fa2d1acf779b16ea0
  - Docs/design/GDD_DIRECTION_2026-11-29.md @ c24c52514b41b234967328d0f876a7b3b5e4739f
  - Docs/design/R02_LEGACY_RECONCILIATION_2026-12-05.md @ 1c1d4c1f1f2fbc7687d96bd2d2fec62a625208ea
  - Docs/design/R03_RUNTIME_SYSTEM_AUDIT_2026-12-05.md @ 6cea3f4e34a1e5cf1d47d11306f089945952aea5
  - Docs/Governance/04_SYSTEM_INTERACTION_MATRIX.md @ d74e15112bca09843b0931590b0160ef76b98dd3
  - Docs/Governance/06_CONTENT_RULES.md @ 7e4a02a6b942ceea40796cf1c7cd9e9e70cec2dc
  - Docs/Governance/02_AI_AUTHORITY.md, 08_TECHNICAL_RULES.md, 09_DEFINITION_OF_DONE.md, RESTART_READINESS.md (trên HEAD 629bd344)
  - Runtime @ 64014d4:
    * Assets/Script/NarrativeChapterEngine.cs @ a66d8db617b01cadedb022d5285228cf39545790
    * Assets/Script/GameManager.Story.cs @ 4e8fcce1529b49ece2a43bbc2deeb1971d75a85a
    * Assets/Script/StoryMilestoneJournalModel.cs @ 110d30f100f6af464b69acb18a728e02a68b6ad1
    * Assets/Script/OfflineCultivationSummaryModel.cs @ eaeccb6b7b3c79b4571ad1e1ffd2be2ad3956776
    * Assets/Script/WorldMapCatalog.cs @ cee325ca60bbf6e9687cd93af592df6965678474
    * Assets/Script/WorldMapNavigationModel.cs @ cd6f59b39f76e5b8897d1cae62c26f638fcc88ea
    * Assets/Script/HeroFormation.cs @ 0eed2014ac443bb8ebaafa8365c5b13c530ce30c
    * Assets/Script/WorldClimate.cs @ c14557fba4bdd1b52a445010e221cb920caa9a9c
    * Assets/Script/DynamicSkyCelestialView.cs @ 32dc8581adde4d69ccde9770a744fdbd1f058f6a
    * Assets/Script/WorldMapFogMask.cs @ b90dc26148ba082f842150d8352f859f6bf75d65
    * Assets/DataScript/EntityDataSO.cs @ fd14eca9e716499d03f7bd05b76dfa3c5781bc3c
    * Assets/Resources/WorldMapCatalog.txt, WorldMapPolygonSeeds.txt, UIManager.StoryOrigin.cs (đối chiếu cấu trúc)
Cách nạp: direct file read + git show 64014d4:<path> (chỉ đọc tĩnh, không chạy Unity/Save I/O)
Trạng thái freeze / file allowlist: PAUSED (docs-only) · Chỉ ghi Docs/design/R06B_WORLD_CLOCK_ENCOUNTER_KARMA_NPC_SPEC_2026-12-05.md
```

---

### 1.2. Design Gate Traceability (`BLTD_CONSTITUTION.md` §5 & `RESTART_READINESS.md` §6)

1. **Vấn đề người chơi & Trải nghiệm mục tiêu:**
   - Khắc phục triệt để hạn chế của bản thử nghiệm cũ (Issue `#429`): nút NPC đính cứng trên HUD, hộp thoại tự trôi chữ, cốt truyện tách rời nhịp lữ hành và đồng đội `B2` chỉ là bóng hình thử nghiệm không có đời sống riêng.
   - Đạt đúng trải nghiệm cốt lõi của GDD mới: người chơi **chính là tu sĩ** (`DIR-01`) bước đi trong một thế giới vận động độc lập (`DIR-02 / A2`), nơi việc treo máy AFK thư giãn không bao giờ tự ý quyết định thay người chơi ở các ngã rẽ lớn (`DIR-03`, `OPEN-01`, `OPEN-05`), mỗi lựa chọn hoặc sự bỏ mặc đều lưu lại nhân quả thực tế (`DIR-06`, `WORLD-004`), thông tin là tài nguyên có thật/giả (`WORLD-035`), và đồng đội / đạo lữ là những con người có chí hướng riêng (`WORLD-040`, `JOUR-006`).

2. **Nguồn truy vết quyết định thiết kế:**
   - **Nguyên tắc gốc & Quyết định mở đã chốt:** `DIR-01..07`, `OPEN-01`, `OPEN-02`, `OPEN-04`, `OPEN-05`, `OPEN-06`.
   - **Quy luật nền tảng & Kiến tạo thế giới (GĐ I–II):** `WORLD-001..005`, `WORLD-009..012`, `WORLD-020`, `WORLD-031`, `WORLD-035`, `WORLD-037..040`, `POL-001..004`, `CONFLICT-001`, `PROTAG-001`.
   - **Cơ chế cốt lõi & Vertical Slice (GĐ III–IV):** `CULT-005..007`, `JOUR-001..006`, `ECON-001..003`, `ECON-005..006`, `PRES-001..003`, `SLICE-001..005`.
   - **Quyết định hòa giải & Quản trị:** `Q-R02-01..04` (`05/12/2026`), `BLTD-DEC-001..037`, `DEC-042`, `DEC-046..050`, `DEC-072..082`, `DEC-085..094`, `DEC-100..119`.

3. **Phân hệ Runtime / Save / UI / Asset chịu ảnh hưởng (khi mở khóa sau `PAUSED`):**
   - *Domain & World Clock:* `WorldClimate.cs`, `DynamicSkyCelestialView.cs`, `OfflineCultivationSummaryModel.cs`, mô-đun mới `WorldEventClockEngine` & `WorldSimulationTierService`.
   - *Map & Navigation:* `WorldMapCatalog.cs`, `WorldMapNavigationModel.cs`, `WorldMapFogMask.cs`, `WorldMapSoftFogGraphic.cs`, `WorldMapPanelUI.cs`.
   - *Narrative, Journal & Rumor/Intel:* `NarrativeChapterEngine.cs`, `GameManager.Story.cs`, `StoryMilestoneJournalModel.cs`, mô-đun mới `ChronicleLogModel`, `RumorIntelService`.
   - *Presentation Overlay:* Thay thế hộp thoại nhỏ trong `UIManager.StoryOrigin.cs` bằng `VisualNovelOverlayUI` (phối hợp `R-07`), tách 2 nút HUD `hud_chronicle` và `hud_rumor_intel` trong `HudW3View.cs` / `uiProgressionJson`.
   - *Karma, NPC & Party:* Nâng cấp `B2` (`HeroFormation.cs`, `CombatManager.cs`, `CombatManager.HeavenlyGate.cs`) sang dữ liệu đồng đội bền vững (`PartySlot2`, `PartySlot3`) và cổng thu hồi đồ nguyên tử (`InventoryStorage.cs`, `EquipmentRuntime.cs`).
   - *Save Persistence (`EntityDataSO`):* Sở hữu trực tiếp 2 thành phần JSON mới **`worldEventStateJson`** và **`companionRosterJson`**; đọc/đồng bộ nguyên tử với **`offlineSessionLedgerJson`** (`R-06A`), **`economyCraftingJson`** (`R-06C`) và **`uiProgressionJson`** (`R-07`).

4. **Bảng Phân tách Minh bạch `CONFIRMED` vs `PROVISIONAL_BENCHMARK` vs `PROPOSED`:**

| Hạng mục đặc tả trong `R-06B` | Nhãn trạng thái | Thẩm quyền (`02_AI_AUTHORITY`) | Căn cứ / Phạm vi & Nội dung chờ duyệt |
| --- | :---: | :---: | --- |
| Tắt game dừng 100% thế giới; mở lại chỉ thưởng tiền + tu vi cơ bản theo map gần nhất đã vượt qua (`lastClearedMapId`), không sinh loot, không đánh offline | **`CONFIRMED`** | Đã chốt bởi Owner | `WORLD-038`, `JOUR-003`, `Q-R02-04` |
| Trần offline **`12h` (`43.200 giây`)** dùng chung cho tiền, tu vi và khấu trừ thời gian chế tạo; giữ quy tắc `0` tiền/tu vi khi `lastClearedMapId == ""` | **`CONFIRMED`** | Đã chốt bởi Owner (`05/12/2026`) | **`D-R06-01`** (`06_CONTENT_RULES.md` §2.4, `JOUR-003`, `Q-R02-04`) |
| `pendingDecision` (tối đa 1) dừng `WorldEventClock` khi AFK tại chỗ; chủ động rời map làm đồng hồ chạy tiếp và rẽ 3 nhánh (Chính tuyến → `savedMainLead`; Kỳ ngộ tức thời → bỏ qua + nhân quả; Di tích tĩnh → giữ nếu còn tồn tại) | **`CONFIRMED`** | Đã chốt bởi Owner | `OPEN-01`, `OPEN-05`, `JOUR-002` |
| Toàn đội thua **quái thường** lúc đang `pendingDecision` / mở VN: **Retry tại chỗ, bảo lưu lựa chọn và khung thoại**, không tính là chủ động rời map *(không áp sang hợp đồng thất bại riêng của Map Thiên Quan hoặc Bí cảnh)* | **`CONFIRMED`** | Đã chốt bởi Owner (`05/12/2026`) | **`D-R06-05`** (`OPEN-01`, `DIR-03`; ngoại trừ `CULT-005`, `ECON-003`) |
| Đồ thị **`9` node (`TL-11..TL-19`) với đúng `12` cạnh vô hướng** (Consolidated Index §2.2) vượt khoảng cách hồ `270 px` giữa `TL-16` và `TL-17`, giữ nguyên `133` node nền và khóa đường ra ngoài Slice tạm thời | **`CONFIRMED`** *(Phạm vi Slice)* | Đã chốt bởi Owner (`05/12/2026`) | **`D-R06-04`** (`SLICE-001`, `SLICE-005`, Consolidated Index §2.2) |
| Mua bản đồ địa phương tại trung tâm mở tầm nhìn vùng nhưng giấu địa điểm ẩn / bí cảnh; hiện điểm sáng cho nơi đã biết thông tin | **`CONFIRMED`** | Đã chốt bởi Owner | `JOUR-001`, `SLICE-001` |
| Tách riêng nút Ký sự hành trình & Tin đồn/Tình báo Ám Lưu Hội; giao diện NPC/Kỳ ngộ dạng lớp phủ Visual Novel làm tối nhẹ nền AFK, không tự trôi chữ | **`CONFIRMED`** | Đã chốt bởi Owner | `JOUR-004`, `JOUR-005`, `POL-003`, `#429` |
| Đồng đội số 2–3 có trang bị/kỹ năng/cảnh giới riêng, khóa ngoài Thiên Quan, cấm tự bỏ đội lúc AFK, chia tay qua biến cố có lựa chọn & thu hồi 100% trang bị/pháp bảo đã cấp | **`CONFIRMED`** | Đã chốt bởi Owner | `JOUR-006`, `ECON-001`, `CULT-005` |
| Tỷ lệ chia tu vi offline khi đang **song tu (`Tu Sĩ` + `Võ Tu`)** | **`PROPOSED`** *(Chưa chốt)* | **Cấp D** (đồng bộ `R-06A`) | Chưa chốt tỷ lệ phân bổ khi song tu (`R-06A` & `Q-R02-03`) |
| Chu kỳ nhịp `WorldEventClock` (`30s` / `20` nhịp), ngưỡng `Anti-Dissonance` (`1.5x`), thang đo `affinity`/`grudge` (`0..1000`), giới hạn `100` dòng Ký sự | **`PROVISIONAL_BENCHMARK`** | Cấp B/D (mốc tham chiếu tạm) | Dùng làm ngưỡng tham chiếu ban đầu, hiệu chỉnh theo kết quả playtest (`DIR-03`, `OPEN-04`) |
| Tập cờ `krm_*` / `rmr_*` / `int_*`, điều kiện từ chối/đồng ý gia nhập tổ đội cụ thể, và kho tạm `reclaimedGearEscrow[]` | **`PROPOSED`** | Cấp B (an toàn dữ liệu) + Cấp D (nội dung) | Đồng bộ chi tiết nội dung với `R-06D` (`WORLD-040`, `ECON-001`) |
| Schema chi tiết `worldEventStateJson` (v1), `companionRosterJson` (v1), hợp đồng chuẩn hóa `WorldTimeSource` và interface `IPartyDeploymentGate` | **`PROPOSED`** | Cấp B/D (`P1/P4` trước `R-08`) | Chờ thống nhất schema & interface giữa `R-06A/B/C` tại `P1/P4`; giữ tương thích ngược `""` & `FutureVersionGuard` |

5. **Tiêu chí Kiểm thử Kỹ thuật & Nghiệm thu Trải nghiệm (khi triển khai ở `R-08`):**
   - *Mono / UnityStub & Unity Edit Mode:* Kiểm thử đơn vị máy trạng thái 3 đồng hồ qua 5 tình huống; kiểm thử chuyển đổi `pendingDecision → savedMainLead / Missed / StaticSite` khi rời map; kiểm thử bất biến `max 1 activePendingDecision`; kiểm thử `idempotencyKey` không kích hoạt/nhận thưởng 2 lần; kiểm thử round-trip JSON, đọc save lịch sử (`""`), và `FutureVersionGuard` (`version > 1` từ chối mutate); kiểm thử giao dịch thu hồi trang bị/pháp bảo khi túi trống một phần và khi túi đầy 100% (`reclaimedGearEscrow`).
   - *Unity Play Mode & Save Isolation:* Bắt buộc dùng GameObject `inactive` + `ConfigureSaveDirectoryBeforeAwake()` (cấm chạm save thật, không chạy Save I/O trên Cloud); kiểm thử mở `VisualNovelOverlayUI` không dừng đòn đánh/di chuyển của `CombatManager` và `HeroFormation`; kiểm thử toàn đội bị hạ giữa lúc hộp thoại VN đang mở; kiểm thử đồng đội tự đứng ngoài khi vào `CombatManager.HeavenlyGate` và tự trở lại đội hình khi ra ngoài.
   - *Human Playtest (`MANUAL_PLAYTESTED` → `OWNER_ACCEPTED`):* Kiểm chứng theo Mục 8 GDD & `SLICE-005` trên build Windows cô lập ở cả 3 kích thước `600 / 800 / 1150`: chữ rõ nét không tự trôi, bỏ lỡ kỳ ngộ tức thời thấy hệ quả hợp lý thay vì cảm giác lỗi game, NPC có cá tính từ chối/đồng ý thuyết phục, treo máy AFK hàng giờ không mất quyền chọn.

6. **Rủi ro & Kế hoạch Rollback:**
   - *Rủi ro cao nhất:* Đụng độ giao dịch lưu giữa tự động nhặt đồ AFK ở nền và quyết định nhận/nộp vật phẩm hoặc thu hồi đồ đồng đội trên lớp phủ Visual Novel; hoặc nhân đôi thưởng offline khi đổi qua lại giữa `AutoSave` và `ManualSave1/2`.
   - *Giảm thiểu & Rollback:* Mọi đột biến trạng thái sự kiện/đồng đội đi qua cổng snapshot nguyên tử giống `TryCommitStoryProgressChange` (`GameManager.Story.cs`); tách riêng 2 chuỗi JSON độc lập (`worldEventStateJson`, `companionRosterJson`) để khi cần quay lui có thể `git revert <sha>` theo từng track kỹ thuật mà không làm hỏng `originStory` v3, `storyProgressJson` hay `storageJson` hiện hữu.

---

## 2. Kiến trúc Ba Đồng Hồ & Mô phỏng Thế giới Ba Tầng (`OPEN-01/02/05`, `WORLD-037/038`, `JOUR-002/003`, `PRES-002`)

### 2.1. Định nghĩa Ba Đồng hồ Vận hành Song song

Hệ thống thời gian của **Bách Luyện Tiên Đồ** tách bạch tuyệt đối thành **ba đồng hồ độc lập về trách nhiệm**, không dùng một biến đếm toàn cục duy nhất ép buộc mọi hệ thống:

#### 1. `EnvironmentClock` — Đồng hồ Khí hậu, Ngày/Đêm & Pha Trăng (`CONFIRMED` định hướng `PRES-002`, kế thừa `WorldClimate.cs` & `DynamicSkyCelestialView.cs`)
- **Hiện trạng tái sử dụng tại `64014d4`:**
  - Cấu trúc `WorldClimateState` (`version = 1`, `seed`, `day`, `dayFraction` thuộc `[0, 1)`), chu kỳ mặc định `DefaultDaySeconds = 780f` (`13 phút` thời gian thực = `1 ngày đêm` trong cảnh).
  - Bốn pha ánh sáng trong ngày (`WorldDayPhase`: `Dawn` `05:00–08:00`, `Day` `08:00–17:00`, `Dusk` `17:00–20:00`, `Night` `20:00–05:00`) và `6` khung thời tiết mỗi ngày (`SlotsPerDay = 6`: `Clear, Cloudy, Fog, LightRain, HeavyRain`) xác định tất định từ `(seed, day, slot, HashMapId(mapId))`.
  - Chu kỳ trăng `28` đêm tính qua `DynamicSkyCelestialView.LunarPhaseIndex(state)` (`0..27`, trăng tròn quanh pha `14`, đêm không trăng quanh pha `0`).
- **Hợp đồng bất biến trong GDD mới:**
  - **Vai trò nền thẩm mỹ:** Tạo bầu không khí thủy mặc sống động, thư giãn khi treo máy dài giờ (`PRES-002`, `PRES-003`).
  - **Giao diện chỉ đọc cho hệ sự kiện (`IEnvironmentConditionReader` — `PROPOSED` Cấp B):** Cung cấp snapshot chỉ đọc `(WorldDayPhase currentPhase, int lunarPhaseIndex0To27, WorldWeather currentWeather)` để các kỳ ngộ hoặc bí cảnh đặc thù kiểm tra điều kiện xuất hiện (ví dụ: *sương đêm trên Lam Tâm Hồ*, *đêm rằm tại cổ mộ*).
  - **Ranh giới cấm tuyệt đối:** `EnvironmentClock` **không bao giờ trừ thọ nguyên nhân vật (`CULT-006`)**, không tự tăng tuổi hay giết NPC (`06_CONTENT_RULES.md` #10), và không làm trôi hạn tình báo khi `WorldEventClock` đang bị khóa bởi biến cố chờ.

#### 2. `IdleProgression & Offline Catch-up` — Đồng hồ Tích lũy Lữ hành & Bù Ngoại tuyến (`CONFIRMED` quy tắc `WORLD-038`, `JOUR-003`, `Q-R02-02`, `Q-R02-04`)
- **Khi ứng dụng đang chạy (Online / AFK):**
  - Vòng lặp di chuyển nội map (`EnvironmentManager`, clamp bước chân Hero tối đa `1/30s` theo `HeroMovementDeltaTime`), chiến đấu tự động theo đợt (`CombatManager`), hồi chiêu võ học (`0` Linh lực với Võ Tu), hấp thu linh khí môi trường (`CultivationEngine`) và hàng đợi chế tạo có thời gian (`timedCraftJobs[]` bên `R-06C`) vận hành liên tục theo thời gian thực của phiên chơi.
  - Theo `Q-R02-02` (`ECON-005`) và `JOUR-004`: mở **Hòm đồ**, **Chế tạo** hoặc **Lớp phủ Visual Novel** **không làm tạm dừng** vòng lặp AFK này.
- **Khi tắt ứng dụng (Offline) & Mở lại (`WORLD-038` + `JOUR-003`):**
  - **Thế giới dừng 100%:** Không trôi `EnvironmentClock`, không trôi `WorldEventClock`, không dịch chuyển NPC, không sinh vật phẩm rơi (`loot = 0`), không mô phỏng đánh quái hay tử vong offline.
  - **Nguồn tính thưởng bắt buộc (`CONFIRMED`):** Khi mở lại bản lưu hợp lệ, phần thưởng ngoại tuyến **chỉ gồm Tiền phàm (`totalCopperCoins`) + Tu vi cơ bản**, tính theo **tốc độ thu nhập trung bình của `lastClearedMapId` (map gần nhất mà người chơi đã hoàn thành đủ `5/5` wave và được ghi nhận vào lịch sử vượt map)** — **TUYỆT ĐỐI KHÔNG tính theo `worldMapId` đang đứng** nếu map đang đứng chưa vượt qua hoặc người chơi vừa lùi/tiến sang map khác.
  - **Tương tác Bình cảnh & Song tu (đồng bộ `R-06A`):**
    - Nếu nhân vật đơn tu `Tu Sĩ` hoặc `Võ Tu`, `100%` định mức tu vi offline của `lastClearedMapId` cộng vào thanh tu vi của con đường đang tu (chạm trần bình cảnh Viên Mãn thì dừng đúng ở trần bình cảnh theo hợp đồng hiện có của `OfflineCultivationSummaryModel`, không tự vượt cảnh giới).
    - Nếu nhân vật đang **Song tu** cả hai đường (`Q-R02-03`), **tỷ lệ chia tu vi offline giữa `Tu Sĩ` và `Võ Tu` hiện vẫn ở trạng thái `PROPOSED / CHƯA CHỐT`** (đồng bộ với `R-06A`, chờ Chủ dự án chốt Cấp D trước khi triển khai; giá trị tham chiếu tạm `50% / 50%` chỉ để minh họa bảo toàn tổng năng lượng không nhân đôi).
  - **Trần thời gian tích lũy ngoại tuyến (`CONFIRMED` — `D-R06-01`, `05/12/2026`, chốt $T_{\text{cap}} = 12\text{ giờ} = 43.200\text{ giây}$ dùng chung tiền + tu vi + chế tạo):**
    - Công thức thời gian hiệu dụng:
      $$\Delta t_{\text{raw}} = \frac{\text{nowUtcTicks} - \text{lastValidSaveUtcTicks}}{10^7}, \quad \Delta t_{\text{eff}} = \begin{cases} 0 & \text{nếu } \Delta t_{\text{raw}} < T_{\min} \\ \min(\Delta t_{\text{raw}}, T_{\text{cap}}) & \text{nếu } \Delta t_{\text{raw}} \ge T_{\min} \end{cases}$$
      với ngưỡng tối thiểu chống nhiễu khi tắt/mở liên tục $T_{\min} = 60\text{ giây}$ (giữ nguyên hằng số `MinimumNotableElapsedSeconds = 60d` trong `OfflineCultivationSummaryModel.cs`).
    - Bảng đối chiếu các phương án đã trình khi chốt `D-R06-01` ($T_{\text{cap}} = 12\text{ giờ} = 43.200\text{ giây}$ áp dụng cho tiền, tu vi và khấu trừ thời gian chế tạo):

| Phương án $T_{\text{cap}}$ | Giá trị giây | Đánh giá nhịp trải nghiệm & cân bằng | Trạng thái chốt |
| --- | :---: | --- | :---: |
| **Phương án A — Ngắn (`8 giờ`)** | `28.800s` | Khuyến khích mở game 2 lần/ngày (sáng – tối), hạn chế lạm phát tiền phàm sớm, nhưng dễ hụt thời gian nếu người chơi đi làm hành chính trọn ngày. | Không chọn |
| **Phương án B — Cân bằng (`12 giờ`)** | `43.200s` | Vừa khít nhịp sinh hoạt người đi làm bận rộn (tắt máy đêm tới trưa/tối hôm sau mở lại 1–2 lần/ngày), đủ đẩy nhanh mẻ luyện đan/rèn đặc biệt (`ECON-005`) mà không biến game thành tự cày hết cảnh giới khi bỏ máy nhiều ngày. | **`CONFIRMED` (`D-R06-01`)** |
| **Phương án C — Rộng (`24 giờ`)** | `86.400s` | Khớp hằng số hiển thị `MaxSummaryElapsedSeconds = 86400d` cũ trong `OfflineCultivationSummaryModel.cs`; nhưng có nguy cơ làm người chơi chạm bình cảnh Trúc Cơ quá nhanh nếu không giảm mạnh hệ số/giờ. | Không chọn |

  - **Quy tắc xử lý Ca biên đầu game khi người chơi chưa vượt qua map nào (`lastClearedMapId == ""` hoặc `worldMapCleared.Count == 0`) (`CONFIRMED` — `D-R06-01`, `05/12/2026`):**
    - *Vấn đề:* Ở đầu lượt `New Game` tại `TL-16 · Vọng Hồ Bình Xuyên`, nhân vật chưa hoàn thành `5/5` wave đầu tiên nên chưa có `lastClearedMapId`. Nếu lấy bừa thông số `TL-16` sẽ vi phạm câu chữ *"map gần nhất đã vượt qua"* và mở kẽ hở tạo nhân vật mới rồi đóng game lấy tiền chùa; ngược lại nếu báo lỗi rỗng sẽ gây khó hiểu.
    - *Quy tắc xử lý đã chốt (`Fail-Safe Zero-Clear Rule`):* Khi `lastClearedMapId` rỗng:
      1. **Tiền phàm & Tu vi thưởng ngoại tuyến = `0`** (`creditedCopperCoins = 0`, `creditedCultivation = 0`), không loot / không mô phỏng thế giới offline, hiển thị lời dẫn hợp bối cảnh trong `OfflineCultivationSummaryPanelUI`: *"Chân ướt chân ráo bước vào giang hồ, chưa đặt vững bước chân qua vùng đất đầu tiên nên chưa có thu hoạch tích lũy khi nghỉ chân."*
      2. **Thời gian chế tạo đang chạy (nếu có do mở khóa đặc biệt) vẫn được khấu trừ bình thường** theo $\Delta t_{\text{eff}}$ trong trần `12h` (`Q-R02-04`) vì nguyên liệu đã tiêu hao từ trước.
  - **Đồng bộ nguyên tử với `R-06C` (Chế tạo có thời gian) & `R-06A` (`offlineSessionLedgerJson` qua `WorldTimeSource` dùng chung):**
    - `WorldEventClock` và `offlineSessionLedgerJson` **bắt buộc dùng chung một nguồn thời gian chuẩn hóa (`WorldTimeSource`)**, không tự suy diễn cơ chế chống vặn giờ tuyệt đối bằng đồng hồ cục bộ phía client.
    - Trong **cùng một giao dịch khởi tạo phiên (`OfflineCatchUpCommitTransaction`)** ngay khi nạp slot thành công:
      1. Đọc `offlineSessionLedgerJson` (`lastValidSaveUtcTicks`, `lastClearedMapId`, `lastClaimedSessionNonce`, `monotonicSeq`) và mốc thời gian hiện hành từ `WorldTimeSource`.
      2. Kiểm tra chặn nhận lặp & đồng hồ không tăng đơn điệu: nếu `currentSessionClaimed == true`, hoặc `saveUtcTicks <= lastClaimedUtcTicks`, hoặc `nowUtcTicks <= lastValidSaveUtcTicks` (đồng hồ cục bộ bị lùi), kẹp an toàn trả $\Delta t_{\text{eff}} = 0$ (không phạt âm tài nguyên, không crash, không giả định chống vặn giờ tuyệt đối nếu người chơi chỉnh tiến đồng hồ ngoài phạm vi kiểm soát cục bộ).
      3. Tính một giá trị $\Delta t_{\text{eff}}$ duy nhất (trong trần `12h = 43.200s`), đồng thời: (a) cộng `totalCopperCoins` (`economyCraftingJson`), (b) cộng tu vi cơ bản (`cultivationJson` / `martialCultivationJson` — riêng tỷ lệ chia khi song tu chờ chốt), (c) trừ lùi `remainingSeconds` cho mọi phần tử trong `timedCraftJobs[]` (`economyCraftingJson`).
      4. Tăng `monotonicSeq = monotonicSeq + 1`, gán `lastValidSaveUtcTicks = nowUtcTicks`, ghi `lastClaimedSessionNonce`, và lưu nguyên tử xuống slot đang mở trước khi hiển thị bảng tóm tắt `OfflineCultivationSummaryPanelUI`. Nhờ vậy, việc bấm Load lại file save vừa lưu, tắt ngang hoặc đổi qua lại giữa `AutoSave` và `ManualSave1/2` **không thể nhận đúp tiền/tu vi hay trừ đúp giờ rèn**.

#### 3. `WorldEventClock` & Mô phỏng Thế giới Ba Tầng (`CONFIRMED` quy tắc `WORLD-037`, `WORLD-038`, `OPEN-01/05`, `JOUR-002`)
- **Định nghĩa nhịp vận hành (`PROVISIONAL_BENCHMARK` Cấp B/D, dùng chung `WorldTimeSource`):**
  - `WorldEventClock` đếm thời gian hoạt động thực tế của thế giới bằng bộ tích lũy `activeWorldSeconds` (`double`, đọc nhịp thời gian delta chuẩn hóa từ cùng **`WorldTimeSource`** với `offlineSessionLedgerJson`, chỉ tăng khi game đang mở trong phiên lữ hành VÀ `clockGateState == Running`).
  - Cứ mỗi `kEventPulseSeconds = 30.0` giây (`PROVISIONAL_BENCHMARK`, hằng số cấu hình tách khỏi C# chiến đấu) phát 1 nhịp `eventTick` (`long currentEventTick`) để đánh giá điều kiện phát sinh kỳ ngộ Tầng 1; cứ mỗi `kRegionalShiftTicks = 20` nhịp (`~10 phút` chơi thực tế, hoặc ngay khi người chơi hoàn tất một chuyến di chuyển chuyển map `TryTravel`) phát 1 nhịp cập nhật Tầng 2–3.
- **Cấu trúc Mô phỏng Thế giới Ba Tầng (`WORLD-037` — Nhất quán nhân quả, không tốn CPU mô phỏng thừa từng cá thể):**

| Tầng mô phỏng (`WORLD-037`) | Phạm vi địa lý trong Vertical Slice | Độ chi tiết dữ liệu & Cái gì được tính toán | Tần suất cập nhật | Chi phí Runtime |
| --- | --- | --- | --- | --- |
| **Tầng 1 · Hiện diện chi tiết (`Active Presence`)** | Duy nhất node hiện tại `hero.worldMapId` (ví dụ đang đứng ở `TL-11` hoặc `TL-17`) | Đánh giá điều kiện xuất hiện biến cố/kỳ ngộ tại chỗ (`evt_*`), trạng thái NPC đang có mặt tại cùng map, kiểm tra phát hiện địa điểm ẩn/động phủ khi đi qua (`srm_*`), ghi nhận sự việc thoáng qua vào Ký sự. | Mỗi nhịp `eventTick` (`30s`) + tại thời điểm hoàn thành wave / đặt chân vào map. | $O(K_{\text{local}})$ với $K_{\text{local}} \le 10$ rule tại map hiện hành; `0` GC alloc trong `Update`. |
| **Tầng 2 · Cụm vùng đã biết (`Known Regional Cluster`)** | `8` node còn lại trong cụm `9` node của Slice (`TL-11..TL-19` trừ map đang đứng) | Cập nhật bước di chuyển/trạng thái hành trình độc lập của các NPC chủ chốt (`npc_*`), đếm lùi hạn hiệu lực của biến cố vùng có thời hạn & tình báo Ám Lưu Hội (`int_*`), kích hoạt dao động cung–cầu hàng hóa địa phương (phối hợp `R-06C`). | Mỗi nhịp vùng (`kRegionalShiftTicks`) hoặc khi người chơi chuyển map (`TryTravel`). | Bảng trạng thái phẳng $< 32$ bản ghi NPC/biến cố vùng. |
| **Tầng 3 · Đại cục ngoài vùng (`Macro World`)** | Các vùng ngoài cụm Slice (`TL-01..10`, `TL-20..29` và 4 đại khu `TV, XD, HT, TM`) | **Không mô phỏng cá thể hay từng map lẻ.** Chỉ duy trì các cờ xu thế thời đại (`CONFLICT-001`: động tĩnh trấn ải Bắc Đại Cảnh, thương thuyền Đông Minh, dị động linh mạch xa) để đẩy tin mới vào bể Tin đồn tửu lâu (`rmr_*`) và Tình báo (`int_*`) tại `TL-17`. | Khi đạt mốc tiến trình chương/cảnh giới hoặc chu kỳ ngày mới tại `TL-17`. | Hằng số $O(1)$ qua bảng trọng số dữ liệu tĩnh. |

---

### 2.2. Bảng Ma trận Trạng thái Ba Đồng hồ trong 5 Tình huống Vận hành

Bảng dưới đây khóa chặt hành vi phối hợp giữa 3 đồng hồ để không xảy ra bất kỳ cách hiểu nước đôi nào giữa Combat, UI và Save:

| # | Tình huống vận hành | `EnvironmentClock` (Ngày/Đêm, Trăng 28 ngày, Thời tiết) | `IdleProgression & Offline Catch-up` (Combat wave, Tu vi, Chế tạo có giờ) | `WorldEventClock` & Mô phỏng 3 Tầng (Kỳ ngộ, NPC tự chủ, Hạn biến cố) | Ghi chú ràng buộc & Căn cứ chuẩn |
| :---: | --- | --- | --- | --- | --- |
| **1** | **Đang lữ hành / AFK bình thường** *(không có `pendingDecision`)* | **`RUNNING`** — Trôi mượt theo thời gian thực (`780s`/ngày), đổi pha sáng/trăng/mưa bình thường. | **`RUNNING (Online)`** — Hero & tổ đội tự đánh wave, nhặt loot, cộng EXP/tu vi, giảm giờ `timedCraftJobs[]`. | **`RUNNING`** — Cả 3 tầng vận động bình thường; sự kiện sinh hoạt (Loại A) tự ghi Ký sự; có thể phát sinh kỳ ngộ mới. | Trạng thái chuẩn của `WORLD-038` & `DIR-04`. |
| **2** | **Đang có `activePendingDecision` tại map hiện tại** *(người chơi treo AFK chưa bấm chọn)* | **`RUNNING (Visual Only)`** — Bầu trời, trăng, mưa vẫn trôi thẩm mỹ thư giãn; **khóa snapshot điều kiện môi trường** của biến cố đang chờ để không tự hủy biến cố do hết đêm/tạnh mưa. | **`RUNNING (Online)`** — Nhân vật **vẫn AFK farm quái, lên cấp, nhặt đồ, di chuyển tới các điểm nội map và trừ giờ chế tạo bình thường**. | **`FROZEN (Paused)`** — `WorldEventClock` dừng 100%; không sinh thêm biến cố chờ thứ 2, không làm trôi hạn tình báo `int_*` hay di chuyển NPC ở Tầng 2–3. | Đúng tuyệt đối `OPEN-01`, `OPEN-05` và `JOUR-002` (không suy từ im lặng rằng người chơi đã chọn). |
| **3** | **Chủ động rời sang map khác (`Explicit Travel`) khi đang có `activePendingDecision`** | **`RUNNING`** — Chuyển sang khí hậu của map đích (`targetMapId`) theo cùng ngày/giờ hiện tại. | **`RUNNING (Online)`** — Chuyển sang wave 1 của map đích sau khi `AutoSave` thành công (`DEC-014`, `DEC-037`). | **`UNFROZEN → RUNNING`** — Mở khóa ngay lập tức trong cùng giao dịch chuyển map; phân giải biến cố cũ theo 3 nhánh `JOUR-002` (`savedMainLead` / `Missed+Karma` / `StaticSite`) rồi phát nhịp cập nhật vùng. | Chống treo khóa thế giới vô thời hạn khi người chơi bỏ đi nơi khác (`JOUR-002`). |
| **4** | **Đang mở Hòm đồ / Chế tạo / Lớp phủ Visual Novel / Bản đồ** | **(a) Hòm đồ / Chế tạo / VN:** **`RUNNING`**.<br>**(b) Mở Bản đồ xem đường:** **`PAUSED`** cùng khung cảnh nền theo `DEC-036` *(trả lại trạng thái trước đó khi đóng Bản đồ)*. | **(a) Hòm đồ / Chế tạo / VN:** **`RUNNING (Online)`** — AFK combat phía dưới vẫn đánh bình thường (`Q-R02-02`, `JOUR-004`).<br>**(b) Mở Bản đồ:** **`PAUSED`** tạm thời combat để người chơi an toàn chọn nút chuyển map giữa wave (`DEC-036/037`). | **(a) Hòm đồ / Chế tạo:** Giữ nguyên trạng thái trước khi mở (`RUNNING` hoặc `FROZEN`).<br>**(b) Đang mở VN của biến cố Loại B (hoặc đang xem Bản đồ):** **`FROZEN`** cho tới khi chốt lựa chọn (hoặc đóng Bản đồ). | Hòa giải sạch `Q-R02-02` (`ECON-005`), `JOUR-004` và `DEC-036/037` trong `04_SYSTEM_INTERACTION_MATRIX.md`. |
| **5** | **Tắt ứng dụng / Offline** | **`STOPPED (100%)`** — Dừng tại đúng `day` và `dayFraction` của lần lưu hợp lệ cuối. | **`OFFLINE CATCH-UP ON RESUME`** — Không đánh quái, không rơi loot lúc tắt máy; khi mở lại tính 1 lần **tiền + tu vi cơ bản** theo `lastClearedMapId` (trong trần $T_{\text{cap}}$) + trừ giờ `timedCraftJobs[]`. | **`STOPPED (100%)`** — Toàn bộ NPC, hạn biến cố, tình báo và cốt truyện đứng yên tại mốc lưu; không bao giờ mất kỳ ngộ vì tắt máy đi ngủ. | Thực thi nghiêm ngặt `WORLD-038`, `JOUR-003` và `Q-R02-04`. |

---

## 3. Máy Trạng Thái Biến cố Chờ (`pendingDecision`), Rời Map & Đầu mối Đã Lưu (`OPEN-01`, `OPEN-05`, `JOUR-002`)

### 3.1. Phân loại Hai Nhóm Sự kiện (`OPEN-05`)

Mọi sự kiện trong catalog dữ liệu (`evt_*`) bắt buộc khai báo trường `eventCategory` thuộc đúng 1 trong 2 nhóm:

1. **Nhóm A — Sinh hoạt & Gặp gỡ thoáng qua (`AmbientPassing`):**
   - *Bản chất:* Phong vị đường xa, thay đổi thời tiết đáng chú ý, thoáng thấy bóng thương đoàn, nhặt được mảnh ghi chép vụn không đòi hỏi ngã rẽ đạo lộ.
   - *Hành vi:* Tự diễn ra khi đủ điều kiện, tự ghi 1 dòng văn phong tu tiên vào **Ký sự hành trình** (có bộ lọc chống lặp thời gian hồi `cooldownTicks`), **không bật** `VisualNovelOverlayUI` chặn màn hình, **không dừng** `WorldEventClock`.
2. **Nhóm B — Biến cố Nhân Quả / Ngã rẽ Đạo Lộ (`CausalCrossroads`):**
   - *Bản chất:* Mọi tình huống làm thay đổi quan hệ thiện cảm/ân oán với NPC (`npc_*`), quyết định cứu hay mặc kệ, nhận hay từ chối lời ủy thác, mở hay khép cơ duyên/động phủ, hòa giải hay chia tay đồng đội, hoặc rẽ nhánh chính tuyến.
   - *Hành vi:* Tạo khóa đơn **`activePendingDecision`** (bất biến hệ thống: **`count(activePendingDecision) <= 1`** tại mọi thời điểm), **đóng băng `WorldEventClock`**, hiển thị tín hiệu mời đọc hoặc mở lớp phủ `VisualNovelOverlayUI` để chờ quyết định tường minh của người chơi.

---

### 3.2. Sơ đồ Máy Trạng Thái (`Mermaid stateDiagram-v2`)

```mermaid
stateDiagram-v2
    [*] --> ClockRunning : Khởi tạo / Load phiên không có biến cố chờ

    state "ClockRunning (WorldEventClock = RUNNING)" as ClockRunning
    state "PendingAtMap (activePendingDecision = 1, WorldEventClock = FROZEN)" as PendingAtMap
    state "VnDialogueOpen (Đang đọc thoại / Chọn nhánh, AFK nền vẫn chạy)" as VnDialogueOpen
    state "ResolvingChoice (Giao dịch nguyên tử Commit + AutoSave)" as ResolvingChoice
    state "ResolvingDeparture (Chủ động rời sang targetMapId != anchorMapId)" as ResolvingDeparture

    ClockRunning --> ClockRunning : Sự kiện Nhóm A (AmbientPassing) -> Tự ghi Ký sự
    ClockRunning --> PendingAtMap : Đủ điều kiện Sự kiện Nhóm B (chưa có trong resolvedEventKeys)

    PendingAtMap --> VnDialogueOpen : Người chơi bấm mở / Tự hiện lớp phủ Visual Novel
    VnDialogueOpen --> PendingAtMap : Người chơi thu gọn tạm hộp thoại (Minimize để xem Hòm đồ / AFK tiếp)
    PendingAtMap --> PendingAtMap : Treo máy AFK / Thua wave thường Retry tại chỗ (Giữ nguyên quyền chọn)
    VnDialogueOpen --> VnDialogueOpen : Thua wave thường ở nền -> Retry tại chỗ (Không đóng thoại, không tự chọn)

    VnDialogueOpen --> ResolvingChoice : Người chơi xác nhận 1 lựa chọn (ChoiceConfirmed)
    ResolvingChoice --> ClockRunning : Commit thành công -> Ghi resolvedEventKeys + Áp nhân quả + Mở khóa Clock

    PendingAtMap --> ResolvingDeparture : Người chơi chủ động TryTravel sang map khác (ExplicitPlayerTravel)
    VnDialogueOpen --> ResolvingDeparture : Đóng thoại & xác nhận chủ động TryTravel sang map khác

    state ResolvingDeparture {
        [*] --> CheckNature
        CheckNature --> SavedMainLead : Loại 1 - Chính tuyến (Mainline)
        CheckNature --> EphemeralMissed : Loại 2 - Kỳ ngộ tức thời (EphemeralEncounter)
        CheckNature --> StaticSiteKept : Loại 3 - Địa điểm / Di tích tĩnh (StaticRelicOrSite)
    }

    SavedMainLead --> ClockRunning : Lưu vào savedMainLeads[] + Bật điểm sáng bản đồ + Thông báo quay lại
    EphemeralMissed --> ClockRunning : Đóng vĩnh viễn (resolvedEventKeys) + Ghi cờ nhân quả krm_* + Ghi Ký sự
    StaticSiteKept --> ClockRunning : Xóa khóa chờ + Giữ trạng thái điểm tĩnh trên map (nếu chưa sụp đổ)
```

---

### 3.3. Bảng Chuyển Trạng thái & Quy tắc Phân giải Chi tiết

| Trạng thái nguồn | Sự kiện kích hoạt (`Trigger`) | Điều kiện bảo vệ (`Guard`) | Hành động xử lý dữ liệu nguyên tử (`Mutation`) | Trạng thái đích & Tác động `WorldEventClock` |
| --- | --- | --- | --- | --- |
| `ClockRunning` | `OnEventPulse` / `OnWaveCleared` khớp `evt_*` Nhóm A | `!HasIdempotencyKey(idemKey)` và qua `cooldownTicks` | Ghi mục mới vào `chronicleEntries[]`; nếu là sự kiện độc nhất thì thêm `idemKey` vào `resolvedEventKeys[]`. | `ClockRunning` (`RUNNING` — không gián đoạn). |
| `ClockRunning` | `OnEventPulse` / `OnMapEntered` / `OnWaveCleared` khớp `evt_*` Nhóm B | `activePendingDecision == null` VÀ `!HasIdempotencyKey(idemKey)` | Khởi tạo `activePendingDecision` gắn `anchorMapId = hero.worldMapId`, chụp `triggeredRealmTier`, `triggeredLevel`, khóa điều kiện khí hậu hiện thời; ghi `AutoSave`. | `PendingAtMap` (`FROZEN` — dừng toàn bộ sự kiện khác). |
| `PendingAtMap` | Người chơi mở đọc / thu gọn `VisualNovelOverlayUI` | `hero.worldMapId == anchorMapId` | Cập nhật `currentLineIndex` hiển thị trên UI; **không** mutate kết quả sự kiện khi chưa bấm nút chốt phương án (`06_CONTENT_RULES.md` #15). | `VnDialogueOpen` ↔ `PendingAtMap` (`FROZEN`). |
| `VnDialogueOpen` | Người chơi bấm xác nhận phương án `choiceId` | Đủ điều kiện phương án (vật phẩm nộp, tiền tệ, chỉ số nếu có) & túi đủ chỗ (hoặc chuyển thưởng vào escrow nhiệm vụ) | 1. Trừ vật phẩm nộp (nếu có, `DEC-048`).<br>2. Áp biến đổi `affinity/grudge`, cờ `krm_*`, `receipts`, mở khóa tính năng.<br>3. Thêm `idemKey` vào `resolvedEventKeys[]`; xóa `activePendingDecision` (và xóa khỏi `savedMainLeads` nếu sự kiện này được khôi phục từ đầu mối đã lưu).<br>4. Ghi dòng Ký sự + `AutoSave` nguyên tử. | `ClockRunning` (`RUNNING` — thế giới vận động tiếp). |
| `PendingAtMap` *(hoặc `VnDialogueOpen`)* | **Chủ động chuyển map (`ExplicitPlayerTravel`)** sang `targetMapId != anchorMapId` (`JOUR-002`) | `TravelBlockReason == null` & người chơi xác nhận rời map | Phân nhánh theo trường `leaveMapPolicy` của `evt_*`:<br>• **`Mainline`:** Chuyển sang `savedMainLeads[]` gắn `anchorMapId`, bật `hasKnownLeadHighlight = true`, hiện toast *"Đầu mối chính tuyến tại [Tên Map] đã lưu vào Ký sự"* (chưa ghi `resolvedEventKeys` vì chưa kết thúc).<br>• **`EphemeralEncounter`:** Ghi `idemKey` vào `resolvedEventKeys[]` với kết quả ` outcome = "missed_by_departure"`, ghi cờ nhân quả bỏ mặc `krm_*` vào `karmaLedger`, ghi Ký sự.<br>• **`StaticRelicOrSite`:** Xóa `activePendingDecision`, đảm bảo `discoveredSecretIds` / `staticSites[]` giữ trạng thái `Intact` tại `anchorMapId` để quay lại sau.<br>Cuối cùng xóa `activePendingDecision` và `AutoSave` cùng bước chuyển map. | `ClockRunning` (`RUNNING` — mở khóa ngay khi sang map mới). |
| `ClockRunning` | Người chơi quay lại `anchorMapId` đang có mục trong `savedMainLeads[]` hoặc `staticSites[]` (`Intact`) | `hero.worldMapId == anchorMapId` & `activePendingDecision == null` | Hiển thị điểm tương tác chủ động trên dải trạng thái khu vực / Ký sự để người chơi bấm tiếp tục (không cưỡng bức bật đè mỗi giây nếu người chơi chỉ đi ngang qua, nhưng cho phép mở lại ngay bằng 1 cú nhấp). | Khi bấm tiếp tục → `VnDialogueOpen` (`FROZEN`). |

> [!IMPORTANT]
> **Ranh giới bảo vệ quyền chọn khi Thất bại Trận đánh AFK (`CONFIRMED` — `D-R06-05`, `05/12/2026`) & Cổng bước vào Thiên Quan / Bí cảnh:**
> 1. **Thua quái thường khi đang `pendingDecision` / mở VN — Retry tại chỗ, KHÔNG tính rời map (`CONFIRMED` — `D-R06-05`):** Khi toàn đội bị **quái thường** hạ gục trong lúc map hiện hành đang có `activePendingDecision` hoặc đang mở khung `VisualNovelOverlayUI`, hệ thống mặc định **Retry tại chỗ, bảo lưu nguyên vẹn lựa chọn và khung thoại**, không kích hoạt `Auto-Return on Defeat` (`DEC-027..030`) sang map trước và tuyệt đối không tính là chủ động rời map (`OPEN-01`: *"không suy từ im lặng/AFK rằng người chơi đã đồng ý hoặc từ chối"*). Chỉ khi người chơi **tự tay chọn đi sang map khác trên Bản đồ** (`ExplicitPlayerTravel`) hoặc tự chọn phương án *"Làm ngơ bỏ đi"* trong hộp thoại thì kỳ ngộ tức thời mới tính là bỏ mặc.
> 2. **Ranh giới ngoại lệ tường minh (`CULT-005`, `ECON-003`):** Quy tắc **Retry tại chỗ bảo lưu lựa chọn và khung thoại** nêu trên **CHỈ áp dụng cho trận quái thường ở map thường**; **KHÔNG áp dụng** quy tắc Retry bảo lưu này sang **hợp đồng thất bại riêng của Map Thiên Quan (`CULT-005`, thuộc `R-06A`) hoặc Bí cảnh (`ECON-003`, thuộc `R-06C`)**.
> 3. **Cổng bước vào Map Thiên Quan độc chiến (`CULT-005`) khi đang có `activePendingDecision`:** Vì Thiên Quan là phiên phụ bản đột phá sinh tử do người chơi chủ động bấm mở, nếu tại map đang đứng có `activePendingDecision`, cửa sổ xác nhận trước Thiên Quan hiển thị cảnh báo rõ: *"Trước mắt đang có cơ duyên/sự việc chờ định đoạt. Hãy giải quyết hoặc xác nhận gác lại trước khi bế quan phá Thiên Quan."* Nếu người chơi vẫn xác nhận vào Thiên Quan ngay, áp dụng đúng luật chủ động rời hiện trường của `JOUR-002`.

---

### 3.4. Giải pháp Chống Lệch Bối cảnh (`Anti-Dissonance`) khi AFK Tăng vọt Sức mạnh lúc Chờ Lựa chọn (`PROVISIONAL_BENCHMARK` Cấp B/D)

Khi một `activePendingDecision` phát sinh lúc nhân vật ở `Luyện Khí Sơ Kỳ (Cấp 4)` nhưng người chơi treo AFK 8 tiếng tại chỗ khiến nhân vật lên `Luyện Khí Viên Mãn (Cấp 15)` rồi mới mở `VisualNovelOverlayUI`:

1. **Tự nhiên khóa trần Đại cảnh giới nhờ `CULT-005`:** Vì mọi mốc đại cảnh giới (`Luyện Khí → Trúc Cơ`, `Tôi Thể → Thông Mạch`) đều bắt buộc người chơi chủ động bấm vào Map Thiên Quan độc chiến, nhân vật treo AFK tại chỗ **không bao giờ tự động hóa thành cao thủ đại cảnh giới sau**. Cấp độ/tu vi tăng thêm hoàn toàn nằm trong phạm vi tiểu cảnh giới hiện hành và kho dự trữ `experienceJson.reserve`.
2. **Đánh giá điều kiện tại thời điểm bấm chọn (`Evaluate-at-Choice-Time`) kèm Nhánh Dẫn Nhập Thích ứng (`PowerDeltaFraming`):**
   - Trong `activePendingDecision`, lưu `triggeredAtPowerScore` / `triggeredAtMinorStage` tại lúc sự kiện nảy sinh.
   - Khi mở hộp thoại VN, so sánh sức mạnh hiện thời với ngưỡng nguy hiểm của biến cố (`recommendedStage`):
     - Nếu tương đương hoặc thấp hơn: hiển thị lời dẫn chuẩn (`openingLinesStandard`).
     - Nếu nhân vật đã mạnh vượt bậc so với đám cướp/yêu thú trong sự kiện (`currentPower >= 1.5 * encounterThreat`): tự động chọn biến thể câu dẫn thích ứng (`openingLinesOverpowered`, ví dụ thay vì *"Đám đạo tặc sát khí đằng đằng ép ngươi vào thế bí"* sẽ hiển thị *"Đám đạo tặc ven đường vốn định vây chặn lữ khách, nhưng vừa chạm ánh mắt trầm ổn và khí tức nội liễm của ta đã thoáng chần chừ..."*), đồng thời mở khóa hợp lý các lựa chọn trấn áp/hóa giải bằng thực lực hoặc Thần Thức nếu kịch bản có hỗ trợ!
   - Quy tắc biên tập thoại bắt buộc (`06_CONTENT_RULES.md`): Không viết câu thoại khẳng định cứng con số cấp độ/máu cụ thể của người chơi trong thân kịch bản tĩnh.

---

### 3.5. Khóa Chống Kích hoạt Trùng (`idempotencyKey`) khi Save / Load / Crash

- **Cấu trúc khóa chuẩn:**
  - Sự kiện độc nhất toàn hành trình (Chính tuyến, Kỳ ngộ cốt lõi, Khai mở Linh căn, Mời đồng đội): `idem:once:<evt_id>` (ví dụ: `idem:once:evt_tl11_road_ambush_01`).
  - Sự kiện tuần hoàn có chu kỳ (nếu có ở giai đoạn sau): `idem:cycle:<evt_id>:tick_<bucket_index>`.
- **Quy trình kiểm tra 3 lớp:**
  1. *Trước khi sinh biến cố (`Pre-Trigger`):* Tra cứu `resolvedEventKeys` và `activePendingDecision.idempotencyKey`. Nếu đã tồn tại → bỏ qua tuyệt đối.
  2. *Trong lúc đang chờ (`Pending Recovery on Load`):* Khi tải bản lưu có `activePendingDecision != null`, khôi phục nguyên trạng biến cố chờ từ JSON đã lưu và giữ `WorldEventClock = FROZEN`, **không chạy lại hàm gieo ngẫu nhiên sự kiện** và không cộng lại bất kỳ hiệu ứng mở màn nào.
  3. *Khi chốt lựa chọn (`Atomic Choice Commit`):* Thực thi trên bản sao `EntityDataSO candidate` (theo mẫu `TryCommitStoryProgressChange` tại `GameManager.Story.cs:233–275`): ghi `idempotencyKey` vào `resolvedEventKeys` **trong cùng một lần gọi `SaveManager.SaveGame(candidate, SaveSlot.AutoSave)`** với phần thưởng/trừ vật phẩm/cờ nhân quả. Nếu ghi đĩa thất bại, hủy `candidate`, giữ nguyên trạng thái trước khi bấm để người chơi bấm lại an toàn, tuyệt đối không xảy ra lỗi "đã nhận đồ nhưng chưa đóng sự kiện" hoặc "đã đóng sự kiện nhưng mất đồ".

---

## 4. Điều hướng Bản đồ Cụm Slice, Mua Bản đồ Vùng & Địa điểm Ẩn (`JOUR-001`, `SLICE-001`, `SLICE-005`)

### 4.1. Đồ thị Cạnh Có Chủ đích của Cụm `9` Node Vertical Slice (`CONFIRMED` phạm vi Slice — `D-R06-04`, Consolidated Index §2.2)

Đối chiếu trực tiếp `Assets/Resources/WorldMapCatalog.txt` và `Assets/Resources/WorldMapPolygonSeeds.txt` tại `64014d4`, node khởi đầu `TL-16 · Vọng Hồ Bình Xuyên` `(640, 328)` và đảo thành `TL-17 · Trung Tâm Thành` `(910, 315)` ngăn cách bởi lòng hồ trung tâm rộng `270 px`, nên hàm nối 4 láng giềng gần nhất tạm thời (`ConnectSpatialNeighbors` trong `WorldMapCatalog.cs`) không nối thẳng 1 bước `TL-16 ↔ TL-17`.

Để vừa tôn trọng địa lý sơn thủy trên `WorldMapArtwork.png`, vừa tạo hành trình Chặng 1 (`TL-16 → TL-17`) gọn gàng và Chặng 2 ngao du đa địa hình đúng `SLICE-001..003`, cụm Vertical Slice đã được Owner chốt (`D-R06-04`, `05/12/2026`) ở **`9` node (`TL-11..TL-19`) thuộc Quốc gia Đại Cảnh (Thương Lam Trung Vực) với đúng `12` cạnh vô hướng** trong Consolidated Index §2.2 (`TL-15↔TL-16`, `TL-16↔TL-11`, `TL-16↔TL-12`, `TL-11↔TL-12`, `TL-12↔TL-17`, `TL-12↔TL-13`, `TL-17↔TL-13`, `TL-17↔TL-14`, `TL-13↔TL-14`, `TL-17↔TL-18`, `TL-17↔TL-19`, `TL-18↔TL-19`):

```mermaid
graph LR
    TL15["TL-15 · Tú Thủy Hà Cốc (Rừng rậm - Tây)"] --- TL16["TL-16 · Vọng Hồ Bình Xuyên [S] (Đồng bằng - Khởi đầu)"]
    TL16 --- TL11["TL-11 · Thanh Dương Điền Viên (Đồng bằng - Đường bộ Bắc)"]
    TL16 --- TL12["TL-12 · Lam Tâm Hồ (Hồ nước - Bến đò vượt hồ)"]
    TL11 --- TL12
    TL12 --- TL13["TL-13 · Vân Ảnh Quần Đảo (Đồng bằng ven hồ)"]
    TL12 --- TL17["TL-17 · Trung Tâm Thành [Hub] (Đảo thành sầm uất)"]
    TL13 --- TL17
    TL13 --- TL14["TL-14 · Bách Mộc Thâm Lâm (Rừng rậm - Đông Bắc)"]
    TL17 --- TL14
    TL17 --- TL18["TL-18 · Thanh Giang Lưu Vực (Hồ nước - Cửa sông Nam)"]
    TL17 --- TL19["TL-19 · Thạch Lâm Sơn Cốc (Rừng đá - Động phủ ẩn & Lối Thiên Quan)"]
    TL18 --- TL19
```

| Mã Node | Tên địa danh (`WorldMapCatalog.txt`) | Địa hình & Sinh thái kẻ địch (`@ 64014d4`) | Các cạnh nối trong Slice (`Curated Links`) | Vai trò thiết kế trong Vertical Slice (`SLICE-001..003`) |
| :---: | --- | --- | --- | --- |
| **`TL-16`** | **Vọng Hồ Bình Xuyên** *(Cờ `S`)* | Đồng bằng · 7 thú (*Thố, Lang, Ngưu, Khuyển, Tước, Xà, Phong*) · *Tu sĩ lưu vong* | `TL-15`, `TL-11`, `TL-12` | Điểm xuất phát `New Game`, diễn ra biến cố mở màn có biến thiên nhẹ (`PROTAG-001`, `PRES-001`). |
| **`TL-11`** | **Thanh Dương Điền Viên** | Đồng bằng · 7 thú · *Đạo tặc thương lộ* | `TL-16`, `TL-12` | Tuyến đường bộ ven bắc từ `TL-16` dẫn sang bến `TL-12`; hiện trường kiểm chứng **Kỳ ngộ tức thời trên đường** (`SLICE-002` mẫu #2). |
| **`TL-12`** | **Lam Tâm Hồ** | Hồ nước · 7 thủy tộc · *Thủy phỉ* | `TL-16`, `TL-11`, `TL-17`, `TL-13` | Tuyến thủy/bến đò vượt hồ lớn vào thẳng đảo thành `TL-17` (Chặng 1 gọn `TL-16 → TL-12 → TL-17` hoặc qua `TL-11`). |
| **`TL-17`** | **Trung Tâm Thành** | Đồng bằng (Đảo thành) · 7 thú · *Tán tu đoạt bảo* | `TL-12`, `TL-13`, `TL-14`, `TL-18`, `TL-19` | **Trung tâm sầm uất của vùng `TL` (`JOUR-001/005`, `ECON-005/006`):** Trắc nghiệm Linh căn, Mua Bản đồ địa phương, Tửu lâu Tin đồn & Chi nhánh **Ám Lưu Hội**, Thương điếm / Đổi vật–vật / Chợ Đen, Mở khóa Lò Rèn / Khảm / Đan thất. |
| **`TL-13`** | **Vân Ảnh Quần Đảo** | Đồng bằng ven hồ · 7 thú · *Tán tu đoạt bảo* | `TL-12`, `TL-17`, `TL-14` | Cụm đảo bắc hồ, nơi triển khai chặng gặp gỡ/thử lòng của **Chuỗi kỳ ngộ NPC nhiều chặng — Đồng đội số 2** (`SLICE-002` mẫu #1). |
| **`TL-18`** | **Thanh Giang Lưu Vực** | Hồ nước · 7 thủy tộc · *Thủy phỉ* | `TL-17`, `TL-19` | Lưu vực phía nam đảo thành, nguồn nguyên liệu hệ Thủy & vật liệu chế tạo chuẩn bị vượt bình cảnh. |
| **`TL-14`** | **Bách Mộc Thâm Lâm** | Rừng rậm · 7 thú rừng · *Lâm tặc* | `TL-17`, `TL-13` | Rừng sâu đông bắc giàu linh thảo luyện đan, nơi kiếm nguyên liệu luyện thuốc khắc chế debuff Thiên Quan. |
| **`TL-15`** | **Tú Thủy Hà Cốc** | Rừng rậm · 7 thú dữ · *Tà tu ẩn lâm* | `TL-16` | Thung lũng hiểm phía tây `TL-16`, tuyến rẽ tùy chọn thử sức với tà tu & nhặt tàn quyển/nguyên liệu hiếm. |
| **`TL-19`** | **Thạch Lâm Sơn Cốc** | Rừng rậm / Đá cổ · 7 thú · *Thợ săn linh thú* | `TL-17`, `TL-18` | Vùng rừng đá cổ đông nam ẩn giấu **Động phủ / Bí cảnh nhỏ ẩn (`srm_*`)** (`SLICE-002` mẫu #3 — chứa phần tiếp theo bí tịch nhiều phần/vật khắc chế) và điểm linh mạch dẫn vào phiên **Map Thiên Quan độc chiến bậc 2 (`Trúc Cơ / Thông Mạch`)** (`CULT-005`). |

- **Cổng Khóa Biên Tạm thời (`SLICE-005` — Không xóa dữ liệu 133 node):**
  - Toàn bộ `133` bản ghi trong `Assets/Resources/WorldMapCatalog.txt` được giữ nguyên vẹn để bảo toàn kiểm thử hồi quy `WorldMapCatalog` (`all.Count == 133`).
  - Các cạnh nối từ biên cụm `9` node dẫn sang `TL-01..10`, `TL-20..29` hoặc 4 đại khu `TV / XD / HT / TM` được kiểm tra bởi tầng chính sách Slice (`SliceBoundaryGate`): khi người chơi nhấp chọn trên bản đồ, `TravelBlockReason` trả về thông báo văn phong tu tiên *"Đường xa sương khóa — quan đạo phía trước đang phong tỏa, chưa mở trong hành trình hiện tại"* thay vì cho phép di chuyển vượt phạm vi Slice.

---

### 4.2. Ba Cờ Trạng thái Hiển thị & Khám phá trên Từng Node (`JOUR-001`)

Hiện tại `WorldMapFogMask.IsRevealed(hero, id)` (`WorldMapFogMask.cs:8–10`) gộp cứng việc mở sương mù với trạng thái đã clear 5 wave (`IsCleared`). Để thực thi đầy đủ `JOUR-001`, trạng thái mỗi node tách thành **3 cờ logic độc lập**:

| Cờ trạng thái logic | Cách bật (`Trigger`) | Hiệu ứng hiển thị trên Bản đồ (`WorldMapPanelUI` & `WorldMapFogMask`) | Ràng buộc Gameplay bất biến |
| --- | --- | --- | --- |
| **1. `isFogRevealed`** *(Tầm nhìn địa lý)* | `true` khi thỏa ít nhất 1 điều kiện:<br>• `id == hero.worldMapId` hoặc `worldMapVisited.Contains(id)` / `worldMapCleared.Contains(id)`;<br>• Hoặc người chơi đã **mua Bản đồ địa phương Thương Lam** (`item:map_scroll_tl_central` → ghi `"region_tl_slice"` vào `purchasedRegionMaps[]`) tại thương điếm `TL-17`. | Xóa lớp sương mù che phủ vùng polygon của node (`R` channel trong `WorldMapFogMask`), hiện rõ tên vùng, loại địa hình, hướng đường nối và thông tin sinh thái bề mặt. **Không làm lộ bất kỳ điểm ẩn / bí cảnh nào bên trong node.** | Mở tầm nhìn **không thay thế** điều kiện vượt `5` wave của map hiện tại để mở quyền bước tiếp sang map kề chưa đi (`TravelBlockReason` và luật không auto-travel xuyên nhiều map vẫn giữ nguyên 100%). |
| **2. `hasKnownLeadHighlight`** *(Điểm sáng dẫn hướng)* | `true` khi node đang gắn ít nhất 1 thông tin vị trí đã biết:<br>• Có mục trong `savedMainLeads[]` tại node đó;<br>• Có đầu mối kỳ ngộ NPC nhiều chặng đang hoạt động chỉ tới node đó;<br>• Có tin đồn `rmr_*` (mà nhân vật đang tin theo) hoặc tình báo `int_*` còn hạn trỏ tới node đó. | Vẽ **điểm sáng / quầng mực kim nhũ dẫn hướng** trên tâm node (`G` channel của `WorldMapFogMask` + icon chỉ dấu thủy mặc theo quy chuẩn `R-07`), kể cả khi node kề đó chưa từng đặt chân tới, giúp người chơi biết rõ nơi muốn hướng tới tiếp theo (`JOUR-001`). | Tự động tắt điểm sáng khi toàn bộ đầu mối tại node đó đã được giải quyết, hết hạn hoặc kiểm chứng xong (ví dụ đến nơi phát hiện tin đồn tửu lâu là tin giả `RumorFalse`). |
| **3. `isSecretLocationDiscovered`** *(Phát hiện Địa điểm ẩn / Bí cảnh)* | **Không bao giờ bật khi mua Bản đồ địa phương (`JOUR-001`).** Chỉ chuyển sang `true` (lưu `srm_id` vào `discoveredSecretIds[]`) khi nhân vật **thực sự có mặt lữ hành tại đúng node chứa nó** (ví dụ đi qua các đợt khám phá tại `TL-19` hoặc mang theo tín vật/tình báo khớp điều kiện kích hoạt tại chỗ). | Trước khi phát hiện: ẩn hoàn toàn trên cả Bản đồ thế giới lẫn danh sách thông tin node.<br>Tại thời điểm phát hiện khi đi ngang qua: mở `VisualNovelOverlayUI` mô tả dấu vết cửa động phủ/bí cảnh để người chơi **chủ động chọn bước vào ngay hoặc ghi nhớ để quay lại sau** (`JOUR-001`, `JOUR-002`). Sau khi đã phát hiện và nếu bí cảnh vẫn còn tồn tại (`ECON-003`), hiện biểu tượng điểm tĩnh riêng khi đứng tại node đó (hoặc ghi chú trong Ký sự). | Nếu là Bí cảnh độc nhất đã sụp đổ vĩnh viễn sau khi hoàn tất (`siteState == Collapsed`), cờ chuyển sang trạng thái di tích đã khép, không cho vào lại nhưng giữ dòng lịch sử trong Ký sự. |

---

## 5. Hệ thống Ký sự Hành trình, Tin đồn & Tình báo Ám Lưu Hội (`WORLD-035`, `POL-003`, `JOUR-005`) và Luồng Trình bày Visual Novel (`JOUR-004`)

### 5.1. Tách Bạch Hai Hệ thống Dữ liệu & Hai Nút Giao diện (`JOUR-005`, `PRES-001`)

Thực thi trực tiếp `JOUR-005` và `PRES-001`, giao diện HUD xóa bỏ lối gộp chung nhật ký vào hộp thoại Hàn Vụ cũ, tách thành **2 nút chức năng độc lập** mở khóa tuần tự theo tiến trình nhân vật:

#### A. Nút `Ký sự hành trình` (`hud_chronicle` — Mở ngay sau biến cố mở màn tại `TL-16`)
- **Ngôi kể & Văn phong (`DIR-01`, `BLTD-DEC-101`):** Chuyển đổi 100% từ giọng người quan sát bên ngoài sang **góc nhìn trải nghiệm trực tiếp của chính tu sĩ** (ngôi *"ta"* hoặc câu ghi chép sổ tay hành cước ngắn gọn, trầm tĩnh, đậm chất tu tiên Hán-Việt, không phơi số liệu thô kiểu dev).
- **Cấu trúc 3 ngăn dữ liệu (kế thừa có chọn lọc `StoryMilestoneJournalModel.cs`):**
  1. **Đầu mối đang theo (`Active & Saved Leads`):** Liệt kê các `savedMainLeads` (chính tuyến tạm gác khi rời map theo `JOUR-002`), các ước hẹn/chuỗi kỳ ngộ NPC đang dang dở và các di tích tĩnh đã phát hiện nhưng chưa khám phá hết. Mỗi mục ghi rõ địa danh liên quan và cho phép bấm bật đánh dấu dẫn hướng trên Bản đồ.
  2. **Dấu chân lữ hành (`Journey Chronicle`):** Dòng thời gian ghi lại các biến cố đã trải qua, lựa chọn nhân quả đã đưa ra, những lần đột phá cảnh giới và các sự kiện sinh hoạt thoáng qua đáng nhớ lúc AFK (giới hạn bộ đệm hiển thị tối đa `100` dòng gần nhất trong `chronicleEntries[]` để nhẹ dung lượng Save; các dấu mốc lớn gắn cờ `isMilestone = true` không bao giờ bị cuốn trôi).
  3. **Chuyện cũ đã khép (`Completed Arcs`):** Tóm tắt những chương đời, mối nhân duyên hoặc biến cố vùng đã khép lại theo đúng những gì nhân vật thực sự biết (`COS-023`, `WORLD-020` — nếu bỏ lỡ một kỳ ngộ trên đường và sau đó nghe tin kết cục ở tửu lâu, Ký sự ghi lại lời nghe kể đó chứ không tiết lộ kịch bản hậu trường của nhánh chưa chọn).

#### B. Nút `Tin đồn / Tình báo` (`hud_rumor_intel` — Ẩn đầu game, mở khóa khi đặt chân tới trung tâm `TL-17`)
- Khi nhân vật đang đứng tại trung tâm sầm uất (`TL-17 · Trung Tâm Thành`), người chơi có thể chủ động thu thập tin tức mới; khi rời `TL-17` ra dã ngoại, nút `Tin đồn / Tình báo` cho phép **xem lại danh sách tin đồn & tình báo đã thu thập** để đối chiếu đường đi, còn việc hỏi tin mới / mua tình báo mới yêu cầu có mặt tại trung tâm có tửu lâu / phân đà Ám Lưu Hội (`WORLD-035`).
- **Bảng đối chiếu 2 nguồn tin tức (`WORLD-035`, `POL-003`, `JOUR-005`):**

| Thuộc tính hợp đồng | Tin đồn Tửu lâu / Trà quán (`rmr_*`) | Tình báo Ám Lưu Hội (`int_*`) |
| --- | --- | --- |
| **Tiền tố ID (`SHARED_CANONICAL_CONTRACT` §5)** | `rmr_<vung>_<ten_snake_case>` | `int_<vung>_<ten_snake_case>` |
| **Chi phí tiếp cận** | **Miễn phí** (nghe lỏm bàn rượu, trò chuyện khách thương tại `TL-17`, làm mới theo nhịp `WorldEventClock` hoặc bước ngoặt). | **Trả phí** bằng Tiền phàm (`Xu / Bạc / Vàng`), Linh thạch (`Hạ phẩm`) hoặc tín vật theo bảng giá `R-06C`. |
| **Độ tin cậy nội bộ (`truthfulness`)** | Có 4 trạng thái ẩn phía Domain:<br>• `True` (Đúng sự thật)<br>• `Partial` (Đúng địa điểm nhưng lệch chi tiết/nguy hiểm cao hơn lời đồn)<br>• `RumorFalse` (Lời đồn thất thiệt / bẫy của tà tu hoặc tán tu tung hỏa mù)<br>• `Expired` (Chuyện có thật nhưng khi nghe được thì cơ hội đã trôi qua) | Luôn **`Verified` (Chuẩn xác 100%)** tại thời điểm mua — nêu đúng bản chất cơ duyên, loại nguyên liệu/pháp bảo khắc chế hoặc tung tích NPC/tà tu, kèm cấp độ rủi ro ước lượng bằng ngôn ngữ tu tiên. |
| **Hiển thị trên Giao diện (`PRES-002` UI hai lớp)** | **Không bao giờ gắn nhãn lộ liễu `[Tin giả]` hay `[Đúng 50%]` trước khi kiểm chứng!** Chỉ thể hiện tinh tế qua văn phong người kể (*"Nghe đám phu thuyền kháo nhau sau vài chén rượu..."* vs *"Nhiều thương đoàn từ Bắc ải về đều xác nhận..."*). Sau khi người chơi tới tận nơi kiểm chứng xong mới cập nhật ghi chú kết quả thực tế. | Trình bày dưới dạng mật giản / thẻ tình báo niêm phong của **Ám Lưu Hội**; hiển thị rõ vùng mục tiêu (`targetMapId`) và **thời hạn biến cố còn hiệu lực** bằng ngôn từ tự nhiên (*"Dị tượng còn kéo dài chừng vài canh giờ lữ hành"*, tooltip hiện thời gian ước tính). |
| **Liên kết Lore thời đại (`POL-003`, `CONFLICT-001`)** | Phản ánh đời sống dân sinh Đại Cảnh, đường buôn thảo dược, thủy phỉ Lam Tâm Hồ và lời đồn xa xôi ngoài biên ải (Tầng 3). | Phản ánh mạng lưới ngầm trung lập vì lợi ích; xen kẽ một vài ủy thác thu mua mảnh cổ vật tiền Đại Biến cố mà chưa tiết lộ bí mật ngoài Tê Vân Đại Lục (`SLICE-002`). |

---

### 5.2. Hợp đồng Trạng thái giữa Domain Sự kiện và `VisualNovelOverlayUI` (`JOUR-004`, phối hợp `R-07`)

Để xử lý triệt để phản hồi `#429` và khớp chặt với quy chuẩn giao diện của `R-07`, tầng Domain sự kiện (`R-06B`) và tầng Presentation (`VisualNovelOverlayUI` trong `R-07`) giao tiếp qua một hợp đồng dữ liệu một chiều rõ ràng:

1. **Nguyên tắc Hiển thị & Điều khiển (`CONFIRMED` — `JOUR-004`):**
   - Khi mở một hội thoại NPC hoặc kỳ ngộ (`dlg_*`), `VisualNovelOverlayUI` phủ một lớp màn mờ làm tối nhẹ cảnh nền (`dimAlpha` do `R-07` quy định, không che kín đen đặc), hiển thị tranh bán thân nhân vật phong cách thủy mặc và khung thoại chữ lớn, sắc nét.
   - **Cấm tuyệt đối cơ chế tự trôi câu thoại theo bộ đếm giây (`No Auto-Advance`):** Mỗi đoạn thoại dừng chờ người chơi chủ động nhấp chuột / phím tiếp tục; khi tới bước rẽ nhánh thì hiện danh sách các nút lựa chọn tường minh.
   - **Nút Thu gọn Tạm thời (`Minimize to Pending Banner` — `PROPOSED` Cấp B):** Khi đang đọc một biến cố chờ Nhóm B mà chưa bấm chốt phương án, người chơi có thể bấm nút *"Tạm thu gọn"* ở góc khung VN để quan sát trận đánh AFK, mở **Hòm đồ** kiểm tra vật phẩm đang có hoặc mở bảng **Nhân vật** xem công pháp (`Q-R02-02`), trong khi trên mép HUD hiện thẻ nhắc nhở nhỏ *"Đang có biến cố chờ quyết định"* để bấm mở lại ngay đúng dòng đang đọc.

2. **Tương tác Đồng thời với Gameplay AFK Phía dưới (`JOUR-004`):**
   - Mở `VisualNovelOverlayUI` **không thay đổi `Time.timeScale`**, **không vô hiệu hóa `CombatManager`**, **không dừng `EnvironmentManager`** và **không ngắt `InventoryQuickUse`**. Ở phía dưới lớp nền tối nhẹ, nhân vật chính và đồng đội vẫn tự động vung kiếm, thi triển võ học, dùng thuốc hồi phục và nhặt chiến lợi phẩm như bình thường.

3. **Quy tắc Xử lý An toàn các Ca Biên Sống còn khi Đang Mở `VisualNovelOverlayUI`:**

| Ca biên thực tế | Quy tắc xử lý an toàn giữa `CombatManager` / `GameManager` và `VisualNovelOverlayUI` | Kết quả bảo đảm cho người chơi |
| --- | --- | --- |
| **Toàn đội bị hạ gục bởi quái wave thường ở nền trong lúc đang mở hộp thoại VN** | Theo **`D-R06-05` (`CONFIRMED`)**: `CombatManager` thực hiện **Retry tại chỗ** (`RestartAfterDefeat` về wave 1 tại map hiện hành, đầy máu, xóa debuff đòn thường, giữ debuff đặc biệt `DEC-019..022`) ngay ở lớp nền bên dưới. **`VisualNovelOverlayUI` KHÔNG bị đóng cưỡng bức, KHÔNG bị reset về câu 1, bảo lưu nguyên vẹn lựa chọn và khung thoại**, không kích hoạt tự quay về map trước và không tính là chủ động rời map. *(Lưu ý: Quy tắc Retry bảo lưu này **không áp dụng** sang hợp đồng thất bại riêng của Map Thiên Quan `CULT-005` hoặc Bí cảnh `ECON-003`).* | Người chơi đang chăm chú đọc truyện không bao giờ bị giật tắt khung chữ hay mất oan lựa chọn kỳ ngộ vì quái đánh dưới nền. |
| **Lựa chọn trong VN dẫn tới Trận đánh Boss Kỳ ngộ / Boss Cốt truyện (`OptInStoryBoss`)** | Chỉ khi người chơi **bấm xác nhận lựa chọn khiêu chiến** (`explicitPlayerOptIn == true`, khớp `NarrativeChapterEngine.cs:233`), `VisualNovelOverlayUI` mới đóng lại, dọn sạch wave thường hiện tại và khởi tạo phiên Boss kỳ ngộ. Nếu thua Boss kỳ ngộ: theo `DEC-030/031`, giữ nguyên tiến độ đầu mối truyện (không mất kỳ ngộ, không tự lặp vô hạn Boss nếu chưa bấm khiêu chiến lại). | Tuân thủ chặt `04_SYSTEM_INTERACTION_MATRIX.md` (Boss truyện/kỳ ngộ chỉ bắt đầu từ lựa chọn chủ động). |
| **Lựa chọn trong VN trao vật phẩm thưởng khi Hòm đồ 20 ô + Giới Chỉ đang đầy** | Giao dịch kiểm tra `GetAvailableStoryRewardSlots(candidate)` trước khi trao: nếu là vật phẩm nhiệm vụ đặc biệt thì ghi vào bộ đếm riêng không tốn ô kho (`DEC-046`); nếu là trang bị/nguyên liệu vật lý mà túi đầy thì chốt kết quả lựa chọn vào cốt truyện và đưa phần thưởng vào ngăn chờ nhận (`pendingEventRewardEscrow[]`), hiện thông báo *"Túi hành trang đã đầy — vật phẩm cơ duyên được cất giữ tạm trong Ký sự để nhận sau khi dọn túi"*. | Không khóa chết nút lựa chọn chỉ vì quái AFK dưới nền vừa nhặt đầy ô túi thứ 20 ngay giây trước đó! |
| **Tắt ngang ứng dụng (Alt+F4 / Mất điện) khi đang mở dở câu thoại thứ 3/5 của biến cố chờ** | Vì `activePendingDecision` đã được `AutoSave` ngay thời điểm phát sinh biến cố (trước câu 1) và chưa có lựa chọn nào được commit, khi mở lại game hệ thống khôi phục nguyên vẹn `activePendingDecision` tại map đó để người chơi đọc lại và đưa ra lựa chọn đầy đủ. | Không mất biến cố, không áp nửa vời hậu quả. |

---

## 6. Hệ thống Nhân Quả, NPC Tự Quyết & Tổ Đội / Đạo Lữ (`WORLD-004`, `WORLD-040`, `JOUR-006`, `ECON-001`)

### 6.1. Sổ Nhân Quả (`karmaLedger`) & Dấu ấn Đạo Tâm Ngầm (`WORLD-004`, `CULT-007`, `SLICE-005`)

1. **Triết lý Nhân Quả Thực tế (`CONFIRMED` — `WORLD-004`, `DIR-06`):**
   - Hệ thống **không dùng một thanh điểm "Chính – Tà / Thiện – Ác" đơn cực**. Trong thế giới tu tiên của **Bách Luyện Tiên Đồ**, cứu một kẻ đang bị truy sát có thể mở ra tri kỷ, nhưng nếu kẻ đó là tà tu mang huyết án thì hành động cứu người lại gieo mầm họa cho dân lành vùng kế tiếp. Thế giới phản ứng với **hệ quả thực tế đã xảy ra (`consequenceFlags`)**, không phán xét đạo đức trừu tượng.
2. **Cấu trúc hai lớp của `karmaLedger` (`PROPOSED` Cấp B/D):**
   - **Lớp 1 — Cờ Hệ quả Cụ thể (`consequenceFlags[]`, tiền tố `krm_`):** Lưu mã sự việc thực tế kèm mốc `eventTick` và `sourceEventId` (ví dụ: `krm_tl11_caravan_saved`, `krm_tl11_caravan_ignored`, `krm_tl13_shared_true_herb`, `krm_tl15_spared_rogue_cultivator`). Các kỳ ngộ về sau, lời đồn tại `TL-17` và thái độ NPC truy vấn trực tiếp tập cờ `krm_*` này để sinh hệ quả nhân quả hữu hình (`SLICE-005` tiêu chí #4).
   - **Lớp 2 — Dấu ấn Khuynh hướng Đạo Tâm Ngầm (`latentDaoImprints[]` — Ẩn hoàn toàn trong Vertical Slice theo `CULT-007` & `SLICE-005`):**
     - Ghi nhận ngầm tần suất lựa chọn của người chơi trên 4 chiều khuynh hướng nội tâm (`PROPOSED` Cấp D):
       1. `dao_axis_empathy_vs_detachment` (*Nhập thế trọng tình* ↔ *Thái thượng vô tình / Độc hành*).
       2. `dao_axis_covenant_vs_expediency` (*Giữ trọn chữ tín / Lời hứa* ↔ *Tùy cơ ứng biến / Trọng lợi ích thực tại*).
       3. `dao_axis_restraint_vs_defiance` (*Thuận thiên / Cẩn trọng bảo toàn cân bằng* ↔ *Nghịch thiên tranh mệnh / Liều lĩnh cầu đạo*).
       4. `dao_axis_mercy_vs_retribution` (*Khoan dung lưu đường sống* ↔ *Ân oán phân minh / Trảm thảo trừ căn*).
     - **Ranh giới hiển thị:** Trong suốt Vertical Slice (`Phàm nhân → Trúc Cơ / Thông Mạch`), `hud_dao_heart` luôn khóa ẩn; không hiển thị bất kỳ con số khuynh hướng nào cho người chơi. Các dấu ấn này chỉ âm thầm tích lũy để: (a) làm cơ sở mở các phương án Đạo Tâm tương ứng khi đạt cảnh giới rèn Đạo Tâm sau Slice (`CULT-007`), và (b) đánh giá nguy cơ dao động tâm cảnh sinh **Tâm Ma (`sts_tam_ma`)** khi nhân vật liên tục hành xử phản bội chính lời thề/nguyên tắc lớn mình vừa chọn (`WORLD-011`).

---

### 6.2. Hồ sơ NPC Độc lập (`npc_*`) & Cơ chế Chiêu mộ Đồng đội / Kết Đạo lữ (`WORLD-040`, `JOUR-006`)

1. **Hồ sơ Tự chủ của NPC Quan trọng (`npc_*`):**
   - Mỗi NPC có tên tuổi, xuất thân, cảnh giới hiện thời (`currentRealmTier`, `cultivationPath`), **mục tiêu sống riêng (`personalGoalId` — ví dụ tìm thuốc cứu sư huynh, truy nguyên cổ kiếm gia truyền, khảo sát thủy mạch Đại Cảnh)**, vị trí hiện hành trên bản đồ (`currentMapId`), trạng thái sinh mệnh (`Alive | Missing | Deceased | Secluded`) và giai đoạn hành trình tự chủ (`autonomousStage`).
   - Khi `WorldEventClock` Tầng 2 vận động mà NPC chưa gia nhập đội người chơi, NPC tự di chuyển giữa các node hợp lý trong vùng theo lịch trình mục tiêu của riêng mình (người chơi có thể tình cờ tái ngộ họ ở `TL-14` đang hái thuốc hoặc nghe tin họ ở tửu lâu `TL-17`).
   - **Hai trục quan hệ độc lập (`PROVISIONAL_BENCHMARK` Cấp D — `affinity` `[0..1000]` & `grudge` `[0..1000]`):**
     - Tách riêng **`affinity` (Thiện cảm / Tri kỷ)** và **`grudge` (Thù ghét / Khúc mắc ân oán)** thay vì cộng trừ triệt tiêu vào một số duy nhất:
       - `affinity`: tăng khi người chơi đồng hành vượt hiểm cảnh, giữ lời hứa, tôn trọng lý tưởng hoặc chia sẻ cơ duyên đúng lúc.
       - `grudge`: tăng khi người chơi nuốt lời, cướp đoạt mục tiêu cốt tử của NPC, sát hại người thân/đồng môn của NPC hoặc đẩy họ vào chỗ nguy hiểm để trục lợi.
     - Nhờ tách 2 trục, hệ thống biểu đạt tự nhiên mối quan hệ phức tạp kiểu tu tiên: một NPC vừa có `affinity` cao (từng vào sinh ra tử) vừa phát sinh `grudge` cao (do bất đồng sinh tử ở một biến cố lớn) sẽ kích hoạt **Biến cố Hòa giải / Chia tay đầy kịch tính**, thay vì biến thành người dưng vô cảm (`0` điểm).

2. **Điều kiện Đồng ý hoặc Từ chối khi Ngỏ lời Mời Tổ đội (`slot 2`, `slot 3`) hoặc Kết Đạo lữ (`JOUR-006`):**
   - Người chơi không thể chiêu mộ NPC bằng tiền hay bấm một nút thu phục tức thì; lời mời chỉ mở ra sau khi đã đi qua **chuỗi kỳ ngộ nhiều chặng** (`SLICE-002` mẫu #1).
   - Khi người chơi chọn ngỏ lời mời gia nhập tổ đội (hoặc kết Đạo lữ ở chặng sâu hơn), hàm đánh giá tự quyết của NPC (`EvaluateNpcConsent` — `PROPOSED` Cấp D) xét đồng thời **4 điều kiện**:
     1. **Đủ độ gắn kết:** `affinity >= recruitMinAffinity` (với Đạo lữ yêu cầu ngưỡng tri kỷ cao hơn hẳn và chuỗi kỳ ngộ riêng tư đã hoàn thành).
     2. **Không vướng ân oán ngầm:** `grudge <= recruitMaxAllowedGrudge` và không mang cờ cấm kỵ `incompatibleKarmaFlags[]` (ví dụ: NPC trọng nghĩa khí sẽ thẳng thừng từ chối nếu sổ nhân quả của người chơi mang cờ vừa cướp bóc thương đoàn phàm nhân ở `TL-11` mà NPC biết được).
     3. **Tương thích mục tiêu giai đoạn hiện tại (`Goal Alignment`):** Mục tiêu ngắn hạn hiện tại của NPC (`personalGoalId`) có thể đi cùng hướng lữ hành của người chơi, hoặc người chơi vừa giúp họ tháo gỡ vướng bận cấp bách. Nếu NPC đang dở việc riêng bắt buộc phải làm một mình, NPC **từ chối tạm thời có lý do hợp tình hợp lý** (*"Đa tạ đạo hữu có lòng, nhưng việc cũ ở Vân Ảnh đảo ta chưa thể buông tay lúc này..."*) và vẫn giữ thiện cảm để tái ngộ sau (`SLICE-005` tiêu chí #3: từ chối hoặc bị từ chối vẫn tiếp tục hành trình bình thường).
     4. **Giới hạn quy mô Tổ đội (`CONFIRMED`):** Đội hình tối đa gồm **Nhân vật chính (`Slot 1`) + tối đa `2` Đồng đội (`Slot 2`, `Slot 3`)**. Nếu cả `Slot 2` và `Slot 3` đã đầy, người chơi không thể nhận người thứ 4 vào đội hình chiến đấu trước khi chủ động tiễn một đồng đội hiện tại qua hội thoại chia tay êm đẹp.

---

### 6.3. Cấu trúc Đồng đội Độc lập Thay thế `B2` Thử nghiệm & Cổng Khóa Thiên Quan (`ECON-001`, `CULT-005`)

1. **Nâng cấp từ `B2` (`HeroFormation.cs` / `CombatManager.cs`) lên Hệ Tổ đội Chính thức:**
   - **Phần giữ nguyên (`KEEP`):** Toàn bộ toán học di chuyển đội hình 3 người trong `HeroFormation.cs` (`Single, Combat, Regrouping, Marching, Halted`, khoảng cách `spacing = 100f`, bước thời gian `HeroMovementDeltaTime` tối đa `1/30s`), cơ chế định tuyến mục tiêu độc lập, thanh máu/timer riêng và khóa an toàn `SpawnVersion` của `CombatManager` tại `64014d4` được giữ nguyên 100% để không gây lỗi trượt chân hay lệch camera Multi-Zone.
   - **Phần thiết kế lại (`REDESIGN` — `ECON-001`):** Xóa bỏ việc sinh actor `B2` mặc định vô danh từ preset test; actor ở vị trí đồng hành số 2 và số 3 nay chỉ được khởi tạo khi `companionRosterJson` có hồ sơ đồng đội đang hoạt động (`activePartySlots`).
   - **Quyền bồi dưỡng & Cấu trúc dữ liệu mỗi Đồng đội (`CompanionMemberData`):**
     - Khởi đầu từ đúng cảnh giới, con đường (`TuSi` / `VoTu` / `Dual`), bộ công pháp/võ học nền và vũ khí riêng (`innateWeaponTemplateId`) mà NPC đang sở hữu lúc nhận lời gia nhập.
     - Trong thời gian đồng hành cùng người chơi:
       - Cùng nhận chia sẻ kinh nghiệm chiến đấu / tu vi lữ hành và tăng độ thành thạo võ học (`Mastery`) khi ra chiêu thực tế.
       - Người chơi được mở bảng Nhân vật chuyển sang thẻ `Đồng đội 2 / 3` để: lắp/tháo trang bị từ Hòm đồ của mình cho đồng đội mượn dùng, trang bị Pháp bảo hỗ trợ/hộ thân (`ECON-002`), sắp xếp thứ tự ưu tiên 5 ô kỹ năng và truyền thụ thêm bí tịch phù hợp căn cốt của đồng đội.
     - **Phân định Rạch ròi Quyền Sở hữu Tài sản trên Đồng đội (`Ownership Tagging` — Chìa khóa cho `ECON-001`):**
       - **Tài sản Gốc của NPC (`innateGear`):** Bộ y phục/vũ khí cơ bản vốn có của NPC trước khi gia nhập — luôn đi theo NPC làm trang bị dự phòng mặc định khi không mặc đồ của người chơi, **không thể tháo bỏ vào túi người chơi để đem bán**.
       - **Trang bị & Pháp bảo do Người chơi Cấp (`loanedEquipmentInstanceIds[]` & `loanedArtifactInstanceIds[]`):** Mọi món trang bị (`EquipmentInstance` trong `EntityDataSO.equipmentItems`) và Pháp bảo giới hạn lượt dùng (`ChargeArtifactInstance` trong `economyCraftingJson`) mà người chơi lấy từ hành trang của mình đeo cho đồng đội đều giữ cờ định danh quyền sở hữu thuộc về người chơi (`owner = PlayerLoanedToCompanion`, kèm `equippedByNpcId`).

2. **Cổng Khóa Tự động Đồng đội trước Map Thiên Quan Độc chiến (`CONFIRMED` — `CULT-005`, tích hợp qua `IPartyDeploymentGate`):**
   - Trước khi triển khai `Solo Lock` Thiên Quan của `R-06A` (`CombatManager.HeavenlyGate.cs`) và luồng thu hồi đồ qua `reclaimedGearEscrow[]` khi túi đầy, **interface tổ đội (`IPartyDeploymentGate` / `companionRosterJson`) bắt buộc phải được thống nhất giữa `R-06A`, `R-06B` và `R-06C`**.
   - Khi nhân vật chính kích hoạt khiêu chiến bất kỳ **Map Thiên Quan** nào (dù là Thiên Quan của đường `Tu Sĩ` như `Luyện Khí → Trúc Cơ` hay đường `Võ Tu` như `Tôi Thể → Thông Mạch`):
     1. Trước khi spawn trận địa Thiên Quan trong `CombatManager.HeavenlyGate.cs`, hệ thống gọi qua `IPartyDeploymentGate` để đặt cờ phiên `partyDeploymentLockedForHeavenlyGate = true` trên `companionRosterJson`.
     2. Các đồng đội ở `Slot 2` và `Slot 3` chuyển sang trạng thái **`StandbyOutsideGate` (Đứng hộ pháp ngoài cửa quan)** — không spawn `HeroController` phụ vào `BattleArea`, `HeroFormation` tự động về pha `Single` cho một mình nhân vật chính độc chiến 100%.
     3. Ngay khi phiên Thiên Quan kết thúc (dù đột phá thành công, thất bại chịu phạt `Q-R02-01`, hay Load lại bản lưu sau Thiên Quan), cờ `partyDeploymentLockedForHeavenlyGate` tự động gỡ bỏ; các đồng đội lập tức hội quân trở lại đội hình ở map thường mà không bị sứt mẻ máu, không dính debuff phạt Thiên Quan của nhân vật chính và không làm xáo trộn trang bị đang đeo.

---

### 6.4. Hợp đồng Biến cố Hòa giải / Chia tay & Giao dịch Thu hồi Đồ Nguyên tử Không Mất Đồ (`JOUR-006`, `ECON-001`)

1. **Ba Luật Bảo vệ Tuyệt đối (`CONFIRMED`):**
   - **Cấm rời đội ngầm 100%:** Không có bất kỳ hàm tick nền, hàm AFK hay hàm chuyển map nào được phép tự xóa NPC khỏi `activePartySlots`. Dù `affinity` giảm thấp hay `grudge` tăng cao, đồng đội vẫn ở trong đội cho tới khi biến cố thoại chính thức diễn ra và được người chơi bấm chọn.
   - **Biến cố Hòa giải hoặc Chia tay có Lựa chọn (`CompanionRiftEvent`):**
     - Khi mâu thuẫn vượt ngưỡng chịu đựng của NPC (`grudge >= riftTriggerGrudge` hoặc người chơi vừa chốt một hành động chạm đúng ranh giới đạo tâm cốt tử `coreTabooFlag` của đồng đội), hệ thống sinh một **`activePendingDecision` ưu tiên (`evt_companion_rift_<npc_id>`)** mở qua `VisualNovelOverlayUI`.
     - Trong biến cố này:
       - Nếu mâu thuẫn còn đường cứu vãn (chưa chạm tội nghịch tuyệt đối như sát hại chí thân của NPC), cung cấp ít nhất **1 nhánh Hòa giải / Cam kết sửa đổi** (có điều kiện thực chất, ví dụ dừng hành vi đó hoặc cùng đi giải quyết hậu quả) bên cạnh **nhánh Chấp nhận Chia tay**.
       - Nếu người chơi chủ động muốn tiễn đồng đội rời đội dù không có mâu thuẫn (để nhường chỗ hoặc đổi hướng độc hành), cung cấp cuộc thoại **Cáo biệt êm đẹp (`AmicableParting`)** giữ nguyên thiện cảm tốt đẹp.
   - **Bảo toàn Đời sống Độc lập của NPC sau Chia tay (`WORLD-040`, `ECON-001`):**
     - Toàn bộ **cảnh giới, cấp độ, công pháp/võ học và độ thành thạo** mà NPC đã đạt được cho tới giây phút chia tay được ghi lưu vĩnh viễn vào bản ghi `npc_*` của NPC đó (không bị thu hồi, không bị reset về cấp 1).
     - NPC quay lại danh sách công dân độc lập của Tê Vân Đại Lục (`currentMapId` đặt tại map hiện tại hoặc điểm đến kế tiếp của `personalGoalId`), tiếp tục vận động ở Tầng 2 của `WorldEventClock` và **hoàn toàn có thể tái ngộ về sau** (dưới tư cách cố nhân giúp đỡ nếu chia tay êm đẹp, hoặc đối thủ cản đường nếu chia tay trong ân oán).

2. **Giao dịch Nguyên tử Thu hồi 100% Trang bị & Pháp bảo (`CompanionGearReclaimTransaction` — Không bao giờ mất đồ kể cả khi túi đầy):**

```mermaid
flowchart TD
    A["Người chơi xác nhận phương án Chia tay trong VisualNovelOverlayUI"] --> B["Tạo bản sao nguyên tử: EntityDataSO candidate + Economy/Companion state"]
    B --> C["Quét toàn bộ loanedEquipmentInstanceIds[] & loanedArtifactInstanceIds[] của NPC rời đội"]
    C --> D["Gỡ liên kết mặc trên NPC; khôi phục innateGear mặc định cho riêng NPC"]
    D --> E{"Còn ô trống trong Hòm đồ 20 ô hoặc Giới Chỉ đang đeo?"}
    E -- "Đủ chỗ cho món thứ i" --> F["Đặt nguyên vẹn instance vào Hòm đồ / Giới Chỉ (giữ đủ affix, lịch sử rèn, remainingCharges)"]
    E -- "Túi đã đầy (0 ô trống)" --> G["Đẩy nguyên vẹn instance vào Kho Tạm Thu Hồi: reclaimedGearEscrow[] (Zero-Loss Escrow)"]
    F --> H{"Đã xử lý hết mọi món đã cấp?"}
    G --> H
    H -- "Chưa hết" --> E
    H -- "Đã quét đủ 100%" --> I["Lưu cảnh giới/công pháp đã lĩnh hội vào hồ sơ npc_* & Xóa NPC khỏi activePartySlots"]
    I --> J["Ghi resolvedEventKeys + Ký sự + SaveManager.SaveGame(AutoSave) nguyên tử"]
    J -- "Ghi đĩa thành công" --> K["Áp trạng thái sang runtime + Cập nhật HeroFormation + Hiện thông báo thu hồi đồ (kèm huy hiệu Escrow nếu túi đầy)"]
    J -- "Ghi đĩa thất bại" --> L["Hủy candidate (Rollback 100%) — Giữ nguyên NPC & trang bị để thử lại an toàn"]
```

   - **Chi tiết xử lý Pháp bảo giới hạn lượt dùng (`ECON-002` phối hợp `R-06C`) khi thu hồi:**
     - Nếu pháp bảo loại `DisableUntilRepair` đã dùng hết lượt (`remainingCharges == 0`) trong lúc đồng đội cầm, món pháp bảo ở trạng thái chờ sửa đó **vẫn được thu hồi nguyên vẹn 100%** về túi người chơi (hoặc `reclaimedGearEscrow[]`) để người chơi mang đi sửa dùng lại.
     - Nếu pháp bảo loại `DestroyPermanently` (tiêu hao một chiều) đã kích hoạt hết lượt và tiêu tán trong trận chiến trước đó theo đúng luật `ECON-002`, nó đã kết thúc vòng đời hợp lệ khi phát huy tác dụng cứu mạng; nếu còn `>= 1` lượt dùng tại thời điểm chia tay thì được thu hồi nguyên vẹn số lượt còn lại (`remainingCharges`).
   - **Quy tắc Rút đồ từ `reclaimedGearEscrow[]`:**
     - Bất cứ khi nào `reclaimedGearEscrow.Length > 0`, trên nút **Hòm đồ** (`hud_bag`) và bên trong giao diện `InventoryPanelUI` hiển thị ngăn nổi bật **"Hành trang đồng hành gửi trả (`N` món)"**.
     - Người chơi dọn trống bao nhiêu ô túi có thể bấm *"Nhận về túi"* bấy nhiêu món (mỗi lần rút ghi `AutoSave` nguyên tử); ngăn tạm này **không có thời hạn hết hạn**, không bao giờ tự xóa khi chuyển map, thua trận hay tắt game.

---

## 7. Đặc tả Schema JSON Lưu trữ (`worldEventStateJson` & `companionRosterJson`)

Tuân thủ nghiêm ngặt `SHARED_CANONICAL_CONTRACT.md` §4, `BLTD-DEC-087` và `BLTD-DEC-111`:
- Cả hai thành phần là trường `string` tùy chọn trên `EntityDataSO` (`public string worldEventStateJson = "";` và `public string companionRosterJson = "";`).
- Chuỗi rỗng `""` (trên toàn bộ bản lưu lịch sử trước Slice) được giải mã an toàn thành trạng thái khởi tạo mặc định (`version = 1`) mà **không sửa đổi hay ghi đè slot cũ khi chỉ đọc**.
- Tương thích `100%` với `UnityEngine.JsonUtility` (chỉ dùng lớp/cấu trúc `[Serializable]` phẳng hoặc mảng tuần tự, không dùng `Dictionary<,>` trực tiếp) kết hợp bộ kiểm tra phiên bản trước qua `CultivationSaveJson.TryObject`: nếu `version < 1` hoặc `version > CurrentVersion` (`FutureVersionGuard`), bộ giải mã từ chối mutate (`CanMutate = false`) để bảo vệ tuyệt đối dữ liệu của bản mới hơn.

### 7.1. Schema Chi tiết `worldEventStateJson` (`CurrentVersion = 1` — `PROPOSED` Cấp B/D, chờ chốt tại `P1/P4`)

```json
{
  "version": 1,
  "clock": {
    "activeWorldSeconds": 1842.5,
    "currentEventTick": 61,
    "lastRegionalShiftTick": 60,
    "gateState": "FrozenByPendingDecision",
    "lockedClimateSnapshot": {
      "isLocked": true,
      "dayPhase": "Dusk",
      "lunarPhaseIndex": 14,
      "weather": "LightRain"
    }
  },
  "activePendingDecision": {
    "hasValue": true,
    "eventId": "evt_tl11_merchant_ambush",
    "dialogueId": "dlg_tl11_merchant_ambush_01",
    "idempotencyKey": "idem:once:evt_tl11_merchant_ambush",
    "anchorMapId": "TL-11",
    "leaveMapPolicy": "EphemeralEncounter",
    "triggeredAtEventTick": 61,
    "triggeredAtLevel": 5,
    "triggeredAtTuSiRealmId": "realm_luyen_khi",
    "triggeredAtTuSiMinorStage": 2,
    "triggeredAtVoTuRealmId": "realm_toi_the",
    "triggeredAtVoTuMinorStage": 1,
    "currentLineIndex": 2,
    "isOverlayMinimized": false
  },
  "savedMainLeads": [
    {
      "leadId": "qst_main_tl17_spirit_root_test",
      "sourceEventId": "evt_tl16_opening_crossroads",
      "targetMapId": "TL-17",
      "resumeDialogueId": "dlg_tl17_spirit_hall_entry",
      "title": "Tìm nơi trắc nghiệm căn cốt tại Trung Tâm Thành",
      "summaryHint": "Theo lời chỉ dẫn bên bờ Vọng Hồ, vượt Lam Tâm Hồ tới Trung Tâm Thành tìm người thẩm định linh căn.",
      "savedAtEventTick": 12,
      "highlightOnMap": true
    }
  ],
  "mapExploration": {
    "sliceGraphMode": "tl_vertical_slice_9_nodes_v1",
    "purchasedRegionMaps": [
      "region_tl_slice"
    ],
    "discoveredSecretIds": [
      "srm_tl19_ancient_stone_grotto"
    ],
    "staticSites": [
      {
        "siteId": "srm_tl19_ancient_stone_grotto",
        "anchorMapId": "TL-19",
        "siteState": "DiscoveredIntact",
        "discoveredAtEventTick": 48
      }
    ]
  },
  "karmaLedger": {
    "consequenceFlags": [
      {
        "flagId": "krm_tl16_buried_exile_token",
        "sourceEventId": "evt_tl16_opening_crossroads",
        "grantedAtEventTick": 3,
        "anchorMapId": "TL-16"
      }
    ],
    "latentDaoImprints": [
      { "axisId": "dao_axis_empathy_vs_detachment", "leftCount": 3, "rightCount": 1 },
      { "axisId": "dao_axis_covenant_vs_expediency", "leftCount": 2, "rightCount": 0 },
      { "axisId": "dao_axis_restraint_vs_defiance", "leftCount": 1, "rightCount": 2 },
      { "axisId": "dao_axis_mercy_vs_retribution", "leftCount": 2, "rightCount": 1 }
    ]
  },
  "rumorIntelState": {
    "lastTavernRefreshTick": 40,
    "knownRumors": [
      {
        "rumorId": "rmr_tl12_mist_herb_whisper",
        "targetMapId": "TL-12",
        "truthfulness": "Partial",
        "verificationState": "Unverified",
        "heardAtEventTick": 42,
        "expiresAtEventTick": 120,
        "highlightOnMap": true
      }
    ],
    "purchasedIntel": [
      {
        "intelId": "int_tl19_grotto_seal_weakening",
        "targetMapId": "TL-19",
        "boughtPriceCopper": 0,
        "boughtPriceLowStones": 2,
        "boughtAtEventTick": 45,
        "expiresAtEventTick": 165,
        "fulfillmentState": "Active",
        "highlightOnMap": true
      }
    ]
  },
  "chronicleEntries": [
    {
      "entrySeq": 1,
      "recordedAtEventTick": 1,
      "mapId": "TL-16",
      "category": "Milestone",
      "isMilestone": true,
      "bodyText": "Rời mái hiên cũ bên Vọng Hồ Bình Xuyên, ta mang theo thanh mộc kiếm sứt mẻ bước vào chốn phong trần."
    }
  ],
  "pendingEventRewardEscrow": [],
  "resolvedEventKeys": [
    "idem:once:evt_tl16_opening_crossroads"
  ]
}
```

**Các bất biến kiểm tra (`Validation Invariants`) của `worldEventStateJson`:**
1. Nếu `activePendingDecision.hasValue == false` thì `clock.gateState` bắt buộc là `"Running"` và `clock.lockedClimateSnapshot.isLocked == false`.
2. Nếu `activePendingDecision.hasValue == true` thì `clock.gateState` bắt buộc là `"FrozenByPendingDecision"`, `anchorMapId` phải tồn tại trong `WorldMapCatalog`, và `idempotencyKey` chưa được nằm trong `resolvedEventKeys`.
3. `leaveMapPolicy` chỉ nhận một trong 3 giá trị hằng: `"Mainline" | "EphemeralEncounter" | "StaticRelicOrSite"`.
4. `truthfulness` của `rmr_*` (`"True" | "Partial" | "RumorFalse" | "Expired"`) chỉ được đọc bởi tầng Domain phân giải sự kiện; tầng UI chỉ được hiển thị trạng thái xác thực sau khi `verificationState == "VerifiedByVisit"`.

---

### 7.2. Schema Chi tiết `companionRosterJson` (`CurrentVersion = 1` — `PROPOSED` Cấp B/D, chờ chốt tại `P1/P4`)

```json
{
  "version": 1,
  "partyDeploymentLockedForHeavenlyGate": false,
  "activePartySlots": [
    {
      "partySlotIndex": 2,
      "npcId": "npc_tl_tham_thanh_ca",
      "joinedAtEventTick": 54,
      "bondRole": "SwornCompanion",
      "combatBuild": {
        "cultivationPath": "VoTu",
        "tuSiRealmId": "",
        "tuSiMinorStage": 0,
        "tuSiFoundationAmount": 0.0,
        "voTuRealmId": "realm_toi_the",
        "voTuMinorStage": 3,
        "voTuFoundationAmount": 420.0,
        "currentLevel": 8,
        "currentExp": 120,
        "innateWeaponTemplateId": "wpn_npc_innate_thanh_phong_kiem",
        "innateArmorSetId": "eq_npc_innate_du_hiep_y",
        "learnedMartialArtIds": [
          "ma_lac_phong_kiem_p1",
          "ma_lac_phong_kiem_p2"
        ],
        "learnedTechniqueIds": [],
        "skillPriorityLoadout": [
          "ma_lac_phong_kiem_p2",
          "ma_lac_phong_kiem_p1",
          "",
          "",
          ""
        ]
      },
      "loanedEquipmentInstanceIds": [
        "eq_inst_8f3a19c2",
        "eq_inst_4b120e77"
      ],
      "loanedArtifactInstanceIds": [
        "art_inst_tinh_tam_ngoc_01"
      ]
    }
  ],
  "npcRegistry": [
    {
      "npcId": "npc_tl_tham_thanh_ca",
      "lifeState": "Alive",
      "currentMapId": "TL-17",
      "isCurrentlyInPlayerParty": true,
      "personalGoalId": "goal_trace_broken_sword_lineage",
      "autonomousStage": "stage_03_traveling_with_protagonist",
      "affinity": 340,
      "grudge": 20,
      "bondType": "SwornCompanion",
      "relationshipFlags": [
        "rel_shared_campfire_tl13",
        "rel_fought_water_bandits_together"
      ],
      "retainedCombatSnapshot": {
        "hasSnapshot": true,
        "cultivationPath": "VoTu",
        "tuSiRealmId": "",
        "tuSiMinorStage": 0,
        "voTuRealmId": "realm_toi_the",
        "voTuMinorStage": 3,
        "currentLevel": 8,
        "learnedMartialArtIds": [
          "ma_lac_phong_kiem_p1",
          "ma_lac_phong_kiem_p2"
        ],
        "learnedTechniqueIds": []
      }
    }
  ],
  "reclaimedGearEscrow": [
    {
      "reclaimSeq": 1,
      "fromNpcId": "npc_tl_co_nhan_mau",
      "reclaimedAtEventTick": 38,
      "itemKind": "EquipmentInstance",
      "serializedEquipmentInstanceJson": "",
      "serializedChargeArtifactJson": ""
    }
  ]
}
```

*(Ghi chú: Tên mã ví dụ `npc_tl_tham_thanh_ca` trong khối JSON trên chỉ là placeholder minh họa định dạng ID `npc_`; danh mục nhân vật, cốt truyện và thoại cụ thể của Vertical Slice do `R-06D` biên soạn và trình Chủ dự án phê duyệt Cấp D theo `BLTD-DEC-103`).*

**Các bất biến kiểm tra (`Validation Invariants`) của `companionRosterJson`:**
1. `activePartySlots.Length <= 2`; `partySlotIndex` chỉ nhận giá trị `2` hoặc `3` và không được trùng nhau; không có hai slot nào cùng trỏ tới một `npcId`.
2. Mọi `npcId` trong `activePartySlots` phải tồn tại trong `npcRegistry` với `lifeState == "Alive"` và `isCurrentlyInPlayerParty == true`.
3. Một `instanceId` xuất hiện trong `loanedEquipmentInstanceIds[]` hoặc `loanedArtifactInstanceIds[]` không được đồng thời nằm ở trạng thái đang mặc trên Nhân vật chính (`Slot 1`) hay đang nằm tự do trong túi chung (tránh nhân đôi trang bị).
4. Khi `reclaimedGearEscrow` chứa bản ghi chưa rút, bản sao đầy đủ của instance (`serializedEquipmentInstanceJson` hoặc `serializedChargeArtifactJson`) được bảo toàn nguyên tử trong `companionRosterJson` cho tới khi chuyển thành công sang `EntityDataSO.equipmentItems` / `economyCraftingJson.chargeArtifacts[]`.

---

## 8. Hợp đồng Giao diện Chéo với `R-06A`, `R-06C`, `R-06D` & `R-07`

| Tài liệu phối hợp | Điểm nối dữ liệu / sự kiện chính xác từ `R-06B` | Nguyên tắc chống xung đột |
| --- | --- | --- |
| **`R-06A`** *(Tu luyện, Chiến đấu, Thiên Quan & Save)* | 1. Dùng chung nguồn thời gian chuẩn hóa **`WorldTimeSource`** giữa `WorldEventClock` và `offlineSessionLedgerJson`; đọc `lastValidSaveUtcTicks`, `lastClearedMapId`, `monotonicSeq` để tính thưởng offline 1 lần (trần `12h = 43.200s`, `0` nếu `lastClearedMapId == ""`).<br>2. Thống nhất interface tổ đội **`IPartyDeploymentGate` / `companionRosterJson`** trước khi nối `Solo Lock` Thiên Quan (`partyDeploymentLockedForHeavenlyGate`) trong `CombatManager.HeavenlyGate.cs` (`CULT-005`).<br>3. Đọc cờ `isSpiritRootRevealed` (`martialCultivationJson`) để điều khiển sự kiện trắc nghiệm căn cốt tại `TL-17`.<br>4. Thay đổi thọ nguyên chỉ thực hiện qua receipt bước ngoặt lớn (`CULT-006`), không bao giờ nối vào `EnvironmentClock` hay `WorldEventClock`.<br>5. Bảo toàn các trạng thái `sts_tam_ma` & `sts_tau_hoa_nhap_ma` qua Retry/Load (`DEC-019..022`). | `R-06A` chủ trì cổng lưu `SaveManager`, `offlineSessionLedgerJson` & `CombatManager.HeavenlyGate`; `R-06B` cung cấp logic `WorldEventClock`, phân giải mốc map đã clear, `IPartyDeploymentGate` và sổ nhân quả. |
| **`R-06C`** *(Kinh tế, Chế tạo, Pháp bảo & Bí cảnh)* | 1. Cộng `totalCopperCoins` khi nhận thưởng offline (`JOUR-003`) và truyền cùng lượng $\Delta t_{\text{eff}}$ (trần `12h`) sang `timedCraftJobs[]` (`Q-R02-04`).<br>2. Khấu trừ Tiền phàm / Linh thạch khi mua Bản đồ vùng `TL` và Tình báo Ám Lưu Hội (`int_*`) tại `TL-17`.<br>3. Thống nhất `IPartyDeploymentGate` / `companionRosterJson` để mượn/trả nguyên tử `chargeArtifacts[]` (`remainingCharges`, `DisableUntilRepair \| DestroyPermanently`) cho đồng đội `Slot 2/3` và đẩy đồ về `reclaimedGearEscrow[]` khi túi đầy.<br>4. Nối cờ `discoveredSecretIds` & `staticSites` với trạng thái phiên Bí cảnh `srm_*` (`ECON-003`); không áp Retry bảo lưu của `D-R06-05` sang thất bại Bí cảnh. | Không nhân bản biến tiền tệ hay danh sách pháp bảo; dùng chung tiền tố `rcp_`, `srm_`, `art_` của hợp đồng chung. |
| **`R-06D`** *(Kịch bản & Nội dung Vertical Slice)* | Cung cấp toàn bộ khung thực thi cho: (a) biến thiên mở đầu ở `TL-16`, (b) chuỗi kỳ ngộ nhiều chặng mời đồng đội số 2 quanh `TL-13 / TL-17`, (c) kỳ ngộ tức thời trên đường tại `TL-11` có nhân quả `krm_*`, (d) động phủ ẩn tại `TL-19` và bể tin đồn `rmr_*` / tình báo `int_*` tại `TL-17`. | `R-06B` định nghĩa cơ chế & schema; `R-06D` định nghĩa nội dung kịch bản, lời thoại và danh sách ID cụ thể trình duyệt Cấp D. |
| **`R-07`** *(Art Bible Thủy mặc & Quy chuẩn UI)* | 1. Mở khóa tuần tự các cờ `hud_map`, `hud_chronicle`, `hud_rumor_intel`, `hud_party` (`hud_dao_heart` giữ khóa trong Slice) trong `uiProgressionJson`.<br>2. Thực thi giao diện `VisualNovelOverlayUI` (làm tối nhẹ nền AFK, không tự trôi chữ, thu gọn tạm thời), điểm sáng dẫn hướng trên bản đồ thủy mặc và hiển thị 2 lớp (`PRES-002`) cho thời hạn tình báo / tóm tắt ngoại tuyến. | `R-06B` cung cấp snapshot hiển thị đã làm sạch ngôn ngữ kỹ thuật; `R-07` quyết định bố cục, màu mực nước, font chữ và hiệu ứng chuyển cảnh. |

### 8.1. Ràng buộc Kỹ thuật Bắt buộc cho `R-08` (`Next Action B & D`)

1. **Chuẩn hóa một nguồn thời gian duy nhất (`WorldTimeSource`):** `WorldEventClock` và `offlineSessionLedgerJson` bắt buộc đọc từ cùng một nguồn thời gian chuẩn hóa (`WorldTimeSource`). Chỉ xử lý kẹp an toàn ($\Delta t_{\text{eff}} = 0$ khi đồng hồ lùi `nowUtcTicks <= lastValidSaveUtcTicks`, chặn nhận lặp qua `monotonicSeq` và `lastClaimedSessionNonce`), **không tự suy diễn cơ chế chống vặn giờ tuyệt đối bằng đồng hồ cục bộ**.
2. **Thống nhất interface tổ đội trước khi nối `Solo Lock` & `reclaimedGearEscrow[]`:** Giao diện tổ đội (`IPartyDeploymentGate` và hợp đồng `companionRosterJson`) bắt buộc phải được thống nhất trước giữa `R-06A`, `R-06B` và `R-06C` ở `P1/P4` rồi mới tích hợp `Solo Lock` Map Thiên Quan của `R-06A` (`CombatManager.HeavenlyGate.cs`) và giao dịch thu hồi trang bị/pháp bảo qua `reclaimedGearEscrow[]` khi túi đầy.

---

## 9. Tổng kết Quyết định `D-R06B-01..04` Đã Chốt & Danh mục `PROPOSED` / `PROVISIONAL_BENCHMARK` Còn lại (Trước `R-08`)

Tuân thủ [02_AI_AUTHORITY.md](../Governance/02_AI_AUTHORITY.md), các điểm sau đây phân tách rõ phần **đã được Chủ dự án chốt ngày `05/12/2026`** (kèm phạm vi và giới hạn áp dụng) và phần **vẫn ở trạng thái `PROPOSED` / `PROVISIONAL_BENCHMARK`**:

### 9.1. Quyết định `D-R06B-01..04` — ĐÃ ĐƯỢC OWNER CHỐT (`05/12/2026`)

1. **`D-R06B-01` (Quyết định Owner `D-R06-01`) — `ĐÃ ĐƯỢC OWNER CHỐT (05/12/2026)`:**
   - **Nội dung chốt:** Trần tích lũy ngoại tuyến là **`12 giờ` (`43.200 giây`)**, đưa vào cấu hình cân bằng và dùng chung cho tiền phàm, tu vi cơ bản lẫn khấu trừ thời gian chế tạo (`Q-R02-04`); không sinh loot, không mô phỏng thế giới offline.
   - **Phạm vi / Giới hạn đi kèm:** Chỉ chốt trần `12h` và cơ chế tính theo `lastClearedMapId`; riêng **tỷ lệ chia tu vi offline khi đang song tu (`Tu Sĩ` + `Võ Tu`) vẫn ở trạng thái `PROPOSED / CHƯA CHỐT`** (đồng bộ với `R-06A`).
2. **`D-R06B-02` (Quyết định Owner `D-R06-01`) — `ĐÃ ĐƯỢC OWNER CHỐT (05/12/2026)`:**
   - **Nội dung chốt:** Khi người chơi chưa vượt qua map đầu tiên (`lastClearedMapId == ""`), tiền phàm và tu vi cơ bản thưởng ngoại tuyến bằng **`0`** (không loot, không mô phỏng thế giới offline).
   - **Phạm vi / Giới hạn đi kèm:** Thời gian chế tạo đang chạy (`timedCraftJobs[]`) vẫn được khấu trừ theo $\Delta t_{\text{eff}}$ trong trần `12h` vì nguyên liệu đã tiêu hao trước đó (`Q-R02-04`).
3. **`D-R06B-03` (Quyết định Owner `D-R06-04`) — `ĐÃ ĐƯỢC OWNER CHỐT (05/12/2026)`:**
   - **Nội dung chốt:** Đồ thị **`9` node (`TL-11..TL-19`) với đúng `12` cạnh vô hướng** trong Consolidated Index §2.2 (`TL-15↔TL-16`, `TL-16↔TL-11`, `TL-16↔TL-12`, `TL-11↔TL-12`, `TL-12↔TL-17`, `TL-12↔TL-13`, `TL-17↔TL-13`, `TL-17↔TL-14`, `TL-13↔TL-14`, `TL-17↔TL-18`, `TL-17↔TL-19`, `TL-18↔TL-19`) được duyệt **`CONFIRMED` cho phạm vi Slice**.
   - **Phạm vi / Giới hạn đi kèm:** Giữ nguyên toàn bộ `133` node nền trong `Assets/Resources/WorldMapCatalog.txt` và khóa đường ra ngoài Slice tạm thời qua `SliceBoundaryGate`.
4. **`D-R06B-04` (Quyết định Owner `D-R06-05`) — `ĐÃ ĐƯỢC OWNER CHỐT (05/12/2026)`:**
   - **Nội dung chốt:** Khi toàn đội thua **quái thường** trong lúc đang `pendingDecision` hoặc đang mở khung Visual Novel của kỳ ngộ: **Retry tại chỗ, bảo lưu lựa chọn và khung thoại**, không kích hoạt tự quay về map trước và không tính là chủ động rời map.
   - **Phạm vi / Giới hạn đi kèm:** **KHÔNG áp dụng** quy tắc Retry bảo lưu tại chỗ này sang hợp đồng thất bại riêng của **Map Thiên Quan (`CULT-005`) hoặc Bí cảnh (`ECON-003`)**.

### 9.2. Danh mục Phần Còn `PROPOSED` & `PROVISIONAL_BENCHMARK` (Chưa khóa cứng)

- **Còn `PROPOSED` (Chưa chốt):**
  1. **Tỷ lệ chia tu vi offline khi đang song tu (`Tu Sĩ` + `Võ Tu`):** Đồng bộ `R-06A`, chờ Chủ dự án chốt Cấp D.
  2. **Schema JSON & Hợp đồng kỹ thuật chi tiết chờ `P1/P4` (`R-08`):** Chi tiết các trường trong `worldEventStateJson` (v1), `companionRosterJson` (v1), giao diện chuẩn hóa `WorldTimeSource`, giao diện tổ đội `IPartyDeploymentGate` (phục vụ `Solo Lock` Thiên Quan của `R-06A` và thu hồi đồ `reclaimedGearEscrow[]`), giao diện `IEnvironmentConditionReader`, và danh sách cờ cụ thể `krm_*` / `rmr_*` / `int_*` (phối hợp `R-06D`).
- **Mốc tham chiếu tạm thời (`PROVISIONAL_BENCHMARK`):**
  1. Chu kỳ nhịp `WorldEventClock` (`kEventPulseSeconds = 30.0s`, `kRegionalShiftTicks = 20`) và `DefaultDaySeconds = 780f` kế thừa từ `WorldClimate.cs`.
  2. Ngưỡng `Anti-Dissonance` (`currentPower >= 1.5 * encounterThreat`), thang đo `affinity` / `grudge` (`0..1000`), và giới hạn `100` dòng đệm `chronicleEntries[]` (hiệu chỉnh khi cân bằng/playtest).
