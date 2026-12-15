# R-06A — Đặc tả Hệ thống Tu Sĩ, Võ Tu, Song Tu, Thần Thức, Tâm Ma / Tẩu Hỏa Nhập Ma, Thiên Quan và Kiến trúc Save/Load Chống Nhân Đôi

## 1. Header Metadata, Bootstrap Receipt & Design Gate Traceability

### 1.1. Metadata & Bootstrap Receipt Rút gọn

```text
Mã công việc: R-06A (Đặc tả Võ Tu, Tu Sĩ, Song tu, Thiên Quan và Save/Load)
Ngày lập: 05/12/2026 (+07:00)
Agent / Client / OS: Neon Subagent (Antigravity / Windows) — Writer docs-only cho R-06A
Ủy quyền & Chế độ dự án: PAUSED (docs-only / read-only audit; cấm sửa code, asset, scene, config hoặc chạm save thật)
Worktree & Nhánh: D:\IdleGame\Worktrees\neon-r05-r07-specs (docs/r05-r07-design-specs-2026-12-05)
Base Tài liệu (R-02/R-03 Head, PR #439): 629bd344ba02320b1e158f6b4b785279c5afc5ae
GDD Canonical SHA (PR #438): 1bdcb534ff3fd5b03994b9736c1639d7179f0e6c (+ đồng bộ Q-R02-01..04 tại 629bd344ba02320b1e158f6b4b785279c5afc5ae)
Runtime Baseline SHA (chỉ đọc): 64014d4e880cf7529a72124d629907fe8fb4d3c1 (integration/idle-game-completion)
Governance Baseline SHA: 3359430 (BLTD-DEC-001..119) + PR #436 @ 5d36db62106cf23276561a7855358244af001e02
Trạng thái DoD tài liệu: IMPLEMENTED — docs-only, PAUSED (Rework vòng 1 theo 10 quyết định Owner & phản hồi PR #440; chờ xác nhận trước R-08)
```

**Danh mục tệp chuẩn và mã nguồn đã đọc trực tiếp (`direct file read` & `git show 64014d4:<path>`):**

| Nhóm nguồn | Đường dẫn tệp | Blob SHA / Commit đối chiếu | Phương thức nạp |
| --- | --- | --- | --- |
| **Hợp đồng liên Agent** | `SHARED_CANONICAL_CONTRACT.md` *(phiên điều phối `R-05..R-07`)* | Khóa giao diện `05/12/2026` | `read_file` trực tiếp |
| **Agent Skills** | `.agents/skills/save-systems/SKILL.md` | `dbfa017473dd69f28217a620bb1fb73621913d36` | `read_file` trực tiếp |
| **Agent Skills** | `.agents/skills/idle-game-project-rules/SKILL.md` | `9be8e8ac6155b42b3e072c4fa2d1acf779b16ea0` | `read_file` trực tiếp |
| **Thiết kế & Hòa giải** | [GDD_DIRECTION_2026-11-29.md](GDD_DIRECTION_2026-11-29.md) | `c24c52514b41b234967328d0f876a7b3b5e4739f` | `read_file` toàn văn |
| **Thiết kế & Hòa giải** | [R02_LEGACY_RECONCILIATION_2026-12-05.md](R02_LEGACY_RECONCILIATION_2026-12-05.md) | `1c1d4c1f1f2fbc7687d96bd2d2fec62a625208ea` | `read_file` toàn văn |
| **Kiểm toán Runtime** | [R03_RUNTIME_SYSTEM_AUDIT_2026-12-05.md](R03_RUNTIME_SYSTEM_AUDIT_2026-12-05.md) | `6cea3f4e34a1e5cf1d47d11306f089945952aea5` | `read_file` toàn văn |
| **Hiến chương & Governance** | [BLTD_CONSTITUTION.md](../../BLTD_CONSTITUTION.md) · [RESTART_READINESS.md](../Governance/RESTART_READINESS.md) | `795765016742` · `0c4dfffc63d3` | `read_file` toàn văn |
| **Governance `02/04/05/06/08`** | [02](../Governance/02_AI_AUTHORITY.md) · [04](../Governance/04_SYSTEM_INTERACTION_MATRIX.md) · [05](../Governance/05_PROGRESSION_BALANCE.md) · [06](../Governance/06_CONTENT_RULES.md) · [08](../Governance/08_TECHNICAL_RULES.md) | `e3d47164` · `d74e1511` · `95e3011c` · `7e4a02a6` · `88951f16` | `read_file` toàn văn |
| **Runtime Save & Data** | `Assets/DataScript/EntityDataSO.cs`, `Assets/Script/SaveManager.cs`, `SaveManager.Cultivation.cs`, `SaveManager.Tribulation.cs`, `CultivationSaveJson.cs`, `CultivationPersistence.cs`, `TribulationSaveTransaction.cs`, `ExperienceProgress.cs`, `OfflineCultivationSummaryModel.cs` | `64014d4e880cf7529a72124d629907fe8fb4d3c1` | `git show` trực tiếp |
| **Runtime Combat & Realm** | `Assets/Script/TuTienEnums.cs`, `CultivationModel.cs`, `RealmProgression.cs`, `CombatStats.cs`, `CombatDamage.cs`, `WeaponBasicAttack.cs`, `WeaponSkillRegistry.cs`, `MartialArtsRegistry.cs`, `MasteryFoundation.cs`, `EquipmentFoundation.cs`, `HeavenlyGateModel.cs`, `HeavenlyGatePenalty.cs`, `TribulationPenaltyDebuff.cs`, `CombatManager.HeavenlyGate.cs` | `64014d4e880cf7529a72124d629907fe8fb4d3c1` | `git show` trực tiếp |

---

### 1.2. Design Gate Traceability (`BLTD_CONSTITUTION.md` §5 & `RESTART_READINESS.md` §6)

1. **Vấn đề người chơi & Trải nghiệm mục tiêu:**
   - Nhân vật xuất phát là một con người bình thường tại `TL-16 · Vọng Hồ Bình Xuyên` chưa biết căn cốt tiên duyên của mình, chỉ cầm món binh khí mộc mạc theo hoàn cảnh xuất thân (`PROTAG-001`, `CULT-001`, `SLICE-004`).
   - Khi bước vào `TL-17 · Trung Tâm Thành` và ngao du vùng Thương Lam, người chơi tự do định hình đạo lộ: chuyên tâm rèn thân luyện võ (**`Võ Tu`** — không cần Linh lực), cảm ngộ linh khí thiên địa (**`Tu Sĩ`** — vận dụng Linh lực, Ngũ hành và **Thần Thức**), hoặc **Song Tu đồng thời cả hai đường** tùy theo cách đầu tư thời gian, kỳ ngộ và ô kỹ năng (`CULT-002`, `CULT-004`, `Q-R02-03`).
   - Những biến động tâm cảnh (**`Tâm Ma`**) hay cưỡng cầu công pháp vượt sức (**`Tẩu Hỏa Nhập Ma`**) để lại hệ quả chân thực ngay trong trải nghiệm chiến đấu và thị giác (`WORLD-011/012`, `CULT-007`, `Q-R02-04`), không thể xóa chùa bằng mẹo tải lại bản lưu (`BLTD-DEC-021/022`).
   - Đột phá đại cảnh giới qua **Map Thiên Quan độc chiến** là cột mốc sinh tử có chiều sâu chuẩn bị (vật phẩm khắc chế, pháp bảo giới hạn lượt dùng, đọc hiểu áp chế thiên địa) nhưng không khóa cứng điều kiện nhập quan và không hủy hoại đại cảnh giới khi thất bại (`CULT-005`, `Q-R02-01`).
   - Mọi tiến trình lữ hành, nhận thưởng ngoại tuyến, chế tạo có thời gian và thu hồi kỷ vật/trang bị khi chia tay đồng đội đều được bảo vệ bằng giao dịch lưu nguyên tử, tương thích ngược hoàn toàn với bản lưu lịch sử (`BLTD-DEC-087, 111`).

2. **Truy vết Nguồn Quyết định Đã duyệt:**
   - **Định hướng cốt lõi:** `DIR-01` (tôi là tu sĩ/võ giả sống cuộc đời mình), `DIR-03` (bảo lưu lựa chọn), `DIR-04` (idle/tu luyện là phương tiện của hành trình), `DIR-06` (nhân quả có hệ quả thực), `OPEN-01..06`.
   - **Quy luật thế giới & GDD GĐ I–IV:** `COS-004..006`, `COS-014..017`, `WORLD-006..014`, `WORLD-038`, `HIST-004`, `PROTAG-001`, `CULT-001..007`, `JOUR-002..003`, `JOUR-006`, `ECON-001..005`, `PRES-001..003`, `SLICE-001..005`.
   - **Quyết định hòa giải giao cắt (`05/12/2026`):** `Q-R02-01` (phạt lũy tiến Thiên Quan trần 1 tiểu cảnh giới), `Q-R02-02` (Hòm đồ & Chế tạo không pause AFK), `Q-R02-03` (danh xưng `Võ Tu`, 10 đại cảnh giới đối xứng & Song tu độc lập), `Q-R02-04` (`Tẩu Hỏa Nhập Ma` mang ảo cảnh/giảm chính xác/loot ≈ 0 trong Slice & trừ thời gian chế tạo theo offline).
   - **Khung quyết định Owner vòng 1 (`PR #440`, `05/12/2026`):** `D-R06-01` (khóa trần offline `12h` vào config; `lastClearedMapId == ""` → `0` thưởng), `D-R06-02` (ngân hàng EXP bình cảnh có trần dung lượng theo đại cảnh giới & quy tắc Song tu), `D-R06-03` (khung Thiên Quan bậc 2 với thông số thử nghiệm cấu hình được & giảm trừ cộng/trừ điểm phần trăm), `D-R06-06` (nền kinh tế đồng bộ & quy đổi an toàn `EntityDataSO.gold`), `D-R06-07` (khóa thay trang bị trong Thiên Quan độc chiến).
   - **Nhật ký Quyết định Governance giữ hiệu lực (`KEEP` / `ADAPT`):** `BLTD-DEC-001..022`, `033..035`, `042`, `048`, `051..054`, `056..063`, `066..068`, `070`, `085..119`.

3. **Hệ thống Runtime, Save, UI & Asset chịu ảnh hưởng (khi mở khóa tại `R-08`):**
   - *Domain & Combat:* `TuTienEnums.cs`, `CultivationModel.cs`, `ExperienceProgress.cs`, `CombatStats.cs`, `CombatDamage.cs`, `WeaponBasicAttack.cs`, `WeaponSkillRegistry.cs`, `MartialArtsRegistry.cs`, `MasteryFoundation.cs`, `HeavenlyGateModel.cs`, `HeavenlyGatePenalty.cs`, `TribulationPenaltyDebuff.cs`, `CombatManager.HeavenlyGate.cs`, `CombatLootRewards.cs`.
   - *Persistence:* `EntityDataSO.cs`, `SaveManager.cs`, `SaveManager.Cultivation.cs`, `SaveManager.Tribulation.cs`, `CultivationSaveJson.cs`, `TribulationSaveTransaction.cs`, `OfflineCultivationSummaryModel.cs`.
   - *UI & Art (đồng bộ `R-07`):* `UIManager.CharacterSheet.cs`, `UIManager.Cultivation.cs`, `UIManager.Tribulation.cs`, `UIManager.HudW3.cs`, `OfflineCultivationSummaryPanelUI.cs`, bộ Rig/Pose Family cho `≥9` vũ khí sơ khởi và lớp phủ thị giác `sts_tau_hoa_nhap_ma`.

4. **Bảng Phân định 3 Nhãn Thẩm quyền (`CONFIRMED` vs `PROVISIONAL_BENCHMARK` vs `PROPOSED`) (`02_AI_AUTHORITY.md`):**

   > **Nguyên tắc phân định bắt buộc:** Việc Chủ dự án đồng ý khung **`D-R06-01..03`** chỉ xác nhận **hướng thiết kế và quy tắc khung**, **không mặc nhiên biến toàn bộ công thức toán học, ngưỡng số học hay schema JSON mở rộng bên dưới thành đã phê duyệt toàn bộ**. Tài liệu tách bạch 3 nhãn:
   > - **`CONFIRMED`**: Quy tắc/bất biến hành vi đã được Owner chốt chính thức (`Q-R02-01..04`, `D-R06-01..03`, `D-R06-06..07`).
   > - **`PROVISIONAL_BENCHMARK`**: Thông số thử nghiệm **cấu hình được** (qua `ScriptableObject`/Config, không đóng cứng trong code), dùng làm mốc vận hành/kiểm thử ban đầu ở `P1/P2` và có thể cân chỉnh sau playtest.
   > - **`PROPOSED`**: Đề xuất kỹ thuật (`Cấp B`) hoặc đề xuất công thức/thông số/schema (`Cấp D`) **chưa được Owner phê duyệt chi tiết**, bắt buộc chốt trước hoặc trong đặc tả thực thi `P1/P2`.

| Hạng mục đặc tả | Nhãn thẩm quyền | Căn cứ / Điều kiện phê duyệt |
| --- | :---: | --- |
| Danh xưng `Tu Sĩ` & `Võ Tu`, 10 đại cảnh giới đối xứng, quyền Song Tu 2 thanh độc lập, kỹ năng Võ Tu tốn `0` Linh lực (không thêm Stamina), nguồn tu vi `Võ Tu` (vận động, thực chiến, dược phẩm, không phụ thuộc mật độ linh khí ngũ hành) | **`CONFIRMED`** | `HIST-004`, `CULT-002`, `Q-R02-03`, `D-R06-02` |
| Quy tắc khung `experienceJson.reserve`: có giới hạn dung lượng theo đại cảnh giới; đầy trần ngừng nhận EXP cấp độ nhưng vẫn nhận đủ `tiền`, `loot`, `mastery`...; thất bại Thiên Quan không mất `reserve`; thắng giải phóng `1` lần chống lặp (`lastReleaseAttempt`); đơn tu giữ nguyên; song tu chỉ bank EXP mới khi cả 2 đường đang mở cùng chạm bình cảnh | **`CONFIRMED`** | `D-R06-02` |
| Ẩn Linh căn đầu game (`isSpiritRootRevealed`), tính trung tính của `Vô Linh Căn` (`ElementType.Vo`), `base debuff` Thiên Quan áp mọi linh căn, không bắt buộc có vật phẩm khắc chế mới được khiêu chiến, Độc chiến Thiên Quan (`Solo Lock`) & **khóa thay trang bị trong trận Thiên Quan** | **`CONFIRMED`** | `COS-005`, `CULT-001`, `CULT-005`, `SLICE-003`, `D-R06-03`, `D-R06-07` |
| Dãy phạt thất bại Thiên Quan liên tiếp `30% → 45% → 67.5% → trần 100%`, tụt tối đa `1` tiểu cảnh giới, không hạ đại cảnh giới | **`CONFIRMED`** | `CULT-005`, `Q-R02-01`, `BLTD-DEC-054` |
| Ranh giới `Tâm Ma` (chỉ suy yếu Thần Thức) vs `Tẩu Hỏa Nhập Ma` (ảo cảnh UI/hình ảnh, quái mạnh hơn, giảm chính xác, loot ≈ `0`), Thọ nguyên `0` hao khi AFK | **`CONFIRMED`** | `WORLD-011/012`, `CULT-006/007`, `Q-R02-04` |
| Tắt game dừng thế giới; thưởng offline tiền + tu vi theo `lastClearedMapId` (`""` → `0` thưởng tiền/tu vi) + khấu trừ thời gian chế tạo có trần; giữ nguyên quyền Load hợp lệ `ManualSave` / `AutoSave` | **`CONFIRMED`** | `WORLD-038`, `JOUR-003`, `ECON-005`, `Q-R02-04`, `D-R06-01` |
| Giá trị khóa cấu hình `MaxOfflineRewardCapSeconds = 43.200s` (`12 giờ`) trong config cân bằng (`D-R06-01`); thông số Thiên Quan bậc 2 (`base 20%` gồm cả `Vô Linh Căn`, hệ thuận `12%`, hệ bất lợi `28%`, vật phẩm/pháp bảo giảm `8–12 điểm phần trăm`, sàn tối thiểu `5%` — `D-R06-03`) | **`PROVISIONAL_BENCHMARK`** *(thông số thử nghiệm cấu hình được)* | Đưa vào Config/SO để tinh chỉnh qua playtest; **không đóng cứng trong mã nguồn** |
| Cấu trúc codec JSON thành phần có `version` + `FutureVersionGuard`, cô lập `ConfigureSaveDirectoryBeforeAwake()`, quy trình tách nhỏ giao dịch Save theo PR trong `P1`, bảng đối chiếu enum ID thực tế `64014d4` & migration một lần chống overflow `EntityDataSO.gold → totalCopperCoins` | **`PROPOSED — Cấp B`** *(khuôn kỹ thuật tuân `DEC-087, 110, 111`, `D-R06-06`)* | Cần chốt hợp đồng kỹ thuật và xác minh bằng test cô lập tại `P1/P2` |
| **4 điểm biên chưa chốt của `D-R06-02`** (trần `EXP reserve` từng bậc, bậc trần khi Song tu lệch đại cảnh giới, tỷ lệ chia tu vi offline khi Song tu, ca biên mở đường thứ 2 khi đã có `reserve`); công thức toán học `Võ Tu`, công thức nền `Thần Thức`, danh mục cụ thể `10` vũ khí sơ khởi, hệ số `Tâm Ma`/`Tẩu Hỏa Nhập Ma`, schema chi tiết 6 component Save mới | **`PROPOSED — Cấp D`** *(chưa duyệt)* | **Tuyệt đối không coi đã duyệt; bắt buộc đặc tả/chốt số với Owner** trước khi khóa cân bằng Production (`BLTD-DEC-103/104`) |

5. **Rủi ro & Chiến lược Rollback:**
   - *Rủi ro lệch enum tuần tự trong Save cũ:* Nếu chèn phần tử mới vào giữa `CombatStatId` hoặc `DamageSchool`, `JsonUtility` sẽ dịch sai số nguyên của `ItemStatLine` cũ → **Biện pháp khóa cứng:** Chỉ nối thêm giá trị enum ở cuối danh sách và ghi tường minh giá trị số nguyên.
   - *Rủi ro kẹt phiên Thiên Quan hoặc nhân đôi tài sản khi crash:* Áp dụng biên nhận 2 pha (`Active` → `Success/Failure`) và `monotonicSaveSeq` + `SaveDirectoryWatermark`.
   - *Rollback:* Tách riêng từng commit theo phân hệ ở `R-08` (`git revert <sha>` độc lập); các component JSON mới đều là trường string tùy chọn độc lập trên `EntityDataSO` (chuỗi rỗng `""` = tắt/vắng mặt an toàn), và `WriteToFile` giữ nguyên `FutureVersionGuard` không bao giờ ghi đè làm hỏng slot cũ hoặc slot tương lai.

---

## 2. Hệ thống Hai Con Đường (`Tu Sĩ` & `Võ Tu`), Song Tu và Vũ Khí Sơ Khởi

### 2.1. Bảng Đối xứng 10 Đại Cảnh Giới × 4 Tiểu Cảnh Giới (`HIST-004`, `CULT-002`, `Q-R02-03`)

#### A. Phần `CONFIRMED` (Đã được Chủ dự án chốt)
- Thế giới dùng chung một thang đo sức mạnh khách quan 10 bậc đại cảnh giới trước phi thăng, đối xứng 1–1 giữa **`Tu Sĩ`** và **`Võ Tu`** (`WORLD-007`, `HIST-004`, `Q-R02-03`).
- Mỗi đại cảnh giới chia làm 4 tiểu cảnh giới chuẩn khớp `RealmMinorStage` hiện có trong `Assets/Script/RealmProgression.cs`: **`Sơ Kỳ` (`1`) → `Trung Kỳ` (`2`) → `Hậu Kỳ` (`3`) → `Viên Mãn` (`4` — ngưỡng Bình cảnh khiêu chiến Thiên Quan)**.
- Trên Tê Vân Đại Lục đương đại (`HIST-004`): cao thủ lộ diện phổ biến dừng ở bậc `5` (`Hóa Thần / Hóa Cảnh`), cực ít ẩn thế lão quái chạm bậc `6` (`Luyện Hư / Phá Hư`), bậc `7 → 10` chỉ còn trong cổ thư/di tích, bậc `10` (`Chân Tiên / Võ Tiên`) là ngưỡng phi thăng rời tinh cầu (`COS-019`). Trong phạm vi **Vertical Slice đầu tiên (`SLICE-001`, `SLICE-005`)**, đích trải nghiệm mở tới **đại cảnh giới bậc `2` (`Trúc Cơ` và/hoặc `Thông Mạch`)**; các bậc `3 → 10` giữ trong catalog nền nhưng khóa đường đột phá ngoài Slice.

#### B. Bảng Ánh xạ Chuẩn 10 Đại Cảnh Giới & Mã Định Danh (`CONFIRMED` tên bậc · `PROPOSED — Cấp B` cho ID catalog)

> **Lưu ý tương thích ngược (`SaveManager.cs`, `EntityDataSO.cs`):** Với đường `Tu Sĩ` ở bậc 1, giữ tương thích hoàn toàn với hằng số `LegacyRealmSnapshotCompatibility.LuyenKhiId` trong trường hợp đọc bản lưu cũ, đồng thời ánh xạ chuẩn trong `CultivationRealmEvaluator` theo bảng dưới đây. `CombatTier` đánh chỉ số `0..9` khớp quy ước `CultivationRealmDefinition.CombatTier` tại `64014d4` (`0 = Bậc 1`, `1 = Bậc 2`…).

| Bậc (`CombatTier`) | Đại cảnh giới **Tu Sĩ** | Mã ID Catalog (`Tu Sĩ`) | Đại cảnh giới **Võ Tu** | Mã ID Catalog (`Võ Tu`) | Tiểu cảnh giới (`×4`) | Trạng thái trong Vertical Slice (`SLICE-005`) | Vị thế trên Tê Vân Đại Lục (`HIST-004`) |
| :---: | --- | --- | --- | --- | --- | :---: | --- |
| **0** *(Khởi đầu)* | *Phàm Nhân (Chưa nhập đạo)* | `realm_mortal` | *Phàm Nhân (Sơ tập võ nghệ)* | `realm_mortal` | — | **Mở (`TL-16`)** | Chúng sinh phàm tục (`PROTAG-001`) |
| **1** (`Tier 0`) | **1. Luyện Khí** | `realm_ts_01_luyen_khi` *(alias legacy `luyen_khi`)* | **1. Tôi Thể** | `realm_vt_01_toi_the` | Sơ Kỳ · Trung Kỳ · Hậu Kỳ · Viên Mãn | **Mở (Chặng 1–2)** | Nhập môn tu hành / rèn thân cơ bản |
| **2** (`Tier 1`) | **2. Trúc Cơ** | `realm_ts_02_truc_co` | **2. Thông Mạch** | `realm_vt_02_thong_mach` | Sơ Kỳ · Trung Kỳ · Hậu Kỳ · Viên Mãn | **Đích Slice (Chặng 3)** | Nền tảng trung kiên địa phương |
| **3** (`Tier 2`) | **3. Kết Đan** | `realm_ts_03_ket_dan` | **3. Ngưng Huyết** | `realm_vt_03_ngung_huyet` | Sơ Kỳ · Trung Kỳ · Hậu Kỳ · Viên Mãn | *Khóa ngoài Slice* | Trưởng lão / cao thủ một phương |
| **4** (`Tier 3`) | **4. Nguyên Anh** | `realm_ts_04_nguyen_anh` | **4. Võ Hồn** | `realm_vt_04_vo_hon` | Sơ Kỳ · Trung Kỳ · Hậu Kỳ · Viên Mãn | *Khóa ngoài Slice* | Chưởng giáo / đại năng trấn quốc |
| **5** (`Tier 4`) | **5. Hóa Thần** | `realm_ts_05_hoa_than` | **5. Hóa Cảnh** | `realm_vt_05_hoa_canh` | Sơ Kỳ · Trung Kỳ · Hậu Kỳ · Viên Mãn | *Khóa ngoài Slice* | Đỉnh phong phổ biến đương đại |
| **6** (`Tier 5`) | **6. Luyện Hư** | `realm_ts_06_luyen_hu` | **6. Phá Hư** | `realm_vt_06_pha_hu` | Sơ Kỳ · Trung Kỳ · Hậu Kỳ · Viên Mãn | *Khóa ngoài Slice* | Ẩn thế lão quái / vùng tách biệt |
| **7** (`Tier 6`) | **7. Hợp Thể** | `realm_ts_07_hop_the` | **7. Kim Thân** | `realm_vt_07_kim_than` | Sơ Kỳ · Trung Kỳ · Hậu Kỳ · Viên Mãn | *Khóa ngoài Slice* | Truyền thuyết cổ thư trước Đại Biến cố |
| **8** (`Tier 7`) | **8. Đại Thừa** | `realm_ts_08_dai_thua` | **8. Chí Tôn** | `realm_vt_08_chi_ton` | Sơ Kỳ · Trung Kỳ · Hậu Kỳ · Viên Mãn | *Khóa ngoài Slice* | Truyền thuyết cổ thư |
| **9** (`Tier 8`) | **9. Độ Kiếp** | `realm_ts_09_do_kiep` | **9. Nghịch Kiếp** | `realm_vt_09_nghich_kiep` | Sơ Kỳ · Trung Kỳ · Hậu Kỳ · Viên Mãn | *Khóa ngoài Slice* | Ngưỡng khảo nghiệm cuối trên tinh cầu |
| **10** (`Tier 9`) | **10. Chân Tiên** | `realm_ts_10_chan_tien` | **10. Võ Tiên** | `realm_vt_10_vo_tien` | Sơ Kỳ · Trung Kỳ · Hậu Kỳ · Viên Mãn | *Khóa ngoài Slice* | Ngưỡng phi thăng rời Vạn Tượng Tinh (`COS-019`) |

**Mốc ngưỡng căn cơ tham chiếu cho Bậc 1 & Bậc 2 trong Slice (`05_PROGRESSION_BALANCE.md` — `CONFIRMED` cho mốc tạm `Tu Sĩ`, `PROPOSED — Cấp D` đối xứng cho `Võ Tu`):**
- **Bậc 1 (`Luyện Khí` / `Tôi Thể`):** `Thresholds = [0, 900, 2100, 3600]` (`Sơ Kỳ: 0..899.99`, `Trung Kỳ: 900..2099.99`, `Hậu Kỳ: 2100..3599.99`, `Viên Mãn / Bình cảnh: 3600`).
- **Bậc 2 (`Trúc Cơ` / `Thông Mạch`):** `Thresholds = [0, 1200, 2900, 5100]` (`BLTD-DEC-061`).

---

### 2.2. Cơ chế Song Tu Độc Lập, Nguồn Tăng Tu Vi & Ngân hàng EXP Bình Cảnh

#### A. Khởi phát Đạo lộ & Quy tắc Song Tu (`CONFIRMED` nguyên tắc · `PROPOSED` chi tiết vận hành)
1. **Khởi điểm tại `TL-16` (`SLICE-001`):** Nhân vật khởi đầu ở bậc Phàm Nhân với vũ khí xuất thân và chiêu thức cơ bản phi hệ phái (`isSpiritRootRevealed = false`, `isImmortalPathUnlocked = false`, `isMartialPathUnlocked = false`).
2. **Mở đường `Võ Tu`:** Kích hoạt ngay khi nhân vật lĩnh hội cuốn nội công / võ đạo nhập môn đầu tiên (`ma_*` bậc `Tôi Thể`, có thể nhận sớm qua biến thiên xuất thân, kỳ ngộ đường đi hoặc võ quán/tiêu cục tại `TL-17`), **không cần khai mở Linh căn**.
3. **Mở đường `Tu Sĩ`:** Kích hoạt khi nhân vật đã khai mở Linh căn (`isSpiritRootRevealed == true`, tại `TL-17` hoặc kỳ ngộ tương đương) **và** lĩnh hội cuốn tâm pháp dẫn khí đầu tiên (`ct_*` bậc `Luyện Khí` — kể cả tâm pháp trung tính dành cho `Vô Linh Căn`).
4. **Độc lập hoàn toàn khi Song Tu (`CULT-002`, `Q-R02-03` — `CONFIRMED`):**
   - Hai thanh tiến độ (`cultivationJson.foundation` cho `Tu Sĩ` và `martialCultivationJson.martialFoundation` cho `Võ Tu`) tích lũy, chạm bình cảnh và vượt Map Thiên Quan **hoàn toàn tách biệt**.
   - Chi phí cơ hội tự nhiên của người Song Tu nằm ở **thời gian thực hành độ thành thạo (`CULT-004`), tài nguyên đan dược/tiền bạc chia cho hai hướng, và giới hạn số ô trang bị kỹ năng chủ động/tâm pháp nội tại trong trận**, tuyệt đối không áp hệ số phạt nhân tạo làm giảm tốc độ tu luyện chỉ vì mở cả hai đường.

#### B. Nguồn Tăng Tu Vi của Hai Con Đường (`CONFIRMED` nguyên tắc nguồn `Võ Tu` (`D-R06-02`) · `PROPOSED — Cấp D` công thức chi tiết)

| Thuộc tính cơ chế | Đường **Tu Sĩ** (`cultivationJson`) — **`CONFIRMED` nền** | Đường **Võ Tu** (`martialCultivationJson`) — **`CONFIRMED` nguồn (`D-R06-02`) · `PROPOSED` công thức** |
| --- | --- | --- |
| **Bản chất năng lượng** | Hấp thu **Linh khí thiên địa** (`WorldQiDistribution`) vào bể `unrefinedQi`, sau đó luyện hóa thành `foundation` (Căn cơ Đạo hạnh). | Rèn giũa thân thể & khí huyết qua **vận động, thực chiến và dược phẩm hỗ trợ** vào bể `martialReserve` (*Khí Huyết Tinh Hoa*), sau đó cô đọng thành `martialFoundation` (Căn cơ Võ đạo). |
| **Nguồn tích lũy trực tuyến (Online Active / AFK)** | Tỷ lệ thuận với mật độ Linh khí của Map (`QiDensity × AbsorptionRate × AbsorptionEfficiency`) và tốc độ luyện hóa của Tâm pháp `ct_*` đang vận hành (`CultivationModel.cs`). | **Không phụ thuộc mật độ Linh khí Ngũ hành của Map** (`CONFIRMED` theo `D-R06-02`, đảm bảo vùng linh khí loãng hoặc `Vô Linh Căn` vẫn luyện võ bình thường):<br>1. **Vận động / Rèn thân nền:** tốc độ nền $R_{\text{stride}}$ khi nhân vật đang vận động/tuần tra trên map (nhân hệ số nội công thể tu `ma_passive_*`).<br>2. **Thực chiến:** mỗi lần thi triển đòn đánh vũ khí / chiêu thức `ma_*` hợp lệ (qua `MasteryExecutionReceipts`) và khi hạ gục kẻ địch ngang/trên bậc cảnh giới cộng vào `martialReserve`, có trần tích lũy mỗi giây $C_{\text{combat/s}}$ để chống exploit tốc đánh cực đại *(chi tiết công thức: `PROPOSED — Cấp D`)*. |
| **Nguồn dược phẩm / hỗ trợ (`ECON-005`)** | Đan dược tụ khí / linh đan (`mat_tu_khi_dan`...), Linh thạch hỗ trợ tụ linh. | Dược phẩm hỗ trợ thể tu: dược tắm tôi thể / Khí huyết đan / Cao dán gân cốt (`mat_toi_the_duoc_dich`, `mat_khi_huyet_dan`...). |
| **Nguồn ngoại tuyến (`JOUR-003`)** | Nhận phần tu vi cơ bản từ bảng định mức của `lastClearedMapId` nếu đường `Tu Sĩ` đã mở (cắt trần tại bình cảnh; `0` nếu `lastClearedMapId == ""`). | Nhận phần tu vi võ đạo cơ bản từ bảng định mức của `lastClearedMapId` nếu đường `Võ Tu` đã mở (`0` nếu `lastClearedMapId == ""`). **Tỷ lệ chia khi Song Tu cả hai đường thuộc Điểm Biên #3 chưa chốt (`PROPOSED — Cấp D`).** |

**Công thức toán học đề xuất tham khảo cho 1 bước tick `dt` của `Võ Tu` (`PROPOSED — Cấp D`, chưa duyệt):**

$$\Delta Q_{\text{martial}} = \min\Big(\text{Cap}_{\text{reserve}} - Q_{\text{martial}},\ \big(R_{\text{stride}} \cdot M_{\text{manual}} + \min(G_{\text{hits}}(dt),\, C_{\text{combat/s}} \cdot dt)\big) \cdot F_{\text{injury}}\Big)$$

$$\Delta F_{\text{martial}} = \min\Big(Q_{\text{martial}} + \Delta Q_{\text{martial}},\ R_{\text{temper}} \cdot dt \cdot M_{\text{temper}} \cdot F_{\text{debuff}},\ T_{\text{bottleneck}} - F_{\text{martial}}\Big)$$

Trong đó $F_{\text{debuff}}$ là hệ số giảm tốc độ tu luyện khi đang mang `sts_thien_quan_suy_yeu` của đường Võ Tu hoặc đang tĩnh tọa xả `sts_tau_hoa_nhap_ma`. Khi $F_{\text{martial}} = T_{\text{bottleneck}}$ (`Thresholds[3]`), quá trình chuyển hóa dừng ở bình cảnh mà không làm tràn số.

#### C. Quy tắc Tích trữ & Giải phóng `experienceJson.reserve` (EXP Cấp Độ Dự Trữ) & Song Tu (`D-R06-02`)

Đối chiếu trực tiếp `EntityDataSO.AddExpUncommitted` và `ExperienceProgress.cs` tại `64014d4`: Level chiến đấu (`currentLevel`, `currentExp`, `experienceJson.reserve`) là cấp độ thực chiến chung của nhân vật, tách khỏi thanh căn cơ cảnh giới (`05_PROGRESSION_BALANCE.md`).

1. **Khung Quy tắc Đã Chốt (`CONFIRMED` — `D-R06-02`):**
   - **Giới hạn dung lượng theo đại cảnh giới:** `experienceJson.reserve` **không còn tích trữ vô hạn** mà bị giới hạn bởi trần dung lượng tăng theo đại cảnh giới (`ReserveCap(realm)`).
   - **Hành vi khi bể dự trữ đầy trần:** Khi `reserve >= ReserveCap(realm)`, nhân vật **không nhận thêm EXP cấp độ nữa**, nhưng **vẫn nhận đầy đủ mọi lợi ích chiến đấu khác** (`tiền`, `loot`, `mastery`, tiến trình nhiệm vụ/kỳ ngộ...).
   - **Thất bại Thiên Quan không làm mất EXP dự trữ:** Mọi lượng EXP đã gửi trong `experienceJson.reserve` được **giữ nguyên 100%** khi khiêu chiến Thiên Quan thất bại.
   - **Thành công giải phóng một lần chống lặp:** Khi vượt Thiên Quan thành công, `ApplyBreakthroughSuccess` giải phóng `reserve` vào `currentExp`/`currentLevel` đúng **1 lần duy nhất** bằng khóa chống lặp `lastReleaseAttempt` (kèm `lastReleaseRealm`).
   - **Quy tắc Đơn tu vs Song tu:**
     - **Đơn tu** giữ nguyên quy tắc bình cảnh hiện hữu (chỉ gửi EXP mới vào `reserve` khi đường đang tu chạm bình cảnh và có đường đột phá hợp lệ).
     - **Song tu chỉ chuyển EXP mới vào dự trữ khi cả hai đường đang mở cùng chạm bình cảnh.** Nếu chỉ mới một đường chạm bình cảnh còn đường kia vẫn đang tiến cấp bình thường, EXP cấp độ mới tiếp tục cộng trực tiếp vào `currentExp` (chỉ có điểm biên lúc mở đường thứ hai khi đang sẵn `reserve` cần chốt ở mục 3 bên dưới).

2. **Bảng Trạng thái Tích trữ EXP Cấp Độ theo Ngữ cảnh Đạo lộ (`CONFIRMED` khung `D-R06-02` · `PROPOSED` điểm biên):**

| Trạng thái Mở Đường của Nhân vật | Trạng thái Bình Cảnh Hiện tại | Giá trị `ShouldBankExperience(hero)` | Hành vi với `currentExp` & `experienceJson.reserve` |
| --- | --- | :---: | --- |
| **Phàm nhân** *(chưa mở đường nào)* | Chưa có bình cảnh đại cảnh giới | `false` | EXP chiến đấu cộng trực tiếp vào `currentExp` để lên Level sơ khởi bình thường (`04_SYSTEM_INTERACTION_MATRIX.md`: *thiếu đường đột phá hợp lệ không khóa Level vĩnh viễn*). |
| **Đơn tu 1 đường** *(chỉ `Tu Sĩ` hoặc chỉ `Võ Tu`)* | Đường đang tu **chưa** chạm bình cảnh | `false` | Cộng trực tiếp vào `currentExp`. |
| **Đơn tu 1 đường** *(chỉ `Tu Sĩ` hoặc chỉ `Võ Tu`)* | Đường đang tu **đã chạm bình cảnh** (`Viên Mãn`) và có `HasBreakthroughPath == true` | **`true`** | EXP cấp độ mới đi vào `experienceJson.reserve` (chuỗi số nguyên dương không âm) **cho tới ngưỡng trần `ReserveCap(realm)`**; khi đầy trần ngừng nhận thêm EXP cấp độ nhưng vẫn nhận đủ `tiền`, `loot`, `mastery`. Thua Thiên Quan không mất `reserve`; thắng giải phóng `1` lần (`lastReleaseAttempt`). |
| **Song Tu 2 đường** *(cả `Tu Sĩ` và `Võ Tu` đều đã mở)* | **Chỉ 1 đường** chạm bình cảnh, đường còn lại **chưa** chạm bình cảnh | **`false`** | Song tu **chỉ bank EXP mới khi cả 2 đường cùng chạm bình cảnh** → EXP mới tiếp tục cộng vào `currentExp`. *(Ca biên nếu trước lúc mở đường thứ 2 nhân vật đã tích sẵn `reserve > 0` xem Điểm Biên #4 bên dưới).* |
| **Song Tu 2 đường** *(cả `Tu Sĩ` và `Võ Tu` đều đã mở)* | **Cả 2 đường cùng chạm bình cảnh** (và ít nhất 1 đường có `HasBreakthroughPath == true` trong phạm vi build) | **`true`** | EXP cấp độ mới đi vào `experienceJson.reserve` tới ngưỡng trần `ReserveCap`; khi đầy trần vẫn nhận đủ `tiền`, `loot`, `mastery`. Vượt thành công Thiên Quan của 1 trong 2 đường giải phóng toàn bộ `reserve` đúng **1 lần duy nhất** (`lastReleaseAttempt`, `lastReleaseRealm`). |
| **Chạm trần phạm vi Slice** *(đã đạt `Trúc Cơ` / `Thông Mạch`, bậc 3 đang khóa `SLICE-005`)* | `HasBreakthroughPath == false` | `false` | Không giam EXP vào `reserve` vô thời hạn khi cổng bậc 3 chưa mở trong phạm vi build (`ExperienceProgress.cs:54`). |

3. **4 Điểm Biên Chưa Chốt (`PROPOSED — Chờ đặc tả kỹ thuật & Owner chốt số`):**

   > **Không tự coi Owner đã duyệt:** `D-R06-02` mới chốt khung nguyên tắc ở mục 1; 4 điểm biên dưới đây bắt buộc giữ nhãn **`PROPOSED`** cho tới khi có đặc tả số học cụ thể và Owner phê duyệt trước khi khóa cân bằng:

| # | Điểm biên chưa chốt (`PROPOSED`) | Phạm vi ảnh hưởng & Câu hỏi cần chốt |
| :---: | --- | --- |
| **1** | **Số trần dung lượng `EXP reserve` cho từng đại cảnh giới** | Bảng giá trị `ReserveCap` cho `Bậc 1 (Luyện Khí / Tôi Thể)`, `Bậc 2 (Trúc Cơ / Thông Mạch)`, và các bậc `3..10` (tính theo số nguyên EXP cố định hay bội số đường cong EXP cấp độ khuyến nghị của cảnh giới đó). |
| **2** | **Quy tắc xác định bậc trần áp dụng khi hai đường Song Tu lệch đại cảnh giới** | Khi nhân vật đang Song Tu ở hai bậc khác nhau (ví dụ `Tu Sĩ` bậc 2 + `Võ Tu` bậc 1 cùng chạm bình cảnh), `ReserveCap` lấy theo **`max(tier_TS, tier_VT)`**, **`min(tier_TS, tier_VT)`**, hay bậc của đường **có `HasBreakthroughPath == true`**? |
| **3** | **Tỷ lệ chia tu vi offline (`JOUR-003`) khi đang Song Tu cả `Tu Sĩ` lẫn `Võ Tu`** | Khi nhận thưởng offline có `lastClearedMapId != ""` và cả hai đường đều đã mở, phần tu vi offline chia cố định **`50% / 50%`**, tự dồn sang đường chưa chạm bình cảnh, hay cho phép chọn ưu tiên theo Tâm pháp / Nội công chủ tu? |
| **4** | **Ca biên mở đường thứ hai khi đang có sẵn `EXP reserve > 0`** | Khi người chơi đơn tu đang chạm bình cảnh và đã tích trữ sẵn `EXP reserve > 0`, sau đó mở thêm đường thứ hai (lúc này chỉ 1/2 đường chạm bình cảnh → ngừng bank EXP mới): cần chốt quy tắc xử lý lượng `reserve` cũ (giữ đóng băng tới khi đột phá đường cũ để **chống lợi dụng mở đường thứ hai chỉ để né bình cảnh**, hay giải phóng có điều kiện) **đồng thời bảo đảm không giam EXP vô hạn** nếu build chưa mở đường đột phá kế tiếp. |

4. **Ghi chú Kỹ thuật Thực chứng từ `64014d4` (`ExperienceProgress.cs:22-36`):**
   - Trong runtime `64014d4`, `ExperienceProgress.TryRead` đang **kiểm tra cứng `fields.Count != 4` và `version != "1"`** đối với 4 trường `{ version, reserve, lastReleaseAttempt, lastReleaseRealm }`.
   - Vì vậy khi triển khai `P1/P2`, cơ chế kiểm tra trần dung lượng `reserve` (`ReserveCap`) nên đặt ở **tầng Evaluator/Config (`CultivationBalance`)** đọc bậc cảnh giới thực tế của nhân vật; **nếu cần lưu thêm cờ trạng thái mới trong `ExperienceSnapshot` (ví dụ cờ chống lợi dụng ở Điểm Biên #4), bắt buộc phải nâng `ExperienceSnapshot.version = 2` kèm giữ nguyên nhánh đọc tương thích ngược `version == "1"` (`fields.Count == 4`)**.

---

### 2.3. Cơ chế Tài nguyên Chiến đấu: `Võ Tu` (`0` Linh lực) vs `Tu Sĩ` (`SpiritualEnergy`) (`CULT-002`, `Q-R02-03`)

1. **Kỹ năng `Võ Tu` (`ma_*` — `CONFIRMED` nguyên tắc, `PROPOSED` schema điều kiện đặc thù):**
   - **Chi phí tài nguyên:** `costType = CombatResourceCostKind.None`, `costValue = 0`.
   - **Cấm tuyệt đối thanh Thể lực / Nội lực riêng (`CULT-002`):** Không thêm thanh Stamina, Vigour hay Rage làm tài nguyên nền cho mọi chiêu võ học.
   - **Ba lớp nhịp độ kiểm soát sức mạnh:**
     1. *Nhịp vận chiêu (`castTimeSeconds >= 0`):* Khoảng thời gian lấy thế/tụ lực trước khi phát đòn (có thể rút ngắn bởi `CombatStatId.CastSpeed` hoặc `AttackSpeed` tùy tag kỹ năng).
     2. *Thời gian hồi chiêu (`cooldownSeconds > 0`):* Chịu tác động có trần của `CombatStatId.CooldownReductionPercent`.
     3. *Điều kiện kích hoạt / Hậu chiêu đặc thù (chỉ gắn trên một số tuyệt kỹ chọn lọc — `PROPOSED` schema):*
        - `triggerConditionTag`: ví dụ `"cond:after_parry"`, `"cond:target_below_50_hp"`, hoặc nối chuỗi `ComboChain` (`"combo:after_part_1"`).
        - `postCastSelfModifier`: hiệu ứng suy yếu ngắn hạn sau đòn sát phạt cực mạnh (ví dụ sau *Phá Giáp Trọng Kích*, tự chịu `-15% Armor` hoặc `-20% AttackSpeed` trong `2.5s` theo đồng hồ combat), tạo chiều sâu sắp xếp thứ tự 5 ô kỹ năng tự động mà không cần bấm tay QTE.

2. **Kỹ năng `Tu Sĩ` (`ct_*` / Pháp thuật — `CONFIRMED`):**
   - **Chi phí tài nguyên:** `costType = CombatResourceCostKind.SpiritualEnergy`, `costValue > 0`. Kiểm tra và trừ nguyên tử qua `MasteryExecutionReceipts.TryCommitAndRecord` (đã có tại `MasteryFoundation.cs:166`, đảm bảo callback trùng lặp không bao giờ trừ `SpiritualEnergy` hai lần).
   - **Cộng hưởng Linh căn:** Sát thương phép thuật Ngũ hành nhân với hệ số tương khắc theo tỷ trọng `rootWeights` và `rootTiers` (`SynergyMath.GetElementalMultiplier`, chỉ tính đúng 1 lần mỗi lượt sát thương theo `04_SYSTEM_INTERACTION_MATRIX.md`).
   - **Nhánh kỹ năng Thần Thức:** Mở khóa các pháp thuật/bí thuật tấn công theo trường `DamageSchool.DivineSense` (xuyên qua Giáp vật lý `Armor` và Kháng phép thông thường `MagicResistance`, đối kháng trực tiếp với `DivineSenseDefense` của mục tiêu).

---

### 2.4. Tích hợp `≥9` Vũ khí Sơ Khởi (`SLICE-004`) và Ánh xạ Họ Động Tác (`Rig/Pose Family` đồng bộ `R-07`)

#### A. Nguyên tắc Thiết kế Tách Lớp (`CONFIRMED` yêu cầu `SLICE-004` · `PROPOSED — Cấp B/D` kiến trúc dữ liệu)
Trong runtime `@ 64014d4` (`WeaponBasicAttack.cs`), `enum WeaponFamily` chỉ mới có 4 giá trị `{ Unarmed, Sword, Bow, Staff }` và được `MasteryFoundation.WeaponId()` dùng làm khóa lưu trữ bất biến (`weapon-family:unarmed`, `weapon-family:sword`, `weapon-family:bow`, `weapon-family:staff`).
Để đáp ứng **`SLICE-004`** (*tối thiểu 9 loại vũ khí sơ khởi gắn biến thiên xuất thân, tạo khác biệt chiến thuật thực tế nhưng tách khỏi số bộ animation nhân vật cần sản xuất*) mà **không làm gãy Save cũ**:

1. **Giữ nguyên `WeaponFamily` làm khóa tương thích ngược và ánh xạ sang 4 Họ Động tác Chuẩn (`AnimationPoseFamily` đồng bộ 1–1 với `R-07` & `R-06D`):**
   - `pose_onehand_slash` (*Đơn thủ trảm / thích / bổ: Kiếm, Đoản đao, Sài đao, Thiết chùy ngắn* — tương thích `WeaponFamily.Sword`)
   - `pose_polearm_thrust` (*Trường cán đâm / quét 2 tay: Trường thương, Ngư xà, Trường côn* — bổ sung `WeaponFamily.Polearm = 4` ở cuối enum, fallback sạch về `Melee` chuẩn trước khi có bộ sprite `Polearm` riêng tại `R-07`)
   - `pose_ranged_draw` (*Viễn trình giương bắn: Cung tre, Đoản nỗ* — tương thích `WeaponFamily.Bow`)
   - `pose_qi_channel` (*Nội khí / Cận quyền / Trượng dẫn khí: Trúc trượng, Hộ thủ quyền chưởng, Pháp trượng* — tương thích `WeaponFamily.Staff` và `WeaponFamily.Unarmed`)
2. **Tạo khác biệt gameplay thực tế ở tầng dữ liệu `WeaponArchetype` (`WeaponTemplate`):** Mỗi loại trong `10` vũ khí sơ khởi dưới đây (khớp 100% danh mục xuất thân `sty_origin_tl16_01..10` tại `R-06D`) có **tầm đánh (`attackRange`), chu kỳ ra đòn (`attackIntervalMultiplier`), hệ số sát thương cơ bản (`damageMultiplier`), chỉ số phụ đặc trưng và chiêu cơ bản phi hệ phái (`ma_basic_*`, `0` Linh lực)** riêng biệt.

#### B. Bảng Danh mục 10 Vũ khí Sơ Khởi Chuẩn cho Vertical Slice (`PROPOSED — Cấp D`, đồng bộ `R-06D` & `R-07`)

| # | Mã `templateId` (`DEC-100`) | Tên hiển thị | Gắn với Biến thiên Xuất thân tại `TL-16` (`R-06D`) | `AttackMode` | Họ động tác `AnimationPoseFamily` (`R-07`) | Khóa Mastery (`MasteryFoundation`) | Khác biệt nhịp đánh & vai trò chiến thuật sơ khởi |
| :---: | --- | --- | --- | :---: | --- | --- | --- |
| 1 | `wpn_starter_moc_kiem_cu` | **Mộc Kiếm Trầm Hương Cũ** | `sty_origin_tl16_01_ban_nong` (Con nhà bần nông xóm Vọng Hồ) | `Melee` | `pose_onehand_slash` | `weapon-family:sword` | Cân bằng chuẩn: tốc đánh `1.00x`, sát thương `1.00x`, kèm `ma_basic_truc_ich_kiem`, `+3%` tốc độ hồi chiêu võ học kiếm. |
| 2 | `wpn_starter_truong_thuong_ri` | **Trường Thương Rỉ Điếm Canh** | `sty_origin_tl16_02_tuan_dinh` (Phụ gác điếm canh ven đê) | `Melee` | `pose_polearm_thrust` | `weapon-family:polearm` *(mới)* | Giữ khoảng cách cận chiến: tầm đâm xa hơn kiếm `1.35x` (ra đòn sớm trước khi quái áp sát), tốc đánh `0.92x`, sát thương `1.08x`, kèm `ma_basic_lan_sa_thuong`. |
| 3 | `wpn_starter_cung_tre_tho_san` | **Cung Tre Gân Nai** | `sty_origin_tl16_03_tho_san` (Thợ săn trẻ gò Bắc Vọng Hồ) | `RangedPhysical` | `pose_ranged_draw` | `weapon-family:bow` | Bắn tỉa linh hoạt: tầm xa chuẩn Cung, tốc bắn `1.05x`, sát thương `0.95x`, kèm `ma_basic_xuyen_dieu_tien` bắn bồi 2 mũi. |
| 4 | `wpn_starter_doan_dao_thao_khau` | **Đoản Đao Lưỡi Khuyết** | `sty_origin_tl16_04_thoat_phi` (Trốn khỏi đám thảo khấu đêm mưa) | `Melee` | `pose_onehand_slash` | `weapon-family:sword` | Tầm ngắn, tốc độ vung nhanh nhất (`1.20x`), dồn sát thương đơn mục tiêu, kèm `ma_basic_ung_trao_kich` gây chảy máu nhẹ. |
| 5 | `wpn_starter_truc_truong_hanh_y` | **Trúc Trượng Bọc Đồng** | `sty_origin_tl16_05_hanh_y` (Học trò sắc thuốc ven đầm) | `Melee` *(mở phép sau `TL-17`)* | `pose_qi_channel` | `weapon-family:staff` | Tầm trung thủ vững (`+8 Armor` / `+5 DivineSenseDefense`), đầu game đánh vật lý `0` Linh lực (`CULT-001`) kèm `ma_basic_hoanh_truc_tao` đẩy lùi nhẹ. |
| 6 | `wpn_starter_thiet_chuy_phu_lo` | **Thiết Chùy Bễ Lò** | `sty_origin_tl16_06_phu_ren` (Phụ việc lò rèn bến nước) | `Melee` | `pose_onehand_slash` | `weapon-family:sword` | Chấn nhiếp vững chãi: tốc đánh chậm `0.82x`, lực đập nặng `1.22x` phá giáp cứng + `+25 MaxHealth`, kèm `ma_basic_chan_thiet_kich`. |
| 7 | `wpn_starter_ngu_xa_lam_tam` | **Ngư Xà Ba Ngạnh** | `sty_origin_tl16_07_dan_chai` (Dân chài thuyền nan Lam Tâm Hồ) | `Melee` | `pose_polearm_thrust` | `weapon-family:polearm` *(mới)* | Cận chiến tầm trung–xa (`1.25x`), tốc đánh `0.95x`, sát thương `1.05x` nhỉnh trước thủy tộc, kèm `ma_basic_pha_lang_thich` đâm 2 nhịp. |
| 8 | `wpn_starter_sai_dao_tieu_phu` | **Sài Đao Lưng Dày** | `sty_origin_tl16_08_tieu_phu` (Tiều phu khe Tú Thủy) | `Melee` | `pose_onehand_slash` | `weapon-family:sword` | Chém bổ đầm tay: tốc đánh `0.88x`, sát thương `1.16x`, thưởng phá chắn/cổng phong ấn, kèm `ma_basic_bo_son_tram`. |
| 9 | `wpn_starter_ho_thu_vo_quan` | **Thiết Tuyến Hộ Thủ** | `sty_origin_tl16_09_vo_sinh` (Học trò võ quán quê cũ) | `Melee` | `pose_qi_channel` | `weapon-family:unarmed` | Liên hoàn cực gần: tốc đánh `1.25x`, sát thương mỗi đòn `0.80x`, tích `Mastery` nhanh, kèm `ma_basic_thong_boi_quyen`. |
| 10 | `wpn_starter_doan_no_cu` | **Thợ Thuyền Đoản Nỗ** | `sty_origin_tl16_10_con_tan_tu` (Con tán tu giữ nỏ gỗ mun cũ) | `RangedPhysical` | `pose_ranged_draw` | `weapon-family:bow` | Xuyên phá tầm xa: tốc bắn `0.80x`, sát thương mỗi phát `1.25x` xuyên một phần `Armor`, kèm `ma_basic_kinh_phong_tien`. |

*(Ghi chú mở rộng `MasteryFoundation.IsValid`: bổ sung hợp lệ hóa khóa `"weapon-family:polearm"` trong `MasteryFoundation.WeaponId` ở `version = 1` hoặc nâng `MasterySnapshot.version = 2` kèm migration đọc `v1` tự động giữ nguyên 4 khóa cũ).*

---

## 3. Chỉ số `Thần Thức`, Khai mở Linh Căn, `Vô Linh Căn` và Bí Tịch Nhiều Phần

### 3.1. Cặp Chỉ số `Thần Thức` trong `CombatStats` & `CombatDamage` (`CULT-002`, `WORLD-011`, `CULT-007`)

#### A. Hợp đồng Enum Bất biến Giá trị Cũ (`PROPOSED — Cấp B`)
Trong `Assets/Script/CombatStats.cs` (`@ 64014d4`), `CombatStatId` đang có 17 phần tử (`0..16`: `MaxHealth = 0` đến `MaxMana = 16`) được serialize trực tiếp dưới dạng số nguyên trong `EntityDataSO.combatStatModifiers` và `EquipmentInstance.mainStats / extraStats`. Khi mở rộng:

```csharp
public enum CombatStatId
{
    // --- GIỮ NGUYÊN THỨ TỰ 0..16 ĐỂ TƯƠNG THÍCH 100% BẢN LƯU CŨ ---
    MaxHealth = 0, Attack = 1, Armor = 2, MagicResistance = 3, ElementResistance = 4,
    PhysicalDamagePercent = 5, MagicalDamagePercent = 6, ElementDamagePercent = 7,
    AttackSpeed = 8, MovementSpeed = 9, CastSpeed = 10, CooldownReductionPercent = 11,
    HealthRegeneration = 12, ManaRegeneration = 13, KillHealBonus = 14,
    MagicalAttack = 15,
    MaxMana = 16,

    // --- MỞ RỘNG CHO GDD CANONICAL (R-06A, NỐI TIẾP TỪ 17) ---
    DivineSenseAttack = 17,               // Thần Thức Công Kích (cường độ phát xuất ý thức)
    DivineSenseDefense = 18,              // Thần Thức Phòng Ngự / Ổn định tinh thần
    DivineSenseDamagePercent = 19,        // Tăng % sát thương Thần Thức gây ra (ratioStat)
    DivineSenseResistancePercent = 20,    // Tăng/giảm % kháng sát thương Thần Thức (ratioStat; âm = dễ tổn thương khi Tâm Ma)
    HitRatePercent = 21,                  // Tỷ lệ đánh trúng cộng/trừ (ratioStat; phục vụ Tẩu Hỏa Nhập Ma)
    EvasionPercent = 22                   // Tỷ lệ né tránh cộng/trừ (ratioStat)
}

public enum DamageSchool
{
    Physical = 0,
    Magical = 1,
    DivineSense = 2 // Trường sát thương tinh thần / tâm linh độc lập
}
```

#### B. Nguồn Hình thành `Thần Thức` cho `Tu Sĩ`, `Võ Tu` và `Song Tu` (`CONFIRMED` nguyên tắc · `PROPOSED — Cấp D` công thức)
Theo `CULT-002`: *"`Thần Thức` là chỉ số nền tảng về sức mạnh và độ ổn định tinh thần; Võ Tu cảnh giới cao hoặc dùng trang bị/pháp bảo phù hợp vẫn đạt phòng thủ thần thức cao."*

1. **`DivineSenseAttack` (Thần Thức Công Kích):**
   - Phàm nhân & `Võ Tu` thuần túy chưa tu luyện nguyên thần: nền `BaseDivineSenseAttack = 0` (vẫn có thể phát động đòn Thần Thức nếu kích hoạt **Pháp bảo công kích Thần Thức giới hạn lượt dùng `art_*`** mang chỉ số `fixedDivineSenseDamage` riêng theo `ECON-002`).
   - `Tu Sĩ`: tăng theo đại cảnh giới và tiểu cảnh giới của đường `Tu Sĩ` (ví dụ đề xuất bậc `Luyện Khí`: `8 → 18`; bậc `Trúc Cơ`: `28 → 55`), cộng thêm Tâm pháp chuyên thần thức (nhánh *Tử Vân Huyền Tông* hoặc bí tịch tinh thần) và Pháp bảo/Trang bị.
2. **`DivineSenseDefense` (Thần Thức Phòng Ngự / Độ Ổn Định Tinh Thần):**
   - Mọi sinh linh đều có ý thức nền (`COS-002`, `COS-014`): khởi điểm Phàm nhân có `BaseWill = 10`.
   - Đường `Tu Sĩ` rèn luyện linh thức trực tiếp cấp lượng cộng cảnh giới $D_{\text{TS}}(\text{tier}, \text{stage})$ (`100%` hiệu suất).
   - Đường `Võ Tu` rèn luyện khí phách và võ đạo ý chí bất khuất cấp lượng cộng cảnh giới $D_{\text{VT}}(\text{tier}, \text{stage})$ (đề xuất bằng **`85%`** mức phòng ngự Thần Thức cùng bậc của `Tu Sĩ` ở cảnh giới thấp và tiệm cận **`95%–100%`** từ bậc `4. Võ Hồn / 7. Kim Thân` trở lên!).
   - Khi **Song Tu**, hai nền ý thức hỗ trợ nhau mà không cộng chồng gấp đôi gây vỡ cân bằng (`PROPOSED — Cấp D`):
     $$D_{\text{realm}} = \max(D_{\text{TS}},\, D_{\text{VT}}) + 0.25 \cdot \min(D_{\text{TS}},\, D_{\text{VT}})$$
   - Tổng chỉ số thực chiến tính qua `CombatStats.Get(entity, CombatStatId.DivineSenseDefense, BaseWill + D_realm)` (bao gồm dây chuyền hộ tâm `eq_*`, pháp bảo trấn hồn `art_*` và hiệu ứng trừ của `sts_tam_ma`).

#### C. Công thức Giải quyết Sát thương `DamageSchool.DivineSense` trong `CombatDamage.Resolve` (`PROPOSED — Cấp D`)
Với một `CombatDamagePart` có `school == DamageSchool.DivineSense`:
1. Sát thương thô:
   $$\text{Raw}_{\text{DS}} = \max\Big(0,\ \text{fixedDamage} + \text{AttackerDivineSenseAttack} \times \text{attackMultiplier}\Big)$$
2. Khuếch đại đầu ra của người đánh (`tag = "damage:divine_sense"`):
   $$\text{Enhanced}_{\text{DS}} = \text{Raw}_{\text{DS}} \times \max\Big(0,\ 1 + \text{DivineSenseDamagePercent}_{\text{att}}\Big)$$
   *(Lưu ý: đòn Thần Thức thuần túy mặc định mang `ElementType.Vo` nên không bị cản bởi khắc hệ Ngũ hành, trừ phi chiêu thức khai báo rõ thuộc tính như Hỏa Hồn Châm).*
3. Giảm trừ phòng thủ tinh thần của người nhận (`tag = "incoming:divine_sense"`):
   $$\text{Mitigation}_{\text{def}} = \operatorname{clamp}\left(\frac{\text{Def}_{\text{DS}}}{100 + |\text{Def}_{\text{DS}}|},\ -0.50,\ 0.85\right)$$
   $$\text{ResistPct}_{\text{def}} = \operatorname{clamp}\big(\text{DivineSenseResistancePercent}_{\text{def}},\ -1.00,\ 0.75\big)$$
   $$\text{Final}_{\text{DS}} = \text{Enhanced}_{\text{DS}} \times (1 - \text{Mitigation}_{\text{def}}) \times (1 - \text{ResistPct}_{\text{def}})$$
   Khi mục tiêu đang mang **`Tâm Ma` (`sts_tam_ma`)**, cả $\text{Def}_{\text{DS}}$ bị giảm phần trăm lẫn $\text{ResistPct}_{\text{def}}$ bị trừ âm (ví dụ `-0.35`), khiến sát thương nhận từ chiêu thức Thần Thức tăng vọt đúng theo `WORLD-011` và `CULT-007`.

---

### 3.2. Trạng thái Khai mở Linh Căn (`isSpiritRootRevealed`) & Tính Trung tính của `Vô Linh Căn` (`CULT-001`)

#### A. Máy Trạng thái `isSpiritRootRevealed` (`CONFIRMED` hành vi · `PROPOSED — Cấp B` quy tắc lưu)
1. **Khởi tạo lúc `New Game`:**
   - Ngay khi tạo nhân vật mới, `SynergyMath.GenerateRootProfile(hero)` vẫn gieo ngầm và lưu cố định `spiritRoots`, `rootTiers`, `rootWeights` vào `EntityDataSO` (đảm bảo căn cốt bẩm sinh là sự thật khách quan của nhân vật từ lúc chào đời, **chống save-scum tải lại ngay trước mặt NPC trắc nghiệm để đổi Linh căn**).
   - Đồng thời khởi tạo `martialCultivationJson.isSpiritRootRevealed = false`.
2. **Tương thích ngược khi Load Save cũ (`BLTD-DEC-111`):**
   - Nếu đọc một bản lưu lịch sử mà `martialCultivationJson == ""` (vắng mặt hoàn toàn), bộ giải mã mặc định gán runtime **`isSpiritRootRevealed = true`** để toàn bộ nhân vật cũ giữ nguyên hiển thị Linh căn và các công pháp đã học.
3. **Ràng buộc khi `isSpiritRootRevealed == false`:**
   - **Trên Giao diện (`PRES-001`, `PRES-002`):** Bảng Nhân vật ẩn toàn bộ danh sách hệ/trọng/tỷ trọng Linh căn, hiển thị dòng tự sự *"Căn cốt: Chưa khai mở (Cần tìm nơi trắc nghiệm tiên duyên)"*; nút Tu luyện Linh khí trên HUD tạm ẩn (`!unlockedHudFlags.Contains("hud_cultivation")`).
   - **Trong `MartialArtsRegistry.Evaluate`:** Bổ sung mã kiểm tra `MartialEligibilityReason.SpiritRootUnrevealed`. Mọi công pháp/pháp thuật yêu cầu cảm ứng linh khí hoặc thuộc tính (`Kind == CultivationMethod` hoặc `RootPolicy != None`) đều bị chặn học/trang bị cho tới khi `isSpiritRootRevealed == true`. Các võ học vũ khí sơ khởi và võ học `Võ Tu` (`RootPolicy == None`) hoạt động hoàn toàn bình thường.
   - **Trong Chiến đấu:** Đòn đánh thường của vũ khí phàm nhân và võ học `Võ Tu` mang `ElementType.Vo` (không nhân hệ số cộng hưởng Linh căn của người đánh).
4. **Sự kiện Khai mở tại `TL-17 · Trung Tâm Thành` (`SLICE-001/002`):**
   - Khi người chơi thực hiện sự kiện kiểm tra căn cốt tại `TL-17` (Trắc Linh Đài / Tán tu giám định hoặc kỳ ngộ tương đương), giao dịch nguyên tử cập nhật đồng thời: `isSpiritRootRevealed = true`, mở cờ `hud_cultivation` trong `uiProgressionJson`, ghi biên nhận sự kiện vào `worldEventStateJson` và ghi mục Ký sự hành trình.

#### B. Quy tắc `Vô Linh Căn` (`ElementType.Vo`) Trung Tính (`CONFIRMED` — `COS-005`, `CULT-001`, `WORLD-014`)
- **Kiểm toán mã nguồn hiện hữu (`EntityDataSO.cs:57` & `TuTienEnums.cs:100–117`):**
  - Trong `SynergyMath.GetElementalMultiplier`: `Counters(Vo, X)` và `Counters(X, Vo)` đều trả về `false`, hệ số trả về chính xác **`1.0f` (`±0%`)** — hoàn toàn khớp quy tắc trung tính!
  - **Điểm cần điều chỉnh nhỏ ở `R-08` trong `EntityDataSO.NormalizeRoots()` (`EntityDataSO.cs:57`):** Hiện tại điều kiện `if (spiritRoots.Contains(ElementType.Vo) && (spiritRoots.Count > 1 || race == RaceType.ConLai))` đang xóa `ElementType.Vo` nếu `race == RaceType.ConLai` và ép về `ElementType.Kim`. Theo `COS-005` và `CIV-001`, chỉ lọc bỏ `ElementType.Vo` khi nó bị trộn lỗi cùng các nguyên tố khác trong mảng đa căn (`spiritRoots.Count > 1`), còn đơn căn `[ElementType.Vo]` với `rootWeights = [1.0f]` là trạng thái hợp lệ cho mọi chủng tộc được phép mang Vô Linh Căn.
- **Quyền tu luyện của `Vô Linh Căn`:**
  1. Luyện **`Võ Tu`** đạt `100%` hiệu suất, không chịu bất kỳ rào cản nào.
  2. Vẫn luyện được **`Tu Sĩ`** thông qua các bộ Tâm pháp Dẫn Khí Vô Thuộc Tính (`ct_dan_khi_thuan_nguyen` — `RequiredRoots = []`, hấp thu linh khí thiên địa thuần túy không kén hệ, tốc độ cơ bản chuẩn không được thưởng cộng hưởng đơn hệ nhưng ổn định ở mọi vùng địa hình).
  3. Tại **Map Thiên Quan (`CULT-005`, `D-R06-03`)**: chịu đúng mức cơ bản (thử nghiệm cấu hình được bậc 2: **`20%`**, không được giảm nhẹ xuống `12%` nhờ khắc hệ Thiên Quan, nhưng cũng không bị nâng lên `28%` do bị Thiên Quan khắc hệ).
  4. Có thể chuyển hóa hoặc thức tỉnh thuộc tính đặc biệt về sau nếu gặp thiên tài địa bảo / biến cố cải tạo căn cốt (`WORLD-014`).

---

### 3.3. Schema Bí Tịch Nhiều Phần (`ma_*` / `ct_*`) & Liên kết `MasteryFoundation` (`CULT-003`, `CULT-004`)

#### A. Mô hình Dữ liệu Catalog cho Bí tịch Nhiều phần (`PROPOSED — Cấp B/D`, tuân `BLTD-DEC-100, 102`)
Mở rộng định nghĩa trong catalog dữ liệu võ học / công pháp (ánh xạ vào `MartialDefinition` của `MartialArtsRegistry.cs`):

```json
{
  "id": "ma_thanh_phong_kiem_p2",
  "displayName": "Thanh Phong Kiếm Pháp · Quyển Trung (Lưu Phong Thức)",
  "status": "PROPOSED",
  "kind": "MartialArt",
  "pathAffiliation": "MartialPath",
  "bookGroupId": "grp_ma_thanh_phong_kiem",
  "partIndex": 2,
  "totalParts": 3,
  "prerequisitePartId": "ma_thanh_phong_kiem_p1",
  "requiredPreviousMasteryTier": 2,
  "multiPartMode": "ComboChain",
  "comboStepOrder": 2,
  "comboWindowSeconds": 3.5,
  "allowedWeapons": ["Sword"],
  "rootPolicy": "None",
  "costType": "None",
  "costValue": 0,
  "castTime": 0.45,
  "cooldown": 6.0,
  "recommendedMartialRealmTier": 0,
  "recommendedDivineSenseDefense": 12,
  "allowForcedOverreachStudy": true,
  "overreachQiDeviationChance": 0.35
}
```

#### B. Quy tắc Vận hành Hai Chế độ Nhiều phần & Kết nối `MasteryFoundation` (`CULT-003`, `CULT-004`, `WORLD-013`)
1. **Điều kiện Lĩnh hội Tuần tự Bắt buộc (`CONFIRMED` nguyên tắc · `PROPOSED` ngưỡng):**
   - Để học chuẩn `partIndex = k` ($k > 1$): nhân vật **bắt buộc** đã học `prerequisitePartId` ($k - 1$) **VÀ** độ thành thạo thực hành của phần $k - 1$ trong `EntityDataSO.mastery.skills` phải đạt tối thiểu `requiredPreviousMasteryTier` (tra qua `MasteryMilestoneSchedule.TierFor(units)`, hiện có các bậc `0: 0`, `1: 25`, `2: 100`, `3: 300`, `4: 750` lần thi triển hợp lệ).
   - Nhờ đó, đầu game nhân vật có thể nhặt được trọn bộ tàn quyển quý trong động phủ (`SLICE-002` mẫu #3), hiểu ngay `Quyển Thượng` (`part 1`), nhưng phải thực sự mang chiêu đó ra chiến đấu rèn luyện đủ độ thuần thục mới lĩnh hội thông suốt `Quyển Trung` và `Quyển Hạ` (`CULT-004`).
   - **Cưỡng ép lĩnh hội vượt tầm (`WORLD-012`, `WORLD-013` — `PROPOSED — Cấp D`):** Nếu người chơi đã học phần $k-1$ nhưng chưa đủ bậc `Mastery` hoặc chưa đủ cảnh giới / `DivineSenseDefense` khuyến nghị đối với bí tịch bậc cao mà chủ động bấm lựa chọn *"Cưỡng ép tìm hiểu"* (có cảnh báo rõ nguy cơ loạn khí), hệ thống kiểm định xác suất phát sinh **`Tẩu Hỏa Nhập Ma` (`sts_tau_hoa_nhap_ma`)**. Học đúng trình tự chuẩn thì rủi ro luôn bằng **`0%`**.

2. **Hai Chế độ Tác động (`CONFIRMED` phân loại `CULT-003`):**
   - **Chế độ 1 — `CumulativeEffect` (Tích lũy hiệu lực — chuẩn cho Tâm pháp `ct_*` và Nội công `ma_passive_*`):**
     - Toàn bộ các phần đã học trong cùng `bookGroupId` gộp chung thành **1 thực thể hiệu ứng nội tại cấp cao nhất** đang kích hoạt (ví dụ `Dẫn Khí Quyết`: Phần 1 `+15%` tốc độ luyện hóa; học xong Phần 2 nâng thành `+32%` tốc độ luyện hóa + `+20 MaxMana`; học trọn 3 phần đạt `+55%` tốc độ luyện hóa + hiệu ứng hồi linh lực khi hạ địch). Không chiếm thêm ô tâm pháp phụ.
   - **Chế độ 2 — `ComboChain` (Chuỗi liên hoàn — chuẩn cho Võ học vũ khí `ma_*` và Pháp thuật liên kích):**
     - Cả bộ võ học `bookGroupId` chỉ gắn vào **1 ô kỹ năng chủ động** trên thanh kỹ năng của nhân vật.
     - Bộ điều phối tự động (`CombatManager.WeaponSkills.cs`) giữ biến trạng thái phiên `currentComboStep` (`1..unlockedMaxPart`) và `comboWindowRemaining`:
       - Lần kích hoạt đầu tiên thi triển `Thức 1` (`part 1`) → mở cửa sổ nối chiêu `comboWindowSeconds` (không tính thời gian bị đóng băng ngoài combat).
       - Nếu đến lượt ra chiêu kế tiếp trong cửa sổ đó và nhân vật đã lĩnh hội `part 2`, tự động tung nối tiếp `Thức 2` (sát thương/hiệu ứng cao hơn, ví dụ phá giáp hoặc đâm xuyên), rồi tới `Thức 3` (tuyệt kỹ kết chuỗi, sau đó mới vào `Cooldown` toàn chuỗi).
     - **Ghi nhận Thành thạo (`MasteryFoundation`):** Mỗi thức (`part 1`, `part 2`, `part 3`) khi phát chiêu thành công qua `MasteryExecutionReceipts` ghi nhận `+1 unit` vào đúng `skillId` của phần đó (1 lần phát chiêu = `+1 unit` dù trúng nhiều quái theo `04_SYSTEM_INTERACTION_MATRIX.md`; đòn bị hủy trước khi release không tính).

---

## 4. Trạng thái `Tâm Ma`, `Tẩu Hỏa Nhập Ma` và Thọ Nguyên Bước Ngoặt

### 4.1. Bảng Phân biệt Rạch ròi `Tâm Ma` (`sts_tam_ma`) vs `Tẩu Hỏa Nhập Ma` (`sts_tau_hoa_nhap_ma`)

> **Căn cứ pháp lý thiết kế (`CONFIRMED`):** `WORLD-011`, `WORLD-012`, `CULT-007` và quyết định hòa giải **`Q-R02-04`** (Owner chốt ngày `05/12/2026`: triển khai ngay cả 2 trạng thái trong Vertical Slice đầu tiên; tách biệt tuyệt đối phạm vi ảnh hưởng; bảo toàn qua Retry/Load theo `BLTD-DEC-021/022`). Các con số phần trăm cụ thể dưới đây gắn nhãn **`PROPOSED (Chờ duyệt Cấp D)`**.

| Tiêu chí đối chiếu | **`Tâm Ma` (`sts_tam_ma`)** | **`Tẩu Hỏa Nhập Ma` (`sts_tau_hoa_nhap_ma`)** |
| --- | --- | --- |
| **Bản chất quy luật (`WORLD-011/012`)** | Mâu thuẫn, rạn nứt hoặc dao động trong **tâm cảnh và ý thức** (không mặc định là tà ác). | **Mất kiểm soát linh khí / nội tức** trong kinh mạch và thức hải, dẫn tới loạn khí và rơi vào ảo cảnh. |
| **Nguồn khởi phát trong Slice (`PROPOSED` chi tiết kịch bản đồng bộ `R-06B/D`)** | 1. Chọn hành động phản bội lời hứa / nghịch đạo tâm dữ dội trong chuỗi kỳ ngộ (`krm_*`).<br>2. Thất bại liên tiếp `≥2` lần tại Map Thiên Quan hoặc trúng đòn chấn nhiếp tâm thần của Boss/cổ vật.<br>3. Đọc di thư/tà vật vượt ngưỡng `DivineSenseDefense`. | 1. Cưỡng ép học/lĩnh hội bí tịch vượt khả năng kiểm soát (`WORLD-013`).<br>2. Dùng đan dược cuồng bạo / linh vật xung khắc kinh mạch.<br>3. Cố tình cưỡng ép đột phá / vận công quá tải trong lúc đang mang **`sts_tam_ma`** chưa hóa giải (`WORLD-011 → WORLD-012`). |
| **Tác động lên `Thần Thức`** | **`CONFIRMED` có:** Giảm `DivineSenseAttack` (**`-25%` `PROPOSED`**), giảm `DivineSenseDefense` (**`-30%` `PROPOSED`**), phạt `DivineSenseResistancePercent` (**`-0.35` = nhận thêm `+35%` sát thương từ chiêu thức Thần Thức `PROPOSED`**). | Có thể kèm nhiễu loạn tinh thần nhẹ, nhưng trọng tâm nằm ở loạn khí thực chiến & ảo cảnh bên dưới. |
| **Ảo giác / Biến đổi UI & Hình ảnh (`R-07`)** | **`CONFIRMED` KHÔNG:** Giao diện, cảnh nền, màu sắc và âm nhạc giữ nguyên bình thường (`0` ảo giác). | **`CONFIRMED` CÓ (`Q-R02-04`):** Kích hoạt lớp phủ **Ảo cảnh Loạn Khí** trên toàn khung cảnh chiến đấu & viền HUD (vệt mực chu sa/hắc mặc loang viền, lệch sắc độ u ám, gợn sóng nhẹ an toàn thị giác theo chuẩn `R-07`, âm thanh chuyển sang tiết tấu căng thẳng theo `PRES-003`). |
| **Biến đổi Sức mạnh Quái vật** | **`CONFIRMED` KHÔNG:** Quái vật giữ nguyên `100%` chỉ số chuẩn của map. | **`CONFIRMED` CÓ (`Q-R02-04`):** Quái vật xuất hiện trong trạng thái loạn khí mạnh và hung hãn hơn (**`+35% MaxHP`, `+25% Attack` `PROPOSED`**; không tăng EXP hay tiền thưởng để chống trục lợi!). |
| **Tác động Tỷ lệ Đánh trúng (`Hit Rate`)** | **`CONFIRMED` KHÔNG:** Đòn vật lý và phép thuật giữ nguyên độ chính xác. | **`CONFIRMED` CÓ (`Q-R02-04`):** Khí huyết nghịch loạn làm giảm mạnh `HitRatePercent` của nhân vật chính (**`-30` điểm phần trăm `PROPOSED`**, ví dụ từ `80%` xuống `50%`). |
| **Tác động Tỷ lệ Rớt đồ (`Loot Drop Rate`)** | **`CONFIRMED` KHÔNG:** Tỷ lệ rơi nguyên liệu/trang bị giữ nguyên `100%`. | **`CONFIRMED` CÓ (`Q-R02-04`):** Tỷ lệ rớt đồ bị áp chế **gần như bằng `0`** (**nhân hệ số `× 0.02` với nguyên liệu thường và khóa `0%` rơi trang bị/bí tịch `PROPOSED`** trong `CombatLootRewards`). |
| **Hành vi khi Chết / Retry / Chuyển Map / Load Save (`DEC-021/022`)** | **Giữ nguyên trạng thái** trong `martialCultivationJson.mentalState`. Không thể tự sát Retry hay Load lại để xóa chùa. | **Giữ nguyên trạng thái** trong `martialCultivationJson.qiDeviationState`. Không thể Retry, đổi map hay thoát mở lại game để xóa chùa. |
| **Điều kiện Hóa giải (`PROPOSED — Cấp D`)** | 1. Dùng vật phẩm *Thanh Tâm Đan* / *Tịnh Hồn Hương* (`mat_*`) hoặc Pháp bảo trấn tâm.<br>2. Giải quyết nút thắt nhân quả trong kỳ ngộ tiếp nối.<br>3. Tĩnh tâm lữ hành không phạm thêm xung đột trong `900s` thời gian chơi chủ động tại vùng yên bình (`TL-17`). | 1. Dùng đan dược chuyên trị loạn khí (*Ngưng Khí Tán* / *Điều Tức Đan* mua hoặc luyện tại `TL-17`).<br>2. Nhờ Y quán / Tiền bối tại `TL-17` châm cứu đạo dẫn (trả phí Tiền phàm / Linh thạch).<br>3. Bật chế độ *Tĩnh Tọa Đạo Dẫn* (tạm khóa tốc độ tăng tu vi về `0` trong `300s` online để tự bình ổn kinh mạch — đảm bảo người chơi hết sạch tiền vẫn luôn có đường tự cứu không bị softlock!). |

*(Lưu ý mở khóa `Đạo Tâm` theo `CULT-007` & `SLICE-005`: Trong phạm vi Vertical Slice bậc `1 → 2`, các lựa chọn kỳ ngộ ngầm ghi nhận cờ dấu ấn `krm_*` vào `worldEventStateJson`, còn bảng giao diện `Đạo Tâm` bậc cao và nút `hud_dao_heart` giữ khóa ngoài Slice).*

---

### 4.2. Hợp đồng Thọ Nguyên Gắn Bước Ngoặt Hành Trình (`lifespanMilestoneState` — `CULT-006`)

1. **Bất biến Thiết kế (`CONFIRMED`):**
   - Thọ nguyên (`currentAgeYears` / `maxLifespanYears`) **tuyệt đối không tiêu hao** theo `Time.deltaTime`, `Time.realtimeSinceStartup`, chu kỳ Ngày/Đêm `WorldClimate`, số wave đã đánh, số lần chuyển map thường, thời gian chế tạo hay thời gian tắt máy ngoại tuyến (`0` nguy cơ chết già khi treo máy AFK).
   - Chỉ có hai nguồn làm thay đổi trạng thái thọ nguyên:
     - **Đột phá Đại cảnh giới thành công:** tăng giới hạn thọ nguyên tối đa (`maxLifespanYears`, ví dụ đề xuất `PROPOSED — Cấp D`: Phàm nhân / Luyện Khí / Tôi Thể `85–100` năm; đột phá lên `Trúc Cơ` hoặc `Thông Mạch` tăng lên `180–200` năm; nếu Song Tu đạt bậc 2 cả hai đường lấy `max` cộng thưởng căn cơ khí huyết nhẹ `+20` năm).
     - **Biến cố Bước ngoặt Chính tuyến / Đại kỳ ngộ có đánh dấu rõ:** cộng số năm trôi qua của chặng đời (`deltaAgeYears > 0`) hoặc tiêu hao/bổ sung thọ nguyên do đại cơ duyên/cấm thuật (`deltaMaxLifespanYears`), chỉ thực thi khi có mã biên nhận `milestoneReceiptId` hợp lệ đã được duyệt Cấp D.

2. **Hợp đồng Idempotency Thuần C# (`PROPOSED — Cấp B`):**
   - Cấu trúc `LifespanMilestoneStateDto`:
     - `currentAgeYears` (`int`, mặc định khởi tạo `16..20` theo biến thiên xuất thân `PROTAG-001`).
     - `maxLifespanYears` (`int`, mặc định khởi tạo `90`, luôn kiểm tra `currentAgeYears < maxLifespanYears` trong Slice).
     - `appliedMilestoneReceipts` (`List<string>` chứa các `receiptId` bất biến như `"ms_age_prologue_tl16"`, `"ms_lifespan_breakthrough_ts_02"`).
   - Nếu `appliedMilestoneReceipts.Contains(receiptId)` đã đúng, lệnh áp dụng trả về `AlreadyApplied` mà không cộng lặp lần hai khi Load hoặc hội tụ nhánh cốt truyện (`04_SYSTEM_INTERACTION_MATRIX.md`).

---

## 5. Map Thiên Quan Độc Chiến & Mô hình Toán học Lũy Tiến Phạt (`CULT-005`, `Q-R02-01`)

### 5.1. Tách Map Thiên Quan theo Đường Đột Phá & Cưỡng chế Độc Chiến (`Solo Lock`)

1. **Hai Phiên Phụ bản Thiên Quan Độc lập ở Bậc 2 (`CONFIRMED` — `CULT-005`, `Q-R02-03`, `SLICE-001`):**
   - Map Thiên Quan không phải là một node farm thường thứ 134 nằm cố định để đi dạo, mà là **phiên phụ bản khảo nghiệm đặc biệt** mở ra khi nhân vật đạt `Viên Mãn` (`Thresholds[3]`) của đường tương ứng (trong Slice gắn trải nghiệm dẫn dắt với vùng linh mạch / đá cổ `TL-19 · Thạch Lâm Sơn Cốc` hoặc kích hoạt từ giao diện Đột phá khi đã hội đủ điều kiện):
     - **Đường `Tu Sĩ` (`Luyện Khí Viên Mãn → Trúc Cơ`):** vào **`Map Thiên Quan Trúc Cơ`** (`gate_ts_02_truc_co`) — khảo nghiệm phá phong ấn thiên môn dưới linh áp Ngũ hành / Hỗn nguyên và thiên lôi giáng định kỳ.
     - **Đường `Võ Tu` (`Tôi Thể Viên Mãn → Thông Mạch`):** vào **`Map Thiên Quan Thông Mạch`** (`gate_vt_02_thong_mach`) — khảo nghiệm phá huyết mạch thạch môn dưới trọng áp vạn cân và xung chấn nội tức.
   - Khi nhân vật **Song Tu**, hai cổng này có `gateId`, cấu hình Boss/Phong ấn, loại vật phẩm khắc chế gợi ý và bộ đếm thua liên tiếp (`immortalConsecutiveFailures` vs `martialConsecutiveFailures`) **tách rời hoàn toàn**.

2. **Cơ chế Cưỡng chế Độc Chiến 1 Mình (`Solo Lock`) & Khóa Thay Trang Bị (`D-R06-07`) (`CONFIRMED` yêu cầu, `PROPOSED — Cấp B` tích hợp runtime):**
   - Trong `CombatManager.HeavenlyGate.cs:89` (`@ 64014d4`), `BeginHeavenlyGate` yêu cầu cứng `heroStates.Count == 1`.
   - Khi tổ đội đang có đồng đội ở `slot 2` và/hoặc `slot 3` (`companionRosterJson`):
     - Trước khi gọi `BeginHeavenlyGate`, tầng điều phối đặt cờ phiên `isSoloHeavenlyGateSession = true`, thu hồi tạm thời các actor phụ khỏi `CombatManager.heroStates` (chỉ giữ duy nhất `primaryHeroState`), hiển thị thông báo ngắn tự nhiên *"Thiên Quan khảo nghiệm căn cơ cá nhân, đồng hành dừng bước ngoài cửa quan"*.
     - **Bất biến an toàn dữ liệu:** Dữ liệu của đồng đội trong `companionRosterJson` (cảnh giới, trang bị đang mượn `loanedEquipmentInstanceIds`, thiện cảm) được **giữ nguyên 100%, không tháo đồ, không sửa JSON đồng đội**.
     - Ngay khi thoát khỏi phiên Thiên Quan (Thắng, Thua, hoặc khôi phục sau Crash về map thường), `HeroFormation` tự động dựng lại actor `slot 2 / slot 3` từ `companionRosterJson`.
   - **Khóa thay trang bị trong phiên chiến đấu Thiên Quan độc chiến (`D-R06-07` — `CONFIRMED`):** Khi `isSoloHeavenlyGateSession == true` hoặc `tribulationJson.outcome == "Active"`, **khóa hoàn toàn thao tác mặc / tháo / đổi trang bị** (kể cả qua `InventoryPanelUI` và API runtime) cũng như thao tác thay đổi đội hình, chỉ cho phép sử dụng vật phẩm/pháp bảo `QuickUse` đã mang theo trước khi nhập quan. Khi phiên Thiên Quan kết thúc về map thường mới mở khóa lại thay trang bị bình thường.

---

### 5.2. Mô hình `Base Debuff` Thiên Quan Bậc 2 (`D-R06-03`), Vật phẩm Khắc chế & Cửa sổ Gợi ý Hai Lớp (`CULT-005`, `ECON-002`, `PRES-002`)

1. **Khung Quy tắc (`CONFIRMED` — `D-R06-03`) & Thông số Thử nghiệm Cấu hình được (`PROVISIONAL_BENCHMARK`):**
   - Toàn bộ con số áp chế và mức giảm trừ dưới đây là **thông số thử nghiệm cấu hình được** (`PROVISIONAL_BENCHMARK` lưu trong `HeavenlyGateConfiguration` / `CultivationBalance`, **không đóng cứng trong mã nguồn**), phục vụ cân bằng Thiên Quan bậc 2 (`Trúc Cơ` / `Thông Mạch`) và có thể tinh chỉnh qua Config sau playtest.
   - **Mức áp chế theo tương tác Linh căn $B_{\text{element}}(\text{Hero}, E_{\text{gate}})$ (`PROVISIONAL_BENCHMARK` cho Thiên Quan bậc 2):**
     - **Mức cơ bản (`base`):** **`20%`** (`0.20`) — áp dụng cho **cả `Vô Linh Căn` (`ElementType.Vo`)**, trường hợp trung tính/đồng hệ không khắc, và `Map Thiên Quan Thông Mạch` của `Võ Tu` ($E_{\text{gate}} = \text{Vo}$).
     - **Hệ thuận** ($R_i$ khắc $E_{\text{gate}}$, ví dụ Thủy gặp Thiên Quan Hỏa): **`12%`** (`0.12`) — giảm nhẹ áp lực nhưng **không bao giờ miễn nhiễm về `0`**.
     - **Hệ bất lợi** ($E_{\text{gate}}$ khắc $R_i$, ví dụ Mộc gặp Thiên Quan Hỏa): **`28%`** (`0.28`).
     - Với nhân vật đa Linh căn có tỷ trọng $w_i$ ($\sum w_i = 1$): $B_{\text{element}} = \sum\limits_{i=1}^{n} w_i \cdot b(R_i, E_{\text{gate}})$, trong đó $b \in \{0.12,\ 0.20,\ 0.28\}$.

2. **Giảm trừ Áp chế nhờ Vật phẩm Khắc chế & Pháp bảo Lượt dùng (`D-R06-03` — `PROVISIONAL_BENCHMARK` cấu hình được):**
   - Khi người chơi gắn sẵn đan dược hộ mạch / phù lục khắc chế (`mat_*`) hoặc Pháp bảo hộ thân giới hạn lượt dùng (`art_*`, ví dụ *Tị Lôi Mộc Bài — 3 lượt dùng*, *Hộ Tâm Đồng Kính — 2 lượt dùng*) trong thanh `QuickUse` / ô Pháp bảo:
   - Mỗi vật phẩm/pháp bảo khắc chế phù hợp **trừ thẳng `8–12 điểm phần trăm`** vào áp chế (**không dùng công thức giảm theo tỷ lệ nhân**, ví dụ từ `20% → 8%..12%`, hoặc từ `28% → 16%..20%`), và bị chặn bởi **sàn tối thiểu `5%`** (`MinEffectiveDebuffFloor = 0.05` cấu hình được):

     $$B_{\text{effective}} = \max\Big(B_{\text{floor}},\ B_{\text{element}} - \sum \Delta p_{\text{item}}\Big), \qquad B_{\text{floor}} = 0.05\ (5\%)\ \text{và}\ \Delta p_{\text{item}} \in [0.08,\ 0.12]\ \text{(PROVISIONAL\_BENCHMARK)}$$

   - **Không bắt buộc phải có vật phẩm mới được bấm khiêu chiến (`CONFIRMED` — `D-R06-03`):** Người chơi luôn được phép vào thẳng Thiên Quan ở mức áp chế $B_{\text{element}}$ mà không bị khóa nút nhập quan nếu chưa mang vật phẩm khắc chế. Cơ chế này bảo đảm tiêu chí nghiệm thu số `(1)` của **`SLICE-005`**: cả `Võ Tu`, `Tu Sĩ` (kể cả Song Tu) và `Vô Linh Căn` đều có lộ trình chuẩn bị vật phẩm hợp lý tại cụm `TL-14 / TL-17 / TL-19` để vượt Thiên Quan bậc 2.

3. **Cửa sổ Nhắc nhở Gợi ý Không Ép buộc Trước Khi Vào (`CULT-005`, `PRES-002` — đồng bộ `R-07`):**
   - Thay thế hoàn toàn các dòng số thô kiểu dev trên `UIManager.Tribulation.cs` cũ (`Issue #429`) bằng hộp thoại 2 lớp:
     - **Lớp 1 (Ngôn từ tu tiên tự nhiên):** Nêu rõ tính chất độc chiến + khóa đổi trang bị trong trận, cảm nhận uy áp của Thiên Quan đối với căn cốt hiện tại (*"Thiên lôi mang hỏa ý bức người, căn cốt Mộc hệ dễ bị thiêu đốt kinh mạch"* hoặc *"Uy áp thiên môn trầm ổn, căn cốt trung tính chịu áp lực vừa phải"*), và gợi ý nhẹ nếu hành trang/ô dùng nhanh chưa gắn đan dược hay pháp bảo hộ thân. Luôn cho phép bấm **「Độc thân nhập quan」** ngay cả khi không mang vật phẩm khắc chế.
     - **Lớp 2 (Tooltip / Chi tiết mở rộng):** Hiển thị số làm tròn sạch (`Áp chế thiên uy: -20%`, `Giảm trừ từ bảo vật mang theo: -10 điểm % → còn -10% (sàn tối thiểu 5%)`, `Tổn thất tu vi nếu thất bại lần này: 30% chặng Hậu Kỳ — không rơi đại cảnh giới`).

---

### 5.3. Công thức Toán học Chính xác cho Phạt Thất bại Lũy tiến `Q-R02-01` (`CONFIRMED` quy tắc & dãy số)

#### A. Dãy Hệ số Phạt Lũy tiến theo Số Lần Thua Liên tiếp cùng Mốc
Gọi $c \in \{0, 1, 2, \dots\}$ là số lần đã thua liên tiếp trước đó tại **cùng một mốc Thiên Quan của cùng con đường** (`consecutiveFailures` trước khi vào trận). Khi thất bại ở lượt thử hiện tại, số lần thua liên tiếp mới là $k = c + 1 \ge 1$.
Theo quyết định chính thức **`Q-R02-01`** của Chủ dự án (`05/12/2026`):
- Lần thua thứ 1 ($k = 1$): trừ **`30%`** khoảng tu vi của tiểu cảnh giới hiện tại.
- Nếu tiếp tục thua liên tiếp ở cùng mốc ($k \ge 2$), mỗi lần sau cộng thêm **`+50%` của mức phạt ở lần liền trước** (tức nhân `1.5x`), chạm trần tối đa **`100%`**:

$$p(k) = \min\Big(1.00,\ 0.30 \times 1.5^{\,k - 1}\Big) = \begin{cases} 0.300 & (k = 1:\ 30\%) \\ 0.450 & (k = 2:\ 45\%) \\ 0.675 & (k = 3:\ 67.5\%) \\ 1.000 & (k \ge 4:\ \text{trần } 100\%) \end{cases}$$

#### B. Ánh xạ Chính xác lên Cấu trúc Ngưỡng Tiểu Cảnh Giới & Sàn Trần Cứng (`BLTD-DEC-054` + `Q-R02-01`)

Đối chiếu trực tiếp `CultivationRealmEvaluator.Evaluate` (`Assets/Script/CultivationModel.cs:109`) và `HeavenlyGatePenalty.Loss` (`Assets/Script/HeavenlyGatePenalty.cs:14`) tại `64014d4`:
- Mỗi đại cảnh giới có mảng 4 ngưỡng mốc `Thresholds = [T_0, T_1, T_2, T_3]` với $0 = T_0 < T_1 < T_2 < T_3$:
  - `Sơ Kỳ` (`stage = 0`): $[T_0, T_1)$, độ rộng $\Delta_0 = T_1 - T_0$.
  - `Trung Kỳ` (`stage = 1`): $[T_1, T_2)$, độ rộng $\Delta_1 = T_2 - T_1$.
  - `Hậu Kỳ` (`stage = 2`): $[T_2, T_3)$, độ rộng $\Delta_2 = T_3 - T_2$.
  - `Viên Mãn / Đỉnh Bình Cảnh` (`stage = 3`): $F = T_3$ (ngưỡng bắt buộc `CanAttemptBreakthrough() == None` để mở Thiên Quan đại cảnh giới).
- Chặng tích lũy tiểu cảnh giới sát trước điểm bình cảnh có độ rộng chính xác là:
  $$\Delta_{\text{span}} = T_3 - T_2$$
- **Lượng tu vi yêu cầu trừ ở lần thua liên tiếp thứ $k$:**
  $$L_{\text{requested}}(k) = p(k) \times \Delta_{\text{span}} = \min\big(1.00,\ 0.30 \times 1.5^{\,k - 1}\big) \times (T_3 - T_2)$$

- **Quy tắc tính lùi qua ranh giới tiểu cảnh giới & Cắt trần cứng toàn cục (`Q-R02-01` thay thế `DEC-055`):**
  1. **Sửa hằng số trần tụt tiểu cảnh giới trong `HeavenlyGatePenalty.cs:12`:**
     - Mã cũ tại `64014d4`: `MaxMinorStageDropForCombatTier(combatTier) => combatTier < 2 ? 1 : 2;` *(từng cho Kim Đan+ tụt 2 tiểu cảnh giới)*.
     - **Hợp đồng mới bắt buộc theo `Q-R02-01`:** `MaxMinorStageDrop = 1` cho **mọi `combatTier` (`0..9`)**!
  2. **Công thức tổng quát an toàn tuyệt đối cho mọi điểm căn cơ $F \in [T_0, T_3]$ thuộc bậc tiểu cảnh giới $s \in \{0, 1, 2, 3\}$:**
     - Gọi bậc tiểu cảnh giới hiện tại là $s$ (tại đỉnh bình cảnh đại cảnh giới: $F = T_3 \implies s = 3$; nếu sau này có kỳ ngộ/tiểu quan khảo nghiệm ở tiểu cảnh giới $s \in \{1, 2\}$ với lượng căn cơ hiện tại $F \in [T_s, T_{s+1}]$ và độ rộng chặng hiện tại $\Delta_{\text{cur}} = T_{\min(3, s)} - T_{\max(0, s-1)}$):
     - Sàn cứng không bao giờ được xuyên thủng (vừa khóa **tối đa lùi `1` tiểu cảnh giới**, vừa khóa **`BLTD-DEC-054` không bao giờ hạ đại cảnh giới**):
       $$F_{\text{floor}}(s) = T_{\max(0,\ s - 1)} \ge T_0 = 0$$
     - Khi trừ lùi từ $F$: nếu $F - L_{\text{requested}}(k)$ đi qua ranh giới tiểu cảnh giới hiện tại, giá trị sau phạt được cắt cứng tại $F_{\text{floor}}(s)$:
       $$F_{\text{after}}(k) = \max\Big(F_{\text{floor}}(s),\ F - L_{\text{requested}}(k)\Big), \qquad \text{ActualLoss}(k) = F - F_{\text{after}}(k)$$

#### C. Bảng Kiểm chứng Số Học Cụ thể tại Bình cảnh `Luyện Khí / Tôi Thể Viên Mãn` (`Thresholds = [0, 900, 2100, 3600]`, $\Delta_{\text{span}} = 1500$, $F_{\text{floor}} = 2100$)

*(Giả định giữa mỗi lần thử, người chơi đã đi luyện hóa đầy lại từ $F_{\text{after}}$ lên `3600` để đủ điều kiện bấm vào Thiên Quan lần kế tiếp):*

| Lần thua liên tiếp ($k$) | Tỷ lệ phạt $p(k)$ | Căn cơ trước trận ($F$) | Lượng trừ $L_{\text{requested}}(k)$ | Căn cơ còn lại ($F_{\text{after}}$) | Tiểu cảnh giới sau khi thua | Lượng cần farm lại để thử lần kế |
| :---: | :---: | :---: | :---: | :---: | --- | :---: |
| **Lần 1** ($k=1$) | **`30.0%`** | `3600.0` *(Viên Mãn)* | `450.0` | **`3150.0`** | `Hậu Kỳ` *(còn 70% chặng Hậu Kỳ)* | `+450.0` |
| **Lần 2** ($k=2$) | **`45.0%`** | `3600.0` *(Viên Mãn)* | `675.0` | **`2925.0`** | `Hậu Kỳ` *(còn 55% chặng Hậu Kỳ)* | `+675.0` |
| **Lần 3** ($k=3$) | **`67.5%`** | `3600.0` *(Viên Mãn)* | `1012.5` | **`2587.5`** | `Hậu Kỳ` *(còn 32.5% chặng Hậu Kỳ)* | `+1012.5` |
| **Lần 4** ($k=4$) | **`100.0%`** *(chạm trần)* | `3600.0` *(Viên Mãn)* | `1500.0` | **`2100.0`** | `Đầu Hậu Kỳ` *(tụt tròn 1 tiểu cảnh giới từ Viên Mãn về đáy Hậu Kỳ; **cấm tụt xuống Trung Kỳ `< 2100`**)* | `+1500.0` |
| **Lần 5+** ($k \ge 5$) | **`100.0%`** *(giữ trần)* | `3600.0` *(Viên Mãn)* | `1500.0` | **`2100.0`** | `Đầu Hậu Kỳ` *(cắt trần cứng tại `T[2] = 2100`)* | `+1500.0` |

#### D. Hậu quả Đi kèm & Điều kiện Reset Bộ đếm (`CONFIRMED`)
1. **Khi Thất bại (`outcome == "Failure"`):**
   - Tăng `consecutiveFailures` của đúng đường vừa thử lên `c + 1`.
   - Áp trạng thái suy yếu tạm thời `sts_thien_quan_suy_yeu` thông qua `TribulationPenaltyDebuff` (giảm tốc độ luyện hóa căn cơ và giảm chỉ số chiến đấu — công kích, máu tối đa, linh lực tối đa; **chỉ đếm ngược theo thời gian chơi trực tuyến `active_online_time`**, không tự trôi khi tắt game hay pause, không xóa khi Retry/Load theo `BLTD-DEC-021, 056, 057`).
2. **Khi Thành công (`outcome == "Success"`):**
   - Chuyển `actualRealmId` của đường vừa vượt lên đại cảnh giới kế tiếp (`realm_ts_02_truc_co` hoặc `realm_vt_02_thong_mach`) với `foundation = 0` (`Sơ Kỳ` của đại cảnh giới mới).
   - **Reset `consecutiveFailures = 0`** cho đường đó, xóa `TribulationPenaltyDebuff` cũ (nếu còn), cập nhật mốc thọ nguyên bước ngoặt (`CULT-006`) và giải phóng `experienceJson.reserve` theo quy tắc Mục `2.2.C`.

---

## 6. Kiến trúc Save/Load, Tương thích Ngược & Ma trận Giao dịch Chống Nhân Đôi Toàn Cục

### 6.1. Nguyên tắc Bảo toàn Kiến trúc `SaveManager` & `FutureVersionGuard` (`BLTD-DEC-087, 111`)

1. **Giữ nguyên 100% Khung Lưu trữ Cốt lõi (`@ 64014d4`):**
   - Ba slot duy nhất trong `persistentDataPath/Saves/`: `AutoSave.json`, `ManualSave1.json`, `ManualSave2.json`.
   - `New Game` và `Reset` chỉ xóa `AutoSave.json` (+ `.tmp`), **tuyệt đối không chạm `ManualSave1.json` và `ManualSave2.json`** (`SaveManager.ResetAutoSave()`).
   - `Continue` chỉ đọc từ `AutoSave.json` (`BLTD-DEC-003, 012`).
   - Ghi tệp nguyên tử qua tệp tạm `.tmp` + `FileStream.Flush(true)` + `CultivationMigrationTransaction.ReplaceExpected` đối chiếu mã băm SHA-256.
   - **Không tạo một biến `rootSaveVersion` tổng** để ép xóa hay migrate toàn file; giữ nguyên toàn bộ các trường lịch sử (`originStory` v3, `cultivationJson`, `tribulationJson`, `storageJson`, `storyProgressJson`, `experienceJson`, `gold`).

2. **Quy ước Bắt buộc cho Toàn bộ 6 Component JSON Mới (`SHARED_CANONICAL_CONTRACT.md` §4 — `PROPOSED — Cấp B/D`):**
   Trên `EntityDataSO`, khai báo thêm đúng 6 trường `string` khởi tạo mặc định bằng chuỗi rỗng `""`:
   ```csharp
   public string martialCultivationJson = "";
   public string worldEventStateJson = "";
   public string companionRosterJson = "";
   public string economyCraftingJson = "";
   public string offlineSessionLedgerJson = "";
   public string uiProgressionJson = "";
   ```
   Mỗi component phải thực thi đầy đủ **4 chốt chặn an toàn** trong `SaveManager`:
   - **Chốt 1 — Clear Before Overwrite (`TryLoadSnapshot`):** Trước khi gọi `JsonUtility.FromJsonOverwrite(jsonData, candidate)`, bắt buộc gán cả 6 chuỗi về `""` trên `candidate` để bản lưu cũ (`0.0.50..0.1.7`) không bao giờ kế thừa dữ liệu mẫu trên ScriptableObject template.
   - **Chốt 2 — Legacy Empty Compatibility:** Khi trường vắng mặt trong JSON gốc hoặc mang giá trị `""`, bộ đọc coi là trạng thái mặc định tương thích ngược của bản lưu cũ (ví dụ `isSpiritRootRevealed = true`, quy đổi một chiều `gold` cũ vào quỹ tiền mới khi khởi tạo lần đầu nếu cần mà không xóa trường `gold` lịch sử, **và việc chỉ đọc/xem preview slot cũ không bao giờ tự động ghi đè lại file slot cũ**).
   - **Chốt 3 — Load-time `FutureVersionGuard` & Strict Boundary Validation:** Dùng `CultivationSaveJson.TryObject` kiểm tra biên JSON trước `FromJsonOverwrite`: bắt buộc có số nguyên `"version"`; nếu `version < 1` hoặc `version > SupportedVersion` (bản lưu sinh ra từ bản game mới hơn trong tương lai), lập tức trả về `false` (`UnsupportedFutureVersion`) **trước khi chạm vào `runtimeHeroData`**.
   - **Chốt 4 — Write-time Overwrite Protection & Non-Erasure (`WriteToFile`):** Trước khi ghi đè lên một `finalPath` đang tồn tại:
     - Đọc thăm dò cả 6 component của tệp đích trên đĩa; nếu tệp đích chứa bất kỳ component nào có `version > SupportedVersion`, **từ chối ghi đè (`return false`)** để không phá hủy bản lưu tương lai.
     - Nếu tệp đích đã có một component hợp lệ khác rỗng (`existing != ""`) mà dữ liệu định ghi vào lại làm rỗng mất component đó (`incoming == ""` ngoài thao tác `ResetAutoSave`), **từ chối ghi đè** (giống chốt bảo vệ `cultivationJson` tại `SaveManager.cs:688`).

---

### 6.2. Đặc tả Schema JSON Chi tiết của 6 Component & Mở rộng `cultivationJson` / `tribulationJson`

#### 1. Mở rộng tương thích cho Đường `Tu Sĩ` (`cultivationJson` & `tribulationJson` — `R-06A` sở hữu)
- **`cultivationJson` (`CultivationComponentDto`):** Giữ nguyên `version = 1` cho các trường hiện hành (`actualRealmId`, `foundation`, `unrefinedQi`, `spiritualEnergy`, `injury`, `bloodCharges`, `settledTransactions`...) để không phá toàn bộ fixture `CultivationPersistence.cs`; bổ sung trường tùy chọn hoặc nâng `version = 2` (đọc tương thích ngược `version = 1` với giá trị mặc định `immortalConsecutiveGateFailures = 0`, `isImmortalPathUnlocked = true` trên save cũ có sẵn `cultivationJson`).
- **`tribulationJson` (`TribulationSaveReceipt` nâng lên `version = 4`, giữ đọc trọn vẹn `v1, v2, v3`):**
  - Kế thừa toàn bộ trường của `v3` (`TribulationSaveTransaction.cs`).
  - Bổ sung ở `v4`:
    - `pathKind` (`"Immortal" | "Martial"` — mặc định `"Immortal"` khi đọc `v1..v3`).
    - `consecutiveFailureIndex` (`int >= 0`: chỉ số $k$ áp vào `Q-R02-01`).
    - `gateElement` (`string`: `"Kim" | "Moc" | "Thuy" | "Hoa" | "Tho" | "Vo"`).
    - `effectiveEnvDebuffRatio` (`double >= 0`).
    - `consumedArtifactChargesJson` (`string`: danh sách `[{ instanceId, chargesSpent, depleted }]` tiêu hao trong phiên Thiên Quan đang chạy để commit nguyên tử lúc kết thúc).

#### 2. `martialCultivationJson` (`version = 1` — `R-06A` sở hữu hoàn toàn schema, `PROPOSED — Cấp D`)

```json
{
  "version": 1,
  "ownerId": "a1b2c3d4e5f6478980123456789abcde",
  "isSpiritRootRevealed": false,
  "isMartialPathUnlocked": true,
  "actualMartialRealmId": "realm_vt_01_toi_the",
  "martialRealmRevision": 1,
  "martialFoundation": 1420.5,
  "martialReserve": 35.0,
  "martialConsecutiveGateFailures": 0,
  "activeMartialTribulationJson": "",
  "mentalState": {
    "hasHeartDemon": false,
    "severity": 0.0,
    "sourceReceiptId": "",
    "calmOnlineSecondsAccumulated": 0.0
  },
  "qiDeviationState": {
    "hasQiDeviation": false,
    "stage": 0,
    "remainingMeditationCureSeconds": 0.0,
    "hitRatePenalty": 0.0,
    "lootMultiplier": 1.0,
    "enemyHpMultiplier": 1.0,
    "enemyAttackMultiplier": 1.0,
    "sourceReceiptId": ""
  },
  "lifespanMilestoneState": {
    "currentAgeYears": 17,
    "maxLifespanYears": 90,
    "appliedMilestoneReceipts": ["ms_origin_tl16_init"]
  },
  "multiPartManuals": [
    {
      "bookGroupId": "grp_ma_thanh_phong_kiem",
      "unlockedPartIds": ["ma_thanh_phong_kiem_p1", "ma_thanh_phong_kiem_p2"],
      "overreachLearnedPartIds": []
    }
  ]
}
```

#### 3. `offlineSessionLedgerJson` (`version = 1` — `R-06A` chủ trì giao dịch lưu, `R-06B` & `R-06C` dùng chung mốc thời gian, `PROPOSED — Cấp D`)

```json
{
  "version": 1,
  "timelineId": "9f8e7d6c5b4a432190fedcba87654321",
  "monotonicSaveSeq": 42,
  "lastValidSaveUtcTicks": 639321600000000000,
  "maxObservedUtcTicks": 639321600000000000,
  "lastClearedMapId": "TL-16",
  "lastClaimedSessionNonce": "d4e5f6a7b8c94123890123456789abcd",
  "lastClaimedFromSaveSeq": 41,
  "totalClaimedOfflineSecondsLifetime": 14400
}
```
- **Quy tắc bất biến của `lastClearedMapId` (`JOUR-003`, `D-R06-01` — `CONFIRMED`):** Chỉ cập nhật khi người chơi hoàn tất clear một map hợp lệ (`worldMapCleared`), **tuyệt đối không bao giờ gán bằng `worldMapId` đang đứng** nếu map đó chưa clear! Nếu `lastClearedMapId == ""` (mới vào `TL-16`, chưa clear map nào), mức thưởng tiền và tu vi offline bằng **`0`** (vẫn cho phép khấu trừ thời gian chế tạo nếu có theo mốc thời gian hợp lệ).
- **Khóa Cấu hình Trần Tích lũy Offline (`D-R06-01` — `PROVISIONAL_BENCHMARK` cấu hình được):**
  - Thời gian vắng mặt tối thiểu để kích hoạt bảng nhận thưởng ngoại tuyến: `60 giây` (khớp `OfflineCultivationSummaryModel.MinimumNotableElapsedSeconds`).
  - Khóa `MaxOfflineRewardCapSeconds = 43.200` (`12 giờ`) vào **cấu hình cân bằng** (`CultivationBalance` / config asset, không đóng cứng rải rác trong logic UI/Save). Cả thưởng tiền + tu vi cơ bản lẫn lượng thời gian khấu trừ vào `timedCraftJobs[]` đều dùng chung chính xác một biến `effectiveOfflineSeconds = clamp(rawOfflineSeconds, 0, MaxOfflineRewardCapSeconds)`.

#### 4. `uiProgressionJson` (`version = 1` — `R-07` sở hữu danh sách cờ hiển thị, `R-06A` lưu trữ, `PROPOSED — Cấp B`)

```json
{
  "version": 1,
  "unlockedHudFlags": [
    "hud_bag",
    "hud_map",
    "hud_chronicle"
  ],
  "acknowledgedUnlockAnimations": [
    "hud_bag",
    "hud_map",
    "hud_chronicle"
  ],
  "twoLayerDetailPreference": 0
}
```
- Danh sách 8 cờ chuẩn bất biến theo `SHARED_CANONICAL_CONTRACT.md` §4.6 (`PRES-001`): `hud_bag`, `hud_map`, `hud_chronicle`, `hud_cultivation`, `hud_craft`, `hud_rumor_intel`, `hud_party`, `hud_dao_heart`.

#### 5. Hợp đồng Đầu nối Nguyên tử (Atomic Connector Contract) với 3 Component của `R-06B` & `R-06C`
Để không xâm phạm quyền đặc tả chi tiết của `R-06B` và `R-06C` nhưng bảo đảm `SaveManager` kiểm chứng nguyên tử xuyên suốt:

| Component | Đơn vị sở hữu Schema chi tiết | Các trường Đầu nối Bắt buộc `SaveManager` (`R-06A`) Kiểm tra & Khóa Giao dịch |
| --- | :---: | --- |
| **`worldEventStateJson`** | **`R-06B`** | `int version >= 1` (`FutureVersionGuard`); khi tắt game (`offlineSessionLedgerJson`), đồng hồ `WorldEventClock` **không cộng bất kỳ giây nào** (`WORLD-038`); các biên nhận mở Linh căn (`TL-17`), phát sinh/hóa giải `sts_tam_ma` và bước ngoặt `lifespanMilestoneState` được ghi cùng một lần `SaveManager.TryCommitChange`. |
| **`companionRosterJson`** | **`R-06B`** *(đồng bộ `R-06A/C`)* | `int version >= 1` (`FutureVersionGuard`); mỗi đồng đội trong `activePartySlots` (`partySlotIndex = 2`, `3`) lưu tường minh mảng `loanedEquipmentInstanceIds[]` (tham chiếu `EntityDataSO.equipmentItems`) và `loanedArtifactInstanceIds[]` (tham chiếu `economyCraftingJson.chargeArtifacts`); thêm mảng `reclaimedGearEscrow[]` (ngăn giữ đồ tràn túi khi thu hồi chia tay) và tuân thủ `partyDeploymentLockedForHeavenlyGate` (`Solo Lock`) khi vào Map Thiên Quan. |
| **`economyCraftingJson`** | **`R-06C`** *(đồng bộ `R-06A`)* | `int version >= 1` (`FutureVersionGuard`); hai quỹ nguyên tử `long totalCopperCoins >= 0` và `long totalLowSpiritStones >= 0` (chuyển đổi 1 lần an toàn từ `EntityDataSO.gold` mà không ghi đè hoặc xóa trường `gold` cũ); mảng `timedCraftJobs[]` (`jobId`, `remainingSeconds`, `status: "InProgress" \| "ReadyToClaim"`, `rolledOutcome`); mảng `chargeArtifacts[]` (`instanceId`, `artifactId`, `remainingCharges`, `maxCharges`, `depletionPolicy: "DisableUntilRepair" \| "DestroyPermanently"`, `isDisabled`). |

#### 6. Hợp đồng Thực thi Save `P1/P2` (`Next Action D`): Kiểm kê Nguồn ghi `EntityDataSO.gold`, Bảng Enum ID `64014d4` & Chiến lược Chia nhỏ PR (`PROPOSED — Cấp B`)

1. **Bảng Đối chiếu Nguồn Ghi / Đọc `EntityDataSO.gold` tại `64014d4` & Quy tắc Migration (`D-R06-06`):**
   - Trong `64014d4`, trường `EntityDataSO.gold` (`long`) được chạm tại đúng các điểm dưới đây:

| Tệp & Dòng (`@ 64014d4`) | Vai trò hiện hành | Hành động bắt buộc khi nối `economyCraftingJson.totalCopperCoins` ở `P1/P2` |
| --- | --- | --- |
| `Assets/DataScript/EntityDataSO.cs:120` | Khai báo `public long gold;` được serialize trong JSON slot cũ | **Giữ nguyên trường `gold`**, không xóa để tương thích ngược save cũ và `FutureVersionGuard`. |
| `Assets/Script/SaveManager.cs:227` | `TryLoadSnapshot` reset `entityData.gold = 0L;` trước `FromJsonOverwrite` (tương thích `0.0.51`) | Giữ nguyên reset trước `FromJsonOverwrite`; **clear cả 6 chuỗi component JSON mới về `""`** cùng chỗ này. |
| `Assets/Script/EquipmentRuntime.cs:17` | `ResetEquipmentState` đặt `hero.gold = 0L;` | Khi tạo mới/reset đồng bộ khởi tạo `economyCraftingJson` tương ứng nếu cần. |
| `Assets/Script/EquipmentRuntime.cs:371` | `Sanitize` chuẩn hóa `if (hero.gold < 0) { hero.gold = 0; changed = true; }` | Giữ nguyên kẹp âm cho `gold` lịch sử; áp dụng kiểm tra `>= 0` tương tự cho `totalCopperCoins`. |
| `Assets/Script/DevelopmentV13GameplayScenario.cs:50` *(cùng snapshot `:321`)* | Fixture test gán `h.gold = 777;` | Không làm vỡ fixture; migration chỉ kích hoạt khi chuyển đổi slot cũ sang `economyCraftingJson` lần đầu. |
| `Assets/Script/UIManager.HudW3.cs:594, 638, 710` | Đọc `hero.gold` kiểm tra điều kiện mở fallback Hòm đồ/Lò Rèn & gợi ý tiến độ | Khi `economyCraftingJson` có hiệu lực, dùng bộ đọc thống nhất (`totalCopperCoins` / quy đổi chuẩn) thay vì chỉ đọc `hero.gold` thô. |
| `Assets/Script/InventoryPanelUI.cs:1205, 2465` | Đọc `hero.gold` để hiển thị văn bản `"Vàng ..."` | Cập nhật hiển thị theo đơn vị tiền tệ mới (`D-R06-06`) khi `economyCraftingJson` đã khởi tạo. |

   - **Chốt an toàn Migration 1 lần & Chống Overflow khi nhân `10.000` (`D-R06-06`):**
     - **Chỉ migrate đúng 1 lần** khi bản lưu cũ chưa có `economyCraftingJson` (`string.IsNullOrEmpty(hero.economyCraftingJson)`).
     - **Tuyệt đối không ghi đè số dư mới `totalCopperCoins`** nếu `economyCraftingJson` đã tồn tại và parse hợp lệ (tránh mỗi lần Load lại bị lấy `EntityDataSO.gold` cũ đè mất tiền đã tiêu/kiếm mới!).
     - **Kiểm tra chống overflow khi nhân `10.000`:** bắt buộc dùng phép kiểm tra ngưỡng trước `long.MaxValue` / `checked` (`gold <= 0 ? 0L : (gold >= long.MaxValue / 10000L ? long.MaxValue : checked(gold * 10000L))`) để tránh tràn số âm silent overflow trên các file test/save có `gold` cực lớn.

2. **Bảng Kiểm tra Enum ID Thực tế tại `64014d4` (Khóa Index Serialize trước khi Nối Giá trị Mới ở `P1/P2`):**
   - `JsonUtility` lưu enum dưới dạng số nguyên (`0, 1, 2...`). Mọi bổ sung mới ở `P1/P2` **bắt buộc nối tiếp vào cuối enum** và giữ nguyên 100% giá trị số dưới đây:

| Tên Enum & Vị trí (`@ 64014d4`) | Giá trị & Chỉ số Số nguyên Đã khóa | Quy tắc Mở rộng An toàn ở `P1/P2` |
| --- | --- | --- |
| `CombatStatId` (`Assets/Script/CombatStats.cs:7`) | `0..16`: `MaxHealth=0`, `Attack=1`, `Armor=2`, `MagicResistance=3`, `ElementResistance=4`, `PhysicalDamagePercent=5`, `MagicalDamagePercent=6`, `ElementDamagePercent=7`, `AttackSpeed=8`, `MovementSpeed=9`, `CastSpeed=10`, `CooldownReductionPercent=11`, `HealthRegeneration=12`, `ManaRegeneration=13`, `KillHealBonus=14`, `MagicalAttack=15`, `MaxMana=16` | Chỉ nối tiếp từ **`17`** (`DivineSenseAttack = 17`..`EvasionPercent = 22`). |
| `WeaponFamily` (`Assets/Script/WeaponBasicAttack.cs:6`) | `0..3`: `Unarmed=0`, `Sword=1`, `Bow=2`, `Staff=3` | Chỉ nối tiếp từ **`4`** (`Polearm = 4`). |
| `ElementType` (`Assets/Script/TuTienEnums.cs:7`) | `0..7`: `Kim=0`, `Moc=1`, `Thuy=2`, `Hoa=3`, `Tho=4`, `Doc=5`, `Bang=6`, `Vo=7` | Giữ nguyên bất biến `0..7`; không chèn hệ mới vào giữa. |
| `EquipmentSlot` (`Assets/Script/EquipmentFoundation.cs:7`) | `0..7`: `Weapon=0`, `Head=1`, `Chest=2`, `Boots=3`, `Artifact=4`, `Necklace=5`, `RingLeft=6`, `RingRight=7` | Giữ nguyên `0..7` (khớp `CountWorn(hero) + "/8"`). |
| `EquipmentRarity` (`Assets/Script/EquipmentFoundation.cs:11`) | `0..5`: `Common=0`, `Hoang=1`, `Huyen=2`, `Dia=3`, `Thien=4`, `Tien=5` | Giữ nguyên `0..5`. |
| `SupportProfession` (`Assets/Script/EquipmentFoundation.cs:15`) | `0..3`: `Forging=0`, `Alchemy=1`, `Talisman=2`, `Enchantment=3` | Giữ nguyên `0..3`; nếu thêm nghề mới chỉ nối từ `4`. |

3. **Lưu ý Chia nhỏ Giao dịch Save trong `P1` (`Next Action D`):**
   - **Không gộp cả 6 component JSON mới và toàn bộ giao dịch Save vào một PR khổng lồ.** Trong `P1`, tách thành các PR nhỏ độc lập, mỗi PR gắn bộ test cô lập `ConfigureSaveDirectoryBeforeAwake()` riêng:
     1. *PR-P1-SaveCore:* Khung 6 trường `string` rỗng trên `EntityDataSO` + 4 chốt an toàn (`ClearBeforeOverwrite`, `LegacyEmpty`, `FutureVersionGuard`, `WriteToFile` non-erasure) + kiểm chứng tương thích save `0.0.50..0.1.7`.
     2. *PR-P1-OfflineLedger:* `offlineSessionLedgerJson` + `SaveTimelineWatermark` + khóa `MaxOfflineRewardCapSeconds = 43.200s` vào config + `lastClearedMapId == ""` → `0`.
     3. *PR-P1-MartialCultivation:* `martialCultivationJson` + `isSpiritRootRevealed` + `ExperienceProgress` cap/Dual-Path + `TribulationSaveTransaction` v4 (`Solo Lock` & khóa đổi trang bị `D-R06-07`).
     4. *PR-P1-EconomyCompanion:* Đầu nối `economyCraftingJson` (kèm migration 1 lần `gold → totalCopperCoins` chống overflow) + `worldEventStateJson` + `companionRosterJson` (`reclaimedGearEscrow`).

---

### 6.3. Ma trận 4 Giao dịch Nguyên tử Chống Nhân Đôi & Chống Gian Lận Load-Scum

Bên cạnh tệp save từng slot, `SaveManager` duy trì một tệp sổ cái đối chiếu nhẹ trong cùng thư mục `saveDirectory` (cô lập hoàn toàn theo `ConfigureSaveDirectoryBeforeAwake()`): **`SaveTimelineWatermark.json`**, lưu bảng ánh xạ `{ timelineId -> { highestSaveSeq, highestObservedUtcTicks, lastSettledOfflineWindowId } }`. Sổ cái này không bao giờ chứa dữ liệu gameplay thay thế slot, và **tuyệt đối không từ chối quyền Load hợp lệ các bản `ManualSave` / `AutoSave` đã lưu đúng chuẩn**.

> **Giới hạn trung thực về chống vặn giờ cục bộ (`SaveTimelineWatermark`):** Trên bản chơi offline cục bộ không có máy chủ thời gian tin cậy, `maxObservedUtcTicks` chỉ là **lớp kiểm soát chặn hồi quy / lạm dụng vặn tiến rồi trả lùi đồng hồ cơ bản** (khi `nowUtcTicks <= maxObservedUtcTicks` thì không cộng lặp thưởng offline); **tài liệu không tuyên bố chống vặn giờ tuyệt đối chỉ bằng đồng hồ cục bộ** (ví dụ không chống được việc người dùng đổi giờ trước khi tạo dữ liệu hoặc tự chỉnh tệp cục bộ ngoài game). Nguyên tắc ưu tiên hàng đầu là **không bao giờ phá hỏng hoặc chặn Load hợp lệ bất kỳ bản `ManualSave` / `AutoSave` chuẩn nào**.

#### Giao dịch (a): Quyết toán Thưởng Offline `JOUR-003` + Khấu trừ Thời gian Chế tạo `Q-R02-04`

```mermaid
sequenceDiagram
    participant Player as Người chơi (Mở lại App -> Continue)
    participant SM as SaveManager
    participant WM as SaveTimelineWatermark
    participant Disk as AutoSave.json (.tmp -> CAS)

    Player->>SM: Continue (đọc AutoSave.json)
    SM->>SM: Kiểm tra version & FutureVersionGuard 6 components
    SM->>WM: Đối chiếu timelineId, monotonicSaveSeq & maxObservedUtcTicks
    alt Vặn lùi giờ Windows (nowUtc < maxObservedUtcTicks) hoặc Nonce đã nhận
        SM->>SM: effectiveOfflineSeconds = 0 (Chặn nhận lặp / âm giờ)
    else Thời gian hợp lệ (nowUtc > maxObservedUtcTicks) & lastClearedMapId != ""
        SM->>SM: effectiveOfflineSeconds = min(Cap, nowUtc - lastValidSaveUtcTicks)
        SM->>SM: Tính tiền + tu vi từ lastClearedMapId (cắt trần tại Bình cảnh)
        SM->>SM: Trừ effectiveOfflineSeconds vào timedCraftJobs[].remainingSeconds
    end
    SM->>SM: Tăng monotonicSaveSeq, cập nhật maxObservedUtcTicks & Nonce mới trên candidate
    SM->>Disk: Ghi nguyên tử candidate -> AutoSave.tmp -> Replace AutoSave.json
    SM->>WM: Ghi cập nhật watermark của timelineId
    SM-->>Player: Chỉ hiển thị OfflineSummaryPanel sau khi Disk Commit == true
```

- **Chống các kịch bản khai thác (Exploit Vectors):**
  1. *Load lại `ManualSave1` cũ để ăn thưởng offline 2 lần:* Thưởng offline + trừ giờ chế tạo **chỉ kích hoạt trên luồng mở ứng dụng `Continue (AutoSave)`** khi `(slot.monotonicSaveSeq >= watermark.highestSaveSeq)` và `nowUtcTicks > watermark.highestObservedUtcTicks`. Nếu người chơi chủ động mở Menu nạp lại một `ManualSave` cũ từ tối hôm qua, trò chơi khôi phục đúng trạng thái tại thời điểm lưu `ManualSave` đó với `effectiveOfflineSeconds = 0` (không tự động phát thêm tiền/tu vi hay tua nhanh mẻ rèn lần hai).
  2. *Đổi qua lại giữa các Slot (`ManualSave1` ↔ `ManualSave2`):* Mỗi lượt `New Game` sinh một `timelineId` (GUID) riêng biệt. Hai nhân vật khác nhau ở hai slot có watermark độc lập; cùng một nhân vật lưu ra nhiều slot dùng chung `timelineId` nên không thể nhân bản khoảng thời gian nghỉ.
  3. *Vặn giờ Windows tiến `+12h` rồi trả lại giờ thật:* Ngay khi vặn tiến `+12h` và nhận thưởng 1 lần, `maxObservedUtcTicks` trong cả `offlineSessionLedgerJson` và `SaveTimelineWatermark.json` đã neo ở mốc `+12h`. Khi người chơi trả đồng hồ Windows về giờ thật, các lần mở lại tiếp theo khi `nowUtcTicks <= maxObservedUtcTicks` đều trả về `effectiveOfflineSeconds = 0`, chặn lớp lạm dụng hồi quy đồng hồ cơ bản mà **vẫn cho phép Load bình thường các slot `ManualSave` / `AutoSave` hợp lệ** (không xem đồng hồ cục bộ là cơ chế chống gian lận tuyệt đối).
  4. *Đứng ở map bậc cao chưa đủ sức đánh rồi tắt máy:* Công thức chỉ tra bảng định mức của `lastClearedMapId` (không bao giờ đọc `worldMapId` hiện tại).

#### Giao dịch (b): Bắt đầu, Kết thúc & Khôi phục Crash tại Map Thiên Quan (`TribulationSaveTransaction` v4)
1. **Pha Bắt đầu (`BeginHeavenlyGateTransaction`):**
   - Kiểm tra nhân vật đạt `Viên Mãn` của đường tương ứng (`Tu Sĩ` hoặc `Võ Tu`), không có `HasPendingReward` đang treo.
   - Ghi nguyên tử lên `AutoSave.json` biên nhận `outcome = "Active"`, `attemptId` mới, `sourceSnapshotHash` và tạo bản sao bất biến `.snapshot.bak` trước khi khung cảnh Thiên Quan bắt đầu đánh cái đầu tiên.
   - Đặt `Solo Lock` tạm cất đồng đội `slot 2 / slot 3`.
2. **Trong khi giao tranh tại Thiên Quan:**
   - Khóa `SaveGame` thường và khóa `ManualSave` (`ExistingTrialBlocks == true` — người chơi không thể tạo điểm lưu giữa lúc Thiên Quan còn 5% máu để save-scum!).
   - Nếu người chơi bấm Alt+F4 / tắt game ngay trước lúc chết để trốn phạt `Q-R02-01`: khi mở lại game, `SaveManager.HasInterruptedDevelopmentTrial()` / `TryReadInterruptedTrial()` phát hiện `AutoSave.json` đang ở trạng thái `outcome == "Active"`. Trò chơi **từ chối cho thoát ra map thường không phạt**, buộc khôi phục lại đúng phiên Thiên Quan `attemptId` đó từ đầu (hoặc từ snapshot `Active`) cho tới khi phân định rõ `Success` hoặc `Failure` (`BLTD-DEC-059`).
3. **Pha Kết thúc (`CommitTerminalHeavenlyGate`):**
   - Trong một phép `TribulationSaveTransaction.Commit` đối chiếu `expectedHash`: cập nhật kết quả `Success` (thăng đại cảnh giới, reset `consecutiveFailures = 0`, giải phóng `experienceJson.reserve` gắn `lastReleaseAttempt = attemptId`) hoặc `Failure` (tăng `consecutiveFailures`, trừ căn cơ theo `Q-R02-01`, gắn `TribulationPenaltyDebuff`), đồng thời quyết toán dứt điểm lượng `SpiritualEnergy`, bình thuốc `QuickUse` và số lượt dùng Pháp bảo (`consumedArtifactChargesJson`) đã tiêu hao trong trận.

#### Giao dịch (c): Thu hồi Trang bị & Pháp bảo khi Chia tay Đồng đội (`JOUR-006`, `ECON-001`)
Khi người chơi chọn nhánh xác nhận chia tay đồng đội (`npcId` ở `slot 2` hoặc `slot 3`) trong biến cố Visual Novel:
1. Toàn bộ quá trình chạy bên trong **một callback duy nhất của `SaveManager.TryCommitChange(hero, candidate => ...)`** (nếu ghi đĩa thất bại, mọi thay đổi trên `candidate` bị hủy sạch, không xảy ra tình trạng đồng đội đã rời đội mà đồ chưa về túi hoặc đồ đã về túi mà đồng đội vẫn còn cầm bản sao!).
2. Trên `candidate`:
   - Duyệt toàn bộ `loanedEquipmentInstanceIds` của `npcId`: xác thực từng `instanceId` tồn tại duy nhất, gỡ trạng thái đồng đội đang mặc, đưa về Hòm đồ chính (`InventoryStorage`).
   - Duyệt toàn bộ `loanedArtifactInstanceIds` của `npcId`: đưa các Pháp bảo có lượt dùng (giữ nguyên chính xác `remainingCharges` còn lại thực tế!) về danh sách hành trang của nhân vật chính.
   - **Cơ chế Chống Mất Đồ Khi Đầy Túi (`reclaimedGearEscrow`):** Nếu Hòm đồ 20 ô + Giới Chỉ đang đeo không đủ sức chứa, các món dôi ra được đẩy vào mảng tạm `companionRosterJson.reclaimedGearEscrow[]` (hiển thị nút *"Nhận lại hành trang đồng hành"* trên giao diện Hòm đồ — chỉ cho rút ra khi dọn trống túi, tuyệt đối không rơi ra đất làm mất vĩnh viễn khi sang wave!).
   - Xóa rỗng `loanedEquipmentInstanceIds` và `loanedArtifactInstanceIds` trên hồ sơ `npcId`, gỡ `npcId` khỏi `activePartySlots`, **giữ nguyên cảnh giới, công pháp và kỹ năng riêng mà NPC đã lĩnh hội** trên bản ghi đời sống độc lập của NPC (`JOUR-006`, `ECON-001`), và đóng dấu `eventReceiptId` chia tay vào `worldEventStateJson`.

#### Giao dịch (d): Trừ Nguyên liệu Chế tạo & Lượt dùng Pháp bảo (`ECON-002`, `ECON-005`, `BLTD-DEC-035`)

| Tác vụ nhạy cảm | Trình tự Giao dịch Nguyên tử Chống Nhân Đôi / Chống Roll-Scum |
| --- | --- |
| **Bắt đầu Chế tạo (Tức thời hoặc Có thời gian `timedCraftJobs`)** | 1. Kiểm tra đủ nguyên liệu (`InventoryStorage`) + Tiền/Linh thạch (`economyCraftingJson`).<br>2. Trong 1 lệnh `TryCommitChange`: **trừ nguyên liệu và phí ngay lập tức**.<br>3. Tiến bộ trạng thái `craftPrngState` xác định (deterministic PRNG lưu trong `economyCraftingJson`) → chống việc sao lưu trước khi đập đồ rồi Load lại bấm cùng công thức để đổi kết quả ngẫu nhiên.<br>4. Nếu là đồ thường (tức thời): sinh vật phẩm đầu ra (hoặc kết quả thất bại theo tỷ lệ), cộng điểm thành thạo nghề (`CULT-004`). Nếu là đồ đặc biệt: thêm bản ghi `TimedCraftJob { jobId = Guid, remainingSeconds = T, isClaimed = false }`.<br>5. Ghi thành công xuống `AutoSave.json` rồi mới phản ánh lên UI (không pause combat AFK theo `Q-R02-02`). |
| **Nhận Thành phẩm Chế tạo Có thời gian (`ClaimTimedCraft`)** | Kiểm tra `remainingSeconds <= 0` và `!isClaimed` và đủ chỗ trống kho → đánh dấu `isClaimed = true` (hoặc chuyển `jobId` vào `recentClaimedJobIds` có giới hạn vòng), sinh `EquipmentInstance` / `InventoryStack` / `ChargeArtifact`, tăng điểm thành thạo nghề → ghi nguyên tử `AutoSave.json` trong 1 pha. |
| **Kích hoạt Pháp bảo Giới hạn Lượt dùng (`ECON-002`)** | Tuân thủ nghiêm `BLTD-DEC-035` (*ghi tiêu hao thành công trước khi phát hiệu ứng*):<br>1. Xác thực `remainingCharges > 0` và `!isDisabledBroken`.<br>2. Giảm `remainingCharges -= 1`. Nếu chạm `0`:<br>   • Với `depletionPolicy == "DisableUntilRepair"`: bật `isDisabledBroken = true` (giữ nguyên `instanceId` để đem về thợ rèn `TL-17` sửa chữa).<br>   • Với `depletionPolicy == "DestroyPermanently"`: xóa hẳn `instanceId` khỏi `chargeArtifacts[]` và gỡ khỏi ô `QuickUse`.<br>3. Ở map thường: commit qua `StageReward` / `TryCommitChange` xuống `AutoSave.json` rồi mới bật khiên/đòn Thần Thức. Ở trong Map Thiên Quan đang `Active`: ghi vào `consumedArtifactChargesJson` của phiên thử để commit nguyên tử lúc kết thúc trận. |

---

### 6.4. Quy tắc Cô lập Kiểm thử `ConfigureSaveDirectoryBeforeAwake()` & Bộ Ca Kiểm thử Bắt buộc cho `R-08`

#### A. Hợp đồng Cô lập Tuyệt đối Khi Kiểm thử Save I/O (`08_TECHNICAL_RULES.md` §3 & `idle-game-project-rules`)
1. **Tuyệt đối cấm chạm `Application.persistentDataPath + "/Saves/"` của người chơi trong mọi ca test.**
2. **Mẫu khởi tạo chuẩn bắt buộc trong mọi Fixture có `SaveManager`:**
   ```csharp
   // 1. Tạo thư mục tạm riêng biệt mang GUID + tệp marker sở hữu
   string tempDir = Path.Combine(Path.GetTempPath(), "bltd-r08-save-test-" + Guid.NewGuid().ToString("N"));
   Directory.CreateDirectory(tempDir);
   File.WriteAllText(Path.Combine(tempDir, ".owned-test-fixture.marker"), "owned");

   // 2. Tạo GameObject ở trạng thái INACTIVE trước khi gắn SaveManager
   var go = new GameObject("IsolatedSaveManagerHost");
   go.SetActive(false);
   var saveManager = go.AddComponent<SaveManager>();

   // 3. Cấu hình đường dẫn cô lập TRƯỚC khi Awake chạy
   saveManager.ConfigureSaveDirectoryBeforeAwake(tempDir);
   go.SetActive(true); // Lúc này Awake() mới chạy và khóa chặt vào tempDir
   ```
3. **Quy tắc Dọn dẹp (`TearDown`) & Giới hạn Môi trường:**
   - Kiểm tra thư mục chứa đúng `.owned-test-fixture.marker` và không phải `FileAttributes.ReparsePoint` (symlink/junction) trước khi xóa từng tệp `.json`, `.tmp`, `.bak`, `.marker` do ca test tạo ra; không gọi `Directory.Delete(..., recursive: true)` mù quáng.
   - Không sử dụng `[NonParallelizable]` hoặc `Assert.Multiple` (giới hạn NUnit đã ghi nhận trong repo).
   - **Không chạy PlayMode SaveLoad I/O trên môi trường Cloud**; tách bạch rõ kết quả báo cáo theo đúng 4 tầng: `Mono/UnityStub`, `Unity EditMode`, `Unity PlayMode (Local)`, và `Windows Isolated Build`.

#### B. Ma trận Ca Kiểm thử Bắt buộc Đưa vào Kế hoạch Thực thi `R-08`

| Mã Nhóm | Tên Bộ Kiểm thử Dự kiến (`R-08`) | Cấp Thực thi | Tiêu chí Khẳng định (`Assertions` bắt buộc PASS) |
| :---: | --- | :---: | --- |
| **`T-R06A-01`** | **Song Tu, Võ Tu 0 Linh lực & Ngân hàng EXP Bình Cảnh (`D-R06-02`)** | `Mono/Stub` + `EditMode` | • `Võ Tu` thi triển `ma_*` khi `SpiritualEnergy == 0` thành công, không trừ Linh lực, tuân đúng `CastTime` + `Cooldown`; nguồn tu vi `Võ Tu` không phụ thuộc mật độ linh khí ngũ hành.<br>• Đơn tu chạm bình cảnh gửi EXP vào `reserve` tới ngưỡng trần `ReserveCap`; khi đầy trần ngừng nhận EXP cấp độ nhưng vẫn nhận đủ `tiền`, `loot`, `mastery`.<br>• Song Tu mới chạm 1 bình cảnh vẫn cộng `currentExp`; Song Tu chạm cả 2 bình cảnh gửi EXP vào `reserve`; thua Thiên Quan không mất `reserve`; thắng giải phóng đúng **1 lần duy nhất** (`lastReleaseAttempt`). |
| **`T-R06A-02`** | **10 Vũ khí Sơ khởi, `Thần Thức`, `isSpiritRootRevealed` & `Vô Linh Căn`** | `Mono/Stub` + `EditMode` | • Toàn bộ `10` `WeaponTemplate` sơ khởi phân giải đúng `AttackMode`, tầm đánh, chu kỳ và khóa `Mastery` mà không vỡ save 4 họ vũ khí cũ.<br>• `CombatStatId` giữ nguyên chỉ số `0..16`; `DamageSchool.DivineSense` tính đúng giảm trừ theo `DivineSenseDefense` (Võ Tu bậc cao vẫn đạt phòng thủ Thần Thức cao).<br>• `New Game` đặt `isSpiritRootRevealed = false` và chặn học công pháp thuộc tính; save cũ thiếu trường mặc định `true`. `ElementType.Vo` giữ hệ số tương khắc `1.0f` ở mọi cặp. |
| **`T-R06A-03`** | **Bí tịch Nhiều phần (`CumulativeEffect` & `ComboChain`)** | `Mono/Stub` + `EditMode` | • Chặn học `partIndex = 2` nếu chưa học `part 1` hoặc chưa đủ `MasteryMilestoneSchedule.TierFor` của `part 1`.<br>• `ComboChain` nối đúng thứ tự `Thức 1 → Thức 2 → Thức 3` trong cửa sổ thời gian và ghi `+1 unit` thành thạo cho đúng từng phần mỗi lần phát chiêu hợp lệ. |
| **`T-R06A-04`** | **`Tâm Ma` vs `Tẩu Hỏa Nhập Ma` & Thọ nguyên `0` hao AFK** | `EditMode` + `PlayMode` | • `sts_tam_ma` chỉ giảm công/thủ/kháng `Thần Thức`, giữ nguyên `100%` Hit Rate, chỉ số quái và tỷ lệ rớt đồ.<br>• `sts_tau_hoa_nhap_ma` bật cờ ảo cảnh UI, tăng chỉ số quái, giảm `HitRatePercent`, ép tỷ lệ rơi đồ về ngưỡng `≈ 0`, và **bảo toàn nguyên vẹn qua Chết / Retry / Chuyển Map / Load Save**.<br>• Mô phỏng `100.000s` `Time.deltaTime` AFK và tắt/mở game nhiều lần: `currentAgeYears` và `maxLifespanYears` biến thiên chính xác bằng `0`; áp cùng 1 `milestoneReceiptId` hai lần chỉ cộng đúng 1 lần. |
| **`T-R06A-05`** | **Map Thiên Quan Độc Chiến (`Solo Lock` & `D-R06-07`), Tham số `D-R06-03` & Lũy Tiến `Q-R02-01`** | `EditMode` + `PlayMode` | • Tổ đội 3 người vào Thiên Quan tự động tạm khóa `slot 2 & 3` ngoài trận và **khóa thay trang bị trong suốt phiên `Active`** (`D-R06-07`); thoát Thiên Quan khôi phục nguyên vẹn đồng đội & trang bị.<br>• Thiên Quan bậc 2 đọc từ cấu hình (`20%` base gồm cả `Vô Linh Căn`, `12%` hệ thuận, `28%` hệ bất lợi), vật phẩm/pháp bảo giảm trừ thẳng `8–12 điểm %`, giữ sàn `5%`, và **vẫn bấm khiêu chiến được khi không mang vật phẩm khắc chế**.<br>• Thua liên tiếp cùng mốc trừ chính xác `30% → 45% → 67.5% → 100% → 100%` của $(T_3 - T_2)$, **không bao giờ tụt quá `1` tiểu cảnh giới ở mọi `combatTier`** và không bao giờ hạ đại cảnh giới; thắng reset bộ đếm về `0`. |
| **`T-R06A-06`** | **Tương thích Ngược 6 Component JSON, `FutureVersionGuard`, Migration `gold` & Giao dịch Chống Nhân Đôi** | `EditMode` + `PlayMode (Local Isolated)` | • Đọc save lịch sử (`0.0.50..0.1.7`) thành công `100%`, không kế thừa rác từ template, không tự ghi đè slot cũ.<br>• Kiểm chứng migration `EntityDataSO.gold → totalCopperCoins` chỉ chạy 1 lần, không ghi đè số dư nếu `economyCraftingJson` đã có, kiểm tra chống overflow `checked` khi nhân `10.000`, và khóa enum ID `64014d4`.<br>• Từ chối Load và từ chối ghi đè khi bất kỳ component nào trong 6 component mới mang `version = 99` (`FutureVersionGuard`).<br>• Giả lập lỗi I/O (`BeforeWrite`, `AfterTempWrite`, `BeforeReplace`), Load-scum `ManualSave1`, đổi slot và lùi đồng hồ cục bộ (`nowUtcTicks <= maxObservedUtcTicks`): **0 nhân đôi tiền/tu vi offline (`effectiveOfflineSeconds = 0` khi lùi giờ hoặc `lastClearedMapId == ""`), vẫn giữ nguyên quyền Load hợp lệ các slot `ManualSave`/`AutoSave` chuẩn**, 0 trừ kép giờ chế tạo, 0 trốn phạt Thiên Quan khi Alt+F4 lúc `Active`, 0 mất/nhân đôi trang bị đồng đội khi chia tay lúc túi đầy, và 0 dùng chùa Pháp bảo hết lượt. |
| **`T-R06A-07`** | **Cổng Nghiệm thu Trải nghiệm Con người (`SLICE-005`)** | `Windows Build` + `Human Playtest` | Chủ dự án / người chơi thật kiểm chứng trên bản build Windows cô lập: cảm nhận rõ khác biệt giữa các vũ khí xuất thân, vượt được Thiên Quan `Trúc Cơ / Thông Mạch` bằng cả `Võ Tu`, `Tu Sĩ` (hoặc Song Tu) và `Vô Linh Căn`, hộp thoại Thiên Quan sạch bóng số thô kiểu dev (`Issue #429`). |
