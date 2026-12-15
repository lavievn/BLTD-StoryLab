# R15/R16 Canonical Completion — Báo cáo Milestone (Owner Decisions D1–D6)

- **Ngày bàn giao:** `10/12/2026`
- **Nhánh GitHub:** `feat/r15-integrated-living-world` (Draft PR `#497`, giữ nguyên `main` và các tag baseline đã đóng băng)
- **Trạng thái DoD thực tế (`09_DEFINITION_OF_DONE.md`):** `IMPLEMENTED` · `AUTOMATED_TESTED` · `BUILD_VERIFIED` *(chưa `MANUAL_PLAYTESTED` / chưa `OWNER_ACCEPTED` — chờ Chủ dự án chơi thử bản Windows Player & duyệt 1 trong 3 phương án UI)*
- **Bảo toàn tài sản & quy tắc:**
  - `neon-4` được bảo toàn nguyên vẹn cho EXP-H Moho2Spine; Master Rig của Owner không bị đụng chạm; không sản xuất hàng loạt animation.
  - Tuân thủ tuyệt đối **Single-Unity-Owner Rule** (duy nhất 1 phiên Unity `6000.5.0f1` chạy tuần tự).
  - Không tự đổi Autopilot/config AI Office, không tự merge `main`, không tự nâng nội dung `PROVISIONAL` (Cấp D) thành `CONFIRMED`.

---

## 1. Quyết định D1–D6 đã ghi Provenance (`BLTD-DEC-120` → `125`)

Đã ghi nguyên văn quyết định của Chủ dự án và hòa giải tài liệu tại:
- [Docs/Governance/10_DECISION_LOG.md](../Governance/10_DECISION_LOG.md) (`BLTD-DEC-120` → `125`, tổng **`125/125 CONFIRMED`**)
- [Docs/Governance/11_OPEN_QUESTIONS.md](../Governance/11_OPEN_QUESTIONS.md) (theo dõi 4 cổng Cấp D/playtest: D4 UI Mockups, D5 `PROVISIONAL` Slice content, D7 Audio live playtest, D2 `PROVISIONAL` balance config)
- [Docs/Governance/12_GOVERNANCE_STATUS.md](../Governance/12_GOVERNANCE_STATUS.md)

---

## 2. Những gì đã triển khai & nối dây Runtime thực tế

| Hạng mục | Trạng thái | Chi tiết triển khai & Commit |
| :--- | :---: | :--- |
| **D1 — Random tên làng khởi đầu (`BLTD-DEC-120`)** | `AUTOMATED_TESTED` · `BUILD_VERIFIED` | `New Game` random tên hiển thị làng/xuất thân từ catalog hợp lệ, lưu additive tương thích ngược; giữ nguyên ID node bản đồ canonical (`TV-20`, `TL-16`, `TL-17`...), quest ID và xuất thân Hàn Vụ. |
| **D2 — Phàm Nhân → Mở Linh Khí & Hai Đường Độc Lập (`BLTD-DEC-121`)** | `AUTOMATED_TESTED` · `BUILD_VERIFIED` | `New Game` bắt đầu là `Phàm Nhân` (`hasUnlockedSpiritualQi = false`), **ẩn cột Linh Khí trên HUD**; chỉ mở hấp thụ Linh Khí sau kỳ ngộ & chọn **Tu Tiên** (`TryUnlockMilestoneQiAbsorption` → `MartialCultivationStorage.UnlockImmortalPath` nguyên tử). Tách hoàn toàn 2 pool EXP thường/`Võ Tu` vs Linh Khí `Tu Sĩ` (không phát minh class mới). **Offline 12h** tăng cả 2 đường theo đúng trạng thái đã mở (Phàm Nhân không tự nhận Linh Khí), không roll combat loot offline. |
| **D3 — Bình hồi phục cơ bản (`BLTD-DEC-122`)** | `AUTOMATED_TESTED` · `BUILD_VERIFIED` | Đan HP/Linh lực cơ bản hồi **20% Max trong 10 giây (HoT)**, **shared cooldown 10 giây**, không cộng dồn, áp dụng đồng nhất cho cả **manual Quick-Use** và **auto-use** (giữ nguyên luật tiêu hao trước & khóa Thiên Quan). |
| **D4 — 3 Phương án Mỹ thuật UI (`BLTD-DEC-123`)** | `WAITING_FOR_OWNER_APPROVAL` | Đã dựng đủ **3 phong cách UI 16:9** (`OptionA_ParchmentBronze`, `OptionB_DarkInkLacquer`, `OptionC_CeladonCinnabar` gồm `NHÂN VẬT`, `TÚI ĐỒ`, `GIAO DỊCH 4×4`) và đồng bộ lên Google Drive (`D:\IdleGame_Upload\R16_UI_Mockups_3_Styles\`). Chưa tự phê duyệt Art Bible hay rollout hàng loạt. |
| **D5 — Nối dây Runtime Nhân quả, Tin đồn, Đồng hành & Bí cảnh (`BLTD-DEC-124`)** | `AUTOMATED_TESTED` · `BUILD_VERIFIED` *(nội dung/số liệu `PROVISIONAL`)* | Nối dây runtime thực tế trọn vòng chơi: Phàm Nhân → Kỳ ngộ chọn Tu Tiên (mở Linh Khí) → Lựa chọn nhân quả `krm_*` (đoàn xe lương) làm thay đổi thực tế giá mua & Barter trong `RegionalMarketService` → Nạp tin đồn/tình báo vào `ChronicleAndIntelService` → Chiêu mộ Đồng hành (`npc_tham_thanh_ha`) → Khám phá & vào Bí cảnh (`srm_tl19_tinh_ha_co_phu`) bền vững qua Save/Reload. |
| **D6 — Lộ trình & Đặc tả Design-First (`BLTD-DEC-125`)** | `PROPOSED` *(docs-only)* | Hoàn thành đặc tả kiến trúc Tông Môn (`sect_*`), Nghề Thu Thập 10 biome, Phân rã trang bị (`BLTD-DEC-071`), và khung Design-First Kinh Mạch/Đan Điền + Linh Thú kèm 6 câu hỏi Cấp D (`D6-Q01..Q06`) tại [R16_D6_ROADMAP_AND_SYSTEM_SPECS.md](R16_D6_ROADMAP_AND_SYSTEM_SPECS.md). |
| **R15 Polish & Peer-Review Integration Fixes** | `AUTOMATED_TESTED` · `BUILD_VERIFIED` | Bảo toàn 100% fix `FB01–FB16`; đồng thời trong quá trình review chéo & chạy PlayMode thật đã phát hiện và sửa 3 lỗi tương thích quan trọng: (1) lệch `LastSavedAutoSaveCheckpoint` khiến `RequestTribulation` bị chặn khi `SaveManager` cập nhật ledger, (2) tương thích ngược sidecar offline v1 không có `allowCultivationRewards`, (3) bảo toàn `bankedMinReleaseTier` cho save hỗn hợp bậc 5 cũ. |

---

## 3. Bằng chứng Kiểm chứng Thực tế (Unity `6000.5.0f1` — sau lần sửa cuối)

- **Unity EditMode (12 bộ R15+R16):** **`313 / 313 PASS`** (`0 failed`, `3.16s`) — bao gồm Save Migration, `DualReserveCapTests`, `OfflineLedgerTransactionTests`, `SaveSliceConvergenceTests`, `ConsumableReadinessBreakdownTests`, `R15FeedbackWave1Tests`, `Track11VfxEditModeTests`.
- **Unity PlayMode (5 bộ End-to-End):** **`41 / 41 PASS`** (`0 failed`, `9.71s`) — bao gồm `HanVuOriginEndToEndPlayModeTests` (10/10 trọn vòng chơi Milestone), `TribulationDurabilityTests` (15/15), `SpiritualEnergyPlayModeTests`, `GameplayTravelReusesBiomeLayersAndKeepsWorldClock` (du hành 10 biome sống), `R11InventorySkillTradePlayTests` (giao dịch lưới 4×4).
- **25 Static Audits (`python Tools/run_all_static_audits.py`):** **`25 / 25 PASS`** (`verify_alpha_gates.py PASS`, `0 errors`).
- **Windows x64 Player (`BUILD_VERIFIED`):** **`Succeeded`** (`0 errors`, `86.25s`, `1.107 GB`) tại `D:\IdleGame\Builds\R15_Integrated_Living_World\IdleGameV10.exe`.

---

## 4. Danh mục Chờ duyệt / Còn mở (`PROVISIONAL` / `BLOCKED`)

1. **D4 (UI Art Direction):** Chủ dự án chọn 1 trong 3 phong cách UI trong `D:\IdleGame_Upload\R16_UI_Mockups_3_Styles\` (hoặc yêu cầu phối hợp chi tiết) để chốt Art Bible & rollout 9-slice.
2. **D5 (Nội dung & Cân bằng `PROVISIONAL`):** Review thoại/tin đồn/tình báo/bảng cân bằng Slice trước khi nâng Cấp D lên `CONFIRMED`.
3. **D6 (Design-First Gate):** Chốt 6 câu hỏi `D6-Q01..Q06` trong [R16_D6_ROADMAP_AND_SYSTEM_SPECS.md](R16_D6_ROADMAP_AND_SYSTEM_SPECS.md) trước khi viết code Kinh Mạch/Đan Điền & Linh Thú.
4. **D7 (Âm thanh):** Nghiệm thu nghe trực tiếp khi Owner playtest bản `IdleGameV10.exe`.
