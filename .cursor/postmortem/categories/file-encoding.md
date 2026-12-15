# File Encoding / Line Ending Issues

> Record CRLF/LF, BOM and non-UTF-8 encoding related bug patterns

## Known Patterns (Historical)

### [P001] Whole-file rewrite silently converts CRLF to LF

- **Symptom**: A data file (e.g. a JSON copy) rewritten with LF-only line endings while
  every sibling file in the folder is CRLF and the repo mandates CRLF.
- **Root Cause**: rewriting a file from parsed/reconstructed content (instead of in-place
  Edit) drops the original line endings and can add or keep a BOM. The `crlf-tab-formatter` hook
  only checks Unity source types (.cs/.shader/.hlsl/.cginc/.compute) after Write/Edit and
  never fixes anything, so a data file or a rewrite via Bash/PowerShell/scripts is not checked.
- **Fix Strategy**: when a task requires rewriting a data file wholesale, write CRLF
  line endings and no BOM (remove an existing BOM: first 3 bytes EF BB BF; line endings: CR
  count vs LF count), and verify byte-level before declaring done. Prefer
  in-place Edit for keyed deletions in JSON.
- **Date**: 2026-12-14
- **Prevention**: byte-verify after any rewrite (set `$p` to the file path first):

  ```powershell
  $b=[IO.File]::ReadAllBytes((Resolve-Path $p)); $lf=0; $bare=0
  for($i=0;$i -lt $b.Length;$i++){ if($b[$i] -eq 10){$lf++; if($i -eq 0 -or $b[$i-1] -ne 13){$bare++}} }
  $bom = $b.Length -ge 3 -and $b[0] -eq 0xEF -and $b[1] -eq 0xBB -and $b[2] -eq 0xBF
  "LF=$lf bareLF=$bare BOM=$bom"   # expected: bareLF=0 BOM=False
  ```

### [P002] Files created outside Write/Edit or of non-Unity-source types are not checked by the CRLF hook

- **Symptom**: Newly-created files (.cs scripts, .asmdef, test files) were bare-LF end to
  end, while every sibling file in the same folders was CRLF.
- **Root Cause**: the `crlf-tab-formatter` hook is verify-only: after Write|Edit|MultiEdit
  on .cs/.shader/.hlsl/.cginc/.compute it reads the whole file and blocks with a message on
  bare-LF lines or leading runs of 4+ spaces; it never modifies files. Not checked: (a) files
  written via Bash/PowerShell/scripts or other agents' tools; (b) every other file type, e.g.
  .asmdef, .asmref, .mdc, .meta, .asset, .prefab, .unity, .mat, .uxml, .uss, .csproj, .sln,
  .json, .md.
- **Fix Strategy**: byte-verify line endings (bare-LF count == 0, CRLF count == total LF
  count) and no BOM with the snippet in P001, and convert the whole file if needed. When the hook
  reports violations, convert the whole file too (e.g. `unix2dos`; tabs for indentation).
- **Date**: 2026-12-14
- **Prevention**: never assume a newly-created file already has CRLF because "the hook
  handles it." Before declaring review/done, byte-verify any file written outside
  Write/Edit or of a type the hook does not check.

### [P003] Legacy non-UTF-8 source file corrupted by UTF-8-assuming editing tools

- **Symptom**: Editing a legacy source file with a UTF-8-assuming tool corrupts existing non-UTF-8 (ANSI/Big5) Chinese comments into mojibake (replacement glyphs). The corruption is silent, hard to notice, ships in later diffs and obscures the original intent.
- **Root Cause**: Some legacy files are saved in a non-UTF-8 encoding and contain Chinese comments; a UTF-8-assuming read/write round-trip garbles those bytes.
- **Fix Strategy**: Before editing a legacy file, check it for non-ASCII bytes; if found, convert any touched comments to ASCII English and verify zero non-ASCII bytes remain after the edit.
- **Date**: 2026-07-21
- **Prevention**: Check for non-ASCII bytes before the first edit of any legacy file, and re-check after the edit.

---

## Search Keywords

When creating or rewriting files, search this file for:
- Concepts: `CRLF`, `LF`, `BOM`, `line ending`, `hook`, `verify-only`
- Cases: `whole-file rewrite`, `new file`, `.asmdef`, `.meta`
- Encoding: `non-UTF8`, `ANSI`, `Big5`, `mojibake`, `legacy file`

**Note**: This section is for general encoding patterns only.
For project-specific issues, see `../project-specific/*.md` (if present).

---

**Last Updated**: 2026-12-14
