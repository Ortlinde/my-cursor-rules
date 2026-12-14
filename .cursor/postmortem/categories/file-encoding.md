# File Encoding / Line Ending Issues

> Record CRLF/LF, BOM and non-UTF-8 encoding related bug patterns

## Known Patterns (Historical)

### [P001] Whole-file rewrite silently converts CRLF to LF

- **Symptom**: A data file (e.g. a JSON copy) rewritten with LF-only line endings while
  every sibling file in the folder is CRLF and the repo mandates CRLF.
- **Root Cause**: rewriting a file from parsed/reconstructed content (instead of in-place
  Edit) drops the original line-ending and BOM properties. When the rewrite goes through
  Bash/PowerShell/scripts (not Write/Edit/MultiEdit), or the extension is outside the
  `crlf-tab-formatter` allowlist, the hook never runs.
- **Fix Strategy**: when a task requires rewriting a data file wholesale, capture the
  original encoding first (BOM: first 3 bytes EF BB BF; line endings: CR count vs LF
  count), reapply after the rewrite, and verify byte-level before declaring done. Prefer
  in-place Edit for keyed deletions in JSON.
- **Date**: 2026-12-14
- **Prevention**: byte-verify after any rewrite (set `$p` to the file path first):

  ```powershell
  $b=[IO.File]::ReadAllBytes((Resolve-Path $p)); $lf=0; $bare=0
  for($i=0;$i -lt $b.Length;$i++){ if($b[$i] -eq 10){$lf++; if($i -eq 0 -or $b[$i-1] -ne 13){$bare++}} }
  $bom = $b.Length -ge 3 -and $b[0] -eq 0xEF -and $b[1] -eq 0xBB -and $b[2] -eq 0xBF
  "LF=$lf bareLF=$bare BOM=$bom"
  ```

### [P002] Files created outside Write/Edit or with non-allowlisted extensions bypass the CRLF hook

- **Symptom**: Newly-created files (.cs scripts, .asmdef, test files) were bare-LF end to
  end, while every sibling file in the same folders was CRLF.
- **Root Cause**: the `crlf-tab-formatter` hook is PostToolUse on Write|Edit|MultiEdit and
  processes any file_path with an allowlisted extension (including new files, whole-file
  rewrites and files outside the working tree). Real gaps: (a) files written via
  Bash/PowerShell/scripts or other agents' tools; (b) extensions not in the allowlist, e.g.
  .asmdef, .asmref, .mdc, .meta, .asset, .prefab, .unity, .mat, .shader, .hlsl, .cginc,
  .compute, .uxml, .uss, .csproj, .sln; (c) if `jq` is missing the hook silently exits 0.
- **Fix Strategy**: byte-verify line endings (bare-LF count == 0, CRLF count == total LF
  count) with the snippet in P001, and convert if needed.
- **Date**: 2026-12-14
- **Prevention**: never assume a newly-created file already has CRLF because "the hook
  handles it." Before declaring review/done, byte-verify any file written outside
  Write/Edit or with a non-allowlisted extension.

### [P003] Legacy non-UTF-8 source file corrupted by UTF-8-assuming editing tools

- **Symptom**: Editing a legacy source file with a UTF-8-assuming tool corrupts existing non-UTF-8 (ANSI/Big5) Chinese comments into mojibake (replacement glyphs). The corruption is silent, hard to notice, ships in later diffs and obscures the original intent.
- **Root Cause**: Some legacy files are saved in a non-UTF-8 encoding and contain Chinese comments; a UTF-8-assuming read/write round-trip garbles those bytes.
- **Fix Strategy**: Before editing a legacy file, check it for non-ASCII bytes; if found, convert any touched comments to ASCII English and verify zero non-ASCII bytes remain after the edit.
- **Date**: 2026-07-21
- **Prevention**: Check for non-ASCII bytes before the first edit of any legacy file, and re-check after the edit.

---

## Search Keywords

When creating or rewriting files, search this file for:
- Concepts: `CRLF`, `LF`, `BOM`, `line ending`, `hook`, `allowlist`
- Cases: `whole-file rewrite`, `new file`, `.asmdef`, `.meta`, `jq`
- Encoding: `non-UTF8`, `ANSI`, `Big5`, `mojibake`, `legacy file`

**Note**: This section is for general encoding patterns only.
For project-specific issues, see `../project-specific/*.md` (if present).

---

**Last Updated**: 2026-12-14
