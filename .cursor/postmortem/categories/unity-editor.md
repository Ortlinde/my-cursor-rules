# Unity Editor Tools Issues

> Record Unity Custom Editor, Editor Window, and Editor scripting related bug patterns

## Known Patterns (Historical)

**Note**: This file holds safety patterns only (patterns that cause bugs). Style and design guidance is kept in the design-lessons skill, not here.

---

### [P024] Shared Validation Must Return Structured Failures, Not Only Log

- **Symptom**: Validation code shared between runtime and editor tooling reported failures only via the project logger (`Logger.Error?.Log(...)`). In edit mode a project logger may be uninitialized and silently no-op, so the editor menu could only report a generic "failed" with no actionable detail.
- **Root Cause**: Single-channel reporting (log-only) conflates two consumers with different needs -- runtime just needs a log line, but editor tooling needs the actual list of failure reasons to display to the operator.
- **Fix Strategy**: Dual-channel `Report(failures, msg)` helper inside shared validation code -- always append to an `IList<string> failures` collector AND attempt the logger call (no-ops silently in edit mode, fires normally in play mode). The editor-side menu item then prints the collected list via `Debug.LogError` with a `[ClassName]` prefix, one entry per failure.
- **Date**: 2026-07-17
- **Prevention**: Applies to any validator called from both a runtime OnValidate path and an editor menu/tool -- the return-value/collector channel is what makes the editor tool actionable; the log channel alone is not enough.
- **Example**:
  ```csharp
  // BAD: log-only, silent in edit mode
  private void ReportInvalid(string msg) {
      ProjectLogger.Error?.Log(msg);
  }

  // GOOD: dual-channel -- collected list survives edit mode
  private void Report(IList<string> failures, string msg) {
      failures.Add(msg);
      ProjectLogger.Error?.Log(msg); // no-op in edit mode, fine -- failures still has it
  }

  // Editor menu prints the collected reasons itself:
  [MenuItem("Tools/Validate Data")]
  static void Validate() {
      var failures = new List<string>();
      DataValidator.Validate(data, failures);
      if (failures.Count == 0) {
          Debug.Log("[DataValidator] all data valid");
          return;
      }
      foreach (var f in failures) {
          Debug.LogError($"[DataValidator] {f}");
      }
  }
  ```

### [P025] File-Split Refactor Dropped a Still-Needed Using Directive

- **Symptom**: Splitting a large editor window into several files to satisfy a per-file line limit moved most methods that consume a vendor DLL namespace from one fragment to another. An over-eager "unused usings" cleanup then removed that `using` from the original fragment -- but it still retained a method calling a type from that namespace. No compiler runs in the agent loop, so the missing using produced no signal until a human compiled the project in Unity.
- **Root Cause**: Split verification checked stale METHOD references by grep (did the moved methods still get called from the right place) but never re-audited USING directives against each fragment's remaining type usage. Removing a using was treated as safe once no *moved* method needed it, without checking what was left behind in the *same* file.
- **Fix Strategy**: After moving code between files, for EACH resulting fragment grep the file for external-namespace types (DLL types especially) and cross-check its using block. A "cleanup usings" step must explicitly list which type usage justified each removal -- never remove a using just because the *moved* methods no longer need it. Cheap verification: `grep -L "using Vendor.Namespace"` over the set of files that still reference that namespace's type names -- this cross-grep locates this class of bug in one step.
- **Date**: 2026-08-11
- **Prevention**: Applies to any file split done to satisfy line-count or single-responsibility rules -- the split changes WHERE code lives, not what each remaining fragment still needs; usings must be re-derived per fragment, never inherited by assumption from the pre-split file.
- **Example**:
  ```csharp
  // BAD: usings cleaned up based on what moved OUT, not what remained
  // SaveGate.cs after split -- using removed because the moved methods
  // (export pipeline) no longer live here...
  // using Vendor.Namespace;  <- deleted

  public class SaveGate {
      public bool TryRoundTrip(string path) {
          // ...still calls a Vendor.Namespace type -- compile error!
          var data = ConfigJsonReader.Parse(path);
          return data != null;
      }
  }

  // GOOD: cross-grep each fragment for external type usage before
  // touching its usings
  // grep -L "using Vendor.Namespace" SaveGate.cs ExportPipeline.cs
  // -> SaveGate.cs matches (uses ConfigJsonReader) => keep using
  using Vendor.Namespace;
  ```

### [P026] Mirroring a Library's Silent-Fallback Validation Is Incomplete Without Cross-Row Constraints and Discriminating Fixtures

- **Symptom**: An editor-side reader pre-validated each row of a data table individually (blank name, blank params, etc.) before handing the table to a library's `Build`, but did not check whether two rows shared the same name. Separately, the self-check's "valid" happy-path case only renamed one row; the other rows and their param keys were left identical to the library's built-in defaults, so the test could not tell "the reader parsed my synthesized JSON" apart from "Build silently fell back to its own defaults".
- **Root Cause**: The library resolves a name collision as last-wins plus a logger warning -- and a project logger may be null in edit mode, so a colliding name is completely silent there. The editor-side pre-validation mirrored the library's per-row shape rules but never mirrored this cross-row constraint. Separately, a self-check fixture built from values that happen to equal the library's defaults cannot distinguish "read correctly" from "silently substituted with defaults" -- a substitution and a correct read produce the same observed output.
- **Risk**: A future duplicate-name edit to the data file (e.g. a copy-paste of a row) passes the editor's own pre-validation gate silently, and a lookup can then resolve to the wrong row at runtime with no console signal in edit mode. A happy-path self-check that would trivially pass even if the reader were replaced with a defaults-returning stub gives false confidence.
- **Fix Strategy**: (1) When pre-validation mirrors a library's own fallback/dedup logic, add the same cross-row/cross-entry uniqueness constraints the library enforces, not just per-row shape rules. (2) A self-check/test fixture exercising "valid input survives unmodified" must use a rename-all canary: every field the library could plausibly default or fall back to (names, param keys, values) is renamed away from its production default, so the test fails if any part of the path silently substitutes a default instead of using the parsed data.
- **Date**: 2026-08-13
- **Prevention**: Applies whenever editor code pre-validates data ahead of a library call that does its own silent-fallback handling -- enumerate what the library forgives silently (missing row -> default row, duplicate name -> last-wins, etc.) and check each explicitly on the editor side. Also applies to any "round-trip survives" self-check -- prefer synthesized canary values (impossible to confuse with defaults) over values that happen to coincide with them.
- **Example**:
  ```csharp
  // BAD: fixture values equal the library defaults -- a silent
  // fallback-to-default bug would still make this test pass
  var json = HeadingRow(1, "DefaultHeadingName");

  // GOOD: rename-all canary -- nothing in the fixture matches a default
  var json = RenamedHeadingRow(1, "H1"); // Name="H1", Params keyed "k0"/"k1"

  // BAD: per-row validation only, no cross-row constraint
  private static bool ValidateAllRows(...) {
      ValidateRow(rowA, errors);
      ValidateRow(rowB, errors);
      // ... no check that Names across rows are distinct
  }

  // GOOD: mirror the library's own collision handling before it gets a
  // chance to silently pick last-wins
  ValidateNameUniqueness(table, errors); // duplicate Name -> explicit error
  ```

### [P027] Parallel Replacement Pipeline Dropped an Old Pipeline's Explicit Ignore-Decision

- **Symptom**: A new two-level (root -> groups -> states) animator-controller scanner, built alongside the old shape checker, did not check a group's own `entryTransitions`, and had no comment explaining why. Code review flagged it as a silently missing check, not a documented decision.
- **Root Cause**: The old checker explicitly documents (and deliberately skips) BOTH `entryTransitions` and `defaultState` on nested sub-machines, because in the old model sub-machines are pure visual grouping with no semantic role. When the new parallel pipeline was written, only the "skip defaultState" half carried over correctly (Unity auto-assigns `defaultState` to the first state added to any sub-machine, so it is always non-null and never carries author intent -- still true in the new model). But the new model promotes groups to top-level graph nodes, so a stray Entry arrow inside one IS now meaningful (almost always an accidental drag) and needed its own check -- the port silently dropped this half instead of re-deciding it.
- **Fix Strategy**: When porting a validation pipeline to a new shape, enumerate every field the OLD pipeline explicitly documents as ignored, and for each one ask whether the new model's semantics still support ignoring it -- do not assume the old comment's bundling of multiple fields still holds. Add the same "why this is ignored" comment style to the new code for whichever fields are still safe to ignore (here: only `defaultState`, not `entryTransitions`).
- **Date**: 2026-08-17
- **Prevention**: "Ignored together" in the old model does not imply "ignored together" in the new one -- each field's ignore-decision must be re-justified against the new model's semantics, not copied as a pair. Unity fact worth remembering: `AnimatorStateMachine.defaultState` on a sub-state machine is auto-set to the first added state, so it can never be a validation signal; only the root layer's own `defaultState` carries real author intent.
- **Example**:
  ```csharp
  // BAD in the NEW pipeline: silently carried over BOTH as ignored, with
  // no comment, even though groups are now top-level graph nodes

  // GOOD in the NEW pipeline: re-decided per field, each with its own
  // "why" comment
  public int EntryTransitionCount; // harvested and CHECKED (new: groups are graph nodes)
  // defaultState is harvested but never checked -- Unity auto-assigns it
  // to the first state added to any sub-machine, so it is always set and
  // carries no author intent; it cannot be used as a validation signal.
  ```

### [U009] Scene Not Loaded on Editor Startup
- **Problem**: Custom Editor Window tries to access scene objects before scene is fully loaded
- **Root Cause**: Editor Window may be auto-opened on Unity startup (if it was open when Unity closed last time)
- **Risk**: NullReferenceException or missing object errors during Unity startup
- **Fix Strategy**: Always check if scene is loaded before accessing scene objects
- **Example**:
  ```csharp
  // BAD: No scene loading check
  public class MyEditorWindow : EditorWindow {
      void OnGUI() {
          var player = GameObject.Find("Player");
          player.transform.position = Vector3.zero; // May crash on startup!
      }
  }
  
  // GOOD: Check scene loaded state
  using UnityEditor;
  using UnityEditor.SceneManagement;
  using UnityEngine.SceneManagement;
  
  public class MyEditorWindow : EditorWindow {
      void OnGUI() {
          // Check if scene is loaded
          if (!IsSceneLoaded()) {
              EditorGUILayout.HelpBox("Scene is not loaded yet.", MessageType.Info);
              return;
          }
          
          var player = GameObject.Find("Player");
          if (player != null) {
              player.transform.position = Vector3.zero;
          }
      }
      
      private bool IsSceneLoaded() {
          // Check if active scene is valid and loaded
          Scene activeScene = SceneManager.GetActiveScene();
          return activeScene.isLoaded && activeScene.rootCount > 0;
      }
  }
  
  // BETTER: Use EditorSceneManager callbacks
  public class MyEditorWindow : EditorWindow {
      private bool _sceneReady = false;
      
      void OnEnable() {
          // Subscribe to scene loading events
          EditorSceneManager.sceneOpened += OnSceneOpened;
          EditorSceneManager.sceneLoaded += OnSceneLoaded;
          
          // Check current scene state
          CheckSceneState();
      }
      
      void OnDisable() {
          // Unsubscribe
          EditorSceneManager.sceneOpened -= OnSceneOpened;
          EditorSceneManager.sceneLoaded -= OnSceneLoaded;
      }
      
      private void OnSceneOpened(Scene scene, OpenSceneMode mode) {
          CheckSceneState();
      }
      
      private void OnSceneLoaded(Scene scene, LoadSceneMode mode) {
          CheckSceneState();
      }
      
      private void CheckSceneState() {
          Scene activeScene = SceneManager.GetActiveScene();
          _sceneReady = activeScene.isLoaded && activeScene.rootCount > 0;
          Repaint(); // Refresh window
      }
      
      void OnGUI() {
          if (!_sceneReady) {
              EditorGUILayout.HelpBox("Waiting for scene to load...", MessageType.Info);
              return;
          }
          
          // Safe to access scene objects now
          var player = GameObject.Find("Player");
          if (player != null) {
              player.transform.position = EditorGUILayout.Vector3Field("Position", player.transform.position);
          }
      }
  }
  ```

### [U010] Editor Window Lifecycle vs Scene Lifecycle
- **Problem**: Editor Window persists across scene changes and Unity restarts
- **Root Cause**: EditorWindow is not a scene object, it's part of Editor UI
- **Risk**: Stale references to scene objects after scene reload
- **Fix Strategy**: Clear references on scene change, revalidate on each access
- **Example**:
  ```csharp
  // BAD: Cached reference becomes invalid
  public class MyEditorWindow : EditorWindow {
      private GameObject _cachedPlayer;
      
      void OnGUI() {
          if (_cachedPlayer == null) {
              _cachedPlayer = GameObject.Find("Player"); // Only finds once
          }
          
          // This will fail after scene reload!
          _cachedPlayer.transform.position = Vector3.zero;
      }
  }
  
  // GOOD: Revalidate references
  public class MyEditorWindow : EditorWindow {
      private GameObject _cachedPlayer;
      
      void OnEnable() {
          EditorSceneManager.sceneOpened += OnSceneChanged;
      }
      
      void OnDisable() {
          EditorSceneManager.sceneOpened -= OnSceneChanged;
      }
      
      private void OnSceneChanged(Scene scene, OpenSceneMode mode) {
          _cachedPlayer = null; // Clear stale reference
      }
      
      void OnGUI() {
          // Revalidate reference
          if (_cachedPlayer == null || !_cachedPlayer) {
              _cachedPlayer = GameObject.Find("Player");
          }
          
          if (_cachedPlayer != null) {
              _cachedPlayer.transform.position = Vector3.zero;
          }
      }
  }
  ```

### [U011] Missing EditorApplication.isPlayingOrWillChangePlaymode Check
- **Problem**: Editor script modifies scene during play mode transition
- **Root Cause**: Editor script doesn't check if entering/exiting play mode
- **Risk**: Changes lost or serialization errors
- **Fix Strategy**: Check EditorApplication.isPlayingOrWillChangePlaymode before modifications
- **Example**:
  ```csharp
  // BAD: Modifies during play mode transition
  public class MyEditorWindow : EditorWindow {
      void OnGUI() {
          if (GUILayout.Button("Randomize Positions")) {
              var objects = FindObjectsOfType<Transform>();
              foreach (var obj in objects) {
                  obj.position = Random.insideUnitSphere * 10;
              }
          }
      }
  }
  
  // GOOD: Check play mode state
  public class MyEditorWindow : EditorWindow {
      void OnGUI() {
          // Disable during play mode transitions
          GUI.enabled = !EditorApplication.isPlayingOrWillChangePlaymode;
          
          if (GUILayout.Button("Randomize Positions")) {
              var objects = FindObjectsOfType<Transform>();
              foreach (var obj in objects) {
                  obj.position = Random.insideUnitSphere * 10;
                  // Mark object as dirty for save
                  EditorUtility.SetDirty(obj);
              }
          }
          
          GUI.enabled = true;
      }
  }
  ```

### [U012] Forgetting EditorUtility.SetDirty
- **Problem**: Scene modifications not saved
- **Root Cause**: Unity doesn't auto-detect changes made by Editor scripts
- **Fix Strategy**: Always call EditorUtility.SetDirty after modifying objects
- **Example**:
  ```csharp
  // BAD: Changes not saved
  public class MyEditorWindow : EditorWindow {
      void OnGUI() {
          var player = GameObject.Find("Player");
          if (player != null && GUILayout.Button("Reset Position")) {
              player.transform.position = Vector3.zero;
              // Changes lost on scene reload!
          }
      }
  }
  
  // GOOD: Mark dirty for save
  public class MyEditorWindow : EditorWindow {
      void OnGUI() {
          var player = GameObject.Find("Player");
          if (player != null && GUILayout.Button("Reset Position")) {
              Undo.RecordObject(player.transform, "Reset Position");
              player.transform.position = Vector3.zero;
              EditorUtility.SetDirty(player);
              
              // Or mark scene dirty
              EditorSceneManager.MarkSceneDirty(player.scene);
          }
      }
  }
  ```

### [U013] Editor Window Memory Leaks
- **Problem**: Editor Window holds references preventing GC
- **Root Cause**: Event subscriptions or cached references not cleared
- **Fix Strategy**: Unsubscribe in OnDisable, clear references properly
- **Example**:
  ```csharp
  // BAD: Event leak
  public class MyEditorWindow : EditorWindow {
      void OnEnable() {
          EditorApplication.update += OnEditorUpdate;
      }
      
      void OnEditorUpdate() {
          Repaint();
      }
      
      // OnDisable missing! Event never unsubscribed!
  }
  
  // GOOD: Proper cleanup
  public class MyEditorWindow : EditorWindow {
      void OnEnable() {
          EditorApplication.update += OnEditorUpdate;
          EditorSceneManager.sceneOpened += OnSceneOpened;
      }
      
      void OnDisable() {
          // Unsubscribe in reverse order
          EditorSceneManager.sceneOpened -= OnSceneOpened;
          EditorApplication.update -= OnEditorUpdate;
      }
      
      void OnEditorUpdate() {
          Repaint();
      }
      
      void OnSceneOpened(Scene scene, OpenSceneMode mode) {
          // Handle scene open
      }
  }
  ```

### [U014] AssetDatabase Not Refreshed
- **Problem**: Asset changes not reflected in Editor
- **Root Cause**: AssetDatabase needs manual refresh after file operations
- **Fix Strategy**: Call AssetDatabase.Refresh() after creating/modifying assets
- **Example**:
  ```csharp
  // BAD: Asset not visible
  [MenuItem("Tools/Create Config")]
  static void CreateConfig() {
      var config = ScriptableObject.CreateInstance<GameConfig>();
      AssetDatabase.CreateAsset(config, "Assets/Config.asset");
      // Asset may not appear until manual refresh!
  }
  
  // GOOD: Refresh database
  [MenuItem("Tools/Create Config")]
  static void CreateConfig() {
      var config = ScriptableObject.CreateInstance<GameConfig>();
      AssetDatabase.CreateAsset(config, "Assets/Config.asset");
      AssetDatabase.SaveAssets();
      AssetDatabase.Refresh();
      
      // Select created asset
      Selection.activeObject = config;
      EditorGUIUtility.PingObject(config);
  }
  ```

### [U015] Editor Folder Under an asmdef Is Not Auto-Excluded From Builds

- **Symptom**: New files under an `Editor/` subfolder called `UnityEditor.AssetDatabase` without an `#if UNITY_EDITOR` guard; local editor compilation succeeded, hiding the problem until a player build.
- **Root Cause**: The folder name `Editor/` only gets Unity's special "editor-only assembly" treatment when it is picked up by Unity's default (no-asmdef) compilation pipeline. When an asmdef covers that folder with `includePlatforms: []` (all platforms), the folder name alone does not exclude the files from player builds -- any file in it that touches `UnityEditor` types fails to compile in a build unless explicitly guarded.
- **Fix Strategy**: Every file under an asmdef-covered `Editor/` folder that references `UnityEditor` must wrap its entire content in `#if UNITY_EDITOR` / `#endif`, even though the folder is already named `Editor`.
- **Date**: 2026-07-31
- **Prevention**: Also applies transitively -- a file with no direct `UnityEditor` usage but that calls into a guarded editor-only type must be guarded too, or it becomes an unguarded reference to an editor-only symbol once that symbol disappears in a player build.
- **Example**:
  ```csharp
  // BAD: relies on folder name alone under an asmdef with includePlatforms: []
  using UnityEditor;
  public static class AssetImport {
      public static void ImportIfUnderAssets(string path) {
          AssetDatabase.ImportAsset(path);
      }
  }

  // GOOD: explicit guard regardless of folder name
  #if UNITY_EDITOR
  using UnityEditor;
  public static class AssetImport {
      public static void ImportIfUnderAssets(string path) {
          AssetDatabase.ImportAsset(path);
      }
  }
  #endif
  ```

### [U016] EditorGUILayout.Foldout Has No GUILayoutOption Overload

- **Symptom**: `EditorGUILayout.Foldout(storedExpanded, GUIContent.none, true, GUILayout.Width(12f))` does not compile -- CS1503, no such overload exists. Since there is no compiler in the agent loop, the failure was invisible until a reviewer ran Roslyn.
- **Root Cause**: The four-argument `params GUILayoutOption[]` overload was guessed from memory instead of confirmed against `UnityEditor.dll`.
- **Fix Strategy**: When a layout-sized foldout (or any IMGUI control) is needed, use `GUILayoutUtility.GetRect(...)` to reserve the sized rect, then call the matching `EditorGUI.<Control>(rect, ...)` non-layout overload instead of guessing at an `EditorGUILayout` overload that takes `GUILayoutOption[]`.
- **Date**: 2026-09-11
- **Prevention**: For any `EditorGUILayout`/`EditorGUI` call that needs layout options, confirm the overload actually exists in `UnityEditor.dll` before writing it -- not every `EditorGUILayout` control has a `GUILayoutOption[]`-accepting overload.
- **Example**:
  ```csharp
  // BAD: no such EditorGUILayout.Foldout overload -- CS1503
  var updated = EditorGUILayout.Foldout(storedExpanded, GUIContent.none, true, GUILayout.Width(12f));

  // GOOD: reserve the rect, then use the EditorGUI non-layout overload
  var rect = GUILayoutUtility.GetRect(12f, EditorGUIUtility.singleLineHeight, GUILayout.Width(12f));
  var updated = EditorGUI.Foldout(rect, storedExpanded, GUIContent.none, true);
  ```

### [U017] IMGUI List Re-Sorted by the Value Being Dragged Retargets hotControl to a Sibling Row

- **Symptom**: In a custom inspector, label-dragging an event's position value displaced OTHER events with the same event name; different-name events were unaffected.
- **Root Cause**: The group panel rebuilt its grouped index on every `OnInspectorGUI` pass, and the build sorts each same-name group by the position value. When the dragged value crossed a same-name sibling the two rows swapped draw order mid-drag. IMGUI control IDs follow draw order, so `GUIUtility.hotControl` now pointed at the sibling's float field and the remaining drag delta was written into the sibling.
- **Fix Strategy**: Cache the grouped index and rebuild it only when the list count changed or on an idle Layout pass (`Event.current.type == EventType.Layout && GUIUtility.hotControl == 0 && !EditorGUIUtility.editingTextField`).
- **Date**: 2026-09-18
- **Prevention**: Never reorder or regroup IMGUI controls by a value that can change while a control is hot or a text field is being edited. Freeze the ordering during interaction and rebuild only on an idle Layout pass so Layout and Repaint of a frame agree.

---

## Search Keywords

When working with Unity Editor tools, search this file for:
- Components: `EditorWindow`, `EditorApplication`, `EditorSceneManager`, `asmdef`
- Concepts: `scene loading`, `play mode`, `serialization`, `dirty flag`
- Issues: `startup`, `scene change`, `stale reference`, `memory leak`, `hotControl`, `IMGUI`, `overload`, `using directive`
- APIs: `SetDirty`, `Refresh`, `isPlayingOrWillChangePlaymode`, `Foldout`, `UNITY_EDITOR`
- Validation: `structured failures`, `edit mode logger`, `silent fallback`, `canary`, `ignore-decision`

---

**Last Updated**: 2026-12-14
