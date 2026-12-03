# Research Note — Factory Local Workstreams & Best Practices

Sources consulted (official docs.factory.com, 2026-12-03):

- [Factory App Quickstart](https://docs.factory.com/factory-app/quickstart)
- [Workstreams overview](https://docs.factory.com/workstreams/overview)
- [Workstreams quickstart](https://docs.factory.com/workstreams/quickstart)
- [Steer a Workstream](https://docs.factory.com/workstreams/steer)
- [Run Workstreams on Your Own Computer](https://docs.factory.com/workstreams/your-computer)
- [Workstream Machines](https://docs.factory.com/workstreams/machines)
- [AGENTS.md](https://docs.factory.com/harness/agents-md)
- [Skills](https://docs.factory.com/harness/skills)
- [Hooks](https://docs.factory.com/harness/hooks)
- [Interaction Modes (Spec / Normal / Mission)](https://docs.factory.com/autonomy-and-safety/specification-mode)

## Local-only mental model

| Surface | When to use (docs) | Local notes |
|---|---|---|
| **Regular session (chat)** | Quick, one-off work | Working directory + model + autonomy on the landing composer. Cheaper than a workstream. |
| **Workstream** | Multi-hour/day work, parallel areas, ongoing coordination | Orchestrator delegates; agents are separate Droid sessions. **Local** = this computer only in the desktop app; work **stops when the app quits**. |
| **Spec Mode** | Plan before edits | Read-only planning; Shift+Tab in CLI/app surfaces; approve plan → Normal Mode. |
| **Mission Mode** | Larger coordinated efforts via Mission Control | Related but distinct from Workstreams; not the focus of this local desktop pass. |
| **AGENTS.md** | Always-on project briefing | Loaded every session; put commands/conventions/safety first; commit with the repo. |
| **Skills (`SKILL.md`)** | Reusable workflows loaded on demand | Project: `<repo>/.factory/skills/…`; Personal: `~/.factory/skills/…`. |
| **Hooks** | Deterministic shell at lifecycle events | `.factory/hooks.json` / settings; PreToolUse, PostToolUse, SessionStart, etc. |
| **Automations** | Recurring / triggered workflows | Docs push these hard; may need cloud triggers — exercise only if usable fully offline/local. |

## Workstream best practices (from docs)

1. **First message quality**: outcome, constraints, verification, decisions reserved for the human.
2. **Orchestrator coordinates, does not implement**: briefs agents (agents do **not** see the user↔orchestrator chat); keeps tasks current; reports at meaningful points.
3. **Steer anytime**: add work, change direction, ask for status, set PR rules — same workstream, don't restart.
4. **Agents tab states**: Waiting on you / Working / Idle; open any agent and message/stop/rename.
5. **`/migrate`**: bounded 0→1 or migration jobs with plan approval + Migration progress UI.
6. **Local machine**: agents share login shell PATH, git creds, signed-in CLIs, AGENTS.md/skills/hooks; share the working directory with the orchestrator.
7. **Shared folder**: plans/notes/deliverables across agents; browse in Files tab.
8. **Parallelism caution**: agents on the same Local checkout share files — ask for **git worktrees** if concurrent edits collide.
9. **Remote delegation**: default On for cloud; on Local, agents stay on this machine unless additional machines / Remote Control are configured (out of scope for local-only).
10. **Token cost**: workstreams cost more than a single session — reserve for large work.

## Instruction surfaces (precedence for the extension)

Narrowest durable surface wins:

1. User goal message (composer)
2. Template / role at workstream creation (hidden “feel like” system text)
3. Orchestrator-written `SpawnAgent` prompts (the real per-agent brief)
4. Task title/notes/links prepended when `taskId` is passed
5. `AGENTS.md` / design.md / skills / hooks on the machine
6. Model + autonomy settings (Settings → Models)

There is **no** first-class per-agent prompt editor in the product UI (confirmed in Pass 3 UI capture).

## Implications for Cursor_Factory (VS Code extension)

To match Factory locally with Cursor CLI:

- Need session types: **chat**, **orchestrator (mission)**, **agent**, plus a **task store** and **cross-session SendMessage/SpawnAgent**.
- Project binding = trusted working directory; Local-only lifecycle tied to the host process.
- Ship AGENTS.md + optional `.factory/skills` scaffolding in generated projects.
- Spec Mode as a first-class plan-then-approve loop.
- UI: Tasks board/list, Agents panel (Waiting/Working/Idle), Activity collapse, per-agent tabs.

## Out of scope for this research note

Cloud Environments, managed Droid Computers, Remote Control, multiplayer/agent-profile workstreams, org policy admin, and any SaaS integrations required only for Automations triggers.
