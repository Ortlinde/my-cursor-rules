# Architecture Design Issues

> Record architecture, data pipeline and validation related bug patterns

## Known Patterns (Historical)

**Note**: This file holds safety patterns only (patterns that cause bugs). Style and design guidance is kept in the design-lessons skill, not here.
For project-specific issues, see `../project-specific/*.md` (if present).

---

### [P004] Multicast Event Subscription Order Is an Implicit API Contract

- **Symptom**: A room attached its own event forwarders to a manager before attaching the tracker that maintains a cached value, so external subscribers of the forwarded events would have observed the stale cached value.
- **Root Cause**: Multicast delegates invoke in subscription order. The old lazy getters always computed fresh values, so subscription order never mattered until the value became an event-driven cache.
- **Fix Strategy**: Attach state-maintaining subscribers (caches/trackers) before event-forwarding subscribers.
- **Date**: 2026-08-11
- **Prevention**: When replacing a lazy pull with an event-driven cache, audit every event that used to be able to read the pulled value. The cache updater must be subscribed ahead of any forwarder that exposes the event externally.

### [P005] Partial Validation Trusting the Emitter (Source Generator NRE)

- **Symptom**: In a Roslyn source generator, the validator only checked the first parameter of each required row, while the emitter consumed the values of every parameter. A missing value on a later parameter reached the emitter unchecked and threw a `NullReferenceException`. Roslyn surfaced it as CS8785 plus a meaningless CS0117 cascade instead of the intended diagnostic -- the NRE escaped the diagnostic system entirely.
- **Root Cause**: Validation coverage was scoped to the first element of a collection ("the common case") while the emit path iterated the whole collection; validator and emitter drifted out of sync on what "a validated row" means.
- **Fix Strategy**: Whatever the emitter consumes, the validator must cover -- validate every element the emit path reads, not just the first. Additionally, add a defensive guard at the emit boundary itself (e.g. return an empty result when the values are null) so a future validation gap degrades gracefully instead of throwing past the diagnostic system.
- **Date**: 2026-08-18
- **Prevention**: When a validator and an emitter iterate the same collection, compare their loop bounds; a validator that stops at index 0 while the emitter walks every element is a red flag.

### [P006] Widening a Lookup Changes Collision Semantics

- **Symptom**: A name lookup was widened from 4 validated rows to all rows. A last-wins dictionary insert let unvalidated extra rows shadow validated known rows, and the matching editor-side uniqueness gate was not widened in the same change, so it kept checking only the original 4 ids and could not catch the new collision class at all.
- **Root Cause**: The lookup builder iterated a dictionary's values and did a last-wins insert. That was safe while the key space was exactly the 4 validated ids; once unvalidated extra rows were added to the same map, a colliding extra row's name could overwrite a validated row's entry. The enumeration order backing "last" was never a real contract.
- **Fix Strategy**: When a lookup's key space widens, re-examine the collision policy AND every mirror/gate that enforced the old key space. (1) Make the collision policy explicit and order-independent -- first-wins with an explicit "known ids in order, then extras sorted ascending" walk, not implicit dictionary enumeration order. (2) Widen every parallel validator/gate (e.g. the editor-side reader) to cover the same key space as the runtime lookup, plus a light structural check so a malformed extra row is reported instead of silently dropped in edit mode.
- **Date**: 2026-08-19

### [P007] Moving a Validation Boundary Silently Drops Canary Coverage

- **Symptom**: A refactor moved a validation boundary (a central catalog -> per-feature factories) and the editor self-check canary silently lost coverage of two of the three factories, while its comment still claimed full coverage.
- **Root Cause**: The catalog was reduced to a generic table lookup and per-event validation/fallback moved into each feature's static `Create` factory. The rename-all canary still asserted only through raw table reads plus one factory, so it could no longer fail if the build step silently substituted a default row/key for the other two -- yet its comment claimed it could not pass in that case.
- **Fix Strategy**: When moving where validation happens, re-derive what every existing check/canary actually exercises afterward, and never let a comment claim coverage the code no longer provides. Add assertions that call each factory and compare its output against the renamed table values.
- **Date**: 2026-08-19

### [P008] Slot Invariant Enforced at One Caller Instead of at the Slot Write

- **Symptom**: A two-slot state machine (current + outgoing) held the invariant "at most one outgoing item". The main swap path enforced it by settling the outgoing slot before writing it, but a sibling path ("None" = retire current with no replacement) wrote the outgoing slot directly. A cue sequence A -> B -> None during a fade overwrote a still-fading outgoing reference: two items faded concurrently on independent timers, the overwritten one became unreachable from the owner, and the pool instantiated a duplicate on the next request for that key.
- **Root Cause**: The invariant was maintained by call-site discipline (remember to settle first) rather than by the code that writes the slot. Every new entry point had to re-discover the rule.
- **Fix Strategy**: Enforce a slot invariant at the single place that writes the slot (or in one shared helper every entry point must go through), not at each caller. When reviewing a state machine, list every method that assigns each slot field and confirm each assignment is preceded by the same settle/release step.
- **Date**: 2026-09-03

### [P009] Widening a First-Wins Claim Order Changes Results for Existing Data

- **Symptom**: An ordered slot/direction table drives first-come claiming (junction stubs, lookups, resolvers). Appending new entries after the legacy ones looks backward compatible, but every consumer that walks the table now probes the new entries too, and a new entry can claim a cell that a later, previously-first consumer used to claim. Existing data compiles to a different shape while the build stays green.
- **Root Cause**: "Legacy entries first" only preserves ordering among the legacy entries; it does not preserve the set of candidates each consumer sees. Compile-only verification never exercises the ordering.
- **Fix Strategy**: Gate the new entries behind the context that needs them (e.g. only probe diagonal slots when the junction is on or entering a diagonal run), so legacy contexts keep the exact legacy candidate set. Before widening, hand-trace every existing fixture/self-check through the new order and re-export a baseline data set; treat any tree/id change as a finding, not noise.
- **Date**: 2026-09-14

### [P010] 增量建構時呼叫依賴完整幾何的派生查詢

- **Symptom**: 某 tree-to-session 轉換流程逐步 append 主路徑 cell 並「當場」掛 stub；`AddStub` 內部用「下一方向查詢」驗證 slot 不得等於該節點的 nextDirection，而該查詢對「目前最後一格」回傳尾端透傳欄位（當時仍是預設 Forward）。結果某節點（nextDirection=Right、forward slot 掛 stub）在建構中被誤判 slot==Forward 而拒絕，開檔直接失敗。DTO 還原路徑（codec）同病：ApplyStubs 排在 ApplyTailDirection 之前，尾節點 stub 用未灌入的預設值驗證。
- **Root Cause**: 派生查詢（derived query）的正確性依賴**完整**幾何狀態，但呼叫點在增量建構（incremental construction）過程中，狀態尚未完整——「目前的尾」不等於「最終的尾」。驗證邏輯本身正確，錯在呼叫時機。
- **Fix Strategy**: 凡是重建（rebuild/import/deserialize）流程，一律**先灌完所有基礎狀態、再執行帶驗證的衍生操作**：two-pass（pass 1 = cells + tileIds + tail 透傳欄位；pass 2 = stubs）；DTO 重建順序 = AppendCells -> ApplyTileIds -> ApplyTailDirection -> ApplyStubs。設計 mutator API 時，若其驗證依賴全域狀態，需在註解載明「僅於幾何完整後呼叫」。
- **Date**: 2026-07-24
- **Prevention**: 這類 bug 靜態檢查難抓（單看每個方法都正確），要靠「用真實資料走一遍」的心智模擬或 round-trip 驗收抓出來。

### [P011] Log-and-skip 解析器必須防 null 集合元素

- **Symptom**: 某 library reader 的 `Parse` 契約為「單條目失敗 → LogError + 跳過、繼續解析」，但 JSON `tiles: [null]` 的 null 元素直接進 `entry.TileId` 拋 NRE，未被任何 catch 攔截，整個 Parse 崩潰——契約只對「內容非法」成立，對「元素本身為 null」失效。
- **Root Cause**: Newtonsoft 反序列化 List<T> 時，陣列中的字面 `null` 會成為 null 元素；逐條目驗證鏈假設元素非 null，第一個取值就炸。try/catch 只包了 Deserialize，不包後續驗證迴圈。
- **Fix Strategy**: 任何「逐條目驗證 + 跳過」的解析器，驗證鏈第一步必須是 null 元素檢查；同時注意驗證鏈內部的順序依賴（如連通性檢查依賴前置 pivot 驗證保證非空集合）要用註解或防衛鎖住，避免重排後變 crash。
- **Date**: 2026-07-28
- **Prevention**: 手編/巨集產出的資料檔什麼都可能出現；「結構層 try/catch + 條目層驗證」的分層中，null 元素落在兩層縫隙裡，是這類 parser 的固定盲點。

### [P012] Fallback + warn-once + 共用快取 = 第二消費者的靜默錯誤輸出

- **Symptom**: 某 library 的 `GetShape` 對未知 tileId 回退單格形狀並「只警告一次」（memoize 在共用靜態快取上）。gizmo 繪製早在匯出前就觸發過該警告，等使用者按下 Export 時，佔用圖建構拿到的 fallback 形狀不再產生任何訊息——十字件變單格、側臂全消失、覆蓋檢查照樣通過，**匯出成功 log + 錯誤的樹**。
- **Root Cause**: 三個獨立設計各自合理（fallback 保 UI 不炸、warn-once 防 log 洪水、共用快取保 WYSIWYG），疊加後「警告」這個唯一的安全訊號被第一個消費者消耗掉，後續消費者拿到降級結果卻毫無知覺。
- **Fix Strategy**: 會產生**輸出檔案**的消費者不得接受靜默降級——匯出/編譯路徑必須主動查 `IsKnown` 並將未知條目升級為 Error 中止；fallback 僅供顯示層使用。通則：warn-once 機制只適用於「重複無新資訊」的訊息，凡訊號被消耗後會影響**不同嚴重度的後續操作**（顯示 vs 寫檔），各路徑要有自己的檢查。
- **Date**: 2026-07-28
- **Prevention**: 同場審查的另一發現同族：Verifier 回傳 bool 被丟棄、成功 log 無條件執行——安全檢查的結果必須真的接進控制流，否則只是心理安慰。

### [P013] 首元素特判繞過共通處理 + 自檢缺對應案例

- **Symptom**: 某 keyframe emitter 把第一個 keyframe `(0,0)` 硬編碼在迴圈外、迴圈從 i=1 起跑——節點共通的「有停留出成對點」處理對 node 0 永不執行。位置 0 的停留被靜默吞掉：停留 tick 融進行進時間、progress 整條拉伸、衍生事件偏離轉角 0.17+ 格。builder 與長度/tick 換算函式全部正確處理了此案例，唯獨 emitter 漏掉——匯出與匯入路徑對同一資料不一致。
- **Root Cause**: 首/尾元素因格式特殊（首點必須恰為 (0,0)、末點必須恰為 1f）而特判，特判時只搬了「特殊的部分」、忘了該元素仍需要的「共通的部分」（停留對）。且自檢案例只覆蓋了中段停留，沒有邊界停留案例，缺陷躲過自檢。
- **Fix Strategy**: 特判首/尾元素時，逐項核對共通處理清單哪些仍適用；邊界值（位置 0、位置 L）必須進自檢/驗收案例——「中段案例通過」不能外推到邊界。同場加映：匯出端每引用一個 runtime 驗證閘（如 Timeline.Build）就要問「還有沒有第二個閘（如 EventTrack.Build）」——漏接的閘 = 匯出成功但 runtime 整包拒收。修法 = 首點後補 node 0 停留對 + 自檢加邊界停留案例 + 組裝端補第二個閘的自檢。
- **Date**: 2026-07-29

### [P014] 量化 + 不連續反函數 = 懸崖放大；診斷表述要說「翻面」不是「放大」

- **Symptom**: keyframe progress 三位 floor（124/126 → 0.984）讓匯入重建的停留邊界偏離整數格 0.016；tick 換算函式在停留節點是**不連續點**（節點上 = 入口 tick、過節點 = 出口側，落差恆等於 holdTicks）——第 124 格轉角事件被推過懸崖，1860 → 2460，誤差「恰好 600」。keyframe 比對卻通過（floor 是冪等投影、tick 殘差被取整吸收），只有事件翻面——不對稱性掩蓋根因。
- **Root Cause**: (a) 有損量化寫出 + 依賴「量化前語義」的反向查詢（整數格索引 vs 重建邊界）+ 查詢函數在該點不連續；(b) 自檢只測正向（document → keyframes），逆向（keyframes → 反推 → 重查）結構上測不到這類損失；(c) **診斷表述失誤**：對 Admin 說「0.016 誤差放大成 600」——聽起來違反直覺而被合理質疑；正確表述是「懸崖翻面：落差高度=holdTicks、與誤差大小無關，誤差只決定落在哪一側」。
- **Fix Strategy**: 量化寫出的欄位若會被反向重建並與精確值（整數格）比對，量化必須無損（全精度 float）或反向端配套吸收（吸合/專用 epsilon——各有副作用，本案裁定全精度）；雙向管線的自檢必須含逆向案例；六位小數仍不夠（需 ≤7.9e-7）——「多幾位」不是解，「不丟資訊」才是。
- **Date**: 2026-07-30
- **Prevention**: 流程教訓——診斷被 Admin 連續駁回時，正確動作是派**中立授權的獨立稽核**（任務設定為「假定我方有錯、找出驗證 bug」）：本案稽核確認機制同時修正框架（懸崖非放大）、把定性從「格式固有」糾正為「pipeline bug（floor 是代碼決定、schema 本存 full float）」、並額外抓到 inverter 分母不一致與自檢缺逆向兩個真缺陷。

### [P015] 只斷言聚合計數的自檢測不出結構性回歸

- **Symptom**: 某編譯器自檢的 case 1（diamond merge）與 case 2（chain meets chain）只斷言 `MainPathLength`/`StubCount` 這類聚合計數。尾方向被覆寫（tail passthrough 破壞）與 worklist 由 FIFO 換成 LIFO（合流節點歸屬改變）這兩種結構性回歸，都不改變總節點數，自檢照樣全綠。
- **Root Cause**: 案例名稱宣稱驗證一種不變量（"tail 透傳"、"FIFO worklist 順序"），但斷言只查總數；總數是不變量的必要條件、不是充分條件——多種不同的錯誤結構都能湊出同一個總數。
- **Fix Strategy**: 以不變量命名的測試案例，斷言必須落在該不變量本身的結構上（用 cell walker 查特定格子的節點、核對 `NextDirection`/`HasBranch`，而非只查總數）；共用的「編譯成功」helper 應該對每個通過的案例額外斷言全域不變量（本例：一格恰一節點），讓所有案例免費繼承這層保護，不必逐一手動加。
- **Date**: 2026-08-07
- **Prevention**: 這與 P013（首元素特判繞過共通處理）同族——都是「案例通過」被過度解讀成「不變量成立」，差別在於本例的漏洞藏在斷言粒度而非案例覆蓋範圍。

### [P016] 變更偵測比對必須對齊「複製時的過濾投影」，不能比對原始未過濾集合

- **Symptom**: 某 listener 的輪詢函式只把非 null/非空字串複製進 `_desired`（HashSet，天然去重），但變更偵測卻拿原始未過濾的 `live.Count` 去跟過濾後的 `_desired.Count` 比對。只要 replicated list 裡出現一個空字串或重複名稱，計數就永遠對不上，比對永遠回傳 false，`_dirty` 每 tick 都被標記，把「只在變更時 retry」的契約變成「每個 render frame 都 Reconcile」。
- **Root Cause**: 複製（copy）與比對（diff）分別實作了兩套不同的過濾規則——複製端知道要過濾+去重，比對端卻直接比對未經過濾的來源集合，兩邊語意不同步。
- **Fix Strategy**: 複製與比對必須共用同一個過濾投影。做法：用一個持久（persistent）的 scratch `HashSet<string>` 把來源逐一過濾/去重填入，再用 `HashSet.SetEquals` 跟目標集合比對；相等才略過、不等才 `Clear()+UnionWith()` 覆蓋目標。scratch 欄位固定重用，warmup 後不再分配。
- **Date**: 2026-08-28
- **Prevention**: 通則——任何「輪詢來源列表 -> 過濾/去重進本地集合 -> 只在變化時才動作」的模式，過濾規則只能定義一次、被複製與比對兩端共用，不能各自實作一份。

### [P017] Dirty-flag broadcast cleared after Broadcast re-arms a per-frame exception loop

- **Symptom**: A listener's `Update()` did `Broadcast(...); _dirty = false;`. If any consumer throws inside the broadcast, `_dirty` never clears and the same broadcast plus exception repeat every frame. Also the consumer assigned its dedupe state before the call that could throw, permanently suppressing that value afterwards.
- **Root Cause**: The flag reset was ordered after the side effect instead of before it, so an exception thrown during the side effect skips the reset and re-arms the same broadcast on the next frame; separately, a consumer committed its own state ahead of an operation that could still fail.
- **Fix Strategy**: Clear the flag before broadcasting; consumers commit state only after the side effect succeeds; guard singleton `.Instance` before use.
- **Date**: 2026-09-08
- **Prevention**: In any stage-on-tick / act-on-frame pattern, the flag reset must precede the side effect; review consumer commit ordering.

### [U001] ScriptableObject Shared State
- **Problem**: Modifying ScriptableObject at runtime affects the asset permanently
- **Root Cause**: ScriptableObjects are assets, not instances
- **Fix Strategy**: Clone ScriptableObject for runtime modifications or use it as readonly template
- **Example**:
  ```csharp
  // BAD: Modifies asset directly
  public class Player : MonoBehaviour {
      public PlayerData data; // ScriptableObject
      
      void TakeDamage(int amount) {
          data.health -= amount; // MODIFIES ASSET FILE!
      }
  }
  
  // GOOD: Clone for runtime use
  public class Player : MonoBehaviour {
      public PlayerData dataTemplate; // ScriptableObject (readonly)
      private PlayerData _runtimeData;
      
      void Awake() {
          _runtimeData = Instantiate(dataTemplate); // Clone
      }
      
      void TakeDamage(int amount) {
          _runtimeData.health -= amount; // Safe, modifies clone
      }
  }
  
  // ALTERNATIVE: ScriptableObject as template only
  public class Player : MonoBehaviour {
      public PlayerData template; // ScriptableObject (readonly)
      private int _currentHealth;
      
      void Awake() {
          _currentHealth = template.maxHealth; // Copy value
      }
      
      void TakeDamage(int amount) {
          _currentHealth -= amount; // Modify local variable
      }
  }
  ```

### [U002] UnityEngine Type-Name Collision When Importing a Project Namespace With a Same-Named Type

- **Symptom**: A file imported both `UnityEngine` and a project audio-library namespace; both declare `AudioType`, so `AudioType.BGM` is CS0104 ambiguous (compile error). The identical expression compiles inside the library's own files only because they live inside the library's namespace, where enclosing-namespace lookup wins.
- **Root Cause**: A short, generic type name (`AudioType`) exists in both `UnityEngine` and a project library namespace; the file that first imports both namespaces is the first to surface the collision, while files living inside the library's own namespace never hit it because enclosing-namespace resolution takes priority over `using`.
- **Fix Strategy**: Add a `using AudioType = ProjectLib.Audio.AudioType;` alias (or fully qualify the type at each use site).
- **Date**: 2026-09-08
- **Prevention**: When a new file outside a library's namespace uses one of that library's short type names (AudioType, Random, Object, Debug, Vector2 clones...), grep UnityEngine for the same simple name; a reviewer should treat "first file to import both namespaces" as a compile-risk signal.

---

## Search Keywords

When refactoring architecture, search this file for:
- Issues: `shared state`, `ScriptableObject`, `type-name collision`, `CS0104`, `using alias`
- Issues: `subscription order`, `multicast`, `event-driven cache`, `forwarder`
- Issues: `partial validation`, `source generator`, `NRE`, `emit boundary`, `defensive guard`
- Issues: `widening lookup`, `collision semantics`, `first-wins`, `last-wins`, `name shadowing`, `mirror gate`
- Issues: `validation boundary`, `canary`, `slot invariant`, `claim order`, `fixture trace`, `baseline re-export`
- Issues: `incremental construction`, `derived query`, `two-pass`, `rebuild order`, `null element`, `log-and-skip`
- Issues: `fallback`, `warn-once`, `first element special case`, `boundary case`, `quantization`, `round-trip`
- Issues: `aggregate assertion`, `invariant`, `self-check`, `change detection`, `filtered projection`, `SetEquals`, `dirty flag`

---

**Last Updated**: 2026-12-14
