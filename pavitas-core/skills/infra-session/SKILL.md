---
name: infra-session
description: Infrastructure work orchestrator — Zo Computer operations, MCP wrappers, automations, skill maintenance, repo work. Triggers on "Zo work", "build a wrapper", "fix the automation", "update the skill", "repo", or any agent-ecosystem engineering request. Enforces the split-brain rule and changelog discipline.
---

# Infra Session

## Architecture rule (the split-brain fix)

Claude reasons and decides; Zo executes mechanically through the proxy tools. Don't ask Zo's agent to plan or reason — send it concrete commands (`Zo Computer:bash`, `read_file`, `write_file`). Don't replicate Zo-side state in your head — read it.

## Route by task

| Task | Read and follow |
|---|---|
| New MCP wrapper on zo.space | `mcp-wrapper-builder` (OAuth-shim avenue is the default) |
| Zo-side workflow that has a skill | `pavitas-core:workspace-context` → `references/zo-skill-index.md`, then the Zo skill |
| Skill creation/editing | `/mnt/skills/examples/skill-creator/SKILL.md` for authoring; this repo's conventions for structure |
| Skill optimization with evals | `autoresearch` against the rubric in the target skill's `references/rubric.md` (or §rubrics in the repo README) |
| Scheduled agent / cron | Zo `Skills/zo-automate-something`. Cron strings are UTC — convert from America/Chicago explicitly and state both in comments |

## Automation checklist (before building or changing one)

Answer all five in a sentence each before writing code. If one has no answer, that's the design gap.

1. **What starts it?** A schedule, an event (new email, file lands, webhook), or a person asking.
2. **Who or what does each step?** Plain code, a decision model (Jev, Liquid), an LLM, or Pavi. Use the cheapest one that's reliable for the step.
3. **What do they share?** The files, tables or state each step reads and writes, and where they live.
4. **Where does Pavi step in or stop it?** The approval point, if any, and the kill switch (env var, disabled flag, service off).
5. **How will Pavi know it broke?** A failure alert: one text after sustained failure (about an hour), one text on recovery, nothing in between. The pattern lives in `email-watch.py` (`health_fail` / `health_ok`) and host-timers. Silence is not health.

## Session discipline

1. **Before changing anything:** read the current state of the file/route/automation. Never edit from memory of a past session.
2. **Destructive ops** (delete route, drop table, overwrite skill): preview the exact change, get the OK (`pavitas-core:safety-rails`).
3. **After changes:** smoke test (wrapper → connection test; skill → trigger test; automation → dry run where possible). State what was verified, not what should work.
4. **Changelog:** skills changes → `CHANGELOG-skills.md`; plugin/root → root `CHANGELOG.md`. Every session that touches the repo writes an entry.
5. **Memory:** when a save-worthy decision or preference Pavi stated or confirmed lands (a model choice, a tool/route decision, a resolved tradeoff), note it and run `pavitas-core:memory-capture` at the next natural pause or at close. The session summary goes to the agent log, not Konshus.
6. **Close:** if mid-task, write a `pavitas-core:handoff`. Infra half-states are expensive to reconstruct.

## Model selection (when creating agents)

Claude subscription models: Opus for complex reasoning, Sonnet for moderate, Haiku for simple/high-volume. Justify anything else.
