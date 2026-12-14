# Async Patterns Issues

> Record Coroutine, async/await, and reactive programming related bug patterns

## Known Patterns (Historical)

**Note**: This file holds safety patterns only (patterns that cause bugs). Style and design guidance is kept in the design-lessons skill, not here.

---

### [P018] async void Trap
- **Problem**: Exceptions are swallowed, cannot be caught by caller
- **Root Cause**: async void methods don't return Task
- **Fix Strategy**: Use async Task or async UniTask (Unity)
- **Example**:
  ```csharp
  // BAD: Exception disappears
  async void LoadData() {
      await Task.Delay(1000);
      throw new Exception("Error"); // Swallowed!
  }
  
  // GOOD: Exception can be caught
  async Task LoadDataAsync() {
      await Task.Delay(1000);
      throw new Exception("Error"); // Can be caught by caller
  }
  
  // Usage
  try {
      await LoadDataAsync();
  } catch (Exception e) {
      Debug.LogError(e);
  }
  ```

### [P019] Race Conditions
- **Problem**: Multiple async operations access shared state
- **Root Cause**: No synchronization mechanism
- **Fix Strategy**: Use locks, ensure single-threaded access, or use immutable data
- **Example**:
  ```csharp
  // BAD: Race condition
  private int _score;
  
  async Task UpdateScoreAsync() {
      var current = _score;
      await Task.Delay(100);
      _score = current + 10; // Another call may have modified _score!
  }
  
  // GOOD: Lock or atomic operation
  private readonly object _lock = new object();
  private int _score;
  
  async Task UpdateScoreAsync() {
      int newScore;
      lock (_lock) {
          newScore = _score + 10;
      }
      await Task.Delay(100);
      lock (_lock) {
          _score = newScore;
      }
  }
  ```

### [P020] Poll-Then-Act Suppression Path Leaves Stale Pending State

- **Symptom**: In a poll-on-tick / act-on-render-frame split (the poller sets a pending payload plus a dirty flag; a later `Update()` consumes it), a branch that decided to suppress an update refreshed the comparison cache but left the dirty flag and the previously built pending payload untouched. Multiple ticks can run between render frames, so `Update()` then fired the stale earlier-tick payload for a state that no longer existed -- and consumed a one-shot first-apply flag meant for the next real update.
- **Root Cause**: The suppression branch was written as "do nothing" but the pattern has three pieces of state (cache, pending payload, dirty flag) that must stay consistent as a set; clearing only the cache desynchronizes them across ticks in the same render frame.
- **Fix Strategy**: Every exit path of the poll method must leave (cache, pending, dirty) mutually consistent: a suppression path that updates the cache must also clear the dirty flag so no stale payload survives to the next `Update()`.
- **Date**: 2026-08-31
- **Prevention**: Review any early return in a poller for which of the three pieces of state it touches.

### [P021] Scheduler Drain-Batch Callback After Same-Batch Teardown

- **Symptom**: A scheduled callback runs against nulled dependencies (NRE risk) even though its handle owner already tore down state in the same frame.
- **Root Cause**: The task scheduler's drain loop snapshots due items into a local list inside the lock, then executes them outside the lock. Disposing a handle mid-batch does not remove an already-snapshotted item, so a callback earlier in the batch that triggers teardown (e.g. dispatches a room-release message, which disposes the tick handle and nulls the scheduler reference) cannot stop a later same-batch callback from running.
- **Fix Strategy**: Every callback registered via the scheduler's `Schedule`/`ScheduleOnInterval` must start with a readiness guard on its own dependencies (`if (!_isReady || _dependency == null) return;`) instead of relying on handle disposal alone.
- **Date**: 2026-07-15
- **Prevention**: Applies to any consumer of a scheduler that snapshots its due items before executing them.

### [U003] Coroutine Leaks
- **Problem**: Coroutines continue running after object is destroyed
- **Root Cause**: No StopCoroutine call or coroutine reference lost
- **Fix Strategy**: Track coroutine references and stop in OnDisable/OnDestroy
- **Example**:
  ```csharp
  // BAD: No cleanup
  void Start() {
      StartCoroutine(UpdateLoop());
  }
  
  // GOOD: Track and stop
  private Coroutine _updateCoroutine;
  
  void Start() {
      _updateCoroutine = StartCoroutine(UpdateLoop());
  }
  
  void OnDisable() {
      if (_updateCoroutine != null) {
          StopCoroutine(_updateCoroutine);
          _updateCoroutine = null;
      }
  }
  ```

### [U004] UniRx Subscription Leaks
- **Problem**: Subscriptions not disposed, causing memory leaks
- **Root Cause**: Missing AddTo(this) or CompositeDisposable not disposed
- **Fix Strategy**: Always bind to GameObject lifecycle or manually dispose
- **Example**:
  ```csharp
  // BAD: No disposal
  void Start() {
      Observable.EveryUpdate()
          .Subscribe(_ => UpdateLogic());
  }
  
  // GOOD: Bind to lifecycle
  void Start() {
      Observable.EveryUpdate()
          .Subscribe(_ => UpdateLogic())
          .AddTo(this); // Auto-dispose on destroy
  }
  
  // GOOD: Manual disposal
  private CompositeDisposable _disposables = new CompositeDisposable();
  
  void Start() {
      Observable.EveryUpdate()
          .Subscribe(_ => UpdateLogic())
          .AddTo(_disposables);
  }
  
  void OnDestroy() {
      _disposables.Dispose();
  }
  ```

### [U005] Coroutine After Destroy
- **Problem**: Starting coroutine after OnDestroy triggers error
- **Root Cause**: Component destroyed but code still tries to start coroutine
- **Fix Strategy**: Check if object is being destroyed before starting
- **Example**:
  ```csharp
  // BAD: May start after destroy
  async void DelayedAction() {
      await Task.Delay(1000);
      StartCoroutine(SomeCoroutine()); // May fail if destroyed
  }
  
  // GOOD: Check before starting
  async void DelayedAction() {
      await Task.Delay(1000);
      if (this != null && gameObject != null) {
          StartCoroutine(SomeCoroutine());
      }
  }
  ```

---

## Search Keywords

When working with async code, search this file for:
- Methods: `StartCoroutine`, `StopCoroutine`, `async`, `await`
- Concepts: `coroutine`, `leak`, `dispose`, `race`, `thread`
- Patterns: `UniRx`, `UniTask`, `Observable`, `Task`
- Issues: `poll`, `dirty flag`, `stale payload`, `scheduler`, `drain batch`, `teardown`, `readiness guard`

---

**Last Updated**: 2026-12-14
