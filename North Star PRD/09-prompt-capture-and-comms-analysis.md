# Prompt Capture & Orchestrator↔Agent Communication (Pass 4)

Evidence from the **PulseBoard Build** workstream on `/home/ubuntu/Desktop/Extension-Test-Repo`, plus cross-checks from Pass 3. Factory maximized; Local only.

Raw captures live in [`prompt-captures/`](prompt-captures/):

| File | Contents |
|---|---|
| `spawnagent-inputs.json` | Four `SpawnAgent` tool inputs from the orchestrator JSONL |
| `spawn-1-board-interface.md` … `spawn-4-review-….md` | Same prompts as readable markdown |
| `sendmessage-inputs.json` | Orchestrator `SendMessage` payloads |
| `session-settings-summary.json` | Model / autonomy / mission tags per session |
| `pulseboard-tasks.json` | Local `task.json` mirrors (note: status can lag UI) |

## 1. Session identities

| Role | Title | Session id | `interactionMode` | `mission-v2.kind` |
|---|---|---|---|---|
| Orchestrator | PulseBoard Build | `d2c3801a-a56d-446e-beb5-989fc39bfabb` | `mission` | `orchestrator` |
| Agent | Board interface | `78603749-2ac3-41de-a9d0-d042f70e9d6c` | `auto` | `agent` |
| Agent | Card behavior | `36ea2eda-895e-41ae-8722-215ff274c583` | `auto` | `agent` |
| Agent | Local run guide | `b45af04d-c2d8-4d97-8848-3ca8616a5da5` | `auto` | `agent` |
| Agent | Review the integrated board | `bbbd2162-f643-4f78-ad06-07ddb27e5f05` | `auto` | `agent` |

Shared space: `2c08bbdd-9ba6-4102-bb12-b3cc3d16fc96` under `~/.factory/spaces/`.

All sessions used **gpt-6.2-sol / high / medium autonomy / `toolExecutionMode: script_only`**.

## 2. Where instructions live (layers, observed)

1. **User goal** (composer) — the north-star outcome + constraints.
2. **Template / role** at workstream creation — injects hidden “feel like” system text (see Pass 3).
3. **Settings → Configuration → custom delegation instructions** (global) — closest product UI to a free-text agent-instruction field; applies as defaults, not per-spawn.
4. **Workstream Settings → Models** — orchestrator vs agent model/autonomy; “use same model as orchestrator”.
5. **`AGENTS.md` in the repo** — always-on project briefing (we seeded this before the run; agents were told to follow it).
6. **`SpawnAgent` prompt** — the real per-agent brief. **No editor**; written by the orchestrator at spawn time.
7. **Task record** (`taskId`) — title/notes/links prepended into the agent’s first message.
8. **Skills / hooks** — discoverable; `/migrate` is a built-in skill. Hooks not exercised in this pass beyond docs research.

Persistence: transcripts in `~/.factory/sessions/<cwd-slug>/<id>.jsonl` and mirrored under `spaces/<spaceId>/sessions/`; settings in `<id>.settings.json`; tasks in `spaces/<spaceId>/docs/tasks/TASK-n/task.json`.

## 3. Anatomy of a SpawnAgent brief (PulseBoard)

Each of the three parallel agents received:

- **Shared preamble**: workstream name, absolute repo path, “follow AGENTS.md”, offline constraints, no commit/push, no user questions, no further delegation.
- **Shared HTML/JS/CSS contract**: explicit element IDs (`#add-card-form`, `#todo-list`, …), storage key `pulseboard.board.v1`, accessibility rules — this is how the orchestrator **prevented merge conflicts** without git worktrees.
- **Assignment slice**: only the files that agent owns (`index.html`+`styles.css` / `app.js` / `README.md`).
- **Shared File Space publish recipe**: `droid space doc write <spaceId> <path> --file <abs>` and the bundled CLI path `/usr/lib/factory-desktop/resources/bin/droid`.
- **Reporting contract**: report paths + checks; **leave task completion to the orchestrator**.

The review agent’s prompt was different: it owned integration across TASK-1/2/3, listed verification steps (Node syntax, browser smoke), and could fix mismatches.

Excerpt (Board interface assignment only):

> Your assignment: Write only index.html and styles.css. Make the dark design polished but simple…

Full text: [`prompt-captures/spawn-1-board-interface.md`](prompt-captures/spawn-1-board-interface.md).

## 4. Communication protocol (observed)

| Direction | Mechanism | UI appearance | Disk |
|---|---|---|---|
| Orchestrator → Agent (handoff) | `SpawnAgent {title, taskId, prompt}` | Activity: “Started N agents”; agent tab opens | Orchestrator JSONL `tool_use`; agent first user message |
| Orchestrator → Agent (redirect) | `SendMessage` to session id | “Sent message…” / agent “Received message from orchestrator” | Both JSONLs |
| Agent → Orchestrator (report) | `SendMessage` back to orchestrator id | “Received message from \<Agent\>” | Both JSONLs |
| Shared status | `CreateTask` / `UpdateTask` | Tasks List/Board columns | `task.json` (+ cloud sync; local mirror may lag) |
| Shared artifacts | Project files + `droid space doc write` | Files tab / Open in | Repo + `spaces/<id>/docs/…` |

Agents **do not** see the user↔orchestrator chat (docs + Pass 3/4 evidence). Coordination quality depends entirely on the brief + task notes + shared contracts.

## 5. Parallelism, models, retries, approvals

- **Parallelism**: three `SpawnAgent` calls in one orchestrator turn for UI / JS / README; review spawned after reports.
- **Collision control**: ID contract in every prompt > separate worktrees (none used).
- **Models**: identical model for orchestrator and agents in this run (`gpt-6.2-sol`).
- **Retries**: still agent-driven (syntax checks, alternate smoke paths). No Retry button.
- **Approvals**: at Medium Autonomy, a High Risk `Script` call paused under **Waiting on you** until the user approved once — then all three tasks unblocked. This is the local “human gate” surface.

## 6. `/migrate` contrast (probed same pass)

`/migrate` is a **skill chip**, not a separate product mode. It writes `promise.md` / `plan.md`, requires plan approval, then runs with an independent delivery-review agent. Mission files under `~/.factory/missions-m/…`. Useful for bounded 0→1 jobs; Workstreams remain the general multi-agent surface.

## 7. Implications for the VS Code + Cursor CLI extension

To match Factory locally you need at least:

1. Session kinds: `chat | orchestrator(mission) | agent` with tags (`missionId`, `spaceId`).
2. Tools: `SpawnAgent`, `SendMessage`, `CreateTask`/`UpdateTask`, shared doc publish.
3. Prompt scaffolding: shared contract + per-agent assignment (orchestrator-authored).
4. UI: Tasks board with Waiting on you, Agents panel, Activity collapse, per-agent tabs, High Risk approval.
5. Project surfaces: honor `AGENTS.md`; optional `.factory/skills`; Local lifecycle tied to the host process.
