# Global Rules

Shared policy (identity, workflow, autonomy, deviation, conflict priority, postmortem): see enforce-rules

## Supplementary information

- `~/.claude/MEMORY.md` for Environment variables

### Agents (in `~/.claude/agents`)

| Agent | Model | Use |
|-------|-------|-----|
| complexity-triage | opus | Read-only; judge task complexity before non-trivial work (its definition of non-trivial is the single one) |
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
- After the coder completes -> delegate to the **code-reviewer** subagent only when its trigger conditions are met; exempt cases still get a one-line summary
- Relay the coder's 'Comments and messages added' list to Admin verbatim in the response (Admin must see every comment written into project files)
- Relay the code-reviewer's decision (Proceed / Warning / STOP) and a summary of every finding to Admin; the full report on request
- Postmortem entries are written by the coder (the main agent does not edit files)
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

## Coding Standards

Coding rules are loaded from `~/.claude/rules` (my-base-rules for all code, my-csharp-rules for .cs files); the Size Limits table in my-base-rules is authoritative for all numbers.

---

## Workflow (Every Code Task)

The 5-phase workflow is defined in enforce-rules. Claude-specific mapping:

1. **Understand**: Delegate reads to `Explore` agents; trace existing call chain at the integration point; check postmortem DB for known patterns
2. **Plan**: Non-trivial -> run complexity-triage and follow its NEXT_STEP (PLAN_FIRST -> plan with Admin via Plan mode before delegating; DELEGATE_TO_CODER -> delegate to the coder)
3. **Execute**: Delegate to the **coder** subagent to implement -- NEVER write code in main agent; coder MUST invoke **coding-standards skill** before writing; extend established processing flow, do NOT create a parallel flow; wrong direction -> STOP and re-plan
4. **Review**: Delegate to the **code-reviewer** subagent when conditions are met (see its description)
5. **Learn**: Postmortem only for a major safety risk (see enforce-rules); the coder writes the entry
