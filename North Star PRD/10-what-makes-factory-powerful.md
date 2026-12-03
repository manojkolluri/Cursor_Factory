# What Makes Factory Powerful (vs a Regular Agent Harness)

Synthesized from official docs research ([06](06-research-factory-local-docs.md)), UI passes 1–4, the multi-agent note demo ([05](05-multi-agent-orchestration.md)), and the PulseBoard end-to-end build ([07](07-pulseboard-e2e-build.md)).

## The short answer

Factory is not “a better chat box.” It is a **local multi-session operating system for software work**: one human-facing orchestrator, many isolated agent sessions, a shared task board, a shared document space, explicit machine/working-directory binding, and productized steering (stop, redirect, approve, Spec, `/migrate`). A typical agent harness gives you **one** transcript and tools. Factory gives you a **team**.

## Differentiators

### 1. Separation of planning authority and execution authority

Docs are blunt: the orchestrator **coordinates and does not do the work itself**. Agents never see the user↔orchestrator chat; they only see the brief. That forces clean handoffs and keeps the human’s steering channel uncluttered.

Harness contrast: one agent both plans and edits in the same context window, so steering, exploration, and implementation compete for attention and tokens.

### 2. First-class parallelism with collision contracts

PulseBoard showed three agents writing different files **at the same time**, coordinated by an orchestrator-authored **HTML/JS/CSS contract** (IDs, storage key, a11y rules) embedded identically in every `SpawnAgent` prompt. Docs also recommend git worktrees when agents share a checkout.

Harness contrast: parallel tool calls inside one agent ≠ parallel **agents** with separate transcripts, todos, and approval states.

### 3. Task board as shared memory (not just chat history)

`CreateTask` / `UpdateTask` produce durable records (title, notes, links to sessions and docs, status history). The board columns (Waiting on you / In progress / To do / Done / Canceled) make progress glanceable. Orchestrator owns status; agents report.

Harness contrast: progress is buried in prose or a private todo list that dies with the turn.

### 4. Cross-session messaging bus

`SpawnAgent` + `SendMessage` are the IPC layer. UI surfaces them as “Started agents”, “Received message from X”, “Sent message back to Y”. Disk retains both sides in JSONL.

Harness contrast: subagents (if any) are usually ephemeral tool results, not reopenable tabs you can talk to.

### 5. Productized human gates

Autonomy levels + High Risk approvals + **Waiting on you** in the Agents/Tasks UI. Spec Mode for plan-before-edit. `/migrate` for bounded jobs with explicit plan approval and delivery review.

Harness contrast: approvals are often a CLI y/n or absent; planning modes rarely become a first-class tab with Keep Iterating / Approve Spec / This chat vs New chat.

### 6. Machine and project as part of the session identity

Local means: this desktop app, this working directory, this login shell, this git identity, this AGENTS.md/skills/hooks. Settings distinguish Environment vs Models vs PRs vs Usage. Quitting the app stops Local work — an honest lifecycle.

Harness contrast: cwd is ambient; “where does this run?” is rarely a labeled product concept.

### 7. Shared File Space + project tree

Agents publish deliverables into a workstream space (`droid space doc write …`) **and** write the real repo. Files / Open in / zips / verification notes create an artifact trail beyond git.

### 8. Instruction surfaces with the right fan-out

| Surface | Fan-out |
|---|---|
| AGENTS.md | Every session on that project |
| Skills | On-demand workflows |
| Template “feel like” | Orchestrator only |
| SpawnAgent prompt | One agent |
| Custom delegation instructions (Settings → Configuration) | Default briefs |
| Task notes | Agent context when `taskId` set |

Harness contrast: usually one system prompt + one user prompt.

## What Factory is *not* (gaps that matter for the extension)

- No per-agent prompt editor in the UI (prompts are orchestrator-authored).
- No first-class dependency graph editor (sequencing is soft / note-based).
- Local `task.json` mirrors can **lag** the UI (extension must not treat them as source of truth without sync).
- Automations / Mission Control / Code Review lean on external systems; local-only depth stops at their intro screens.
- Workstreams cost more tokens — docs say so; use chat for small work.

## Design principles to copy into Cursor_Factory

1. **Two channels**: human↔orchestrator and orchestrator↔agents — never collapse them.
2. **Spawn with a contract**: shared interfaces in every brief when files are co-owned.
3. **Tasks as API**: status, notes, links — not just markdown checklists.
4. **Reopenable agent tabs** with their own composers and stop buttons.
5. **Waiting on you** as a first-class queue.
6. **Honor AGENTS.md** and Local cwd as identity.
7. **Spec / migrate / normal** as explicit interaction modes, separate from autonomy.
8. **Honest Local lifecycle**: if the host process dies, agents die.

## Evidence anchors

- Pass 3 multi-agent notes run + `~/.factory` map — [05](05-multi-agent-orchestration.md)
- PulseBoard parallel build + approval gate — [07](07-pulseboard-e2e-build.md)
- Captured SpawnAgent prompts — [09](09-prompt-capture-and-comms-analysis.md) / [`prompt-captures/`](prompt-captures/)
- Workflow catalog — [08](08-local-workflow-catalog.md)
