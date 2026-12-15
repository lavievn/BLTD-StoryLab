# R-07 — Art Bible Thủy Mặc & Quy chuẩn UI Hai Lớp (*Bách Luyện Tiên Đồ*)

> **Mục tiêu:** Xác lập chuẩn mực mỹ thuật **Thủy mặc / Mực nước / Tranh cổ** thống nhất (`PRES-003`), quy chuẩn **Giao diện Hai Lớp** (`PRES-002`), **Progressive HUD** (`PRES-001`), **Lớp phủ Visual Novel** (`JOUR-004`), kiến trúc tối ưu animation cho `≥9` vũ khí sơ khởi (`SLICE-004`), giải pháp kỹ thuật khắc phục triệt để lỗi **chữ tiếng Việt nhòe** (`#429`) trên cửa sổ Windows Overlay, và cổng **Benchmark `Agent Sprite Forge` + `OpenGame`** trước khi rời trạng thái `PAUSED`.

---

## 1. Header Metadata, Bootstrap Receipt & Design Gate Traceability

### 1.1. Metadata & Bootstrap Receipt

| Trường hồ sơ | Giá trị xác minh |
| --- | --- |
| **Mã công việc** | `R-07` (song song `R-05` và `R-06A..D`) |
| **Ngày lập** | `05/12/2026` (+07:00) |
| **Vai trò / Agent thực hiện** | Subagent `R-07` — Art Bible & Quy chuẩn UI/UX (Writer `docs-only`) |
| **Trạng thái dự án** | **`REWORK_APPLIED — Đã đồng bộ D-R07-01 & D-R07-02, chờ Review vòng 2`** *(PR `#440`, `docs-only`, chưa sinh asset production hàng loạt, chưa sửa code/scene/prefab)* |
| **Trạng thái DoD** | **`IMPLEMENTED (REWORK_APPLIED)`** *(Đã đồng bộ `D-R07-01` & `D-R07-02`, chờ `[chatgpt supervisor]` Review vòng 2 & Owner chốt `OWNER_ACCEPTED`)* |
| **Worktree & Nhánh làm việc** | `D:\IdleGame\Worktrees\neon-r05-r07-specs` · `docs/r05-r07-design-specs-2026-12-05` |
| **Base SHA (`R-02 / R-03`, PR `#439`)** | `629bd344ba02320b1e158f6b4b785279c5afc5ae` |
| **GDD Canonical SHA (`PR #438`)** | `1bdcb534ff3fd5b03994b9736c1639d7179f0e6c` *(đã đồng bộ `Q-R02-01..04` tại `629bd344`)* |
| **Runtime Audit Baseline SHA** | `64014d4e880cf7529a72124d629907fe8fb4d3c1` (`integration/idle-game-completion`) |
| **Governance & Skill Baseline SHA** | `3359430` (`BLTD-DEC-001..119`) + `PR #436 @ 5d36db62106cf23276561a7855358244af001e02` |
| **Tài liệu & Skill đã đọc trực tiếp** | `SHARED_CANONICAL_CONTRACT.md`; `.agents/skills/create-game-assets/SKILL.md`; `.agents/skills/idle-game-project-rules/SKILL.md`; `Docs/Governance/07_ASSET_MANIFEST.md`; `Docs/Governance/RESTART_READINESS.md`; `Docs/design/GDD_DIRECTION_2026-11-29.md`; `Docs/design/R02_LEGACY_RECONCILIATION_2026-12-05.md`; `Docs/design/R03_RUNTIME_SYSTEM_AUDIT_2026-12-05.md`; `Docs/Art/W4_ART_DIRECTION_BRIEF.md`; `Docs/Art/W4_UI_AND_ASSET_INVENTORY.md`; `Docs/Art/ANIM_PREP_01_SPEC.md`; `Docs/Art/AI_ASSET_ANIMATION_PIPELINE.md`; `Docs/Art/Track11_BattleVfx/README.md`; `Docs/Art/W7-368/CATALOG.md`; `Docs/architecture/UNIFIED_CHARACTER_VISUAL_CONTRACT.md`; `Docs/architecture/TRANSPARENT_WINDOW_OVERLAY_SPEC.md`; `Docs/architecture/BETA_AUDIO_UI_ACCEPTANCE_PLAN.md`; `Docs/architecture/D05_ASSET_PROVENANCE_REGISTER.md` |
| **Mã nguồn & Issue đã kiểm tra trực tiếp (`@ 64014d4`)** | `Assets/Script/HudW3Layout.cs`, `HudW3View.cs`, `UIManager.cs`, `UIManager.HudW3.cs`, `UIManager.StoryOrigin.cs`, `UIManager.Tribulation.cs`, `GroundPresentation.cs`, `InventoryArtTheme.cs`, `WeaponBasicAttack.cs`, `Assets/TextMesh Pro/Resources/TMP Settings.asset`, `LiberationSans SDF.asset`, `Tools/verify_dpi_matrix_evidence.py`, `Assets/Resources/Environment/{Plains,Forest,Lake}/*.png`, `gh issue view 429 -R lavievn/IdleGame --comments` |
| **Phạm vi file allowlist** | Duy nhất `Docs/design/R07_ART_BIBLE_AND_UI_STANDARDS_2026-12-05.md` |

### 1.2. Design Gate Traceability

| Trục Design Gate | Nội dung truy vết chuẩn |
| --- | --- |
| **Trải nghiệm người chơi mục tiêu** | Người chơi thực sự nhập vai tu sĩ lữ hành (*"Tôi là tu sĩ"*) trong một thế giới **Thủy mặc / Mực nước / Tranh cổ** thống nhất, vận hành gọn gàng như cửa sổ overlay trên Windows (`600 / 800 / 1150`), chữ tiếng Việt sắc nét ở mọi mức DPI (`100% / 125% / 150%`), bề mặt UI nói ngôn ngữ tu tiên gọn sạch không phơi biến số dev, đọc thoại kiểu Visual Novel mà không ngắt nhịp AFK bên dưới. |
| **Liên kết mã GDD & Quyết định gốc** | `DIR-01..07`, `OPEN-01..06`, `PRES-001..003`, `JOUR-001..006`, `CULT-001/002/005/007`, `WORLD-011/012/035`, `ECON-002/005`, `SLICE-001..005`; quyết định giao cắt `Q-R02-01..04`; quyết định thiết kế **`D-R06-08`**, **`D-R07-01`**, **`D-R07-02`**; quy chuẩn tài nguyên `BLTD-DEC-105..109`. |
| **Hệ thống / Save / UI / Asset chịu ảnh hưởng** | `UIManager*.cs`, `HudW3Layout.cs`, `HudW3View.cs`, `InventoryArtTheme.cs`, `GroundPresentation.cs`, `CultivationSpriteBridge`, `Assets/TextMesh Pro/`, `Assets/Resources/{Environment,HeroAnimation,BattleVfx,CombatSfx,UIKit}`, và component Save mới `uiProgressionJson` (lưu cờ mở khóa Progressive HUD theo `SHARED_CANONICAL_CONTRACT.md` §4). |
| **Phân tách `CONFIRMED` vs `CANDIDATE / PROPOSED`** | **`CONFIRMED` về định hướng (`D-R07-01` & `D-R07-02`):**<br>• **Thẩm mỹ & Trình bày:** Phong cách thủy mặc / mực nước / tranh cổ (`PRES-003`), UI hai lớp (`PRES-002`), Progressive HUD (`PRES-001`), tách nút Ký sự & Tin đồn/Tình báo (`JOUR-005`), Visual Novel overlay làm tối nhẹ nền AFK & cấm auto-advance (`JOUR-004`), Hòm đồ/Chế tạo không pause (`Q-R02-02`), ảo cảnh gắn `Tẩu Hỏa Nhập Ma` (`Q-R02-04`).<br>• **Chữ & Khả năng đọc:** Sắc nét chữ theo kích thước cửa sổ (`600 / 800 / 1150`) & DPI (`100–150%`), và **tuyệt đối không làm rung/nhòe chữ (`TextMeshProUGUI`) do ảo cảnh `Tẩu Hỏa Nhập Ma`**.<br>• **Animation vũ khí:** Kiến trúc **4 họ động tác nền cho 10 vũ khí sơ khởi (`D-R06-08`)**.<br>• **Cổng Benchmark Art (`D-R07-02`):** Đã duyệt thử nghiệm benchmark `Agent Sprite Forge` + `OpenGame` trên **1 Hero (`idle / walk / run / attack / cast / hurt`)** theo rubric 10 tiêu chí; **chỉ sản xuất hàng loạt khi Owner nghiệm thu hình ảnh/chuyển động**; nếu không đạt thì dùng **pipeline cắt/chuẩn hóa ảnh hiện có (`Placeholder chuẩn BLTD-DEC-105` + pipeline hiện tại)**, và **tuyệt đối không để tiến độ sản xuất Art chặn toàn bộ các pha lập trình (`P1–P4`)**.<br>• **Kỹ thuật nền:** Pivot `Bottom-Center` & cấm bù `+1px/epsilon` (`BLTD-DEC-107`), giữ `Assets/Resources/` & `Assets/StreamingAssets/` (`BLTD-DEC-106`), provenance bắt buộc (`BLTD-DEC-108`), giữ `.meta`/GUID (`BLTD-DEC-109`).<br>**`CANDIDATE / PROPOSED` (CHƯA KHÓA CỨNG — Bắt buộc qua bước dựng Mockup thực tế ở `600 / 800 / 1150`, `D-R07-01`):**<br>• **Bảng màu HEX** (§2.2), **cặp font (`Noto Serif` + `Be Vietnam Pro` / `Noto Sans`)** + thông số SDF Atlas (§4.2) và **bố cục khung UI** (§5.3) hiện là **ỨNG VIÊN (`CANDIDATE / PROPOSED`)**, **CHƯA KHÓA CỨNG** — bắt buộc phải dựng **Mockup thực tế tại 3 kích thước `600 / 800 / 1150`** để Owner duyệt trực quan trước khi áp dụng sản xuất cho toàn game.<br>• Chi tiết hiệu ứng thị giác/âm thanh cụ thể của `Tẩu Hỏa Nhập Ma` (§2.3, §5.4). |
| **Tiêu chí kiểm thử Kỹ thuật & Trải nghiệm** | **Kỹ thuật:** `asset_report.py`, `validate_animation_prep.py`, `check_unity_project.py` (0 missing GUID/reference), `verify_dpi_matrix_evidence.py` (`3×3` ma trận `600/800/1150 × 100/125/150% DPI`), test Unity PlayMode mở Hòm đồ/VN overlay không pause combat & click-through `TransparentWindow` không kẹt.<br>**Trải nghiệm (Human Playtest):** Người chơi tự đọc hết chữ ở `600×338` mà không nhòe/nheo mắt, phân biệt được ngay `Tâm Ma` vs `Tẩu Hỏa Nhập Ma`, cảm nhận 9 vũ khí sơ khởi khác biệt rõ về cảm giác đánh/VFX/âm thanh, và nghe thử BGM/Environment audio nhiều giờ không mỏi tai. |
| **Rủi ro & Rollback** | **Rủi ro:** (1) Đổi theme toàn bộ từ Dark Ink-Jade W4 sang nền giấy tuyên sáng quá gắt sẽ làm chói mắt trên desktop hoặc giảm tương phản chữ nếu không khóa độ tối/độ tương phản; (2) Seamless 8 bộ địa hình còn lại (`Forest`, `Lake` trong Slice) cần sửa ảnh nguồn cẩn thận tránh mất chi tiết; (3) TMP SDF font Việt lớn có thể tăng dung lượng asset.<br>**Rollback:** Mọi thay đổi UI/Art đi qua `InventoryArtTheme` / catalog ID giữ `.meta`/GUID cũ (`BLTD-DEC-109`); trong giai đoạn `PAUSED` hiện tại chỉ tạo 1 file Markdown duy nhất nên rollback là `git revert <sha>`. |

---

### 1.3. Kiểm kê Nguồn Art Hiện có (`@ 64014d4`) & Đối chiếu 10 Điểm Phản hồi `#429`

Trước khi đề xuất hướng sản xuất mới, toàn bộ kho art/brief hiện hữu đã được kiểm kê thực tế theo `07_ASSET_MANIFEST.md` và `RESTART_READINESS.md`:

| Nhóm nguồn hiện có | Bằng chứng thực tế trong cây Git (`@ 64014d4`) | Điểm dùng lại được (`REUSE / ADAPT`) | Khoảng trống & Vấn đề cần xử lý ở `R-07` |
| --- | --- | --- | --- |
| **Brief & Staging W4** | `W4_ART_DIRECTION_BRIEF.md`, `W4_UI_AND_ASSET_INVENTORY.md`, `Docs/Art/Staging/W4-UIKit/` (27 PNG 9-slice + contact sheet), `Staging/W4-Icons/` (18 icon), `InventoryArtTheme.cs` | Khung `9-slice` có `border` đo chuẩn, `InventoryArtTheme.FitBorder()`, quy tắc không bake chữ vào PNG, kích thước mục tiêu `512×256` / `128×128` / `64×64`. | Tone màu W4 thiên về *Dark Teal Digital* (`#071A21`) và đồng bóng; chưa mang hồn **giấy tuyên cổ, vết bút lông, mực nước loang và ấn chu sa** của `PRES-003`. |
| **Character & Animation** | `UNIFIED_CHARACTER_VISUAL_CONTRACT.md`, `ANIM_PREP_01_SPEC.md`, `Assets/Resources/HeroAnimation/` (`sword_idle` 48f `360×500`, `sword_walk` 17f, `sword_run` 11f), `CultivationSprites/` (`Swordsman_Normal.png`, `Wolf_Normal.png` `900×600`), `W7-368/` (48 loài thú + 32 nhóm người ở mức staging/concept). | Hợp đồng khóa nhân dạng đơn (`DefaultHeroVisualKey`), pivot `Bottom-Center (0.5, 0.0)`, `CultivationSpriteBridge` tách khỏi logic `CombatManager`, ngưỡng đo `validate_animation_prep.py`. | Thiếu bộ animation thống nhất cho **4 họ vũ khí** (`≥9` `WeaponTemplate`), thiếu trạng thái `cast/hurt/die` chuẩn hóa phong cách thủy mặc, nhiều icon/sprite thử nghiệm bị lệch padding hoặc có pixel rác (`#429` #1). |
| **Environment & Sky** | 9 bộ 4 lớp trong `Assets/Resources/Environment/`. Riêng cụm Slice `TL-16 / TL-17` dùng: **`Plains`** (`Ground.png` `2172×530`, `Ground2.png` `2172×724`, `Ground3.png` `2172×724`, `sky.png` `2172×274`), **`Forest`** (`ground_j*.png`, `sky_j.png` đều `2172×724`), **`Lake`** (`ground_l*.png`, `sky_l.png` đều `2172×724`). | Hệ 4 lớp (`Sky`, `Far`, `Near`, `Ground`) của `GroundPresentation.cs` + `Plains/Ground2.png` đã được xử lý seamless bằng `Tools/make_plains_ground2_seamless.py`. | **`Forest` và `Lake` chưa xử lý seamless ngang** (lộ đường cắt khi cuộn); `Sky` & mây hiện tại còn 2 trạng thái đơn điệu và **lộ mép nối giữa lớp mây** (`#429` #5). `Free HDR Skyboxes Pack` & `RainMaker` nằm trong `.gitignore` (provenance `UNDEFINED` ở `D05`). |
| **Track 11 BattleVfx** | `Assets/Resources/BattleVfx/{Sword,Bow,Staff}/` (13 PNG `1024×1024`, import max 512, nền đen `#000000` additive). | Đường dẫn resource chuẩn và quy trình QA `asset_report.py`. | **Chưa nối vào combat** (procedural renderer vẫn đang chạy); file tải từ Flow còn **dấu attribution/AI badge**, dùng nền đen additive dễ gây lỗi khi chạy trên **Transparent Desktop Overlay** (`Track11/README.md` §Visual review boundary). |
| **Typography & TMP** | `Assets/TextMesh Pro/Resources/TMP Settings.asset` trỏ vào `LiberationSans SDF.asset` (`1024×1024`, `_GradientScale: 10`, `m_fallbackFontAssets: []`). | Pipeline TMP có sẵn trong dự án. | **Nguyên nhân gốc gây chữ nhòe (`#429`)**: thiếu font tiếng Việt SDF atlas độ phân giải cao, dùng cỡ chữ quá nhỏ (`6–10px`) kèm `outlineWidth = .2f` trong `HudW3View.cs`, thiếu pixel-snapping tọa độ RectTransform. |
| **Audio (BGM / SFX / Env)** | 20 OGG (`Assets/BGM/`), 29 WAV (`Assets/Resources/CombatSfx/{Sword,Shoot,Magic}/`), 191 OGG môi trường ở nhánh RC4. | Kênh tách biệt BGM/SFX/Environment trong `AudioVolumeSettings.cs` và giới hạn voice trong `EnvironmentAudioRules.cs`. | Thiếu SFX UI giấy/ấn/rèn/khảm/đột phá, thiếu lớp âm thanh `Tẩu Hỏa Nhập Ma`, chưa nghiệm thu nghe thực tế nhiều giờ trên Windows Player (`D05`). |

#### Bảng Đối chiếu 10 Điểm Phản hồi Playtest của Owner tại Issue `#429`

| # | Phản hồi thực tế của Owner (`#429`, 28/11/2026) | Phạm vi xử lý trong `R-07` | Cơ chế giải quyết chuẩn hóa trong đặc tả `R-07` |
| :-: | --- | :---: | --- |
| **1** | Icon **Mộc Kiếm** bị lệch mép trên, thu nhỏ, có 1 chấm pixel rác ở vùng trong suốt. | **Trực tiếp** | Quy tắc chuẩn hóa icon `128×128`: quét alpha threshold lọc rác (`alpha < 16` xóa sạch), crop khít bounding box thực, căn giữa margin an toàn `10%–12%`, xoay chéo `45°` cho vũ khí dài (`asset_report.py`). |
| **2** | **World Map**: nhãn tên map quá lớn che node, không tự focus Hero khi mở, zoom chậm. | **Trực tiếp (UI/UX)** | Quy chuẩn nhãn bản đồ thủy mặc gọn nhẹ (thu nhỏ pill label, tắt `raycastTarget` trên nhãn để không chặn click node), auto-center & zoom mặc định vào node hiện tại khi mở, tăng độ nhạy scroll (`worldMapZoomPerNotch`). |
| **3** | **Khung nhiệm vụ**: tiêu đề lệch sát mép trên đè viền cuộn giấy, thiếu nút Đóng (`×`). | **Trực tiếp** | Thiết kế khung cuộn giấy 9-slice có vùng đệm an toàn (`safe inner padding >= 18px` top/bottom, `>= 16px` left/right) tách hẳn khỏi họa tiết cuộn; bắt buộc có nút Đóng (`×` / `Đóng`) ở góc trên phải mọi panel/hộp thoại trừ `PendingDecision` có lựa chọn rõ. |
| **4** | **Tích hợp NPC & Flow thoại**: bỏ nút HUD trôi nổi cố định, thoại tự trôi; chuyển sang flow tiếp cận/bấm NPC → cảnh thoại tập trung. | **Trực tiếp (UI/Presentation)** | Gỡ bỏ nút hotspot/NPC trôi nổi chiếm HUD trong `UIManager.StoryOrigin.cs`; chuẩn hóa **`VisualNovelOverlayUI`** (`JOUR-004`) làm tối nhẹ nền AFK (`45%–60%`), chân dung thủy mặc, bấm tay từng câu (**cấm auto-advance**). |
| **5** | **Bầu trời & Mây**: đơn điệu 2 trạng thái và **lộ mép nối giữa lớp mây**. | **Trực tiếp** | Bổ sung chuẩn mây khối thủy mặc (cumulus vẽ bằng nét cọ nước/mực loang, đỉnh sáng – bụng mây đổ bóng xanh-xám chuyển sắc mềm), xử lý seamless 360°/ngang và feather biên mềm; tách 3–4 tầng mây xa–gần, cấm đường cắt thẳng. |
| **6** | **Ảnh chân dung bị bóp méo** (kéo dãn dọc / bóp ngang trong Hồ sơ). | **Trực tiếp** | Khóa cứng `Image.preserveAspect = true` trên mọi `Portrait` / `Avatar` / `Paperdoll` / `VN Character Bust`; chuẩn hóa aspect container trùng tỷ lệ ảnh gốc (`1:1` cho avatar, `3:4` hoặc `2:3` cho bán thân VN). |
| **7** | **Bảng Độ Kiếp**: chữ quá "dev" (`963.36/3600.0`, `<= 0.0`, `Tinh huyết...`) & lỗi nút `Xác nhận Độ Kiếp`. | **Trực tiếp (UI Two-Layer)** | Áp dụng **UI Hai Lớp (`PRES-002`)** dọn toàn bộ biến nội bộ khỏi bề mặt Độ Kiếp (chỉ nêu mục tiêu đột phá, gợi ý khắc chế & cảnh báo phạt gọn bằng ngôn từ tu tiên; số làm tròn sạch đưa vào tooltip/chi tiết); tách nút `Xác nhận Độ Kiếp` rõ ràng có phản hồi thị giác trạng thái khóa/sẵn sàng. *(Sửa wiring code khi mở khóa code ở `R-08`.)* |
| **8–9** | **Combat quá dễ**: Boss chết sau 2 hit, Trượng/skill quá mạnh, quái đi quá chậm. | *Phối hợp `R-06A`* | Thuộc cân bằng số ở `R-06A`; `R-07` đảm bảo **hit-stop hình ảnh** và **tín hiệu VFX/SFX trúng đòn** tách khỏi stun logic để cảm giác giao tranh rõ nhịp nhưng không phá công thức combat. |
| **10** | **Tổ chức đội ngũ & ngân sách**: chuyên môn hóa song song, tránh helper nhỏ lẻ. | *Tham chiếu `R-05 / R-08`* | `R-07` khóa sẵn bảng benchmark & cổng kiểm định `Agent Sprite Forge` + `OpenGame` để khi mở khóa sản xuất không lãng phí token/credit vẽ lại hàng loạt. |

---

## 2. Art Bible Chủ đạo: Thủy Mặc / Mực Nước / Tranh Cổ (`PRES-003`)

### 2.1. Triết lý Thị giác Thống nhất (`CONFIRMED` định hướng Thủy mặc / Tranh cổ theo `D-R07-01` · Chi tiết bố cục khung & màu HEX là `CANDIDATE / PROPOSED` chờ Mockup `600 / 800 / 1150`)

Toàn bộ *Bách Luyện Tiên Đồ* vận hành trên cùng một ngôn ngữ **Thủy mặc & Tranh cổ phương Đông** (*Ink Wash · Mineral Watercolor · Aged Xuan Paper*), trong đó **nét bút, độ loang mực và khoảng trắng (lưu bạch / sương mù)** quyết định chiều sâu chứ không dùng ánh sáng neon hay hiệu ứng nhựa bóng hiện đại:

1. **Cảnh nền Địa hình 4 Lớp (`Sky`, `Far`, `Near/Mid`, `Ground`):**
   - Áp dụng phép phối cảnh **Tam Viễn** của tranh sơn thủy cổ:
     - **`Sky` (Tầng Trời):** Bầu trời lụa/giấy cổ chuyển sắc dịu (thiên thanh ban ngày, hổ phách hoàng hôn, mặc lam đêm trăng) cùng các lớp mây cuộn vẽ bằng nét cọ khô–ướt mềm, không viền đen cứng.
     - **`Far` (Núi xa / Viễn cảnh):** Độ tương phản thấp, nét mờ tan vào sương lam (`#5A6E73` – `#8B9CA0`), gợi cảm giác đại lục mênh mông (`GEO-001`) mà không tranh chấp thị giác với nhân vật.
     - **`Near` (Rừng cây / Kiến trúc trung cảnh):** Đậm hơn tầng `Far` một nấc, thể hiện rõ đặc trưng sinh cảnh (`Plains`, `Forest`, `Lake`), nét cọ lá/thân cây có độ rỗng tự nhiên.
     - **`Ground` / `Ground2` (Mặt đất chiến đấu):** Có đường chân đất (ground baseline) rõ ràng cho Hero & Quái bám trụ, chi tiết vừa phải ở vùng sát bàn chân, dìm tối nhẹ phía dưới để thanh máu / shadow / VFX nổi bật.
2. **Nhân vật & Quái vật 2D (`PROTAG-001`, `W7-368`):**
   - Phong cách **Tiên hiệp Chibi cách điệu tỷ lệ `~1:2.2`** (thừa kế chọn lọc tỷ lệ dễ đọc ở cửa sổ nhỏ `600px` từ `W4_ART_DIRECTION_BRIEF`, nhưng chuyển chất liệu tô sang **màu nước khoáng vật + viền mực tàu biến thiên dày-mỏng tự nhiên** thay cho tô phẳng vector bóng).
   - **Quy tắc Silhouette & Readability:** Đường viền ngoài bằng mực tàu trầm (`#1A1614`, độ dày nhất quán `2–3px` trên canvas `360×500`), trang phục/lông thú dùng mảng màu trung tính–trầm kết hợp 1–2 điểm nhấn khoáng sắc (ngọc bích, chu sa, lam chàm) để tách bạch tức thì khỏi nền `Plains / Forest / Lake`.
   - **Nguồn sáng thống nhất:** Ánh sáng chính dịu từ **trên-trước (`top-left ~11h`)** để khi lật ngang sprite (`scale.x = -1`) bóng đổ không bị mâu thuẫn gắt.
3. **Chân dung Visual Novel (`JOUR-004`):**
   - Vẽ ở tỷ lệ bán thân chi tiết cao hơn (`512×680` hoặc `512×768`, tỷ lệ chuẩn **`3:4` hoặc `2:3`**), giữ **cùng thiết kế trang phục, kiểu tóc, vũ khí biểu trưng và bảng màu khoáng vật** với sprite chibi ngoài chiến trường (để người chơi nhìn chân dung là nhận ra ngay nhân vật ngoài trận).
   - Áp dụng nét phác thảo mực tàu thanh thoát trên nền loang mực nhẹ ở phần rìa (soft brush vignette phía sau lưng nhân vật trong ảnh bust hoặc nền trong suốt alpha sạch).
4. **Chất liệu Khung Giao diện (UI Chrome):**
   - **Hai chất liệu chủ đạo kết hợp:**
     - **Mực Đậm & Đá Ngọc Bích Trầm** cho **HUD nổi và cửa sổ thao tác thường trực** trên nền desktop (`HUD`, `Bag`, `World Map` header): giữ bề mặt tối có độ mờ kiểm soát để không chói mắt khi treo máy cạnh cửa sổ làm việc, viền **Đồng Cổ (`#B89352`)** mảnh kết hợp nét bút lông gãy gọn ở góc khung.
     - **Giấy Tuyên Cổ Ám Mực (Aged Warm Xuan Paper)** cho **lòng hộp thoại Visual Novel, Thư tín/Bí tịch, Ký sự hành trình & Cuộn thông báo**: tạo cảm giác đang giở một trang cổ thư / hành trình lục, nhưng luôn giữ vùng chữ có độ tương phản cao (hoặc lót dải giấy ngà sáng chữ mực tàu `#1E1A17`, hoặc nền mực trà thẫm chữ ngà `#EAE2CE` — quy định cụ thể ở Bảng màu §2.2).
   - **Điểm nhấn Ấn Chu Sa (`#A62C22`):** Chỉ dùng cho ấn triện hoàn thành/cảnh giới, nút xác nhận quyết định quan trọng (`Đột Phá`, `Xác Nhận`), thông báo mới (`!`) và tiêu đề chương/địa danh, **tuyệt đối không lạm dụng phủ đỏ cả khung**.

---

### 2.2. Master Color Palette (`CANDIDATE / PROPOSED — CHƯA KHÓA CỨNG` theo `D-R07-01`)

> **Ranh giới khóa chuẩn (`D-R07-01`):** Bảng màu HEX dưới đây hiện là **ỨNG VIÊN (`CANDIDATE / PROPOSED`), CHƯA KHÓA CỨNG**. Bắt buộc phải dựng **Mockup thực tế ở cả 3 kích thước cửa sổ (`600 / 800 / 1150`)** để Owner duyệt trực quan độ tương phản, chất giấy/mực và độ dịu mắt trên Windows Transparent Overlay trước khi áp dụng sản xuất cho toàn game.

Bảng màu ứng viên được thiết kế theo nguyên tắc **chống mỏi mắt khi AFK nhiều giờ**, **hài hòa trên Windows Transparent Overlay**, và **không dùng màu neon RGB thuần (`#00FF00`, `#FF00FF`, `#00FFFF`)**:

#### A. Nhóm Nền Giấy, Mực & Vật liệu Khung

| Tên màu | Mã HEX | Vai trò sử dụng | Ghi chú tương phản |
| --- | :---: | --- | --- |
| **Mặc Đậm (Deep Void Ink)** | `#0B1215` | Nền chính HUD nổi, thẻ nhân vật, ô chứa đồ (`opacity 92%–96%`) | Đạt tương phản `> 11:1` với chữ Tuyên Chỉ Sáng |
| **Mặc Trung (Slate Wash)** | `#162328` | Nền phụ, bảng lót chi tiết trang bị, header phụ | Phân tách lớp với Mặc Đậm mà không cần viền dày |
| **Mặc Nhạt / Sương Lam (Mist Wash)** | `#283D44` | Trạng thái hover nút HUD, track thanh tiến độ, sương mù bản đồ | Không vượt luminance 25% để giữ chữ đọc rõ |
| **Tuyên Chỉ Sáng (Aged Ivory Xuan)** | `#EAE2CE` | **Chữ nội dung chính trên nền tối** & mặt giấy thư/Ký sự sáng | Độ sáng dịu hơn `#FFFFFF` thuần, chống lóa mắt ban đêm |
| **Tuyên Chỉ Trà Cổ (Tea-Stained Paper)** | `#D5C7AA` | Nền lòng cuộn giấy VN / Bảng Ký sự sáng, chữ phụ trên nền tối (`#CFC5B0`) | Dùng với chữ mực `#1D1916` đạt tương phản `> 8.5:1` |
| **Mực Tàu Đậm (Calligraphy Black)** | `#1D1916` | Viền nhân vật/quái, chữ nội dung trên nền giấy Tuyên Chỉ sáng | Mềm mại hơn `#000000`, giữ chất mực tự nhiên |
| **Mực Xám Ghi (Secondary Ink)** | `#8D8678` | Chữ chú thích phụ / nhãn không hoạt động trên nền tối; hoặc `#575046` trên nền giấy sáng | Luôn kiểm tra WCAG `>= 4.5:1` |

#### B. Nhóm Điểm nhấn Chức năng, Đồng cổ, Ngọc bích & Chu sa

| Tên màu | Mã HEX | Vai trò sử dụng |
| --- | :---: | --- |
| **Đồng Cổ (Antique Bronze)** | `#B89352` | Viền khung 9-slice, họa tiết góc, khung trang bị cơ bản |
| **Vàng Kim Dịu (Muted Imperial Gold)** | `#E2C178` | Viền ô đang chọn, điểm nhấn tên nhân vật chính, nút sẵn sàng Độ Kiếp |
| **Chu Sa Ấn Triện (Cinnabar Seal)** | `#A62C22` | Ấn triện cảnh giới, dấu `!` kỳ ngộ, nút quyết định sinh tử / Độ Kiếp, HP nguy hiểm |
| **Ngọc Bích Trầm (Deep Jade)** | `#2B6E63` | Nút hành động chính (`Trang bị`, `Xác nhận`), thanh tiến độ khám phá map |
| **Huyết Thanh HP (Vitality Red-Jade)** | `#9E3834` *(hoặc `#3B7A57` cho thanh HP bình thường, chuyển `#B84A39` khi `<= 30%`)* | Thanh Sinh lực (giữ nhất quán trên HUD và dưới chân actor; không chói) |
| **Linh Khí Thanh Lam (Qi Teal)** | `#2D6F8A` | Thanh Linh lực (`Tu Sĩ`) — ẩn hoặc hiện dịu mờ cho thuần `Võ Tu` (`CULT-002`) |
| **Thần Thức Tử Lam (Spirit Sense Indigo)** | `#5D548E` | Thanh / biểu tượng **Thần Thức** (`CULT-002`, `WORLD-011`) |

#### C. Nhóm Ngũ Hành Tiết chế Cổ phong (Sắc khoáng vật)

*(Dùng cho ấn ký Linh căn khi đã khai mở theo `CULT-001`, VFX ngũ hành, tag khắc chế Thiên Quan — tuyệt đối không dùng neon bão hòa 100%.)*

| Hệ | Tên sắc khoáng vật | Mã HEX chính | Mã HEX ánh dịu (VFX/Glow) |
| :---: | --- | :---: | :---: |
| **Kim** | Bạch Kim Cổ / Vàng Khoáng | `#D4B872` | `#F0DFB0` |
| **Mộc** | Lục Tùng / Thanh Trúc | `#4B8B63` | `#7FBF94` |
| **Thủy** | Thanh Hoa / Mặc Lam | `#3F7E9E` | `#74B4D1` |
| **Hỏa** | Chu Sa / Xích Thổ | `#B84535` | `#DF7A5E` |
| **Thổ** | Hoàng Thổ / Hổ Phách | `#A67C46` | `#CFA66E` |
| **Vô** *(Trung tính)* | Vân Khói / Xám Sương | `#8B9598` | `#B8C1C4` |

#### D. Nhóm 6 Bậc Phẩm chất Vật phẩm (`Phổ thông → Bất hủ`)

*(Tiết chế độ bão hòa từ bộ W4 để hòa nhập tranh cổ nhưng vẫn phân biệt rõ ngay ở cửa sổ `600px`.)*

| Bậc phẩm chất | Tên hiển thị | Mã HEX Viền / Tiêu đề |
| :-: | --- | :---: |
| 1 | **Phàm phẩm / Phổ thông** | `#8E9B9D` *(Xám đá)* |
| 2 | **Linh phẩm / Tinh lương** | `#4E9F72` *(Ngọc lục)* |
| 3 | **Huyền phẩm / Hiếm** | `#4A86B8` *(Thanh lam)* |
| 4 | **Địa phẩm / Cực phẩm** | `#8D5FB8` *(Tử vân)* |
| 5 | **Thiên phẩm / Truyền thuyết** | `#D4A446` *(Hoàng kim cổ)* |
| 6 | **Tiên phẩm / Bất hủ** | `#C44943` *(Chu sa đỏ thẫm — tách biệt hoàn toàn với đồ thường)* |

---

### 2.3. Đặc tả Thị giác `Tâm Ma` (`WORLD-011`) vs Ảo cảnh `Tẩu Hỏa Nhập Ma` (`WORLD-012`, `CULT-007`, `Q-R02-04`)

Theo quyết định đã chốt **`Q-R02-04`** và `CULT-007`, **`Tâm Ma`** và **`Tẩu Hỏa Nhập Ma`** là hai trạng thái tách biệt hoàn toàn về cả cơ chế lẫn biểu hiện thị giác:

| Tiêu chí | `Tâm Ma` (`sts_tam_ma` · `WORLD-011`) | `Tẩu Hỏa Nhập Ma` (`sts_tau_hoa_nhap_ma` · `WORLD-012`) |
| --- | --- | --- |
| **Bản chất hiển thị** | **Kín đáo, nội tâm** — chỉ suy yếu Thần Thức & kháng tinh thần. | **Ảo cảnh loạn khí toàn cục** — mất kiểm soát nội tức, bóp méo cảm nhận thế giới. |
| **Lớp phủ màn hình (Screen Vignette)** | **Không có.** | **Có (`Vignette Loạn Khí`):** Lớp mực loang đỏ thẫm–đen tím (`#5C1218` pha `#100B12`, opacity mép `0.45–0.65`) có vệt mực chảy nhẹ quanh 4 cạnh màn hình, vùng trung tâm chiến đấu vẫn giữ đủ độ sáng để thấy vị trí nhân vật. |
| **Hành vi Khung UI & Chữ** | Chỉ hiện **ấn ký rạn tím mờ** + hào quang tâm cảnh trên **biểu tượng Thần Thức** ở thẻ Hero (rê chuột đọc rõ tác động giảm kháng Thần Thức). | Viền khung HUD chính và thẻ Hero chuyển sắc **Mực Tím Huyết (`#6D222B`)**, phát **nhịp rung viền trang trí biên độ cực nhỏ (`1–2px` trên border/sprite frame)** và hiệu ứng vết mực nứt ở góc khung.<br>**QUY TẮC BẮT BUỘC (`CONFIRMED` — `D-R07-01`):** **Tuyệt đối KHÔNG làm rung hay nhòe chữ (`TextMeshProUGUI`) do ảo cảnh `Tẩu Hỏa Nhập Ma`** — cấm rung lắc, dịch subpixel hay làm mờ các nhãn tên nút, HP, chỉ số hoặc nội dung thoại cần đọc! |
| **Sắc thái Quái vật & Nền trận** | Không đổi màu hay hình dạng quái. | Áp **shader/tint dị biến nhẹ** lên quái vật (viền hào quang mực đen-đỏ, mắt/bóng đậm bất thường), bầu trời/nền trận dìm sắc độ lạnh u ám (`desaturate ~30%` + ám sắc mực đỏ sẫm) để người chơi nhận ra ngay quái đang mạnh lên và tỉ lệ rớt đồ đang suy sụp (`≈ 0`). |
| **Tín hiệu Âm thanh** | Chỉ có 1 tiếng ngân trầm ngắn khi mới phát sinh `Tâm Ma`. | Chuyển tầng âm thanh **Tẩu Hỏa Nhập Ma** (§5.4): bộ lọc low-pass dịu bớt âm thanh tự nhiên bên ngoài, lồng tiếng nhịp tim trầm / tiếng sáo rạn đứt quãng nhẹ nhàng, lập tức khôi phục khi giải trừ trạng thái. |

---

## 3. Quy chuẩn Nhân vật, Quái vật, VFX & Kiến trúc Tách `≥9` Vũ khí (`SLICE-004`, `BLTD-DEC-105..109`)

### 3.1. Bảo toàn Hợp đồng Hình ảnh & Địa hình (`BLTD-DEC-106`, `BLTD-DEC-107`, `UNIFIED_CHARACTER_VISUAL_CONTRACT`)

1. **Khóa Hợp đồng Nhân vật & Pivot (`UNIFIED_CHARACTER_VISUAL_CONTRACT` v0.9 + `ANIM-PREP-01`):**
   - **Định dạng:** PNG 8-bit **RGBA** có kênh alpha thật (`alpha_min == 0`, 4 góc ảnh `alpha <= 16`). **Cấm** dùng nền trắng, nền đen additive giả trong suốt cho nhân vật, hoặc checkerboard giả.
   - **Pivot chân cứng:** **`Bottom-Center (0.5, 0.0)`**, bàn chân/móng vuốt thực tế chạm sát đáy khung (`bottom_gap <= 6px`, đo tại ngưỡng `alpha > 16`), khớp tuyệt đối điểm chân logic trên `BattleArea`.
   - **Hướng mặt & Lật ngang:** Mọi asset nhân vật/quái vật vẽ chuẩn **hướng sang PHẢI (`Facing Right`)**; khi quay trái chỉ lật `Cultivation Sprite Body` (`scale.x`), **cấm lật thanh HP, nhãn cấp/tên, hoặc damage text**, và **cấm tắt GameObject logic** chỉ để ẩn thân trong VFX.
   - **Sạch pixel rác (`#429` #1):** Mọi icon/sprite trước khi đưa vào `Assets/Resources/` phải qua script kiểm alpha bounding box, tự xóa các đảo pixel rời cô lập (`area <= 4px` hoặc `alpha <= 16` ở rìa) để không kéo giãn sai `bbox`.
2. **Xử lý Seamless Địa hình Vertical Slice (`TL-16 / TL-17`) & Bầu trời Mây (`#429` #5):**
   - Các bộ địa hình dùng trong Slice gồm **`Plains`**, **`Forest`** và **`Lake`**:
     - `Plains`: `Ground2.png` (`2172×724`) đã có seamless; kiểm tra lại `Ground.png` (`2172×530`), `Ground3.png` (`2172×724`), `sky.png` (`2172×274`).
     - **`Forest`** (`ground_j.png`, `ground_j1.png`, `ground_j2.png`, `sky_j.png` — đều `2172×724`) & **`Lake`** (`ground_l.png`, `ground_l2.png`, `ground_l3.png`, `sky_l.png` — đều `2172×724`): **Bắt buộc sửa seamless thật ở hai mép trái–phải ngay trên file ảnh nguồn** (quy trình tương tự `Tools/make_plains_ground2_seamless.py`, kiểm chứng lặp `3×1` không lộ đường cắt ở cả `600 / 800 / 1150`), **tuyệt đối CẤM bù `+1px` hay `epsilon` bằng code** (`BLTD-DEC-107`).
   - **Bầu trời & Mây khối (`#429` #5):** Thay bộ mây 2 trạng thái cắt ngang bằng **2–3 dải mây khối thủy mặc (cumulus)** có ánh sáng đỉnh trắng ngà ấm – bụng mây đổ bóng lam-xám chuyển sắc mềm, mép trái–phải hòa tan hoàn toàn (alpha feather hoặc toroidal horizontal wrap seamless), tuyệt đối không lộ đường cắt thẳng giữa các lớp mây.
3. **VFX trên Windows Transparent Overlay (`Track 11` & Ngũ hành):**
   - Mọi VFX mới phục vụ `R-07 / SLICE` phải xuất **PNG RGBA alpha thật** (nếu chuyển thể hoặc tái tạo từ `Track 11`, phải loại bỏ nền đen `#000000` additive và loại bỏ mọi dấu attribution/AI badge theo `Track11_BattleVfx/README.md` §Visual review boundary), vì additive-black render lên cửa sổ `TransparentWindow` trên nền desktop sáng sẽ bị mất sáng hoặc xuất hiện hình vuông xám bẩn.
   - Kích thước tối đa texture VFX: `256×256` đến `512×512` (không giữ `1024×1024` không cần thiết để nhẹ GPU/VRAM khi chạy AFK nhiều giờ). Mọi hiệu ứng phải hủy sạch khi actor chết, đổi map hoặc tái dùng pool.

---

### 3.2. Kiến trúc Tối ưu Chi phí Sản xuất cho 10 Vũ khí Sơ khởi (`SLICE-004`, `D-R06-08`, `D-R07-01`)

Thay vì vẽ 9–10 bộ sprite animation toàn thân riêng biệt (làm tăng gấp 3–4 lần khối lượng frame và chi phí kiểm định), kiến trúc chuẩn hóa tách **`WeaponTemplate` (`wpn_*`)** thành 2 tầng dữ liệu–trình bày:

1. **Tầng Dữ liệu & Cảm giác Vũ khí (`10 WeaponTemplate` sơ khởi theo `D-R06-08`):**
   - Mỗi vũ khí sơ khởi gắn với các biến thiên xuất thân (`PROTAG-001`, `SLICE-004`) có:
     - **Icon riêng (`128×128`)** mang hình dáng đặc trưng (Mộc kiếm, Đao nhỏ, Sài đao, Thiết chùy, Trường thương, Ngư xà ba ngạnh, Cung tre, Đoản nỗ, Trúc trượng, Thiết tuyến hộ thủ).
     - **Chỉ số & nhịp đánh riêng** (tầm đánh, tốc độ ra đòn, xuyên giáp/phép, cơ chế võ học cơ bản).
     - **Sprite vũ khí cầm tay (Weapon Socket Layer) hoặc Vệt đánh VFX + SFX riêng** để người chơi nhìn và nghe thấy sự khác biệt rõ ràng ngay từ đòn đánh đầu tiên.
2. **Tầng Động tác Cơ thể (`4 Họ Động tác Nền — Animation Pose Families`, `CONFIRMED` định hướng theo `D-R07-01` & `D-R06-08`):**
   - Ánh xạ toàn bộ `≥9` vũ khí vào đúng **4 bộ động tác cơ thể dùng chung** (`CultivationSpriteBridge` mở rộng theo ranh giới của `UNIFIED_CHARACTER_VISUAL_CONTRACT` §Minimal future boundary — **giữ nguyên 1 nhân dạng Hero**, không biến thành class khác):

| Mã Họ Động tác (`AnimationPoseFamily`) | Cơ chế Animation dùng chung | 10 `WeaponTemplate` sơ khởi ánh xạ vào (`SLICE-004`, đồng bộ `R-06A` & `R-06D`) | Khác biệt nhận diện cho từng Vũ khí |
| --- | --- | --- | --- |
| **`pose_onehand_slash`** *(Đơn thủ trảm / thích / bổ)* | Thế đứng bộ tấn gọn, vung tay phải 1 nhịp chém ngang/chéo, đâm thẳng hoặc bổ xuống | 1. **Mộc Kiếm Trầm Hương Cũ** (`wpn_starter_moc_kiem_cu`)<br>2. **Đoản Đao Lưỡi Khuyết** (`wpn_starter_doan_dao_thao_khau`)<br>3. **Sài Đao Lưng Dày** (`wpn_starter_sai_dao_tieu_phu`)<br>4. **Thiết Chùy Bễ Lò** (`wpn_starter_thiet_chuy_phu_lo`) | Vệt chém VFX (tia kiếm mảnh thanh thoát vs vòng cung đao sắc vs nhát bổ đầm vs chấn động cùn + bụi đất của chùy) + `CombatSfx/Sword` biến thể đâm/chém/đập. |
| **`pose_polearm_thrust`** *(Trường cán đâm / quét)* | Thế cầm 2 tay rộng vai, đưa mũi vũ khí về trước, đâm xuyên hoặc quét rộng | 5. **Trường Thương Rỉ Điếm Canh** (`wpn_starter_truong_thuong_ri`)<br>6. **Ngư Xà Ba Ngạnh** (`wpn_starter_ngu_xa_lam_tam`) | Cán gỗ/mũi sắt hoặc ba ngạnh trên socket tay, tầm đánh dài hơn kiếm (`1.25x–1.35x`), VFX tia xuyên dài vs sóng nước tách đôi + SFX vút gió nặng. |
| **`pose_ranged_draw`** *(Viễn trình giương bắn)* | Thế đứng nghiêng thủ, kéo dây/ngắm đường thẳng, giật nhẹ khi nhả đòn | 7. **Cung Tre Gân Nai** (`wpn_starter_cung_tre_tho_san`)<br>8. **Thợ Thuyền Đoản Nỗ** (`wpn_starter_doan_no_cu`) | Hình dáng cung dài vs nỏ ngang, đạn bay riêng (`arrow` mảnh liên tiếp vs `bolt` ngắn xuyên giáp) + SFX bật dây cung vs lẫy cò nỏ. |
| **`pose_qi_channel`** *(Nội khí / Cận quyền / Pháp trượng)* | Thế tụ kình/khí bằng tay hoặc vung trượng dẫn nội tức/linh khí | 9. **Trúc Trượng Bọc Đồng** (`wpn_starter_truc_truong_hanh_y`)<br>10. **Thiết Tuyến Hộ Thủ** (`wpn_starter_ho_thu_vo_quan`) | Đầu game đánh kình lực vật lý `0` Linh lực (`CULT-001`); sau khi mở Linh căn tại `TL-17` hỗ trợ dẫn linh cầu mực-linh khí cho `Tu Sĩ` hoặc quyền chưởng `Võ Tu`. |

- **Lợi ích thực dụng:** Giảm từ **9–10 bộ frame** xuống còn **4 họ động tác** (tổng cộng ~80–110 keyframe prototype thay vì ~250–300 frame), giữ nguyên `WeaponFamily` hiện có (`Sword`, `Bow`, `Staff`, `Unarmed`) làm lớp fallback tương thích ngược cho save/test cũ.

---

### 3.3. Quy chuẩn Placeholder, Cấu trúc Thư mục & Kiểm định (`BLTD-DEC-105..109`)

- **Placeholder Chuẩn hóa (`BLTD-DEC-105`):** Bắt buộc nền đỏ cảnh báo (`#B82020`) viền đen, chữ đen in đậm ghi chính xác `assetId` (ví dụ `chr_hero_polearm_idle`, `wpn_starter_truong_thuong_ri`), giữ đúng **kích thước khung & pivot thật (`Bottom-Center`)** của asset đích để không làm sai hitbox/layout và nhìn thấy ngay trong Play Mode.
- **Cấu trúc Thư mục & Định dạng (`BLTD-DEC-106`):**
  - **Không chuyển sang Addressables.** Giữ nguyên `Assets/Resources/` (runtime `Resources.Load`), `Assets/StreamingAssets/` (Opening / ArtSource), `Assets/BGM/`.
  - Ảnh 2D/UI: **PNG RGBA 8-bit** (`Texture Type: Sprite (2D and UI)`, `Read/Write: false`, `MipMaps: false`, `Compression: Normal Quality` — tránh `Uncompressed` trừ trường hợp cần thiết đã duyệt để kiểm soát kích thước build Windows RC4 `~1,06 GB`).
  - Nhạc nền/Môi trường: **OGG Vorbis** loop mượt; SFX: **WAV / OGG** độ trễ thấp.
- **Bảo toàn `.meta` / GUID (`BLTD-DEC-109`):** Khi thay thế Placeholder → Production, ghi đè đúng file tại đường dẫn đã đăng ký trong catalog hoặc cập nhật tham chiếu qua ID/catalog mà không xóa `.meta` gây missing reference trong `MainGame.unity`.
- **Quy trình Kiểm định Bắt buộc (Chỉ đọc trước import):**
  1. `python3 create-game-assets/scripts/asset_report.py <file.png> --require-alpha --json` (kiểm kích thước, alpha min/max, phát hiện nền đục/checkerboard giả).
  2. `python3 Tools/validate_animation_prep.py --subject <hero|wolf> --input <dir> --min-frames 3` (kiểm `bottom_gap`, `scale drift`, `pivot drift`).
  3. `python3 Tools/check_unity_project.py` (kiểm 0 lỗi GUID/.meta sau khi đưa vào Unity).

---

## 4. Quy chuẩn Typography Tiếng Việt Sắc Nét (Khắc phục Lỗi Chữ Nhòe `#429`) & Khung Windows Overlay

### 4.1. Chẩn đoán Nguyên nhân Gốc rễ Lỗi Chữ Nhòe (Xác minh từ Mã nguồn `@ 64014d4`)

Từ kiểm tra trực tiếp `Assets/TextMesh Pro/Resources/TMP Settings.asset`, `LiberationSans SDF.asset`, `UIManager.cs` và `HudW3View.cs`, lỗi chữ nhòe tại `#429` xuất phát từ **4 nguyên nhân cộng hưởng**:

1. **Atlas Font không tối ưu cho dấu Tiếng Việt (`LiberationSans SDF`):** `TMP Settings.asset` đặt mặc định `LiberationSans SDF` (`_TextureWidth: 1024`, `_TextureHeight: 1024`, `_GradientScale: 10`, `m_fallbackFontAssets: []` trống). Dấu kép tiếng Việt (như *ồ, ệ, ử, ặ*) ở mật độ atlas 1024 thiếu khoảng padding/độ phân giải glyph đủ mịn.
2. **Ép Cỡ chữ Quá nhỏ kèm Outline dày (`HudW3View.cs`):** Nhiều nhãn HUD ép `fontSizeMin = 6..7.5px`, `fontSizeMax = 9..10px`, `ManaLabel = 10px`, `Health = 11px`, thậm chí `CooldownTimer` dùng `7–10px` kèm `outlineWidth = 0.2f` — ở kích thước `6–10px`, SDF outline `0.2` nuốt trọn khoảng trống giữa thân chữ và dấu thanh, làm chữ bị nhòe bết.
3. **Tọa độ Nửa Pixel (Subpixel Blurring) trong `UIManager.cs`:** `InstallReadableCanvas()` bật `ScreenSpaceOverlay` với `scaleFactor = 1` nhưng không bật pixel snapping; `MakeLabel` đặt `pivot = (0.5f, 0.5f)` và `PlaceUI` truyền các kích thước lẻ hoặc số thực thập phân (ví dụ `height = 15`, `17`, `cw - 43`, `w * 0.18f`). Khi `height` là số lẻ mà `pivot = 0.5`, toàn bộ đỉnh glyph bị dịch đúng `0.5px` trên màn hình, buộc GPU lọc bilinear làm mờ cạnh nét chữ.
4. **Hiệu ứng DWM Compositing trên `TransparentWindow` & DPI `125% / 150%`:** Trên màn hình Windows đặt DPI scale `125%` hoặc `150%`, hoặc khi chữ đặt trên nền alpha bán trong suốt quá thấp (`< 0.80`), bước dựng ảnh cửa sổ trong suốt làm mềm thêm các nét ngang mảnh của chữ không dấu-nhấn.

### 4.2. Bộ Quy chuẩn Typography Tiếng Việt (`CONFIRMED` định hướng sắc nét · Font & SDF cụ thể là `CANDIDATE / PROPOSED` chờ Mockup `600 / 800 / 1150`)

> **Phân tách hiệu lực (`D-R07-01`):**
> - **Đã `CONFIRMED` về định hướng:** Chữ tiếng Việt phải sắc nét theo 3 kích thước cửa sổ (`600 / 800 / 1150`) & 3 mức DPI (`100–150%`), khóa pixel-snapping (không tọa độ lẻ / không scale biến dạng), và **tuyệt đối không làm rung/nhòe chữ do ảo cảnh `Tẩu Hỏa Nhập Ma`**.
> - **Ứng viên `CANDIDATE / PROPOSED` — CHƯA KHÓA CỨNG:** Cặp font cụ thể (**`Noto Serif` + `Be Vietnam Pro` / `Noto Sans`**), thông số SDF Atlas và bảng cỡ chữ/bố cục dưới đây đang ở trạng thái **ứng viên**, bắt buộc phải dựng **Mockup thực tế ở `600 / 800 / 1150`** để Owner duyệt trực quan trước khi áp dụng sản xuất cho toàn game.

#### 1. Cặp Font Ứng viên Tiếng Việt Đầy đủ Dấu & Hán-Việt (`CANDIDATE / PROPOSED`)
*(Ưu tiên font mã nguồn mở giấy phép **SIL Open Font License — OFL 1.1**, hỗ trợ trọn bộ Unicode Latin Extended Additional tiếng Việt, giữ dấu Hán-Việt rõ ràng ở cỡ nhỏ.)*
- **Font Tiêu đề / Danh xưng Cổ phong (`Font_Title_Serif`):** **`Noto Serif`** *(hoặc **`Cormorant Garamond` / `EB Garamond`** phiên bản hỗ trợ đầy đủ tiếng Việt — ưu tiên `Noto Serif` vì độ dày nét ngang `stem` ổn định khi thu nhỏ xuống `600×338`)*. Dùng cho tên Map, Tiêu đề bảng, Tên cảnh giới, Tên chương Ký sự.
- **Font Nội dung / HUD / Số liệu (`Font_Body_Sans`):** **`Be Vietnam Pro`** *(hoặc **`Noto Sans`** / **`Inter`**)* — thiết kế riêng cho khoảng cách dấu tiếng Việt thoáng, dấu mũ/móc không dính thân chữ ở `11–13px`, ưu tiên bật chữ số đều độ rộng (`tabular numbers`) cho HP, thời gian hồi chiêu và tiền tệ.
- **Fallback Chain trong `TMP Settings.asset`:** Thiết lập `Font_Body_Sans SDF` làm mặc định, gắn thêm `Font_Title_Serif SDF` và một fallback CJK/Hán-Việt nếu cần ký tự cổ tự trang trí.

#### 2. Cấu hình TextMeshPro SDF Atlas Chuẩn
- **Chế độ:** **Dynamic SDF** *(hoặc Static Multi-Atlas đã nạp đủ bảng ký tự Tiếng Việt + số + dấu câu)*, khóa `ClearDynamicDataOnBuild = false` nếu dùng Static Atlas, hoặc giữ `Dynamic` với bộ font `.ttf/.otf` đi kèm build.
- **Atlas Resolution:** Tối thiểu **`2048 × 2048`** (cấm `512` hay `1024` cho font tiếng Việt đa cỡ).
- **Sampling Point Size:** **`64 px` – `72 px`** (tạo trường khoảng cách mịn cho cả tiêu đề lớn lẫn chữ HUD).
- **Padding / Spread:** **`6 px` – `8 px`** (tương ứng `_GradientScale` chuẩn; tránh padding `< 4px` gây lem bóng sang ký tự bên cạnh).
- **Shader & Material Rules:**
  - Giữ `_FaceDilate = 0` và `_Sharpness = 0.15..0.25` (tăng nhẹ độ sắc cạnh vừa phải, không đẩy lên mức răng cưa).
  - **CẤM dùng `Outline` (`_OutlineWidth > 0`) trên chữ có `fontSize < 14px`!** Thay vào đó, dùng **nền panel tối sạch (opacity `>= 0.88`)** hoặc bóng đổ rất nhẹ `Underlay` (`OffsetX = 0, OffsetY = -1, Dilate = 0, Softness = 0`) trên nhãn nổi trên cảnh chiến đấu.

#### 3. Khóa Pixel-Perfect & Chống Tọa độ Lẻ
- Bật **`canvas.pixelPerfect = true`** cho `Readable HUD` (hoặc đặt `PixelSnap` tại helper `PlaceUI` / `HudW3View.Place`).
- Mọi helper đặt `RectTransform` chứa `TextMeshProUGUI` bắt buộc:
  - Dùng `anchoredPosition = new Vector2(Mathf.Round(x), Mathf.Round(y))` và `sizeDelta = new Vector2(Mathf.Round(w), Mathf.Round(h))`.
  - Khi `pivot = (0.5f, 0.5f)`, ưu tiên kích thước **số nguyên chẵn** cho chiều cao/rộng hộp chữ; hoặc dùng `pivot = (0f, 1f)` kết hợp tọa độ nguyên để cạnh trên-trái luôn khớp lưới pixel vật lý.
  - **Cấm** đặt `localScale` khác `(1, 1, 1)` lên bất kỳ panel hay nhãn chữ nào để scale giao diện (chỉ scale bằng layout kích thước pixel thực).

#### 4. Bảng Cỡ chữ Sàn Tối thiểu (`minFontSize`) & Ngưỡng Tương phản theo 3 Kích thước Cửa sổ

| Loại văn bản | Cửa sổ **`600×338`** *(Compact)* | Cửa sổ **`800×450`** *(Default)* | Cửa sổ **`1150×647`** *(Wide)* | Quy tắc `AutoSize` & Tương phản |
| --- | :---: | :---: | :---: | --- |
| **Chữ HUD nhỏ nhất** *(HP, Linh lực, Wave, Nhãn nút nhỏ)* | **`11 px`** *(Sàn tuyệt đối `>= 11px`, xóa sạch mức `6–10px` cũ)* | **`12 px`** | **`13–14 px`** | Tắt `enableAutoSizing` ở mọi chỗ có thể tính trước; nếu bắt buộc `AutoSize` cho tên map dài, khóa `fontSizeMin >= 11px` + `Ellipsis`. |
| **Nội dung Bảng / Hòm đồ / Tooltip Lớp 2** | **`11.5–12 px`** | **`13 px`** | **`14–15 px`** | Khoảng cách dòng `lineSpacing >= 8..12` để dấu dưới (nặng) không chạm dấu trên (mũ/hỏi/ngã) của dòng dưới. |
| **Thoại Visual Novel (`VisualNovelOverlayUI`)** | **`13 px`** | **`14–15 px`** | **`16–18 px`** | `lineSpacing = 14..18`, chiều rộng dòng tối đa `55–65` ký tự để đọc lướt tự nhiên không mỏi mắt. |
| **Tiêu đề Bảng / Tên Map / Tên Cảnh giới** | **`14–16 px`** | **`16–18 px`** | **`18–22 px`** | Tương phản nền–chữ tối thiểu **WCAG AA `>= 4.5:1`** (mục tiêu **`>= 7:1`** cho chữ `11–13px` trên nền HUD `#0B1215` hoặc giấy `#D5C7AA`). |

#### 5. Quy tắc Khung Cửa sổ Windows Overlay (`TRANSPARENT_WINDOW_OVERLAY_SPEC`)
- **Bảo toàn 9 ô ma trận kiểm chứng:** `w600 / w800 / w1150 × 100% / 125% / 150% DPI` (`Tools/verify_dpi_matrix_evidence.py`).
- **Vùng nhận click & Click-through:** Mọi vùng nền trong suốt ngoài `BattleArea` và panel UI mở phải trả quyền chuột về desktop; mọi nút/khay mở ra (kể cả `VisualNovelOverlayUI` hay khay `Hòm đồ` không pause) phải đăng ký qua `TransparentWindow.RegisterClickable()` và tắt `raycastTarget` trên chữ/ảnh trang trí không bấm.
- **Bảo toàn tỷ lệ ảnh:** Mọi ảnh chân dung (`Hero`, `NPC`, `Paperdoll`, `Avatar`) bắt buộc `Image.preserveAspect = true` (`#429` #6), khung chứa khóa đúng tỷ lệ gốc.

---

## 5. Quy chuẩn Giao diện Hai Lớp (`PRES-002`), Progressive HUD (`PRES-001`), Hòm đồ Không Pause (`Q-R02-02`) & Visual Novel Overlay (`JOUR-004`)

### 5.1. Quy chuẩn Ngôn ngữ UI Hai Lớp (`PRES-002`)

Bề mặt giao diện (**Lớp 1**) **cấm tuyệt đối** phơi biến số nội bộ, số thập phân dài kiểu debug (`963.36/3600.0`, `0.333`, `<= 0.0`) hoặc từ khóa code tiếng Anh (`baseDebuff`, `rootWeight`, `escrow`, `commit`). Mọi con số phục vụ tính toán build nằm gọn ở **Lớp 2 (Tooltip khi rê chuột / Ngăn Chi tiết mở rộng)** và được làm tròn sạch sẽ.

| Vị trí giao diện | Chuỗi kỹ thuật CẤM phơi ở bề mặt (`#429` / Legacy) | **Lớp 1: Bề mặt Tu tiên Tự nhiên** *(Gọn sạch cho mọi người chơi)* | **Lớp 2: Tooltip / Chi tiết Tính Build** *(Làm tròn sạch khi rê chuột / bấm Chi tiết)* |
| --- | --- | --- | --- |
| **Bảng Tu luyện & Đột phá (`UIManager.Tribulation`)** | `Căn cơ: 963.36/3600.0`, `Thương tích: 0.0 / cho phép <= 0.0`, `Tinh huyết: Không có khoản đốt cần quyết toán` | *"Bình cảnh Luyện Khí tầng 9: Linh khí đã viên mãn, có thể bước vào Thiên Quan Trúc Cơ (Độc chiến). Thất bại sẽ suy yếu tạm thời và hao tổn tu vi hiện tại."* + Nhắc gọn *"Mang theo Tĩnh Tâm Đan / Phù Hộ Mạch sẽ giảm áp lực Thiên Quan."* | **Linh khí tích lũy:** `963 / 3.600` (`27%`)<br>**Áp lực Thiên Quan:** Giảm `25%` công/thủ cơ bản *(tương khắc: giữ nguyên / giảm còn `15%` nếu dùng Ngọc Thanh Phù)*<br>**Rủi ro thất bại:** Hao `30%` tu vi tiểu cảnh giới *(lần kế `45%`, tối đa tụt 1 tầng)*. |
| **Linh căn (`CULT-001`)** | `rootWeights: [0.333, 0.333, 0.334]`, `ElementType.Vo` | *Trước trắc nghiệm:* **"Căn cốt chưa tỏ"** *(ẩn bảng hệ)*<br>*Sau trắc nghiệm:* **"Tam Linh Căn (Kim · Thủy · Thổ)"** hoặc **"Vô Linh Căn (Trung tính)"** | **Tương thích công pháp:** Kim `+15%` · Thủy `+15%` · Thổ `+15%`<br>**Vô Linh Căn:** Không cộng hưởng, không bị khắc hệ (`±0%`). |
| **Công pháp & Võ học (`CULT-002/003`)** | `CastTime: 1.250s, ManaCost: 0, Mastery: 42/100 (+0.125)` | **"Thanh Phong Tam Thức (Phần 1/3) · Thuần thạo: Nhập Môn"**<br>Tag gọn: `Võ Tu · Không tốn Linh lực` hoặc `Tu Sĩ · Tiêu hao Linh lực` | **Sát thương:** `145%` Vật lý *(tăng `+12%` từ độ thuần thạo)*<br>**Nhịp chiêu:** Vận `1.3 giây` · Hồi `6.0 giây` · Phá giáp `18%`. |
| **Thần Thức & Tâm Ma (`CULT-002/007`)** | `SpiritSenseDefense: 18.4, sts_tam_ma=true` | **"Thần Thức: Vững Vàng"** *(bình thường)* / **"Tâm Cảnh Dao Động (Tâm Ma)"** *(có ấn ký tím mờ)* | **Thần Thức:** `42` (Kháng công kích tinh thần `+18%`)<br>**Tâm Ma hiện hành:** Giảm `20%` Kháng Thần Thức *(không ảnh hưởng rơi đồ)*. |
| **Tẩu Hỏa Nhập Ma (`WORLD-012`)** | `sts_tau_hoa_nhap_ma=true, hitPenalty=-0.35, dropMult=0.01` | **"Nội Tức Nghịch Chuyển (Tẩu Hỏa Nhập Ma)"** *(kèm vignette mực đỏ-đen)* | **Ảnh hưởng:** Độ chính xác `-35%` · Yêu thú kích động mạnh hơn · **Hầu như không rơi bảo vật (`~0%`)** cho tới khi điều tức phục hồi. |
| **Pháp bảo lượt dùng (`ECON-002`)** | `remainingCharges: 2/3, DisableUntilRepair` | **"Hộ Tâm Ngọc Giản (Còn 2/3 lần)"** | **Tác dụng:** Kháng `1` đòn Thần Thức mạnh (`+120` lá chắn)<br>**Hết lượt:** Vô hiệu hóa — có thể mang về Lò Rèn sửa chữa. |
| **Tổng kết Ngoại tuyến (`JOUR-003`)** | `offlineCap=28800, lastClearedMapId=TL-11` | **"Trong lúc vắng mặt, hành trình tạm lắng — nhận phần tích lũy tĩnh tọa tại Thanh Dương Điền Viên."** | **Thời gian quy đổi:** `4 giờ 20 phút` *(trần `8 giờ`)*<br>**Thu được:** `+1 Bạc 40 Xu` · `+420 Tu vi cơ bản` *(không sinh vật phẩm rơi)*. |
| **Bản đồ & Kinh tế (`ECON-006`)** | `totalCopperCoins=12540, priceMult=1.15` | Hiển thị ghép bậc gọn: **`1 Vàng 25 Bạc 40 Xu`** · **`3 Linh thạch Hạ phẩm`** | **Giá địa phương tại Trung Tâm Thành:** Cao hơn mặt bằng chung `15%` đối với thảo dược rừng sâu. |

---

### 5.2. Ma trận Mở khóa Tuần tự `Progressive HUD` (`PRES-001`, `JOUR-005`, `uiProgressionJson`)

Khởi đầu game ở `TL-16 · Vọng Hồ Bình Xuyên`, giao diện phải tối giản hết mức để người chơi không bị ngợp bởi hàng chục nút chưa dùng tới. Các cờ hiển thị được lưu trong `uiProgressionJson` (khớp đúng 8 khóa chuẩn trong `SHARED_CANONICAL_CONTRACT.md` §4):

| Cờ hiển thị (`uiProgressionJson`) | Nút / Thành phần trên HUD | Trạng thái khởi đầu (`New Game` ở `TL-16`) | Thời điểm & Điều kiện Mở khóa trong Vertical Slice (`TL-16 → TL-17`) | Ghi chú UX bắt buộc |
| --- | --- | :---: | --- | --- |
| *(Luôn hiện)* | **Thẻ Nhân vật chính** (Tên, Avatar `preserveAspect`, HP, Trạng thái), **Tên Map & Tiến độ Wave**, **Cài đặt/Âm thanh/Thu phóng** | **HIỆN** | Ngay giây đầu tiên sau opening. | Gọn trong 2 góc trên; trên thẻ Hero lúc đầu **ẩn thanh Linh lực** nếu chưa có công pháp tiêu hao Linh lực. |
| `hud_bag` | **Hòm đồ & Trang bị** | **HIỆN (hoặc mở ngay sau biến cố mở đầu nhặt/nhận vũ khí đầu tiên)** | Khi nhân vật có vũ khí/kỷ vật xuất thân đầu tiên tại `TL-16`. | Mở dạng khay không pause trận đánh (`Q-R02-02`). |
| `hud_map` | **Bản đồ Thế giới** | **ẨN lúc cutscene mở màn → HIỆN ngay khi bước ra đường lữ hành `TL-16`** | Sau khi hoàn thành lựa chọn mở đầu đầu tiên. | Khi mở, tự center & zoom vào `TL-16` (`#429` #2). |
| `hud_chronicle` | **Ký sự Hành trình** *(tách độc lập theo `JOUR-005`)* | **HIỆN** sau sự kiện mở đầu đầu tiên | Ghi nhận nhật ký AFK, đầu mối chính tuyến đã lưu (`JOUR-002`) và kỳ ngộ đang mở. | **Tách riêng 100%** khỏi nút Tin đồn/Tình báo. |
| `hud_cultivation` | **Tu luyện / Linh căn / Công pháp** | **ẨN** | Khi gặp sự kiện trắc nghiệm/khai mở Linh căn tại **`TL-17`** (`CULT-001`) hoặc lĩnh hội mảnh bí tịch đầu tiên (`CULT-003`). | Trước khi mở `isSpiritRootRevealed`, không hiện bảng Linh căn 5 hệ. |
| `hud_craft` | **Nghề phụ (Rèn · Khảm · Luyện đan)** | **ẨN** | Khi mở khóa từng xưởng/lò tại trung tâm **`TL-17`** (`ECON-005`). | Mở dạng tab bên trong hoặc khay chung gọn nhẹ, **không pause AFK**. |
| `hud_rumor_intel` | **Tin đồn / Tình báo** *(tách độc lập theo `JOUR-005`)* | **ẨN** | Khi tới khu chợ / tửu lâu **`TL-17`** và chạm hệ thống nghe ngóng tin tức / Ám Lưu Hội (`POL-003`). | Phân biệt rõ huy hiệu *"Tin đồn truyền miệng (Chưa kiểm chứng)"* vs *"Tình báo Ám Lưu Hội (Đã xác thực)"*. |
| `hud_party` | **Tổ đội / Đồng hành** | **ẨN** | Khi hoàn thành chuỗi kỳ ngộ và mời thành công đồng đội thứ 2 (`JOUR-006`). | Thẻ nhân vật 2 & 3 trên góc phải chỉ bật khi có đồng đội gia nhập; tự hiển thị nhãn *"Tạm rời khi độc chiến"* khi vào Thiên Quan (`CULT-005`). |
| `hud_dao_heart` | **Đạo Tâm** | **ẨN hoàn toàn trong Slice đầu** | Giữ **ẨN** ở tầng Phàm nhân → Trúc Cơ (`SLICE-005`, `CULT-007`), chỉ ngầm ghi nhận dấu ấn lựa chọn (`krm_*`). | Chỉ bật ở giai đoạn cảnh giới cao hơn sau Vertical Slice. |

- **Xóa bỏ triệt để nợ UX cũ (`#429` #4):** Loại bỏ toàn bộ nút hotspot cố định và panel NPC góc dưới-phải chiếm chỗ của `UIManager.StoryOrigin.cs`. Thay vào đó, khi tại map có điểm tương tác / kỳ ngộ sẵn sàng, hiển thị **1 dấu ấn báo hiệu gọn** (hoặc dấu `!` chu sa trên NPC/biểu tượng kỳ ngộ trên cảnh) để người chơi chủ động bấm vào mở `VisualNovelOverlayUI`.

---

### 5.3. Bố cục `VisualNovelOverlayUI` (`JOUR-004`) & Hòm đồ Không Ngắt AFK (`ECON-005`, `Q-R02-02`)

> **Lưu ý hiệu lực (`D-R07-01`):** Các nguyên tắc hành vi (UI Hai Lớp `PRES-002`, Progressive HUD `PRES-001`, làm tối nhẹ nền AFK không pause combat, cấm auto-advance) đã **`CONFIRMED`**. Riêng **bố cục khung chi tiết và kích thước dải UI** dưới đây là **ỨNG VIÊN (`CANDIDATE / PROPOSED`), CHƯA KHÓA CỨNG** — phải dựng **Mockup thực tế ở `600 / 800 / 1150`** để Owner duyệt trực quan trước khi sản xuất toàn game.

Sơ đồ phân lớp **Canvas Z-Order** chuẩn đảm bảo hai trải nghiệm cùng lúc: **(1) Hòm đồ/Chế tạo luôn thấy chiến trường đang chạy, (2) Thoại VN tập trung nhưng không che chết nhịp sống AFK**:

```text
+-------------------------------------------------------------------------+
| Lớp 5: Modal Khẩn / System Menu / Xác nhận Độ Kiếp (chỉ khi bật)       |
+-------------------------------------------------------------------------+
| Lớp 4: VisualNovelOverlayUI (Chỉ bật khi đọc thoại / kỳ ngộ)            |
|   - Trái: Chân dung bán thân Hero (preserveAspect, 3:4)                 |
|   - Phải: Chân dung bán thân NPC (preserveAspect, 3:4, mờ nhẹ khi Hero nói)|
|   - Đáy: Khung thoại Giấy Tuyên Cổ / Mặc Đậm + Danh sách Lựa chọn       |
|          + Nút [Xem lại] [Tiếp tục (Bấm tay — CẤM auto-advance)] [Đóng] |
+-------------------------------------------------------------------------+
| Lớp 3: VN Dimming Scrim (rgba(8, 14, 18, 0.52) — tối nhẹ 45%–60%)      |
|        -> Vẫn nhìn thấy Hero & quái chiến đấu AFK mượt mà bên dưới!     |
+-------------------------------------------------------------------------+
| Lớp 2: Cửa sổ Thao tác Không Pause (Hòm đồ / Chế tạo / Ký sự / Tin đồn)|
|        -> Chừa rìa trên/hoặc nửa khung để luôn thấy HP & cảnh báo HUD   |
+-------------------------------------------------------------------------+
| Lớp 1: HUD Chính (Góc trên trái: Map/Wave · Góc trên phải: 1-3 Thẻ Hero |
|                   Cạnh phải: Nút chức năng đã mở theo Progressive HUD)  |
+-------------------------------------------------------------------------+
| Lớp 0: Thế giới Chiến đấu AFK 4 lớp (Sky/Far/Near/Ground + Actors + VFX)|
+-------------------------------------------------------------------------+
```

#### Quy tắc Tương tác Bắt buộc cho từng Lớp
1. **`VisualNovelOverlayUI` (Lớp 3–4, `JOUR-004`):**
   - **Độ tối nền (`Dimming Scrim`):** `alpha` cố định trong khoảng **`0.45 – 0.60`** (đề xuất **`0.52`**). Đủ làm nổi bật chân dung & chữ thoại, nhưng vẫn nhìn rõ thanh kiếm chém và nhịp bước chân AFK ở Lớp 0.
   - **Cấm Auto-Advance (`#429`):** Câu thoại chỉ chuyển sang câu kế tiếp khi người chơi **click chuột / bấm phím Space hoặc Enter**. Có nút **Lịch sử thoại** nhỏ ngay góc khung để đọc lại câu vừa qua.
   - **Chân dung (`preserveAspect = true`):** Nhân vật đang phát ngôn giữ `alpha = 1.0`, scale `1.0`; người đối thoại còn lại giảm nhẹ sắc độ (`#9AA3A6`) để mắt tự nhiên nhìn đúng người đang nói.
   - **Nút Đóng (`×` / `Tạm gác`):** Với hội thoại thông thường/mua bán/Ký sự luôn có nút Đóng rõ ràng ở góc trên phải khung (`#429` #3); với *Pending Decision* quan trọng (`OPEN-01`), thay nút đóng ngầm bằng lựa chọn rõ ràng (hoặc nút *"Tạm gác lại — suy nghĩ thêm"* nếu thiết kế kỳ ngộ cho phép giữ trạng thái chờ).
2. **Hòm đồ, Trang bị & Chế tạo Không Pause (`ECON-005`, `Q-R02-02`):**
   - Khi mở Hòm đồ / Rèn / Khảm / Luyện đan: **TUYỆT ĐỐI KHÔNG dừng `Time.timeScale` hay `CombatManager`**.
   - Bố cục ở `800×450` và `1150×647`: chừa tối thiểu **`48–60px` dải trên cùng** (hoặc hiển thị thẻ HP thu gọn ngay đầu khay Hòm đồ) để nếu Hero bị tụt máu dưới `30%` hay phát sinh `Tẩu Hỏa Nhập Ma`, người chơi nhìn thấy cảnh báo đỏ chu sa ngay lập tức mà không cần đóng Hòm đồ mới biết!
   - Tại `600×338`: dùng layout tab gọn (Tab *Trang bị* / *Hành trang* / *Nghề phụ*) giữ nguyên chiều cao ô vật phẩm đọc rõ chữ (`>= 11px`).

---

### 5.4. Định hướng Âm thanh Cổ phong (`PRES-003`)

Kế thừa ranh giới voice/gain trong `BETA_AUDIO_UI_ACCEPTANCE_PLAN.md` (3 kênh độc lập `BGM / SFX / Environment`), âm thanh được phân thành 4 tầng trải nghiệm để vừa thư giãn khi treo máy nhiều giờ, vừa sắc nét lúc cao trào:

| Tầng Trạng thái | Bối cảnh áp dụng | Nhạc nền (`BGM`) & Nhạc cụ | Âm thanh Môi trường (`Environment`) | Hiệu ứng (`SFX`) | Nguyên tắc chống mỏi tai |
| --- | --- | --- | --- | --- | --- |
| **1. Lữ hành & AFK Thư giãn** | Đánh quái thường, đi đường giữa `TL-16 ↔ TL-17`, đọc Ký sự/Hòm đồ | Cổ cầm, tiêu trúc, đàn tranh nhịp chậm (**60–75 BPM**), **nhiều khoảng lặng (`negative space`)** giữa các câu nhạc. | Gió đồng bằng (`Plains`), tiếng lá xào xạc & chim xa (`Forest`), sóng nước vỗ bờ (`Lake`), mưa nhẹ/mưa rào êm (`LightRain / HeavyRain`). | Tiếng vũ khí gọn gàng theo 4 họ, giảm bớt độ sắc tần số cao (`> 6 kHz`) ở đòn đánh lặp liên tục; tiếng sột soạt giấy cổ / chạm ngọc cực nhẹ khi bấm UI. | Giới hạn âm lượng BGM thấp hơn hoặc hòa với Environment; tránh loop ngắn `< 30s` dễ gây thuộc lòng khó chịu khi treo 4–8 tiếng. |
| **2. Giao lưu Trung tâm & VN** | Vào `TL-17`, tửu lâu, chợ, đối thoại NPC | Chuyển crossfade mượt sang giai điệu tỳ bà / sáo trúc ấm áp, sinh động nhẹ. | Tiếng phố chợ / nước chảy xa dịu nhỏ (`-6 dB` khi mở `VisualNovelOverlayUI`). | Tiếng lật trang giấy, đóng triện chu sa, tiếng xu/linh thạch chạm nhẹ khi giao dịch. | Crossfade `>= 1.5–2.0s`, không cắt ngang đột ngột câu nhạc cũ. |
| **3. Cao trào: Boss / Thiên Quan (`CULT-005`)** | Boss Động phủ (`TL-19`), **Map Thiên Quan Độc Chiến** bậc 2 | Trống trận cổ, tiếng huyền cầm dồn nhịp (**110–130 BPM**), âm hưởng trang nghiêm áp lực. | Tiếng sấm rền Thiên Kiếp, gió rít lớn, dìm tiếng sinh cảnh thường. | Tiếng sét nổ, va chạm linh khí/phá giáp uy lực hơn rõ rệt; tiếng chuông cảnh báo HP nguy kịch. | Chỉ kích hoạt trong phiên Boss/Thiên Quan; kết thúc lập tức fade mượt về Tầng 1. |
| **4. Ảo cảnh `Tẩu Hỏa Nhập Ma` (`CULT-007`)** | Khi trạng thái `sts_tau_hoa_nhap_ma` đang hiệu lực | Áp bộ lọc **Low-Pass** làm tối và méo nhẹ BGM hiện tại, chèn lớp âm nền **nhịp tim trầm + tiếng dây đàn rạn nhẹ**. | Âm thanh môi trường bị bóp nghẹt/lùi xa, tạo cảm giác tách rời thực tại. | SFX ra đòn nghe đục hơn khi đánh trượt (`-35% hit rate`), có tiếng rít khí nghịch nhẹ khi mới phát tác. | Không dùng tiếng hú chói tai kéo dài; tắt ngay toàn bộ filter khi giải trừ trạng thái. |

---

## 6. Cổng Benchmark Bắt buộc cho `Agent Sprite Forge` + `OpenGame` & Ranh giới Không Chặn Code (`D-R07-02`, `RESTART_READINESS` §5.1)

> **Quyết định điều phối (`CONFIRMED` theo `D-R07-02`):**
> 1. **Đã duyệt thử nghiệm Benchmark 1 Hero:** Cho phép chạy thử nghiệm kiểm chứng `Agent Sprite Forge` + `OpenGame` trên **1 Hero duy nhất (`idle / walk / run / attack / cast / hurt`)** theo **rubric 10 tiêu chí** bên dưới (bao gồm identity, anatomy, motion, pivot chân `Bottom-Center`, alpha/halo, seam/hit timing, import Unity, và provenance/license/chi phí).
> 2. **Điều kiện mở sản xuất hàng loạt:** **Chỉ sản xuất hàng loạt khi Owner trực tiếp nghiệm thu hình ảnh/chuyển động** của đợt benchmark này.
> 3. **Phương án dự phòng khi Benchmark không đạt (`FAIL`):** Nếu benchmark không đạt, **dùng pipeline cắt/chuẩn hóa ảnh hiện có (`Placeholder chuẩn BLTD-DEC-105` + pipeline hiện tại)** thay vì lặp lại chi phí sinh AI không hiệu quả.
> 4. **Ranh giới Không Chặn Tiến độ Lập trình (`Non-Blocking`):** **Tuyệt đối không để tiến độ sản xuất Art chặn toàn bộ các pha lập trình (`P1–P4`).** Các pha lập trình triển khai độc lập trên `Placeholder chuẩn BLTD-DEC-105` và thay thế asset theo đúng `.meta`/GUID (`BLTD-DEC-109`) khi Art đạt nghiệm thu.

### 6.1. Phạm vi Đợt Benchmark Thử nghiệm Đầu tiên (1 Subject Gate)

- **Đối tượng duy nhất:** **1 Human Hero chuẩn** (giữ thiết kế nhân dạng theo `UNIFIED_CHARACTER_VISUAL_CONTRACT` & bảng màu Thủy mặc §2.2).
- **6 Trạng thái animation cần xuất thử:**
  1. `idle` (loop `4–6` frames — thở, tà áo/dải lụa rung nhẹ)
  2. `walk` (loop `6` frames — bước đi lữ hành ổn định)
  3. `run` (loop `6` frames — di chuyển nhanh tiếp cận mục tiêu)
  4. `attack` (`5–6` frames — thử nghiệm với 1 họ động tác đại diện `pose_onehand_slash`)
  5. `cast` (`4–5` frames — tụ khí / phát quyết sơ cấp)
  6. `hurt` (`3` frames — giật nhẹ lùi và phục hồi về `idle`)
- **Pipeline ưu tiên (`RESTART_READINESS` §5.1):** Ảnh gốc đã duyệt (`create-game-assets` / ChatGPT reference) → Video/Keyframe qua `video2dsprite` / `generate2dsprite` (HD finish, **không mặc định pixel art**) → Hậu xử lý local Python/FFmpeg (key alpha mềm, crop/register đúng canvas `360×500` pivot `Bottom-Center`) → Kiểm định script + soi Unity PlayMode.

### 6.2. Bảng Tiêu chí Chấm điểm `PASS / FAIL Gate` (10 Hạng mục Bắt buộc)

Một đợt thử nghiệm chỉ được chấm **`PASS`** để xin Owner duyệt mở rộng khi đạt **10/10 hạng mục** dưới đây (trượt bất kỳ hạng mục **Bắt buộc (`HARD GATE`)** nào = **`FAIL`**, tuyệt đối không mang vào `Assets/Resources/`):

| # | Hạng mục Kiểm định | Cách đo / Công cụ | Ngưỡng Đạt (`PASS`) | Điều kiện Trượt (`FAIL`) |
| :-: | --- | --- | --- | --- |
| **1** | **Giữ Nhân dạng (Identity Lock)** | So sánh Contact Sheet `6` trạng thái với ảnh Master gốc (`build_preview_sheet.py`) | Giữ đúng khuôn mặt, kiểu tóc, màu áo đạo bào, họa tiết đai lưng & nét vẽ thủy mặc xuyên suốt 6 trạng thái. | Đổi màu áo, mất phụ kiện tóc, hoặc biến nét vẽ sang 3D/anime bóng mượt khác hệ. |
| **2** | **Giải phẫu & Ổn định Tỷ lệ** | `validate_animation_prep.py` + soi mắt người | Tỷ lệ đầu–thân ổn định (`~1:2.2`), **`scale drift <= 12%`** giữa các frame cùng chuỗi, không thừa/thiếu ngón tay/tay chân dị dạng. | Chênh chiều cao nhân vật `> 12%`, đầu phình to bất thường khi chuyển từ `idle` sang `attack`. |
| **3** | **Khóa Pivot `Bottom-Center` & 0 Trượt chân** *(HARD GATE)* | `validate_animation_prep.py` + test chạy trên sàn `BattleArea` | Pivot `(0.5, 0.0)`, **`bottom_gap <= 6px`** (`alpha > 16`), độ trôi tâm ngang **`pivot drift <= 8%`**, bàn chân trụ đứng yên khi `idle`/`cast`/`attack` (không trôi/giật). | Nhân vật bay lơ lửng (`bottom_gap > 6px`), hoặc bàn chân trượt ngang khi đánh/chạy. |
| **4** | **Khử Alpha / Halo & Rác Pixel** *(HARD GATE)* | `asset_report.py --require-alpha` + soi ghép thực tế lên **cả nền tối `#0B1215` lẫn nền `Plains`** | `alpha_min == 0`, 4 góc `alpha <= 16`, **0 viền trắng/xám bẩn (halo)** quanh tóc và gấu áo trên cả nền tối lẫn nền sáng, **0 pixel rác rời rạc**. | Còn viền răng cưa trắng khi đặt trên nền tối, hoặc sót nền checkerboard / chấm rác kéo giãn bbox. |
| **5** | **Đọc rõ ở `600 / 800 / 1150` & DPI `100–150%`** | Chụp thực tế trong scene `MainGame` qua `verify_dpi_matrix_evidence.py` | Silhouette, hướng mặt, chiêu đánh đọc rõ ngay ở cửa sổ **`600×338`** mà không bị bết nét hay hòa lẫn vào nền `Plains / Forest / Lake`. | Chi tiết quá mảnh biến mất ở `600px` hoặc màu thân trùng màu cỏ/đất. |
| **6** | **Motion & Loop Seam (`idle / walk / run / attack / cast / hurt`)** | Phát vòng lặp 10 chu kỳ liên tục ở `30/60 FPS` + soi keyframe `attack / cast / hurt` | Chuyển động mạch lạc, nhịp ra đòn/phát chiêu/giật lùi rõ ràng; frame cuối của `idle / walk / run` nối về frame đầu mượt mà, không khựng nhịp hay nhảy vị trí vai/đầu đột ngột. | Động tác cứng/vỡ nhịp, hoặc khựng rõ khi lặp chu kỳ và dịch vị trí nhảy cóc giữa frame cuối và frame 0. |
| **7** | **Hit Timing & Tách Hit-Stop Hình ảnh khỏi Stun Logic** *(OpenGame `game-feel-craft`)* | Kiểm tra `CultivationSpriteBridge` + `CombatManager` PlayMode | Hit timing khớp điểm chạm vũ khí; hit-stop chỉ dừng/rung cục bộ sprite tối đa vài khung hình ở tầng presentation; **0 thay đổi cooldown, damage, timer hay chain-CC** trong `CombatManager`. | Gắn timer sát thương vào animation complete hoặc gây đóng băng logic chiến đấu (`UNIFIED_CHARACTER_VISUAL_CONTRACT`). |
| **8** | **Unity Import & Project Integrity** | `check_unity_project.py` + `Unity 6000.5.0f1` Import | Đúng `Texture Type: Sprite (2D and UI)`, `MipMaps: false`, `Read/Write: false`, giữ nguyên `.meta`/GUID nếu thay tại chỗ, **0 missing reference / warning mới**. | Tự bật Read/Write, tạo `.meta` trùng, hoặc phá `HeroAnimation` hiện tại. |
| **9** | **Provenance & License (`BLTD-DEC-108`)** *(HARD GATE)* | Hồ sơ nguồn đối chiếu `D05_ASSET_PROVENANCE_REGISTER.md` | Ghi rõ tool/model, hash file gốc, prompt/seed, giấy phép sử dụng thương mại, **0 watermark / AI badge sót trên pixel**. | Thiếu ghi nhận nguồn gốc, còn logo công cụ, hoặc vi phạm điều khoản sử dụng. |
| **10** | **Trần Chi phí & Ngân sách VRAM/Build** | Báo cáo dung lượng PNG/Atlas + log token/credit API | Chi phí benchmark 1 Hero nằm trong trần được Owner duyệt trước lúc mở test; tổng dung lượng bổ sung không đẩy kích thước build Windows (`~1,06 GB` tại RC4) tăng bất thường; kích thước frame chuẩn hóa `<= 512px`. | Phát sinh chi phí vượt trần chưa duyệt hoặc xuất frame `2K/4K` thẳng vào `Resources/`. |

### 6.3. Quy tắc Phối hợp Chọn lọc `OpenGame` (Không tạo 2 Pipeline Trùng lặp)

Theo phân loại đã chốt tại `RESTART_READINESS.md` §5.1, chỉ chuyển thể **nguyên lý thủ công nghệ thuật (craft)** từ 10 handbook ưu tiên của `OpenGame` vào quy trình Unity/BLTD mà **tuyệt đối không cài bộ khung JS/Three.js/browser hay ngưỡng game ngắn hạn của `OpenGame`**:

- **`game-stylization`, `game-2d-animation`, `game-textures` → Nạp vào bước chuẩn bị của `Agent Sprite Forge`:** Khóa 1 master pose trước khi sinh loạt, kiểm start/mid/end của mỗi động tác, kiểm tra lặp `3×3` / `3×1` cho tile nền `Forest` & `Lake`, và cấm xóa watermark bất hợp pháp.
- **`game-feel-craft`, `game-3c-modules`, `game-audio` → Nạp vào tầng Presentation Unity:** Bổ sung hit-flash/hit-stop thuần hình ảnh và độ nặng SFX cho 4 họ vũ khí mà giữ nguyên toàn bộ công thức combat `CombatDamage`/`CombatBalance`.
- **`game-gates`, `review-rubric`, `game-flow` → Nạp vào cổng QA Playtest:** Chuyển hóa thành checklist kiểm tra trực quan (silhouette over background, contact sheet, audio fatigue check) trên Unity EditMode/PlayMode & Windows Player.

---

## 7. Tóm tắt Điểm đã Khóa Định hướng (`D-R07-01 / D-R07-02`) & Điểm Chờ Mockup / Nghiệm thu

1. **Đã `CONFIRMED` định hướng (`D-R07-01`):** Phong cách thủy mặc / tranh cổ (`PRES-003`), UI hai lớp (`PRES-002`), Progressive HUD (`PRES-001`), sắc nét chữ theo kích thước cửa sổ (`600 / 800 / 1150`) & DPI (`100–150%`), **tuyệt đối không làm rung/nhòe chữ do ảo cảnh `Tẩu Hỏa Nhập Ma`**, và kiến trúc **4 họ động tác nền cho 10 vũ khí sơ khởi (`D-R06-08`)**.
2. **Ứng viên `CANDIDATE / PROPOSED` — CHƯA KHÓA CỨNG (`D-R07-01`):** **Bảng màu HEX (§2.2)**, **cặp font (`Noto Serif` + `Be Vietnam Pro` / `Noto Sans`) (§4.2)** và **bố cục khung UI (§5.3)** đều ở trạng thái ứng viên — bắt buộc phải qua **bước dựng Mockup thực tế ở `600 / 800 / 1150`** để Owner duyệt trực quan trước khi áp dụng sản xuất toàn game.
3. **Cổng Benchmark `Agent Sprite Forge` + `OpenGame` & Ranh giới Không Chặn Code (`D-R07-02`):** Đã duyệt thử nghiệm benchmark trên **1 Hero (`idle / walk / run / attack / cast / hurt`)** theo rubric **10 tiêu chí** (§6). **Chỉ sản xuất hàng loạt khi Owner nghiệm thu hình ảnh/chuyển động**; nếu không đạt thì dùng **pipeline cắt/chuẩn hóa ảnh hiện có (`Placeholder chuẩn BLTD-DEC-105` + pipeline hiện tại)**, và **tuyệt đối không để tiến độ sản xuất Art chặn toàn bộ các pha lập trình (`P1–P4`)**.
4. **Trạng thái vòng duyệt hiện tại:** **`REWORK_APPLIED — Đã đồng bộ D-R07-01 & D-R07-02, chờ Review vòng 2`** trên PR `#440`.
