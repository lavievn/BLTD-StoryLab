# Bách Luyện Tiên Đồ — Đặc tả Kiến trúc Chính thức: Hệ thống Kinh Mạch & Đan Điền (R16-D6)

- **Mã tài liệu:** `R16-D6-MERIDIAN-DANTIAN-SPEC`
- **Đường dẫn đích:** `Docs/r16/R16_D6_MERIDIAN_DANTIAN_CANONICAL_SPEC.md`
- **Nhánh đối chiếu mã nguồn:** `feat/r15-integrated-living-world` @ `4a447be2`
- **Trạng thái tài liệu:** `CONFIRMED` *(cho các quyết định định hướng Cấp D đã được Owner phê duyệt: `D6-Q01=A` / `BLTD-DEC-126`, `D6-Q02=C` / `BLTD-DEC-127`, `D6-Q03=C` / `BLTD-DEC-128`)* · `PROVISIONAL` *(cho bảng thông số định lượng, tọa độ huyệt vị và hệ số cân bằng cụ thể)*
- **Nguồn đối chiếu Governance & Code:**
  - `Docs/r16/R16_D6_ROADMAP_AND_SYSTEM_SPECS.md`
  - `Docs/Governance/10_DECISION_LOG.md` (`BLTD-DEC-121` — D2 Phàm Nhân khởi đầu & mở cột Linh khí; `BLTD-DEC-125` — Lộ trình D6; `BLTD-DEC-126..128`)
  - `Docs/Governance/03_SYSTEM_RULES.md` (`PRES-001`, `CULT-001`, `CULT-002`, `CULT-005`, `WORLD-038`, `JOUR-003`)
  - `Assets/Script/Cultivation/MartialCultivationStorage.cs`
  - `Assets/Script/Cultivation/DualPathExperiencePolicy.cs`
  - `Assets/DataScript/EntityDataSO.cs`
  - `Assets/Script/SaveManager.cs`
  - `Assets/Script/UI/UiFeatureUnlock.cs` & `Assets/Script/UI/UiProgressionStorage.cs`

---

## 1. Tóm tắt Định hướng Owner Đã Phê duyệt (`D6-Q01..Q03`)

| Câu hỏi | Lựa chọn đã duyệt | Nội dung chuẩn hóa bắt buộc |
| :---: | :---: | :--- |
| **`D6-Q01`** | **Phương án A — Sơ đồ kinh mạch** (`BLTD-DEC-126`) | Biểu diễn dưới dạng **sơ đồ giải phẫu cơ thể & mạch lưu chuyển khí** (anatomical body & energy-flow diagram), gồm mạch nối tuần tự giữa các huyệt vị và Đan Điền; **tuyệt đối không** thiết kế thành cây kỹ năng nhân bản chỉ số (`stat-clone skill tree`). Quy mô đề xuất **6–8 huyệt vị** (`PROVISIONAL`). |
| **`D6-Q02`** | **Phương án C — Cùng cấu trúc, khác cách khai thác** (`BLTD-DEC-127`) | **Võ Tu** và **Tu Sĩ** dùng chung một cấu trúc giải phẫu **Kinh Mạch & Đan Điền** trên cơ thể nhân vật, nhưng **khác phương thức khai thác & vận hành**. Võ Tu thuần có thể đả thông kinh mạch và rèn luyện cấu trúc Đan Điền bằng Khí Huyết/Nội Kình mà **không cần mở Tu Sĩ**. Tuân thủ tuyệt đối khóa Phàm Nhân của D2 (`BLTD-DEC-121`): **0 hấp thụ Linh khí** trước khi mở khóa Linh khí (`hasUnlockedSpiritualQi`). Tách bạch rạch ròi **tồn tại cấu trúc trong Domain Model** với **mở khóa UI/sử dụng**. |
| **`D6-Q03`** | **Phương án C — An toàn hoặc chủ động mạo hiểm** (`BLTD-DEC-128`) | Đả thông huyệt vị / khai mở Đan Điền **thành công tất định 100%** khi đạt đủ điều kiện tiên quyết (**không ép RNG thất bại ở lượt đả thông chuẩn**). Người chơi có quyền **chủ động cưỡng ép sớm** (voluntary early forcing) khi chưa đủ điều kiện an toàn, chấp nhận rủi ro **Tẩu Hỏa Nhập Ma / Tổn Thương Kinh Mạch** theo chính sử. |

---

## 2. Ranh giới Canonical vs PROVISIONAL

Mọi triển khai C#, tài sản cấu hình và test tự động phải giữ đúng ranh giới dưới đây. Không được tự nâng mục `PROVISIONAL` thành `CONFIRMED` khi chưa có xác nhận của Owner (`02_AI_AUTHORITY.md`).

| Hạng mục | Phân loại | Quy định cụ thể |
| :--- | :---: | :--- |
| Hình thức hiển thị là sơ đồ giải phẫu & dòng chảy khí, không phải cây kỹ năng nhân bản chỉ số | **`CONFIRMED`** | Bắt buộc (`D6-Q01=A`). Mỗi huyệt mở khóa dòng vận khí hoặc hiệu ứng cơ chế đặc trưng, không spam node `+1% ATK`. |
| Cấu trúc vật lý Kinh Mạch & Đan Điền dùng chung cho Võ Tu & Tu Sĩ, khác cách khai thác | **`CONFIRMED`** | Bắt buộc (`D6-Q02=C`). Chỉ tồn tại 1 đồ thị kinh mạch + 1 Đan Điền trên mỗi nhân vật; khác nhau ở `MeridianExploitationMode`. |
| Khóa D2 Phàm Nhân (`BLTD-DEC-121` & `PRES-001`): ẩn hoàn toàn UI khi là Phàm Nhân; 0 hấp thụ Linh khí trước `hasUnlockedSpiritualQi` | **`CONFIRMED`** | Bắt buộc (`D6-Q02=C`). Domain model luôn có cấu trúc cơ thể ở trạng thái `Sealed/Dormant`, nhưng UI giữ `UiUnlockState.Undiscovered` và mọi thao tác Linh khí bị từ chối cứng. |
| Võ Tu thuần được phép đả thông Kinh Mạch mà không cần mở `isImmortalPathUnlocked` | **`CONFIRMED`** | Bắt buộc (`D6-Q02=C`). Khai thác qua nhánh `MartialBloodQi` (Khí Huyết / Nội Kình). |
| Đả thông chuẩn thành công 100% (tất định); cưỡng ép sớm là tùy chọn tự nguyện có rủi ro Tẩu Hỏa Nhập Ma / tổn thương kinh mạch | **`CONFIRMED`** | Bắt buộc (`D6-Q03=C`). Không có tỷ lệ trượt ẩn trên nhánh `Safe`. |
| Không đột phá tự động / không roll rủi ro khi Offline (`WORLD-038`, `JOUR-003`) | **`CONFIRMED`** | Bắt buộc. Offline chỉ có thể giữ nguyên trạng thái hoặc giảm bộ đếm hồi phục an toàn (nếu được bật), không bao giờ mở huyệt hay kích hoạt Tẩu Hỏa Nhập Ma. |
| Số lượng cụ thể **6–8 huyệt vị**, tên huyệt, tọa độ hiển thị trên sơ đồ cơ thể và thứ tự nhánh phụ | **`PROVISIONAL`** | Lưu trong `MeridianDantianCatalog` (config-driven), dễ điều chỉnh sau playtest. |
| Ngưỡng cảnh giới mở từng huyệt (ví dụ Võ Tu từ `realm_vt_02_thong_mach`, Tu Sĩ từ Luyện Khí), chi phí nguyên liệu/tu vi, biên độ thưởng chỉ số/vận khí | **`PROVISIONAL`** | Không hardcode trong UI hay SaveManager; tách riêng vào bảng cấu hình cân bằng. |
| Cửa sổ cưỡng ép sớm (`ForcedEarly`), công thức xác suất thành công khi cưỡng ép, mức phạt & thời gian điều dưỡng Tẩu Hỏa Nhập Ma / tổn thương kinh mạch | **`PROVISIONAL`** | Đóng gói trong `MeridianDantianBalanceConfig`; mọi tham số được kiểm chứng biên độ qua EditMode test. |
| Tỷ lệ cộng hưởng Song Tu (`DualCirculation`) khi mở cả Võ Tu & Tu Sĩ | **`PROVISIONAL`** | Chỉ áp dụng khi đồng thời `isMartialPathUnlocked && hasUnlockedSpiritualQi`; hệ số tinh chỉnh sau playtest. |

---

## 3. Thiết kế Sơ đồ Giải phẫu & Phương thức Khai thác (`D6-Q01=A`, `D6-Q02=C`)

### 3.1. Sơ đồ 7 Huyệt Vị Chính & Hạ Đan Điền (`PROVISIONAL` Topology)

Cấu trúc cơ thể gồm **1 Đan Điền trung tâm (`dantian_lower`)** và **7 huyệt vị liên thông theo mạch Nhâm–Đốc / Chu Thiên** (`PROVISIONAL`, nằm trong biên 6–8 huyệt):

```text
                        [7] Bách Hội (mer_baihui)
                                   │
                        [6] Ấn Đường (mer_yintang)
                                   │
                        [5] Đản Trung (mer_danzhong)
                         ╱                     ╲
       [3] Lao Cung (mer_laogong)     [4] Mệnh Môn (mer_mingmen)
                         ╲                     ╱
                        [2] Quan Nguyên (mer_guanyuan)
                                   │
                       [1] Khí Hải (mer_qihai) ◄══► [Đan Điền: dantian_lower]
```

| Thứ tự | `acupointId` (`PROVISIONAL`) | Tên hiển thị | Huyệt tiền đề (`prerequisiteIds`) | Vai trò mạch khí (không nhân bản stat thuần) |
| :---: | :--- | :--- | :--- | :--- |
| 1 | `mer_qihai` | Khí Hải | `[]` *(gốc)* | Khai thông cửa ngõ dẫn khí vào/ra Hạ Đan Điền; mở vòng vận chuyển cơ bản. |
| 2 | `mer_guanyuan` | Quan Nguyên | `["mer_qihai"]` | Ổn định nội tức & tăng dung tích tích trữ (Nội Kình hoặc Linh Khí tùy mode). |
| 3 | `mer_laogong` | Lao Cung | `["mer_guanyuan"]` | Mạch phát lực chi trên — tối ưu hiệu suất xuất chiêu / dẫn khí qua binh khí hoặc pháp khí. |
| 4 | `mer_mingmen` | Mệnh Môn | `["mer_guanyuan"]` | Mạch hộ thể & căn cơ sinh lực — tăng kháng phản phệ và độ bền kinh mạch. |
| 5 | `mer_danzhong` | Đản Trung | `["mer_laogong", "mer_mingmen"]` | Giao hội Tông Khí — nối liền hai nhánh công/thủ, mở khóa lựa chọn **Hướng Vận Khí** (`CirculationFocus`). |
| 6 | `mer_yintang` | Ấn Đường | `["mer_danzhong"]` | Thanh tỉnh thần thức — giảm tích tụ Tâm Ma / giảm hậu quả nếu từng cưỡng ép kinh mạch. |
| 7 | `mer_baihui` | Bách Hội | `["mer_yintang"]` | Hoàn thành Tiểu Chu Thiên — khuếch đại toàn mạch và mở bậc tinh luyện Đan Điền cao hơn. |

> **Ghi chú kiến trúc:** Mọi liên kết tiền đề tạo thành một **DAG có thứ tự tô-pô cố định** (không chu trình). Không cho phép mở huyệt con nếu bất kỳ `prerequisiteId` nào chưa ở trạng thái `Opened`.

### 3.2. Khác biệt Cách Khai thác trên Cùng Cấu trúc (`D6-Q02=C`)

| Chế độ khai thác (`MeridianExploitationMode`) | Điều kiện mở khóa | Nguồn năng lượng vận hành | Vai trò Đan Điền (`dantian_lower`) | Ảnh hưởng Linh Khí (`cultivationJson`) |
| :--- | :--- | :--- | :--- | :--- |
| `None` *(Phàm Nhân)* | `!isMartialPathUnlocked && !hasUnlockedSpiritualQi` | Không có | `Dormant` (tồn tại giải phẫu, chưa kích hoạt) | **Tuyệt đối 0** |
| `MartialBloodQi` *(Võ Tu thuần)* | `isMartialPathUnlocked` | Khí Huyết / Nội Kình / EXP Võ Tu | `TemperedCore` — nén & tôi luyện Khí Huyết/Nội Lực thể chất | **Tuyệt đối 0** (cấm đọc/ghi Linh Khí) |
| `ImmortalSpiritualQi` *(Tu Sĩ)* | `hasUnlockedSpiritualQi \|\| isImmortalPathUnlocked` | Linh Khí Thiên Địa | `AwakenedQiSea` — tụ khí, luyện hóa và ổn định Linh Khí | Hợp lệ (đồng bộ qua service tu luyện) |
| `DualCirculation` *(Song Tu)* | `isMartialPathUnlocked && (hasUnlockedSpiritualQi \|\| isImmortalPathUnlocked)` | Khí Huyết + Linh Khí song hành | `DualVessel` — vận chuyển đồng thời hai tầng khí trên cùng kinh mạch | Hợp lệ (giới hạn bởi khóa `hasUnlockedSpiritualQi`) |

---

## 4. Mô hình Domain & Hợp đồng C# Service (Thuần C#, Tách khỏi `MonoBehaviour`/`UIManager`)

Tất cả mã Domain đặt trong namespace `TuTienCore` (tại `Assets/Script/Cultivation/`), **không tham chiếu `MonoBehaviour`, `UIManager`, `SceneManager` hay UI Canvas**. Chỉ dùng `UnityEngine.JsonUtility` tại ranh giới serialization DTO như `MartialCultivationStorage.cs`.

### 4.1. Enums & Data Transfer Objects (`MeridianDantianStorage.cs`)

```csharp
using System;
using UnityEngine;

namespace TuTienCore
{
    public enum MeridianExploitationMode
    {
        None = 0,
        MartialBloodQi = 1,
        ImmortalSpiritualQi = 2,
        DualCirculation = 3
    }

    public enum DantianVesselState
    {
        Dormant = 0,          // Phàm nhân: tồn tại giải phẫu, chưa kích hoạt
        TemperedCore = 1,     // Võ Tu khai thác Khí Huyết / Nội Kình (0 Linh Khí)
        AwakenedQiSea = 2,    // Tu Sĩ khai mở Linh Hải hấp thụ Linh Khí
        DualVessel = 3        // Song Tu: cả Khí Huyết lẫn Linh Hải cùng vận hành
    }

    public enum AcupointStatus
    {
        Sealed = 0,
        Opened = 1
    }

    public enum CirculationFocus
    {
        Balanced = 0,         // Chu Thiên cân bằng (mặc định)
        OffensiveFlow = 1,    // Thiên về phát lực / công kích
        DefensiveFlow = 2,    // Thiên về hộ thể / sinh lực
        RefiningFlow = 3      // Thiên về tốc độ tích lũy / luyện hóa
    }

    public enum MeridianBreakthroughMode
    {
        Safe = 0,             // Đủ điều kiện -> 100% thành công tất định
        ForcedEarly = 1       // Tự nguyện cưỡng ép sớm -> có rủi ro Tẩu Hỏa Nhập Ma / tổn thương kinh mạch
    }

    [Serializable]
    public sealed class MeridianDantianStorage
    {
        public int version = 1;
        public string ownerId = "";

        public MeridianExploitationMode activeExploitationMode = MeridianExploitationMode.None;
        public DantianVesselState dantianState = DantianVesselState.Dormant;
        public int dantianTier;                     // 0 khi Dormant; >= 1 khi đã kích hoạt
        public double dantianIntegrity = 1.0;       // [0.0 .. 1.0], giảm khi tổn thương kinh mạch
        public CirculationFocus circulationFocus = CirculationFocus.Balanced;

        public AcupointProgressRecord[] acupoints = Array.Empty<AcupointProgressRecord>();
        public MeridianInjuryState injuryState = new MeridianInjuryState();

        public long attemptSequence;                // Tăng đơn điệu sau mỗi lần đột phá / cưỡng ép
        public string[] appliedRewardReceipts = Array.Empty<string>();

        [Serializable]
        public sealed class AcupointProgressRecord
        {
            public string acupointId = "";
            public AcupointStatus status = AcupointStatus.Sealed;
            public MeridianExploitationMode unlockedByMode = MeridianExploitationMode.None;
            public bool openedViaForcedAttempt;
            public long openedAtSequence;
        }

        [Serializable]
        public sealed class MeridianInjuryState
        {
            public bool hasInjury;
            public int severityTier;                // 0 = không có, 1 = Trệ Khí, 2 = Tổn Thương, 3 = Tẩu Hỏa Nhập Ma
            public double remainingRecoverySeconds; // >= 0
            public double efficiencyPenalty;        // [0.0 .. 0.75] giảm hiệu suất vận khí (PROVISIONAL cap)
            public bool blocksFurtherForcing;       // True khi đang bị thương nặng
            public string sourceReceiptId = "";
            public string injuredAcupointId = "";
        }

        public static MeridianDantianStorage CreateMortalDefault(string ownerId = "")
            => new MeridianDantianStorage { ownerId = ownerId ?? "" };

        public static bool TryRead(string json, out MeridianDantianStorage value, out string reason)
            => SaveDtoJson.TryRead(json, (MeridianDantianStorage data, out string error)
                => data.Validate(out error), out value, out reason);

        public string ToJson() => JsonUtility.ToJson(this);
        public bool Validate(out string reason) { reason = null; return true; }
    }
}
```

### 4.2. Hợp đồng Pure C# Service (`MeridianDantianService.cs`)

`MeridianDantianService` hoạt động theo mô hình **Command/Query thuần (stateless service)**, nhận `EntityDataSO` hoặc bản sao `candidate` bên trong `SaveManager.TryCommitChange(hero, candidate => ...)`, không giữ state toàn cục và không gọi UI:

1. `ReadOrDefault(EntityDataSO hero)` — Đọc & chuẩn hóa an toàn (không mutate hero).
2. `CanUseExploitationMode(EntityDataSO hero, MartialCultivationStorage martial, MeridianExploitationMode mode, out string blockReasonCode)` — Kiểm tra khóa D2 Phàm Nhân / Võ Tu / Tu Sĩ.
3. `TrySetExploitationMode(EntityDataSO candidate, MeridianExploitationMode mode, out string reasonCode)` & `TrySetCirculationFocus(...)` — Chuyển hướng khai thác / vận khí trên candidate.
4. `EvaluateBreakthrough(EntityDataSO hero, string acupointId, MeridianBreakthroughMode mode, MeridianDantianCatalog catalog = null)` — Preview rõ ràng `Safe` (100%) vs `ForcedEarly` (xác suất & mức rủi ro `PROVISIONAL`).
5. `ExecuteBreakthroughOnCandidate(EntityDataSO candidate, string acupointId, MeridianBreakthroughMode mode, bool confirmRisk, string timelineId, MeridianDantianCatalog catalog = null)` — `Safe`: 100% tất định, 0 RNG; `ForcedEarly`: bắt buộc `confirmRisk == true`, PRNG tất định từ `(ownerId, timelineId, attemptSequence + 1, acupointId)`, ghi đồng bộ `MeridianInjuryState` (và `MartialCultivationStorage.qiDeviationState` khi `severityTier == 3`).
6. `TickOnlineRecoveryOnCandidate(EntityDataSO candidate, double deltaSeconds, bool isMeditating)` — Điều dưỡng hồi phục tổn thương kinh mạch theo thời gian chủ động.
7. `ComputeDerivedModifiers(EntityDataSO hero, MartialCultivationStorage martial, MeridianDantianCatalog catalog = null)` — Trả về modifier chỉ đọc cho Combat/Cultivation (cưỡng chế hệ số Linh Khí = `0` khi chưa mở Linh Khí).

---

## 5. Hợp đồng Save/Load Cộng thêm & Migration (`EntityDataSO` / `SaveManager`)

1. **Trường mới trên `EntityDataSO`:** `public string meridianDantianJson = "";` (versioned v1, rỗng = legacy/mortal default).
2. **Reset template trước `FromJsonOverwrite` trong `SaveManager.TryLoadSnapshot`:** `entityData.meridianDantianJson = "";`.
3. **Đăng ký vào `SliceComponentFields` & `TryValidateSliceComponents`:** gọi `MeridianDantianStorage.TryRead`, fail-closed với `version > 1` hoặc JSON sửa sai tô-pô.
4. **Kiểm định nhất quán chéo D2 (Cross-Component Invariant):** nếu `!martial.hasUnlockedSpiritualQi && !martial.isImmortalPathUnlocked`, từ chối Save/Load nếu `activeExploitationMode` là `ImmortalSpiritualQi`/`DualCirculation` hoặc `dantianState` là `AwakenedQiSea`/`DualVessel`.
5. **Di trú tương thích ngược & Offline Safety:**
   - Save cũ Phàm Nhân → `CreateMortalDefault()`, UI ẩn (`Undiscovered`).
   - Save cũ Võ Tu → lazy-init `MartialBloodQi`, `dantianState = Dormant`, 0 Linh Khí.
   - Save cũ Tu Sĩ → lazy-init `ImmortalSpiritualQi` (hoặc `DualCirculation`), không tự tặng huyệt chưa mở.
   - Offline (`OfflineSessionLedger`): **không** tự mở huyệt, **không** cưỡng ép, **không** roll RNG, **không** rò Linh Khí cho Võ Tu thuần / Phàm Nhân.

---

## 6. Hợp đồng Cổng Mở khóa UI (Đồng bộ D2 Mortal Start & `UiFeatureUnlock`)

Thêm `UiFeatureId.MeridianDantian = 12` vào `UiFeatureUnlock` (`PRES-001`):

| Trạng thái nhân vật (`MartialCultivationStorage`) | `UiFeatureId.MeridianDantian` | Cột / Dòng Linh Khí trên sơ đồ | Trạng thái hiển thị UI |
| :--- | :---: | :--- | :--- |
| **Phàm Nhân** (`!isMartialPathUnlocked && !HasImmortalPath`) | **`Undiscovered`** | Ẩn hoàn toàn | Ẩn hoàn toàn nút & panel Kinh Mạch/Đan Điền (`BLTD-DEC-121`). |
| **Võ Tu thuần** (`isMartialPathUnlocked && !HasImmortalPath`) | **`Unlocked`** *(mốc Võ Tu — `PROVISIONAL`)* | **Ẩn hoàn toàn & 0 Linh Khí** | Hiển thị sơ đồ chế độ **Khí Huyết / Nội Kình (`MartialBloodQi`)**. |
| **Tu Sĩ thuần** (`!isMartialPathUnlocked && HasImmortalPath`) | **`Unlocked`** | Hiển thị (Linh Khí) | Hiển thị sơ đồ chế độ **Linh Khí (`ImmortalSpiritualQi`)**. |
| **Song Tu** (`isMartialPathUnlocked && HasImmortalPath`) | **`Unlocked`** | Hiển thị (Linh Khí + Khí Huyết) | Hiển thị đầy đủ sơ đồ & chuyển mode `MartialBloodQi` / `ImmortalSpiritualQi` / `DualCirculation`. |
| **Đang trong Thiên Quan (`hasTribulationLiability`)** | **`TemporarilyUnavailable`** | Chỉ đọc / khóa thao tác | Khóa mọi thao tác đả thông/cưỡng ép (`CULT-005`). |

---

## 7. Các Bất biến Chống Khai thác Lỗ hổng (Anti-Exploit Invariants)

1. **`INV-MD-01` (Path-Switch Risk Bypass):** `MeridianInjuryState` gắn với cơ thể vật lý chung; chuyển giữa `MartialBloodQi` ↔ `ImmortalSpiritualQi` ↔ `DualCirculation` **không xóa, không giảm thời gian và không bỏ qua** `efficiencyPenalty` hay `blocksFurtherForcing`.
2. **`INV-MD-02` (Duplicate Breakthrough Reward):** Huyệt chỉ chuyển đơn điệu `Sealed -> Opened`; mỗi thưởng vĩnh viễn gắn `receiptId = $"mer:{acupointId}:open"` trong `appliedRewardReceipts[]`, chống nhận lặp.
3. **`INV-MD-03` (Save-Scum Reroll & State Desync):** `ForcedEarly` dùng PRNG tất định theo `(ownerId, timelineId, attemptSequence + 1, acupointId)` và ghi nguyên tử qua `SaveManager.TryCommitChange`.
4. **`INV-MD-04` (Invalid Acupoint Order / Graph Tampering):** Cả Service và `MeridianDantianStorage.Validate` cưỡng chế đồ thị tiên quyết DAG; mọi JSON mở sai thứ tự bị từ chối fail-closed.
5. **`INV-MD-05` (D2 Mortal & Zero-Qi-Leak):** Khi chưa mở Linh Khí, chuyển sang `ImmortalSpiritualQi`/`DualCirculation` trả `QI_LOCKED` và hệ số Linh Khí luôn cưỡng chế = `0`.

---

## 8. Ma trận QA & Kiểm thử Tự động (Automated Test Matrix)

Mọi test Save I/O bắt buộc cô lập thư mục qua `SaveManager.ConfigureSaveDirectoryBeforeAwake(tempDir)` trên `GameObject` inactive trước `AddComponent`.

| Nhóm Test | Bộ Suite | Ca kiểm thử | Tiêu chí PASS bắt buộc |
| :--- | :---: | :--- | :--- |
| **1. Domain & Topology** | `EditMode` | `MeridianCatalog_IsAcyclicDag_AndMatches6To8Acupoints`, `Breakthrough_SafeMode_Is100PercentDeterministic`, `Breakthrough_RejectsOutOfOrderAcupoint`, `Breakthrough_RejectsDuplicateAcupointAndReward` | Đồ thị không chu trình, `Safe` 100% tất định, chặn mở nhảy cóc & chặn nhận thưởng lặp. |
| **2. Forcing & Injury (`Q03=C`)** | `EditMode` | `ForcedEarly_RequiresExplicitConfirmRisk`, `ForcedEarly_DeterministicSeed_PreventsSaveScumReroll`, `ForcedEarly_Failure_AppliesInjuryAndBlocksPathSwitchBypass`, `ForcedEarly_SevereFailure_SyncsQiDeviationAtomically` | Bắt buộc xác nhận rủi ro, chống save-scum reroll, chống chuyển đạo lộ né phạt, đồng bộ `QiDeviationState`. |
| **3. D2 Mortal & Pure Võ Tu (`Q02=C`)** | `EditMode` | `MortalHero_HasDormantStructure_UiIsUndiscovered_ZeroQi`, `PureVoTu_CanOpenMeridians_WithoutUnlockingImmortalPath`, `PureVoTu_CannotSwitchToImmortalOrDualMode` | Phàm Nhân ẩn UI & 0 Linh Khí; Võ Tu thuần mở được kinh mạch bằng Khí Huyết và không mở khóa Linh Khí. |
| **4. Save/Load & Migration** | `SaveLoad.EditMode` | `LegacySave_WithoutMeridianField_LoadsCleanlyAndRespectsPath`, `RoundTripSaveLoad_PreservesAcupointsInjuryAndSequence`, `FutureVersionOrTamperedTopology_FailsClosed`, `CommitChange_RollbackOnWriteFailure_NoStateDesync` | Save cũ load sạch, round-trip nguyên vẹn, fail-closed với v2/sai tô-pô, atomic rollback. |
| **5. Offline & Tribulation** | `EditMode` / `PlayMode` | `OfflineSettlement_NeverTriggersBreakthroughOrForcingOrQiLeak`, `TribulationActive_LocksMeridianUiTemporarilyUnavailable` | Offline 12h không tự đột phá/không rò Linh Khí; Thiên Quan khóa thao tác kinh mạch. |

---

## 9. Kế hoạch Triển khai Từng Bước (Zero Overlap với D4)

| Slice | Phạm vi file | Chạm `UIManager` / Scene D4? | Tiêu chuẩn hoàn thành (DoD) |
| :---: | :--- | :---: | :--- |
| **Slice 1 — Pure Domain Core** | `Assets/Script/Cultivation/MeridianDantianStorage.cs`, `MeridianDantianCatalog.cs`, `MeridianDantianService.cs` + `Assets/Tests/EditMode/MeridianDantianDomainTests.cs` | **KHÔNG** | `IMPLEMENTED` + `AUTOMATED_TESTED` |
| **Slice 2 — Additive Save/Load** | `Assets/DataScript/EntityDataSO.cs` (`meridianDantianJson`), `Assets/Script/SaveManager.cs` + `Assets/Tests/SaveLoad/MeridianDantianSaveTests.cs` | **KHÔNG** | `IMPLEMENTED` + `AUTOMATED_TESTED` |
| **Slice 3 — Progressive Unlock Gate** | `Assets/Script/UI/UiProgressionStorage.cs`, `Assets/Script/UI/UiFeatureUnlock.cs` + `Assets/Tests/EditMode/MeridianDantianUnlockTests.cs` | **KHÔNG** | `IMPLEMENTED` + `AUTOMATED_TESTED` |
| **Slice 4 — Anatomical Diagram View** *(sau D4)* | `Assets/Script/UI/MeridianDantianPanelView.cs` (4-theme compliant) | **Sau khi D4 chốt** | `IMPLEMENTED` + `AUTOMATED_TESTED` + `BUILD_VERIFIED` |
