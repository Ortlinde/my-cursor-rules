# Unity Lifecycle Issues

> Record Unity MonoBehaviour lifecycle-related bug patterns

## Known Patterns (Historical)

<!-- Add discovered patterns here using this format: -->
<!--
### [<ID>] Awake Order Dependency

- **Symptom**: NullReferenceException during object initialization
- **Root Cause**: Cross-object Awake execution order is unpredictable
- **Fix Strategy**: Use lazy initialization or Script Execution Order settings
- **Related CL**: CL#12345
- **Date**: 2026-01-13
- **Prevention**: Initialize self in Awake, reference others in Start
-->

**Note**: This file holds safety patterns only (patterns that cause bugs). Style and design guidance is kept in the design-lessons skill, not here.

---

### [U018] Awake vs Start Order
- **Awake**: All objects' Awake methods execute first (order unpredictable between objects)
- **Start**: Executes before first Update, after all Awake methods complete
- **Rule**: Initialize self-contained data in Awake, reference other components in Start
- **Example**:
  ```csharp
  // BAD: Dependency in Awake
  void Awake() {
      gameManager = FindObjectOfType<GameManager>(); // May be null!
      gameManager.RegisterPlayer(this); // NullReferenceException risk
  }
  
  // GOOD: Dependency in Start
  void Awake() {
      _health = maxHealth; // Self initialization
  }
  void Start() {
      gameManager = FindObjectOfType<GameManager>(); // Safe
      if (gameManager != null) gameManager.RegisterPlayer(this);
  }
  ```

### [U019] OnEnable Timing
- **Behavior**: Called when object becomes enabled (before Start, after Awake)
- **Risk**: `SetActive(true)` triggers OnEnable immediately
- **Rule**: Don't assume Start has been called in OnEnable
- **Example**:
  ```csharp
  // BAD: Assumes Start was called
  void OnEnable() {
      _audioSource.Play(); // _audioSource may be null if Start hasn't run
  }
  
  // GOOD: Null check or lazy initialization
  void OnEnable() {
      if (_audioSource != null) _audioSource.Play();
  }
  ```

### [U020] OnDestroy Cleanup
- **Must Do**:
  - Unsubscribe from all events
  - Stop all coroutines
  - Release unmanaged resources
- **Scene Loading**: OnDestroy order is unpredictable during scene transitions
- **Critical Rule**: Cleanup order MUST be reverse of initialization order
- **Example**:
  ```csharp
  // Initialization order
  void Awake() {
      InitA();  // 1st
      InitB();  // 2nd
      InitC();  // 3rd
  }
  
  // Cleanup MUST be reverse order
  void OnDestroy() {
      DisposeC();  // 3rd → 1st to cleanup
      DisposeB();  // 2nd → 2nd to cleanup
      DisposeA();  // 1st → 3rd to cleanup
  }
  
  // WHY: Avoid destroying lower layer before upper layer
  // Example: If C depends on B, and B depends on A
  // - Must dispose C first (remove dependency on B)
  // - Then dispose B (remove dependency on A)
  // - Finally dispose A (no more dependencies)
  ```

### [U021] OnDisable vs OnDestroy
- **OnDisable**: Called when object becomes inactive (SetActive(false))
- **OnDestroy**: Called when object is destroyed or scene unloads
- **Rule**: Clean up external subscriptions in OnDestroy, reset state in OnDisable
- **Example**:
  ```csharp
  void OnDisable() {
      // Stop ongoing operations
      StopAllCoroutines();
  }
  
  void OnDestroy() {
      // Permanent cleanup
      EventManager.OnGameOver -= HandleGameOver;
  }
  ```

### [U022] Initialization/Disposal Order (CRITICAL)
- **Problem**: Disposing upper layers before lower layers causes crashes or errors
- **Root Cause**: Upper layers may depend on lower layers being available during disposal
- **Fix Strategy**: ALWAYS dispose in exact reverse order of initialization
- **Rule**: If init order is A→B→C, dispose order MUST be C→B→A
- **Example**:
  ```csharp
  // BAD: Wrong disposal order
  public class GameController : MonoBehaviour {
      private DatabaseService _database;
      private NetworkService _network;
      private GameLogic _logic;
      
      void Awake() {
          _database = new DatabaseService();
          _network = new NetworkService(_database);  // Depends on database
          _logic = new GameLogic(_network);          // Depends on network
      }
      
      void OnDestroy() {
          _database.Dispose();  // ❌ WRONG! Network still needs it!
          _network.Dispose();   // ❌ Crash! Database already disposed
          _logic.Dispose();     // ❌ May fail if network disposed
      }
  }
  
  // GOOD: Reverse order disposal
  public class GameController : MonoBehaviour {
      private DatabaseService _database;
      private NetworkService _network;
      private GameLogic _logic;
      
      void Awake() {
          _database = new DatabaseService();         // 1st
          _network = new NetworkService(_database);  // 2nd - depends on 1st
          _logic = new GameLogic(_network);          // 3rd - depends on 2nd
      }
      
      void OnDestroy() {
          _logic?.Dispose();     // ✅ 3rd → Dispose first (no dependencies)
          _network?.Dispose();   // ✅ 2nd → Then dispose (logic done)
          _database?.Dispose();  // ✅ 1st → Finally dispose (all done)
      }
  }
  
  // ALTERNATIVE: Track initialization order automatically
  public class GameController : MonoBehaviour {
      private readonly Stack<IDisposable> _disposables = new Stack<IDisposable>();
      
      void Awake() {
          // Push in initialization order
          _disposables.Push(new DatabaseService());
          _disposables.Push(new NetworkService(_database));
          _disposables.Push(new GameLogic(_network));
      }
      
      void OnDestroy() {
          // Pop in reverse order automatically
          while (_disposables.Count > 0) {
              _disposables.Pop()?.Dispose();
          }
      }
  }
  ```
- **Real-world scenario**:
  ```csharp
  // Event system example
  void Start() {
      // Init order
      RegisterToEventSystem();   // 1. Subscribe to events
      StartNetworkConnection();  // 2. Start network (may trigger events)
      LoadGameData();            // 3. Load data (triggers events)
  }
  
  void OnDestroy() {
      // Dispose in REVERSE order
      UnloadGameData();          // 3. Unload first (no more events)
      StopNetworkConnection();   // 2. Stop network (no more triggers)
      UnregisterFromEventSystem(); // 1. Unsubscribe last
  }
  ```

### [U023] OnEnable State Reset Must Be Complete (Dedupe Keys Reset With Values)

- **Symptom**: A component's `OnEnable` re-read its baseline values, but a plain field used as a dedupe/comparison key survived the disable/enable cycle still holding the pre-disable identity. After re-enable, the actual state was baseline while the key claimed the old state, so the next update carrying the same identity was dropped by the dedupe check and the component stayed visibly wrong until a different identity arrived.
- **Root Cause**: The enable-cycle reset touched the value state but not the identity/key state guarding it; the two only stay meaningful as a pair.
- **Fix Strategy**: Treat every dedupe key, cached identity, or "current X name" field as part of the same reset set as the values it guards -- `OnEnable` (or any re-init path) must reset them together. If the component has a release/teardown path that already resets both, mirror that exact set in `OnEnable`.
- **Date**: 2026-08-31
- **Prevention**: When reviewing an `OnEnable` reset, list every field the update path compares against and confirm each one is reset with the values.

### [U024] Auto-Creating Singleton Touched From a Lifecycle Callback

- **Symptom**: A new component checked scene-manager readiness inside `OnEnable` via a `Singleton<T>.Instance` getter whose miss path AUTO-CREATES the component (`AddComponent` on a shared host GameObject). When the real manager was not yet registered, a phantom instance appeared with all serialized fields null; its own `OnEnable` set an `IsReady` flag true BEFORE dereferencing the null fields, so the phantom advertised itself as ready, threw inside a critical broadcast, and later caused the REAL manager to self-destroy (duplicate-Awake Destroy branch).
- **Root Cause**: Two weaknesses stacked: (1) a lifecycle callback touched an auto-creating singleton before the scene was fully alive; (2) the singleton getter had no non-creating probe, so even a readiness CHECK had the side effect of creation, and the phantom's `IsReady` was set before its dependencies were initialized.
- **Fix Strategy**: Provide a non-creating static probe (registered in `Awake`, cleared in `OnDestroy`) for readiness checks, and only call the creating getter after the probe passed. Managers must set `IsReady` only AFTER their dependencies initialize (base-last), and lifecycle methods must null-guard serialized fields. Keep singleton access out of Unity lifecycle callbacks entirely where possible.
- **Date**: 2026-09-02
- **Prevention**: A readiness check must never have the side effect of creating the thing it checks.

### [U025] Deferred Pool Return Carried Only by a Callback the Pooled Object Clears on Deactivation

- **Symptom**: A pooled item deferred its own return (fade-out, then return) via a completion callback stored on the item. The item's `OnDisable` deliberately dropped that callback without invoking it (to avoid re-entering Return during `SetActive(false)`). The owner's forced-cleanup path ("settle now") then relied on the same callback to perform the return: it nulled its own reference and called Settle, expecting the callback to return the item. If hierarchy deactivation reached the item before the owner (sibling order dependent), the callback was already gone, Settle became a no-op, and the item stayed checked out of the pool with no reference left anywhere: a leaked pooled instance until process exit.
- **Root Cause**: The "who returns this item" responsibility was split between the owner and a callback whose lifetime depended on Unity deactivation order. Forced cleanup must never depend on state that another object's lifecycle callback can erase.
- **Fix Strategy**: The owner performs forced cleanup explicitly: clear the item's pending callback (show instantly / reset), then call the pool return itself. Completion callbacks serve only the natural-completion path. Any forced-settle path in an owner must be traceable to an explicit return call in the owner's own code, never through a callback held by the thing being returned.
- **Date**: 2026-09-03

### [U026] One-Shot Broadcast Dependency Goes Permanently Inert on Re-Enable

- **Symptom**: A `MonoBehaviour` that acquires a long-lived dependency via a one-shot broadcast message (e.g. an initial-room message carrying the room) goes permanently inert if disabled and re-enabled while the dependency is still live -- `OnEnable` re-registers the message listener, but the message already fired once and will not fire again, so the dependency is never re-acquired. No error surfaces; the component silently stops reacting.
- **Root Cause**: `OnEnable` treats "listen for the next broadcast" as the only acquisition path, but the broadcast is one-shot per dependency lifetime -- it does not repeat just because a listener re-subscribed after the fact.
- **Fix Strategy**: On `OnEnable`, also attempt to pull-acquire the current dependency from a live source if one exists (e.g. a static/singleton holder already holding the room), instead of relying solely on the next broadcast. At minimum, log a warning when enabling with no dependency while the system expects one to already exist, so the silent-inert state is diagnosable.
- **Date**: 2026-08-04
- **Prevention**: When reviewing any `MonoBehaviour` or room consumer that acquires its dependency via a one-shot broadcast, check whether `OnEnable` alone is sufficient after a disable/re-enable cycle, or whether a pull-based re-acquisition (or at least a diagnostic warning) is also needed.

### [U027] Setting `enabled = false` Inside OnEnable Re-Enters OnDisable Mid-Method

- **Symptom**: A component's `OnEnable()` set `enabled = false` on a null-dependency guard-fail before `return`. This synchronously invokes `OnDisable` right there, which runs `RemoveListener(...)` on a message hub for handlers that `OnEnable` never got to `AddListener` (the `AddListener` calls sit after the guard). No exception surfaced only because the hub's `RemoveListener` tolerates removing an unregistered handler.
- **Root Cause**: `enabled = false` inside `OnEnable` is not a deferred flag -- Unity re-enters `OnDisable` synchronously before `OnEnable`'s remaining statements run, so an `OnDisable` written under the standard "unsubscribe everything" assumption fires against a partially-initialized component.
- **Fix Strategy**: On a guard-fail in `OnEnable`, warn and `return` without touching `enabled`. If self-disable is genuinely required, gate `OnDisable`'s unsubscribe block on a `_subscribed` flag set only after the `AddListener` calls succeed, so `OnDisable` never assumes subscriptions exist.
- **Date**: 2026-09-01
- **Prevention**: When a guard-fail path in `OnEnable` is tempted to call `enabled = false`, check whether `OnDisable` unconditionally unsubscribes -- if so, prefer warn + return instead of self-disable.

---

## Search Keywords

When modifying lifecycle methods, search this file for:
- Method names: `Awake`, `Start`, `OnEnable`, `OnDisable`, `OnDestroy`
- Concepts: `order`, `timing`, `initialization`, `cleanup`, `dependency`
- Issues: `NullReference`, `race condition`, `leak`, `dedupe key`, `singleton`, `phantom instance`, `one-shot broadcast`, `enabled = false`, `deferred return`

---

**Last Updated**: 2026-12-14
