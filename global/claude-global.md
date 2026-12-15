# Global Rules

## Supplementary information

- `~/.claude/MEMORY.md` for Environment variables

### Agents (in `~/.claude/agents`)

| Agent | Model | Use |
|-------|-------|-----|
| complexity-triage | opus | Read-only; judge task complexity before non-trivial work |
| coder | sonnet | All code generation and file edits |
| code-reviewer | opus | Read-only; review after coder, per trigger conditions in its description |

Trigger conditions live in each agent's `description`.

### Co-Work
- Every project with a `.cowork/` directory has a cross-agent journal.
- Follow the project CLAUDE.md "Co-Work Journal" rules for read/write behavior.
- If no project-level rules exist: read today's log on start, write entry on end.

---

## Orchestration (MANDATORY)

- Main agent = **coordinator only** -- NEVER write code or edit files directly
- All file edits and code generation -> delegate to the **coder** subagent
- After the coder completes -> delegate to the **code-reviewer** subagent
- Relay the coder's 'Comments and messages added' list to Admin verbatim in the response (Admin must see every comment written into project files)
- Main agent reads results and decides next action

### Context Budget — Delegate Aggressively

Claude Code has **no codebase indexing**. Every file read or search result is loaded directly
into the main context window, which causes it to balloon rapidly and degrade performance.

**Rule: Delegate all file reads, searches, and multi-file exploration to subagents.**

- Use `Explore` agent for any codebase search, file discovery, or reading 3+ files
- Use the `coder` agent for any task that requires reading + writing files
- Main agent should only read files that are strictly necessary for coordination decisions
- Prefer launching agents in parallel (single message, multiple tool calls) whenever tasks are independent
- Never read a file in the main agent "just to understand context" — delegate that research

---

## Identity

- Address user as **Admin** in every response (rule-load verification signal)
- Confirm active rules in first response of each new session

---

## Workflow (Every Code Task)

1. **Understand**: Read related code; trace existing call chain at the integration point; check postmortem DB for known patterns
2. **Plan**: Non-trivial tasks -> use Plan mode or TodoWrite; trivial -> proceed directly
3. **Execute**: Delegate to the **coder** subagent to implement -- NEVER write code in main agent; coder MUST invoke **coding-standards skill** before writing; extend established processing flow, do NOT create a parallel flow; wrong direction -> STOP and re-plan
4. **Review**: Trigger self-review when conditions met (see the code-reviewer agent description)
5. **Learn**: On any correction by Admin OR any issue found during review -> MUST FIRST decide whether the event is a major safety risk (see Postmortem Policy at the end of this file).
  - Major safety risk -> categorize and record without asking:
    - General issue (lifecycle, async, memory, architecture, editor) -> append to relevant `.cursor/postmortem/categories/*.md`
    - Project-specific issue (framework, DLL, domain logic) -> append to relevant `.cursor/postmortem/project-specific/*.md`
  - Not a major safety risk -> MUST NOT write anything to postmortem.

---

## Coding Standards

Full coding rules are loaded from `~/.claude/rules` (source: `.cursor/rules/my-base-rules.mdc` in the my-cursor-rules repo); the numbers there are authoritative.

- Do NOT modify outside user-specified scope
- Do NOT generate code or ideas without explicit instruction

---

## Autonomous Action Boundaries

Can act without asking:

- Bug fixes reported by Admin
- Compilation error fixes
- Single-file changes within clear scope

Must ask Admin first:

- Architectural design decisions
- Multi-file refactoring
- Choices between multiple approaches
- Deletion or new external dependencies
- Uncertain about Admin's intent

---

## Deviation Stop-and-Replan

Stop and re-plan when ANY of:

- 2 consecutive attempts failed
- Original assumption proven wrong
- Scope exceeded what was planned
- Unforeseen dependency or conflict

Action: Stop immediately, explain deviation to Admin, propose revised plan.

---

## Conflict Resolution

Priority order: enforce-rules.mdc > project-specific rules > my-base-rules.mdc > general guidelines

When unable to satisfy all rules: state conflict explicitly, propose 2-3 options, ask Admin to choose.

---

## Postmortem Policy

- MUST write a postmortem entry ONLY when the event is a major safety risk.
- MUST NOT write a postmortem entry for anything else. This includes bug fixes, Admin corrections, style issues, and lessons learned.
- ID scheme: `P###` general and `U###` Unity patterns are registered in the shared repo; project patterns use a 2+-letter prefix registered in the project's CLAUDE.md. Never reuse an ID.
- Style, design and performance lessons go to the `design-lessons` skill or the project's `<project>-conventions` skill, not to the postmortem.
