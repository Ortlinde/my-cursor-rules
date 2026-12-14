# Memory Management Issues

> Record memory leaks and resource lifetime related bug patterns

## Known Patterns (Historical)

**Note**: This file holds safety patterns only (patterns that cause bugs). Style and design guidance is kept in the design-lessons skill, not here.

---

### [P022] Event Subscription Leaks
- **Problem**: Static event subscriptions prevent garbage collection
- **Root Cause**: Event holds reference to object, preventing GC
- **Fix Strategy**: Always unsubscribe in OnDestroy or use weak references
- **Critical Rule**: Unsubscribe in REVERSE order of subscription
- **Example**:
  ```csharp
  // BAD: Never unsubscribes
  void Start() {
      EventManager.OnPlayerDied += HandlePlayerDeath;
  }
  
  // GOOD: Unsubscribe in OnDestroy
  void Start() {
      EventManager.OnPlayerDied += HandlePlayerDeath;
  }
  
  void OnDestroy() {
      EventManager.OnPlayerDied -= HandlePlayerDeath;
  }
  
  // BEST: Multiple subscriptions in reverse order
  void Start() {
      // Subscribe in order
      EventA.OnEvent += HandlerA;  // 1st
      EventB.OnEvent += HandlerB;  // 2nd
      EventC.OnEvent += HandlerC;  // 3rd
  }
  
  void OnDestroy() {
      // Unsubscribe in REVERSE order
      EventC.OnEvent -= HandlerC;  // 3rd → 1st to unsubscribe
      EventB.OnEvent -= HandlerB;  // 2nd → 2nd to unsubscribe
      EventA.OnEvent -= HandlerA;  // 1st → 3rd to unsubscribe
      
      // WHY: HandlerC might depend on EventB
      //      HandlerB might depend on EventA
  }
  ```

### [P023] Closure Captures
- **Problem**: Lambda expressions capture variables, extending their lifetime
- **Root Cause**: Closure holds reference to outer scope
- **Fix Strategy**: Be aware of what variables are captured, use local copies in loops
- **Example**:
  ```csharp
  // BAD: Captures loop variable incorrectly
  for (int i = 0; i < 10; i++) {
      button.onClick.AddListener(() => Debug.Log(i)); // All print 10!
  }
  
  // GOOD: Capture local copy
  for (int i = 0; i < 10; i++) {
      int index = i; // Local copy
      button.onClick.AddListener(() => Debug.Log(index)); // Correct
  }
  ```

### [U006] Unity Resource Leaks
- **Problem**: Textures, Materials created at runtime not released
- **Root Cause**: Unity doesn't auto-release dynamically created assets
- **Fix Strategy**: Explicitly destroy or use Resources.UnloadUnusedAssets
- **Example**:
  ```csharp
  // BAD: Texture leak
  void CreateDynamicTexture() {
      Texture2D tex = new Texture2D(256, 256);
      // Use texture...
      // Never destroyed!
  }
  
  // GOOD: Explicit cleanup
  private Texture2D _dynamicTexture;
  
  void CreateDynamicTexture() {
      _dynamicTexture = new Texture2D(256, 256);
      // Use texture...
  }
  
  void OnDestroy() {
      if (_dynamicTexture != null) {
          Destroy(_dynamicTexture);
          _dynamicTexture = null;
      }
  }
  ```

### [U007] Manager Readiness Guard Must Not Gate Pool Return or State Cleanup

- **Symptom**: Two manifestations of one pattern. (a) Pooled objects stay active and visible (or accumulate) after the owner believes it released them; the pool grows because the object was never unregistered, so the next spawn instantiates a duplicate. (b) A despawn method replaced an always-valid serialized pool dependency with a `Singleton.Instance != null && Instance.IsReady` check applied to the whole method; during a teardown-ordering window where the singleton was already gone, the method early-returned WITHOUT nulling its active-items field, so on the next re-init the spawn method hit `if (_activeItems != null) return;` and the content silently never respawned.
- **Root Cause**: The owner routes the return/cleanup through a scene-manager facade guarded by `manager.IsReady` (or a similar readiness check), and either clears its own slot/list entry and resets visuals (e.g. alpha back to 1) BEFORE the guarded call, or applies the guard to the whole method including internal bookkeeping. When the guard is false (manager disabled during a fade, or during room teardown where the manager's OnDisable can precede the consumer's release handler), the return is skipped silently while the owner's state already says "released" (or is never reset). Readiness of a manager is a precondition for ACQUIRING from a pool, not for RETURNING to it or for state cleanup; the pool itself is usually still alive.
- **Fix Strategy**: A pooled object's return must go through the direct delegate the pool attached to the object on Get (the pool's return interface/callback, e.g. `item.ReturnPool()` -> return callback -> `pool.Return`). Separate "service call" from "state cleanup": bookkeeping/state resets run unconditionally, and only the calls that actually touch the possibly-unready singleton are gated. Never place a guard that can skip a release AFTER the state that records the release has been mutated; readiness guards belong on the acquire path only. If a guarded return is unavoidable, either check the guard before mutating owner state, or fall back to deactivating the object and logging a warning. Also guard every acquire/return funnel, not just the top-level entry points -- readiness can flip mid-frame during teardown, and any internal path that calls the singleton directly is an equally valid NRE surface.
- **Date**: 2026-07-14, 2026-09-07
- **Prevention**: Detection checklist: grep for `.IsReady` / `PoolReady` / `Check*Ready` immediately before a `Return*` call; check whether any field is nulled, any `Remove`/`Clear`, or any visual reset happens before that call; check whether the pooled type lacks a self-return in `Update`. When reviewing a refactor that replaces a serialized reference with `Singleton.Instance` (+ readiness flag), ask for every method touching that dependency: (1) does any early return skip state cleanup that must always happen? (2) are there internal helpers that call the singleton directly without their own readiness guard?

### [U008] Pooled Instance Ownership Race: Liveness Check Is Not Ownership Check

- **Symptom**: Holding a reference to a pooled object (e.g. an effect instance) across frames and later deciding "is this still mine" from `gameObject.activeSelf` is unsafe. A mis-registered non-looping prefab can auto-return itself, and the pool can re-issue the same instance (same reference) to a different owner before your own bookkeeping checks it again -- `activeSelf` flips back to true and your stale entry looks alive, so a later forced release would kill someone else's live effect.
- **Root Cause**: `activeSelf` (or any pure liveness check) answers "is this object currently enabled", not "does this object currently belong to me". Ownership of a pooled instance can transfer to the next `Get()` caller at any point after it returns, while the underlying reference stays identical.
- **Fix Strategy**: Subscribe a self-unsubscribing handler to the instance's return event at acquisition time. On fire: unsubscribe first, then remove your bookkeeping entry only if it still `ReferenceEquals` this exact instance -- ownership loss is detected by the event plus a reference check, not inferred later from polling liveness. If the pool reassigns a serial number on every `Get()`, a serial-number token comparison is an equally valid alternative; prefer the event approach when the pool's serial-reassignment behavior cannot be verified from source.
- **Date**: 2026-08-28
- **Example**:
  ```csharp
  // BAD: liveness check mistaken for ownership check
  void SweepDeadEntries() {
      foreach (var pair in _spawned) {
          if (!pair.Value.gameObject.activeSelf)
              _spawned.Remove(pair.Key); // misses: reissued instance looks "alive" again
      }
  }

  // GOOD: ownership tracked by event + reference identity, not polled liveness
  void SpawnFx(string fxName, PooledFx fx) {
      _spawned.Add(fxName, fx);
      void OnReturned(PooledObject p) {
          fx.OnReturned -= OnReturned;
          if (_spawned.TryGetValue(fxName, out var current) && ReferenceEquals(current, fx))
              _spawned.Remove(fxName); // only removes if still ours
      }
      fx.OnReturned += OnReturned;
  }
  ```

---

## Search Keywords

When working with events, pools or runtime resources, search this file for:
- Operations: `Subscribe`, `Destroy`, `Return`, `Get`
- Concepts: `leak`, `reference`, `resource`, `closure`
- Issues: `event`, `pool`, `ownership`, `liveness`, `IsReady`, `readiness guard`, `return`, `cleanup`

---

**Last Updated**: 2026-12-14
