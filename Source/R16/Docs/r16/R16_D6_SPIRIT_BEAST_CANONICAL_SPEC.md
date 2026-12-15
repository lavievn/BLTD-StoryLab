# Bách Luyện Tiên Đồ — Đặc tả Kiến trúc Canonical Hệ thống Linh Thú (`R16-D6 Spirit Beast`)

- **Mã tài liệu:** `R16-D6-SPIRIT-BEAST-SPEC`
- **Đường dẫn mục tiêu:** `Docs/r16/R16_D6_SPIRIT_BEAST_CANONICAL_SPEC.md`
- **Phạm vi & Nhánh đối chiếu mã nguồn:** `feat/r15-integrated-living-world` @ `4a447be2`
- **Trạng thái tài liệu:** `IMPLEMENTABLE_SPEC` *(Định hướng Cấp D `Q04-C`, `Q05-B`, `Q06-C` đã được Owner phê duyệt `BLTD-DEC-129..131`; toàn bộ chỉ số, hạn mức, chi phí, bảng loài và điều kiện mở khóa chi tiết giữ nhãn `PROVISIONAL` cho tới khi Owner chốt cân bằng)*
- **Nguồn đối chiếu:** `Docs/r16/R16_D6_ROADMAP_AND_SYSTEM_SPECS.md`, `Docs/Governance/02_AI_AUTHORITY.md`, `Docs/Governance/08_TECHNICAL_RULES.md`, `Docs/Governance/09_DEFINITION_OF_DONE.md`, `Assets/DataScript/EntityDataSO.cs`, `Assets/Script/Party/CompanionRosterStorage.cs`, `Assets/Script/Party/CompanionRosterService.cs`, `Assets/Script/GameManager.Companions.cs`, `Assets/Script/GameManager.Tribulation.cs`, `Assets/Script/SaveManager.cs`, `Assets/Script/Offline/OfflineSessionLedger.cs`

---

## 1. Khóa Định hướng Owner Approved & Ranh giới Canonical vs PROVISIONAL

### 1.1. Ba quyết định Cấp D đã được Owner phê duyệt

1. **Q04 — C (`Tùy chủng loài và năng lực` · `BLTD-DEC-129`):**
   - Linh Thú là sinh linh có bản tính và năng lực đặc thù theo từng chủng loài: có loài thiên về **Hỗ trợ hành trình** (dò linh thảo/khoáng mạch, cảm ứng cơ duyên/nguy hiểm, hỗ trợ khám phá), có loài **Tham chiến trực tiếp** (cận chiến, linh thuật, khống chế/hộ chủ), hoặc kết hợp có vai trò chính–phụ rõ ràng theo định nghĩa loài trong `SpiritBeastCatalog`.
   - **Cấm tuyệt đối:** Không thiết kế Linh Thú thành "trang bị đội lốt thú" (*reskinned equipment stat stick* chỉ cộng phẳng ATK/HP vào nhân vật mà không có hành vi, năng lực loài hoặc dấu ấn hành trình riêng).
2. **Q05 — B (`Sở hữu nhiều, mang theo một` · `BLTD-DEC-130`):**
   - Người chơi có thể kết duyên và sở hữu nhiều Linh Thú trong danh sách đã kết khế ước/nuôi dưỡng (`ownedBeasts`), nhưng tại mọi thời điểm chỉ được triển khai **tối đa 01 Linh Thú đồng hành chủ động** (`activeBeastInstanceId`, `MaxActiveBeasts = 1`).
   - **Tách biệt hoàn toàn với Đồng hành nhân vật (Slot 2–3):** Không chiếm chỗ, không dùng chung mảng `activePartySlots` (`partySlotIndex` `2` hoặc `3`) và không dùng chung trang bị cho mượn của `CompanionRosterStorage`.
   - **Bảo toàn Thiên Quan độc chiến (`CULT-005`):** Khi bước vào Thiên Quan (cả Tiên Đạo lẫn Võ Đạo), Linh Thú tự động đứng ngoài cửa quan (`StandbyOutsideGate`), không tham chiến, không kích hoạt buff/kỹ năng trong trận, và tự phục hồi trạng thái sau khi kết toán Thiên Quan.
   - **Không phạt chết đói khi AFK/Offline:** Tuyệt đối không giảm độ thân mật, không trừ máu, không làm Linh Thú bỏ đi hay chết đói theo thời gian bỏ máy/Offline.
3. **Q06 — C (`Nhiều phương thức có điều kiện` · `BLTD-DEC-131`):**
   - Kết duyên Linh Thú thông qua nhiều con đường có điều kiện rõ ràng: **Kỳ ngộ / Gặp gỡ (`Encounter`)**, **Giải cứu (`Rescue`)**, **Trứng dị thú / Ấp nở (`EggIncubation`)**, **Thuần hóa có điều kiện (`ConditionalTaming`)**, **Khế ước (`Contract`)**, và **Bí cảnh (`SecretRealm`)**.
   - **Không bắt đại trà mọi quái thường:** Quái vật thông thường trong vòng lặp combat không mặc định bắt được; chỉ thực thể/chủng loài có cờ `isContractable == true` và thỏa điều kiện nhân quả mới hợp lệ.
   - **Sinh linh có nhân quả (`Karma / Causality`):** Linh Thú có thể có điều kiện tương hợp/cấm kỵ nhân quả nối qua `WorldEventStateStorage` / `ChronicleAndIntelService`, tránh cơ chế "bắt làm công cụ vô hồn".
   - **Không hard-lock mở khóa hệ thống vào Tiên Đạo (`Tu Sĩ`):** Không được chặn cứng hệ thống Linh Thú chỉ bằng `Cultivation.HasUnlockedSpiritualQi` khi chưa có căn cứ canonical; việc mở khóa đi qua **năng lực / sự kiện / cơ duyên kết khế ước** (tương thích cả Võ Tu, Tu Sĩ hoặc sự kiện chuyển tiếp hợp lệ theo cốt truyện).

### 1.2. Bảng Ranh giới Canonical vs PROVISIONAL

| Hạng mục | Quy tắc / Ranh giới | Phân loại | Ghi chú kiểm soát (`02_AI_AUTHORITY.md`) |
| :--- | :--- | :---: | :--- |
| Vai trò theo chủng loài (`JourneySupport` / `CombatParticipant` / `Hybrid`), cấm stat-stick | Khóa theo **Q04-C** (`BLTD-DEC-129`) | `CANONICAL` | Không được hạ cấp thành bonus chỉ số phẳng đơn thuần |
| Sở hữu nhiều, tối đa **1** Linh Thú đồng hành chủ động (`MaxActiveBeasts = 1`) | Khóa theo **Q05-B** (`BLTD-DEC-130`) | `CANONICAL` | Kiểm chứng cứng ở cả Domain Validator và Service |
| Tách biệt hoàn toàn với Đồng hành người (Slot 2–3 trong `CompanionRosterStorage`) | Khóa theo **Q05-B** (`BLTD-DEC-130`) | `CANONICAL` | File lưu trữ JSON độc lập, không đụng `companionRosterJson` |
| Tự động đứng ngoài Thiên Quan độc chiến (`StandbyOutsideGate`) | Khóa theo **Q05-B**, `CULT-005` | `CANONICAL` | Áp dụng đồng nhất cho cả Tiên Đạo và Võ Đạo |
| Không phạt chết đói / không suy giảm thân mật khi AFK hoặc Offline | Khóa theo **Q05-B** | `CANONICAL` | Không tạo đồng hồ đói (*hunger decay*) |
| Thu nhận đa phương thức có điều kiện; cấm bắt đại trà quái thường; gắn nhân quả | Khóa theo **Q06-C** (`BLTD-DEC-131`) | `CANONICAL` | Kiểm tra `isContractable` và điều kiện nhân quả |
| Không hard-lock mở khóa vào `HasUnlockedSpiritualQi` (Tiên Đạo) | Khóa theo **Q06-C** | `CANONICAL` | Mở khóa qua cờ sự kiện / năng lực / cơ duyên kết duyên |
| Tách thuần C# khỏi `UIManager`, lưu additive JSON trên `EntityDataSO` | `08_TECHNICAL_RULES.md` | `CANONICAL` | Theo đúng mẫu `CompanionRosterStorage` / `SaveManager` |
| Danh sách chủng loài cụ thể, chỉ số chiến đấu, công thức scale theo cấp/cảnh giới | Thiết kế khởi điểm | `PROVISIONAL` | Chờ Owner duyệt cân bằng (`05_PROGRESSION_BALANCE.md`) |
| Hạn mức tổng số Linh Thú sở hữu tối đa (ví dụ đề xuất `12–24`), hạn mức kho trứng | Thiết kế khởi điểm | `PROVISIONAL` | Cấu hình qua hằng số/catalog dễ điều chỉnh |
| Chi phí nuôi dưỡng, vật phẩm yêu thích, ngưỡng điểm thân mật (`0..1000`), mốc tiến hóa | Thiết kế khởi điểm | `PROVISIONAL` | Không chốt cứng vào quy tắc bất biến |
| Thời gian ấp trứng, thời lượng hồi chiêu đổi Linh Thú, mức trần hỗ trợ hành trình Offline | Thiết kế khởi điểm | `PROVISIONAL` | Mọi con số đều gắn nhãn `PROVISIONAL` trong Catalog |
| Trigger sự kiện mở khóa chính xác theo chương/map/kỳ ngộ cụ thể | Thiết kế khởi điểm | `PROVISIONAL` | Chờ đối chiếu kịch bản cốt truyện khi tích hợp |
| **Asset Art / Sprite / Animation hàng loạt của Linh Thú** | **HARD STOP trước Master Rig** | `BLOCKED_BY_MASTER_RIG` | **CẤM sản xuất hàng loạt art/animation trước khi Owner chốt Master Rig** (`07_ASSET_MANIFEST.md`) |

---

## 2. Mô hình Miền & Hợp đồng Dịch vụ C# (`namespace TuTienCore`)

Toàn bộ tầng miền và dịch vụ được đặt trong `Assets/Script/SpiritBeast/` (thuộc `namespace TuTienCore`), **thuần C#, không tham chiếu `UIManager`, không phụ thuộc `MonoBehaviour` hay cảnh Unity**, tương thích chạy trực tiếp trong EditMode tests.

### 2.1. `SpiritBeastCatalog` (Dữ liệu bất biến định nghĩa chủng loài — `PROVISIONAL` stats)

```csharp
namespace TuTienCore
{
    public enum SpiritBeastRole
    {
        JourneySupport = 1,    // Hỗ trợ hành trình (tìm thảo dược, khoáng mạch, cảm ứng cơ duyên/nguy hiểm)
        CombatParticipant = 2, // Tham chiến trực tiếp cùng nhân vật (ngoài Thiên Quan)
        Hybrid = 3             // Có năng lực hành trình phụ trợ + kỹ năng tham chiến đặc thù
    }

    public enum SpiritBeastAcquisitionMethod
    {
        Encounter = 1,         // Kỳ ngộ / gặp gỡ trên bản đồ
        Rescue = 2,            // Giải cứu trong sự kiện thế giới
        EggIncubation = 3,     // Nhặt / nhận trứng dị thú và ấp nở
        ConditionalTaming = 4, // Thuần hóa có điều kiện trên đối tượng được gắn cờ contractable
        Contract = 5,          // Lập khế ước đồng thuận
        SecretRealm = 6        // Cơ duyên trong Bí cảnh
    }

    public sealed class SpiritBeastSpeciesDefinition
    {
        public string SpeciesId { get; }                   // vd: "beast_thanh_loan_au", "beast_linh_ho_bach_vi" (PROVISIONAL)
        public string DisplayName { get; }
        public SpiritBeastRole Role { get; }
        public bool IsContractable { get; }                // Chỉ loài có cờ này mới được phép thu nhận/lập khế ước
        public SpiritBeastAcquisitionMethod[] AllowedMethods { get; }
        public string[] RequiredWorldFlags { get; }        // Điều kiện nhân quả/sự kiện bắt buộc (nếu có)
        public string[] ForbiddenKarmaFlags { get; }       // Cấm kỵ nhân quả (đối chiếu ChronicleAndIntelService)
        public string JourneyAbilityId { get; }            // Rỗng nếu thuần tham chiến
        public string CombatSkillId { get; }               // Rỗng nếu thuần hỗ trợ hành trình
        public int BaseMaxHp { get; }                      // PROVISIONAL
        public int BaseAttack { get; }                     // PROVISIONAL
        public float BaseAttackSpeed { get; }              // PROVISIONAL
        public long EggIncubationSeconds { get; }          // PROVISIONAL (0 nếu không nở từ trứng)
    }

    public interface ISpiritBeastCatalog
    {
        bool TryGetSpecies(string speciesId, out SpiritBeastSpeciesDefinition definition);
        bool IsContractableTarget(string speciesId, SpiritBeastAcquisitionMethod method);
    }
}
```

### 2.2. `SpiritBeastStorage` (DTO Lưu trữ JSON độc lập, theo mẫu `CompanionRosterStorage`)

```csharp
namespace TuTienCore
{
    public interface ISpiritBeastDeploymentGate
    {
        bool IsLockedForHeavenlyGate { get; }
        void SetLockedForHeavenlyGate(bool locked);
    }

    [Serializable]
    public sealed class SpiritBeastStorage
    {
        public const int SupportedVersion = 1;
        public const int MaxActiveBeasts = 1;                  // CANONICAL (Q05-B)
        public const int ProvisionalRosterCap = 16;            // PROVISIONAL
        public const int ProvisionalEggSlotCap = 4;            // PROVISIONAL
        public const int MaxBondPoints = 1000;                 // PROVISIONAL
        public const string Deployed = "Deployed";
        public const string StandbyOutsideGate = "StandbyOutsideGate";
        public const string Resting = "Resting";

        public int version = SupportedVersion;
        public bool systemUnlocked;                            // Mở qua sự kiện/năng lực/cơ duyên, KHÔNG hard-lock Tiên Đạo
        public string unlockSourceKey = "";                    // Idempotency key của nguồn mở khóa
        public bool deploymentLockedForHeavenlyGate;
        public string activeBeastInstanceId = "";              // Rỗng hoặc đúng 1 instanceId tồn tại trong ownedBeasts
        public string activeDeploymentState = Resting;         // Deployed / StandbyOutsideGate / Resting
        public long lastSwapUnixSeconds;                       // Guard chống spam đổi thú
        public BeastRecord[] ownedBeasts = Array.Empty<BeastRecord>();
        public IncubatingEggRecord[] incubatingEggs = Array.Empty<IncubatingEggRecord>();
        public string[] appliedAcquisitionKeys = Array.Empty<string>(); // Chống nhận lặp kỳ ngộ/giải cứu/trứng
        public string[] appliedBondMilestoneKeys = Array.Empty<string>(); // Chống nhận lặp thưởng mốc thân mật
        public string lastSettledOfflineKey = "";              // Đồng bộ idempotency với OfflineSessionLedger

        [Serializable]
        public sealed class BeastRecord
        {
            public string instanceId = "";                     // GUID N-format duy nhất
            public string speciesId = "";
            public string nickname = "";
            public string acquisitionMethod = "";              // Tên enum SpiritBeastAcquisitionMethod
            public string acquisitionSourceKey = "";           // Idempotency key nguồn nhận
            public long acquiredAtEventTick;
            public int growthStage = 1;                        // PROVISIONAL (vd: 1..3)
            public int bondPoints;                             // 0..MaxBondPoints (không bao giờ giảm do AFK)
            public int currentHealth = -1;                     // -1 = chưa khởi tạo/đầy máu; chỉ dùng cho loài tham chiến
            public float remainingSkillCooldownSeconds;        // Bảo toàn CD qua lần đổi thú / save-load
            public string[] unlockedTraitIds = Array.Empty<string>();
        }

        [Serializable]
        public sealed class IncubatingEggRecord
        {
            public string eggInstanceId = "";
            public string speciesId = "";
            public string sourceKey = "";
            public long elapsedSeconds;                        // Tiến triển online + offline có trần an toàn
            public long requiredSeconds;                       // Snapshot tại thời điểm bắt đầu ấp
        }

        public static bool TryRead(string json, out SpiritBeastStorage value, out string reason)
            => SaveDtoJson.TryRead(json, (SpiritBeastStorage data, out string error)
                => data.Validate(out error), out value, out reason);

        public string ToJson() => JsonUtility.ToJson(this);
        public bool Validate(out string reason) { /* Chi tiết invariant tại Mục 3 & Mục 5 */ }
    }
}
```

### 2.3. `SpiritBeastService` (Nghiệp vụ nguyên tử, tách hoàn toàn `UIManager`)

- **Phụ thuộc khởi tạo:** `(EntityDataSO hero, SaveManager save, ISpiritBeastCatalog catalog, bool preserveStorage = false)` — giữ nguyên mẫu `CompanionRosterService` (hỗ trợ `sessionLocked` khi cần khóa phiên Thiên Quan mà không làm sai lệch bản lưu).
- **Nhóm hàm công khai tối thiểu:**
  1. `UnlockSystem(string unlockSourceKey)` — Mở khóa hệ thống bằng sự kiện/năng lực/kỳ ngộ hợp lệ (idempotent theo `unlockSourceKey`), **không** kiểm tra bắt buộc `HasUnlockedSpiritualQi`.
  2. `EvaluateAcquisition(string speciesId, SpiritBeastAcquisitionMethod method, string sourceKey, bool encounterConditionMet)` → trả về `AcquisitionEligibility` (`Eligible`, `SystemLocked`, `NonContractableTarget`, `UnsupportedMethod`, `DuplicateSourceKey`, `MissingRequiredFlag`, `IncompatibleKarma`, `RosterFull`, `LockedForHeavenlyGate`).
  3. `TryAcquireBeast(string speciesId, SpiritBeastAcquisitionMethod method, string sourceKey, bool encounterConditionMet, out string createdInstanceId)` — Ghi nguyên tử qua `SaveManager.TryCommitChange`.
  4. `TryStartEggIncubation(string speciesId, string sourceKey)` & `TryHatchCompletedEgg(string eggInstanceId, out string hatchedBeastInstanceId)` — Xác định loài ngay từ nguồn trứng hợp lệ (`speciesId` đã gắn vào trứng), không cho save-scum reroll loài lúc nở.
  5. `TrySetActiveBeast(string beastInstanceId, bool isInActiveCombat, long nowUnixSeconds, out SwapRejectionReason reason)` — Thực thi quy tắc **tối đa 1 Linh Thú chủ động** và **chặn đổi thú giữa trận (`MidCombatLocked`)**.
  6. `TryRecallActiveBeast(bool isInActiveCombat)` — Thu hồi Linh Thú đang triển khai về trạng thái nghỉ (`Resting`), giữ nguyên `remainingSkillCooldownSeconds`.
  7. `TryFeedOrBond(string beastInstanceId, string itemId, int bondGain, string milestoneRewardKey)` — Tăng thân mật nguyên tử (trừ vật phẩm trong cùng transaction `SaveManager.TryCommitChange`), chống nhận lặp thưởng mốc bằng `appliedBondMilestoneKeys`.
  8. `SetLockedForHeavenlyGate(bool locked)` & `ReadDeployedBeast(out SpiritBeastStorage.BeastRecord deployed)` — Khóa/mở triển khai trong Thiên Quan; trả `false` khi `sessionLocked || deploymentLockedForHeavenlyGate`.
  9. `ApplyOfflineProgress(string settlementIdempotencyKey, long cappedOfflineSeconds, bool allowJourneySupport)` — Xử lý tiến trình ngoại tuyến 12h không phạt đói, có trần an toàn và idempotent.

---

## 3. Hợp đồng Lưu/Tải Additive, Di trú & Tương thích Offline 12h

### 3.1. Lưu trữ Additive trên `EntityDataSO` & `SaveManager`

1. **Trường mới trên `EntityDataSO.cs`:**
   - Thêm trường additive dưới nhóm `[Header("R16-D6 - LINH THU")]`:
     ```csharp
     public string spiritBeastJson = "";
     ```
   - Quy ước: chuỗi rỗng `""` nghĩa là save cũ hoặc người chơi chưa chạm hệ thống Linh Thú (không kế thừa dữ liệu từ template `ScriptableObject`).
2. **Xóa sạch trước khi nạp save cũ (`SaveManager.cs`):**
   - Ngay bên cạnh `entityData.companionRosterJson = "";`, bắt buộc reset `entityData.spiritBeastJson = "";` trước `JsonUtility.FromJsonOverwrite` để save cũ không bao giờ kế thừa nhầm dữ liệu template.
3. **Đăng ký xác thực chặt (`SaveManager.cs`):**
   - Thêm `nameof(EntityDataSO.spiritBeastJson)` vào mảng `SliceComponentFields` và nhánh `switch` trong `TryValidateSliceComponents` gọi `SpiritBeastStorage.TryRead(json, out _, out detail)`.
   - Giữ nguyên cơ chế `HasStrictJsonTokens` + `SaveDtoJson.FutureVersionGuard(version, out reason)`: từ chối ghi/đọc nếu `version > SpiritBeastStorage.SupportedVersion` (fail-closed, không tự hạ phiên bản làm hỏng save tương lai).
4. **Di trú thuận ngược (Backward Compatibility):**
   - Save cũ không có trường `spiritBeastJson` → nạp thành công với `spiritBeastJson = ""` → `SpiritBeastStorage.TryRead("", ...)` trả về trạng thái mặc định sạch (`systemUnlocked = false`, `ownedBeasts = []`, `activeBeastInstanceId = ""`), **không** ép dirty hoặc ghi đè file save nếu người chơi chưa tương tác.
   - Ghi nguyên tử mọi thay đổi qua `SaveManager.TryCommitChange(hero, candidate => ...)`.

### 3.2. Tương thích Offline 12h (`OfflineSessionLedger.MaxOfflineSeconds = 43200L`)

| Khía cạnh Offline | Quy tắc triển khai | Căn cứ |
| :--- | :--- | :--- |
| **Chết đói / Suy giảm thân mật** | **BẰNG 0 (`0%` decay).** Không giảm `bondPoints`, không giảm HP, không bỏ đi, không debuff dù AFK 12h hay nhiều ngày. | Q05-B (Canonical) |
| **Loot chiến đấu / Bắt thú Offline** | **KHÔNG** roll combat loot, **KHÔNG** tự bắt thú hay kích hoạt kỳ ngộ bắt thú khi Offline (`allowCombatLoot = false`). | `WORLD-038`, `JOUR-003`, `OfflineSessionLedger.cs` |
| **Hỗ trợ hành trình thụ động (Journey Support)** | Chỉ áp dụng khi có Linh Thú vai trò `JourneySupport` hoặc `Hybrid` đang ở trạng thái `Deployed`, `lastClearedMapId` hợp lệ và `!deploymentLockedForHeavenlyGate`. Kết toán theo cửa sổ đã kẹp trần `cappedOfflineSeconds <= 43200L`, giới hạn cứng sản lượng phụ trợ theo trần `PROVISIONAL`, kiểm tra sức chứa kho — kho đầy bỏ qua mềm và ghi Ký sự. | Q04-C, Q05-B, `OfflineSessionLedger` |
| **Ấp trứng dị thú (Egg Incubation)** | Cộng `cappedOfflineSeconds` (tối đa `43200L` mỗi cửa sổ hợp lệ) vào `elapsedSeconds` của trứng đang ấp (tương tự cơ chế `timedCraftingSeconds`), kẹp tối đa tại `requiredSeconds`. Việc nở thành `BeastRecord` diễn ra chủ động khi người chơi nhận sau khi quay lại để đảm bảo không vượt trần roster. | Q06-C, `OfflineSessionLedger.timedCraftingSeconds` |
| **Chống nhận lặp & Rollback đồng hồ** | Toàn bộ cập nhật Offline cho Linh Thú chạy bên trong cùng callback commit của `OfflineSessionLedger.TryMarkCommitted`, kiểm tra `storage.lastSettledOfflineKey != settlementIdempotencyKey` rồi ghi `storage.lastSettledOfflineKey = settlementIdempotencyKey`. Nếu `SaveTimelineWatermark` phát hiện rollback đồng hồ (`cappedOfflineSeconds == 0`), bỏ qua hoàn toàn. | `OfflineSessionLedger.cs` |

---

## 4. Hợp đồng Thiên Quan Độc Chiến & Cách ly Slot Đồng hành Người

### 4.1. Cách ly tuyệt đối với Đồng hành Người (Slot 2–3)

- **Tách dữ liệu:** Đồng hành người nằm trong `EntityDataSO.companionRosterJson` (`CompanionRosterStorage`, tối đa 2 slot với `partySlotIndex` chỉ nhận `2` hoặc `3`). Linh Thú nằm trong `EntityDataSO.spiritBeastJson` (`SpiritBeastStorage`, tối đa 1 thực thể chủ động).
- **Tách vòng đời & thực thể:** `GameManager.Companions.cs` quản lý `companionActors` cho NPC người; Linh Thú sẽ có partial riêng (`GameManager.SpiritBeasts.cs`) quản lý duy nhất `activeSpiritBeastActor` (nếu là loài tham chiến hoặc có hiển thị theo sau sau khi có Master Rig).
- **Tách trang bị & tài sản:** Linh Thú **không** dùng `loanedEquipmentInstanceIds`, `loanedArtifactInstanceIds`, hay `reclaimedGearEscrow` của `CompanionRosterStorage`. Không có tình trạng trang bị người bị kẹt hay mất khi đổi/thu hồi Linh Thú.
- **Độc lập điều kiện tuyển mộ:** Số lượng Linh Thú sở hữu hay việc đang mang theo 1 Linh Thú **không** ảnh hưởng tới kiểm tra `roster.activePartySlots.Length == 2` (`Consent.PartyFull`) khi chiêu mộ Đồng hành người.

### 4.2. Hợp đồng Thiên Quan Độc Chiến (`GameManager.Tribulation.cs`)

Linh Thú phải tuân thủ đầy đủ 5 điểm móc trong vòng đời Thiên Quan giống (nhưng độc lập dữ liệu với) `IPartyDeploymentGate`:

1. **Trước khi vào trận (`RequestGate` trong `GameManager.Tribulation.cs`):**
   - Khi tạo `staged` candidate và ghi `tribulationJson`, đồng thời đóng băng trạng thái Linh Thú hiện tại (lưu `currentHealth`, `remainingSkillCooldownSeconds`) và đặt `deploymentLockedForHeavenlyGate = true`, `activeDeploymentState = StandbyOutsideGate` trên `staged.spiritBeastJson` (áp dụng cho **cả** Tier 1 lẫn `c.IsTier2` — cả Tiên Đạo và Võ Đạo, không bỏ sót nhánh nào).
   - Đồng bộ `runtimeHeroData.spiritBeastJson = staged.spiritBeastJson` sau khi `CommitTrialCandidate` thành công.
2. **Bắt đầu trận độc chiến (`BeginSoloGateCombat`):**
   - Gọi `SpiritBeastService.SetLockedForHeavenlyGate(true)` và `ClearSpiritBeastActor()` ngay cạnh `ClearCompanionActors()`.
   - Hủy đăng ký mọi nguồn gây sát thương, hồi phục hoặc aura chiến đấu của Linh Thú khỏi `CombatManager` trước khi gọi `combatManager.BeginSuppressedHeavenlyGate(...)`.
   - Khóa mọi thao tác đổi/gọi/thu hồi/cho ăn Linh Thú khi `IsInSoloHeavenlyGateSession == true` (`HasTribulationLiability == true`).
3. **Phục hồi phiên Thiên Quan bị gián đoạn (`ResumeLoadedTrial`):**
   - Khi tải lại checkpoint Thiên Quan chưa kết toán (`DEC-059`), tái khẳng định `SetLockedForHeavenlyGate(true)` trên `candidate.spiritBeastJson` và không spawn Linh Thú vào đấu trường.
4. **Kết toán Thiên Quan (`PrepareTrialResult` & `RetryTribulationCommit`):**
   - Đặt `deploymentLockedForHeavenlyGate = false`; nếu `activeBeastInstanceId` không rỗng thì khôi phục `activeDeploymentState = Deployed` trên `candidate.spiritBeastJson` (người chơi không bị mất lựa chọn Linh Thú đang mang theo).
   - Sau `ApplyLoadedCandidate` thành công, gọi `RefreshSpiritBeastDeployment()` để đưa Linh Thú trở lại bản đồ thường.
5. **Bất biến không thưởng/không cộng hưởng:**
   - Trong suốt `TribulationFighting == true`, Linh Thú không nhận điểm thân mật, không kích hoạt năng lực hành trình (tìm thảo dược/khoáng), không gây sát thương và không nhận sát thương.

---

## 5. Bất biến Chống Khai thác Lỗi (Anti-Exploit Invariants)

| # | Kịch bản khai thác | Bất biến bắt buộc (Invariant) | Nơi cưỡng chế |
| :-: | :--- | :--- | :--- |
| **AE-01** | **Đổi Linh Thú giữa trận để reset hồi chiêu kỹ năng** | Cấm đổi hoặc triệu hồi Linh Thú khác khi `isInActiveCombat == true` (hoặc đang có `HasTribulationLiability`). Kể cả ngoài giao tranh, `remainingSkillCooldownSeconds` được **lưu bền vững theo từng `BeastRecord`** (không reset về `0` khi thu hồi, đổi thú hay Save/Load) và áp dụng cửa sổ hồi chuyển đổi tối thiểu (`ProvisionalSwapCooldownSeconds`, `PROVISIONAL`). | `SpiritBeastService.TrySetActiveBeast`, `SpiritBeastStorage` |
| **AE-02** | **Nhận lặp Linh Thú / Trứng / Thưởng mốc thân mật (Duplicate Claim)** | Mọi nguồn thu nhận phải cấp `sourceKey` duy nhất và được ghi vĩnh viễn vào `appliedAcquisitionKeys`; mọi mốc thưởng thân mật ghi vào `appliedBondMilestoneKeys`. Nếu khóa đã tồn tại → từ chối ngay (`DuplicateSourceKey`) trước khi sửa trạng thái. | `SpiritBeastService.TryAcquireBeast`, `TryStartEggIncubation`, `TryFeedOrBond` |
| **AE-03** | **Vượt giới hạn 1 Linh Thú chủ động (Bypass 1-Active Cap)** | Schema chỉ chứa **duy nhất 1 trường chuỗi vô hướng** `activeBeastInstanceId` (không dùng mảng active). `SpiritBeastStorage.Validate` từ chối mọi JSON có `activeBeastInstanceId` không tồn tại trong `ownedBeasts`, có trùng `instanceId`, hoặc trạng thái `Deployed` khi `activeBeastInstanceId` rỗng. | `SpiritBeastStorage.Validate`, `SaveManager.TryValidateSliceComponents` |
| **AE-04** | **Bắt quái thường không được phép lập khế ước** | `TryAcquireBeast` bắt buộc tra cứu `ISpiritBeastCatalog.IsContractableTarget(speciesId, method)`: từ chối ngay nếu loài không có trong catalog, `IsContractable == false`, `method` không nằm trong `AllowedMethods`, hoặc vi phạm `RequiredWorldFlags` / `ForbiddenKarmaFlags` trên `ChronicleAndIntelService`. | `SpiritBeastService.EvaluateAcquisition` |
| **AE-05** | **Save-scum kết quả ấp trứng hoặc kẹt Linh Thú trong Thiên Quan** | Loài của trứng (`speciesId`) được cố định ngay lúc nhận trứng vào `incubatingEggs` (không random khi bấm nở). Khi vào Thiên Quan, khóa `deploymentLockedForHeavenlyGate` được ghi nguyên tử vào cùng snapshot CAS `CommitTrialCandidate`, ngăn tải lại checkpoint để lách vào đấu trường cùng Linh Thú. | `SpiritBeastService.TryStartEggIncubation`, `GameManager.Tribulation.cs` |
| **AE-06** | **Lạm dụng chỉnh đồng hồ hệ thống để nhận lặp Offline / ấp trứng nhanh** | Tiến trình Offline chỉ đi qua `OfflineSessionLedger` + `SaveTimelineWatermark` (kẹp trần `43200s`, phát hiện clock rollback → `0s`, chống cộng lặp bằng `lastSettledOfflineKey == settlementIdempotencyKey`). | `OfflineSessionLedger`, `SpiritBeastService.ApplyOfflineProgress` |

---

## 6. Ma trận QA & Kiểm thử Tự động (Automated Test Matrix)

Mọi bài kiểm thử Save I/O bắt buộc cô lập thư mục trước `Awake` qua `ConfigureSaveDirectoryBeforeAwake()` trên `GameObject` inactive và tuyệt đối không chạm `AppData/LocalLow` hay Cloud (`08_TECHNICAL_RULES.md`). Lưu ý `IdleGame.SaveLoad.EditMode.asmdef` có `"references": []` nên test trong nhóm này truy cập kiểu runtime qua `IdleGame.Tests.SaveLoad.RuntimeData.Type("...")`.

| Mã Test | Kịch bản kiểm chứng | Bộ kiểm thử mục tiêu | Điều kiện PASS bắt buộc |
| :--- | :--- | :--- | :--- |
| **SB-QA-01** | **Giới hạn 1 Linh Thú chủ động (1-Active Cap)** | `IdleGame.Gameplay.EditMode` | Sở hữu ≥ 3 Linh Thú; kích hoạt thú B khi thú A đang `Deployed` → thú A chuyển `Resting`, chỉ duy nhất thú B có `activeBeastInstanceId`; JSON có `activeBeastInstanceId` trỏ tới ID không tồn tại bị `SpiritBeastStorage.TryRead` từ chối. |
| **SB-QA-02** | **Chặn đổi thú giữa trận & Bảo toàn hồi chiêu (Mid-Combat Swap Guard)** | `IdleGame.Gameplay.EditMode` | Gọi `TrySetActiveBeast(..., isInActiveCombat: true)` trả về `false` (`MidCombatLocked`), giữ nguyên thú đang ra trận. Đổi thú ngoài trận và Save/Load không làm reset `remainingSkillCooldownSeconds` về `0`. |
| **SB-QA-03** | **Từ chối bắt quái thường & Kiểm tra nhân quả (Non-Contractable & Karma Guard)** | `IdleGame.Gameplay.EditMode` | Thử bắt ID quái thường (`IsContractable == false`) hoặc sai `AcquisitionMethod` → trả `NonContractableTarget` / `UnsupportedMethod`. Nhân vật có cờ cấm kỵ nhân quả trên `WorldEventStateStorage` → trả `IncompatibleKarma`. |
| **SB-QA-04** | **Chống nhận lặp nguồn thu & mốc thân mật (Idempotency)** | `IdleGame.Gameplay.EditMode` | Gọi lặp `TryAcquireBeast` / `TryStartEggIncubation` với cùng `sourceKey` hoặc `TryFeedOrBond` với cùng `milestoneRewardKey` → lần 2 trả `false`, không tạo bản sao `BeastRecord`, không trừ lặp vật phẩm. |
| **SB-QA-05** | **Mở khóa không hard-lock Tiên Đạo (Path-Agnostic Unlock)** | `IdleGame.Gameplay.EditMode` | Nhân vật Võ Tu thuần (`HasUnlockedSpiritualQi == false`) thỏa sự kiện/kỳ ngộ mở khóa vẫn gọi `UnlockSystem` và thu nhận Linh Thú hợp lệ. |
| **SB-QA-06** | **Thiên Quan độc chiến (Solo Tribulation Stand-Down)** | `IdleGame.Gameplay.EditMode` & `IdleGame.SaveLoad.PlayMode` | Trước Thiên Quan (cả Tiên Đạo và Võ Đạo) thú đang `Deployed` → vào Thiên Quan `deploymentLockedForHeavenlyGate == true`, `ReadDeployedBeast` trả `false`, actor bị gỡ khỏi `CombatManager`, đổi thú bị chặn → crash/reload `ResumeLoadedTrial` vẫn khóa → kết toán thành công/thất bại tự khôi phục `Deployed`. |
| **SB-QA-07** | **Cách ly Đồng hành Người Slot 2–3 (Human Companion Isolation)** | `IdleGame.Gameplay.EditMode` | Tuyển đủ 2 Đồng hành người (Slot 2 & 3) và đồng thời mang 1 Linh Thú chủ động → cả hai hoạt động độc lập; thu hồi/đổi Linh Thú không thay đổi `companionRosterJson`, `activePartySlots` hay `loanedEquipmentInstanceIds`. |
| **SB-QA-08** | **Di trú Save cũ & Future-Version Guard (Save Migration)** | `IdleGame.SaveLoad.EditMode` (reflection) & `IdleGame.SaveLoad.PlayMode` | Save legacy không có trường `spiritBeastJson` nạp sạch không lỗi, không kế thừa template. Save chứa `spiritBeastJson` có `version: 99` bị `SaveManager` từ chối (fail-closed). Round-trip Save → Load bảo toàn đầy đủ `ownedBeasts`, `incubatingEggs`, `appliedAcquisitionKeys`. |
| **SB-QA-09** | **Offline 12h & Không phạt chết đói (Offline 12h & Zero Starvation)** | `IdleGame.Gameplay.EditMode` & `IdleGame.SaveLoad.EditMode` | Mô phỏng Offline 12h (`43200s`) và 72h (kẹp trần `43200s`): `bondPoints` không giảm, HP không giảm, không roll combat loot/bắt thú; tiến trình ấp trứng và hỗ trợ hành trình thụ động cộng đúng 1 lần theo `settlementIdempotencyKey`; gọi lặp cùng key là no-op; rollback đồng hồ cộng `0`. |
| **SB-QA-10** | **Static Audits & Diff Hygiene** | `Tools/run_all_static_audits.py` & `git diff --check` | 25/25 static audits PASS, `git diff --check` sạch, không rò rỉ tham chiếu `UIManager` trong thư mục `Assets/Script/SpiritBeast/`. |

---

## 7. Kế hoạch Triển khai Tăng dần (Zero Overlap với D4 `UIManager` / Scene)

Để tuyệt đối không xung đột với nhánh/công việc D4 (4-Theme UI & 20 màn hình `UIManager`) và tuân thủ nguyên tắc không tạo asset hàng loạt trước Master Rig, hệ thống Linh Thú được chia thành **5 lát cắt tăng dần**:

| Lát cắt (Slice) | Phạm vi tệp chạm tới | Xung đột D4 / Scene | Điều kiện hoàn thành (`09_DEFINITION_OF_DONE.md`) |
| :--- | :--- | :---: | :--- |
| **Slice 1 — Pure Domain & Catalog** | `Assets/Script/SpiritBeast/SpiritBeastStorage.cs`, `SpiritBeastCatalog.cs`, `SpiritBeastService.cs` + `Assets/Tests/Gameplay/EditMode/SpiritBeastDomainTests.cs` | **0 xung đột** (không đụng `UIManager`, không đụng `.unity`/`.prefab`) | `IMPLEMENTED` + `AUTOMATED_TESTED` (SB-QA-01..05, SB-QA-07) |
| **Slice 2 — Additive Save/Load & Offline 12h** | `Assets/DataScript/EntityDataSO.cs` (+1 trường `spiritBeastJson`), `Assets/Script/SaveManager.cs` (reset + `SliceComponentFields`), hook `OfflineSessionLedger` + `Assets/Tests/SaveLoad/EditMode/SpiritBeastSaveMigrationTests.cs` | **0 xung đột** | `IMPLEMENTED` + `AUTOMATED_TESTED` (SB-QA-08, SB-QA-09) |
| **Slice 3 — Solo Tribulation & Runtime Bridge** | `Assets/Script/GameManager.SpiritBeasts.cs` (partial mới), móc 4 dòng khóa/mở vào `Assets/Script/GameManager.Tribulation.cs` + `Assets/Tests/SaveLoad/PlayMode/SpiritBeastTribulationTests.cs` | **0 xung đột `UIManager`** | `IMPLEMENTED` + `AUTOMATED_TESTED` (SB-QA-06, SB-QA-10) |
| **Slice 4 — UI Panel 4-Theme Compliant** *(sau khi D4 ổn định)* | `Assets/Script/UIManager.SpiritBeastPanel.cs` (dùng đúng `UiThemeManager`, `Surface`/`Skin`/`ThemeText`, không tự tạo style riêng) | Thực hiện **sau** khi D4 chốt | `IMPLEMENTED` + `AUTOMATED_TESTED` + `BUILD_VERIFIED` |
| **Slice 5 — Visual / Master Rig & Species Art** *(Gated)* | **CHỜ OWNER CHỐT MASTER RIG.** Chỉ sản xuất sprite/animation Linh Thú và gắn visual actor sau khi Master Rig & bảng loài `PROVISIONAL` được Owner phê duyệt. | Không thực hiện trước cổng duyệt | `BLOCKED` cho tới khi có Master Rig (`OWNER_ACCEPTED` để mở khóa) |
