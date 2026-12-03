# Factory Desktop — Multi-Agent Orchestration (Pass 3)

Factory UX north-star capture, window maximized, signed in as Manoj Kolluri. This pass created a **new workstream**, **"Multi-Agent Orchestration Demo"**, bound to `/home/ubuntu/Desktop/Factory-Test-Project`. It then ran a goal that needed several agents and inspected both the UI and what Factory wrote to disk (`~/.factory` and the project). Automations, Search and More were not opened. Auth files under `~/.factory` were not read.

Environment: Factory desktop 1.25.0, orchestrator and agents on **GPT-6.2 Sol / High**, **Medium Autonomy**, Local environment.

Contents: 1. Creating the workstream · 2. The goal and the run · 3. Where instructions live · 4. How the orchestrator talks to agents · 5. Task graph, parallelism and failure/retry · 6. User controls · 7. Persistence · 8. Files on disk · **9. Key findings for the extension team**.

---

## 1. Creating the workstream (template flow)

Starting point (the earlier "North Star Workstream" open, Settings panel showing):

![Start state](screenshots/50-pass3-start-state.png)

**+** in the Workstreams header opens the template picker (role = Engineering):

![Template picker](screenshots/51-p3-new-workstream-page.png)

I picked **Core Development Partner**. Unlike "Start blank", this flow **skips the "What should we call it?" step**. The form shows `Type: Core Development Partner` (pencil to edit), **Where should it run?** (Local, plus a "Run this workstream in the cloud" banner) and **Working directory** (default `ubuntu`):

![Template form](screenshots/52-p3-template-core-dev-partner.png)

The working directory is a project dropdown: it lists linked projects (`Factory-Test-Project`) plus "Add new project". Picking it changes the helper text to "The orchestrator starts in /home/ubuntu/Desktop/Factory-Test-Project. Agents on this machine start there too."

![Directory chosen](screenshots/53-p3-template-form-ready.png)

**Create workstream** opens the workstream tab. The template's header card shows Type and "Runs on: Local · Factory-Test-Project". **The composer is pre-filled with the template's goal**, not empty: *"Be our core development partner: take issues from triage to merged PRs, keep main green, and run agents across our dev machines."*

![Created](screenshots/54-p3-template-workstream-created.png)

### Renaming
The tab's **"…"** menu offers **Pin, Rename, Settings, Archive, Open Machine Terminal, Copy Working Directory, Copy Session ID, Copy Session Link, Copy as Markdown**. Rename edits the title in place (Ctrl+A, type, Enter):

![Tab menu](screenshots/55-p3-workstream-tab-menu.png)
![Renamed](screenshots/57-p3-renamed.png)

The tab and sidebar entry now read "Multi-Agent Orchestration Demo". The header card still says "Core Development Partner", which is the *type* and not the name. The rename is stored as the session title (`isSessionTitleManuallySet: true`) and re-injected to the model as `Workstream title: Multi-Agent Orchestration Demo`.

---

## 2. The goal and the run

I replaced the pre-filled text with:

> Create two parallel tasks: (1) Agent A reads README.md and writes notes/agent-a-summary.md summarizing it. (2) Agent B lists the project files and writes notes/agent-b-listing.md. Then have a third review task compare both notes and write notes/review.md. Do not ask me clarifying questions; proceed.

![Goal typed](screenshots/58-p3-goal-typed.png)

On send, the **Tasks panel opens automatically** on the right (Board view). The composer turns into "Send follow-up · Ctrl+Enter to queue for later" with a **Stop** (square) button. The orchestrator's first text is *"I'm running on cursor in /home/ubuntu/Desktop/Factory-Test-Project. I'll have two agents write the README summary and file listing in parallel, then have a third agent compare them."* Below it is a collapsed **Working · N events** line.

![Goal sent](screenshots/59-p3-goal-sent.png)

Within about 15 s two cards appear under **In progress** (the Board is wider than the panel, so columns are cut off; see §5).

![Board running](screenshots/60-p3-tasks-board-running.png)

As work proceeds, the transcript grows in **Activity · N events** groups, each followed by a one-line orchestrator status. A **"1 agent working ↗"** chip appears above the composer, and the composer placeholder becomes "Message the orchestrator…":

![Progress](screenshots/61-p3-orchestrator-progress.png)

### Activity trace (what the orchestrator did)
Expanding the first Activity group shows tool calls rendered as friendly labels:
- "Create tasks for the three notes" → *Made 3 task changes*
- "Check shared setup notes and load shared context guidance" → *Explored 1 search and loaded 1 skill*
- "Launch the README and inventory agents in parallel" → **Started 2 agents**: *Agent A: README summary*, *Agent B: Project inventory* (agent names are clickable)
- "Attach both agents to their tasks" → *Made 2 task changes*

![Activity 1](screenshots/62-p3-activity-expanded-1.png)

Later groups show **"Received message from Agent B: Project inventory"**, **"Received message from Agent A: README summary"**, three `Update Task TASK-n` calls, then **Started 1 agent: Review agent: Compare notes**, and finally **"Received message from Review agent"**:

![Activity all](screenshots/63-p3-activity-expanded-all.png)

The whole three-task run completed in about **2 minutes** (goal sent 01:22:14, review done 01:24:20). The final orchestrator message lists the three files and says it verified they match the Shared File Space copies.

Results on disk (all written by agents, not by me):

| File | Content |
|---|---|
| `notes/agent-a-summary.md` | "The README describes Factory Test Project as a simple scratch project for Factory UX documentation. It provides no further details." |
| `notes/agent-b-listing.md` | Only `README.md` was original; no hidden entries or subdirectories; assignment notes excluded. |
| `notes/review.md` | Agreement, scope and "Discrepancies: None". |

---

## 3. Where each agent's instructions live

**There is no per-agent prompt, role or template editor in the UI.** Instructions are layered, and most layers are *generated at runtime* by the orchestrator.

| Layer | Where it comes from | Editable in UI? | Where stored |
|---|---|---|---|
| Template / role | Picker card (Core Development Partner, Engineering role) | Only at creation (pencil next to Type, Engineering ▾) | Session JSONL: `workstream-setup` message `{"starter":{"kind":"partner","role":"engineering"},"name":"Core Development Partner","goal":"…","machine":"Local · Factory-Test-Project"}` (user-only visibility) |
| "What this workstream should feel like" | Hidden `<system-reminder>` injected for the orchestrator from the template. Text for this one: "A senior engineer on the team… introduce yourself… keep a short list of what's in flight in the shared folder… propose a Factory automation…" | **No** | Orchestrator session JSONL (llm-only visibility) |
| Workstream goal | The user's first message (prefilled from the template, editable) | Yes (composer) | JSONL |
| Orchestrator runtime rules | Hidden system-reminders: "before you hand work to an agent, create a workstream task with CreateTask… pass taskId in SpawnAgent/SendMessage", "make sure tasks are up to date before ending your turn", workstream title, shared-folder rules, tool catalog | **No** | JSONL |
| **Per-agent instructions** | The orchestrator **writes a prompt for each agent** in the `SpawnAgent` call (`title`, `taskId`, `prompt`). Same shared preamble for all agents, plus a role-specific paragraph | **No before spawn.** After spawn the user can message the agent directly | Orchestrator JSONL (tool_use) and the agent's own JSONL (first user message) |
| Agent task context | Task id, status, notes and links are **prepended** to the agent's first message automatically because `taskId` was passed | Via task edits | Agent JSONL |
| Model / autonomy | **Settings → Models → Edit** | **Yes** (dialog below) | `<sessionId>.settings.json` |
| Shared setup notes | `docs/setup-notes/<one-note-per-file>` in the workstream's shared space (agents are told to list it first; it does not exist until someone writes notes) | Not in the UI as far as I saw | `~/.factory/spaces/<spaceId>/docs/setup-notes/` |
| Project instructions | Agents are told to "follow applicable project instructions" (AGENTS.md-style). The test project has none, and there is no `~/.factory/droids` or `AGENTS.md` | n/a | Project root (none here) |
| Built-in subagent types | Agents' context lists "Available subagents for the Task tool": **worker** (general read/write) and **explorer** (read-only). Workstream agents here ran as a general agent | No | Built into the app |

Settings panel (Settings tab) shows **Environment** (orchestrator machine = Local, working directory), **Models** (Orchestrator vs Agents), **PRs** (auto-fix, draft PRs), and **Usage** (Agents 3, Sessions 4):

![Settings](screenshots/73-p3-settings-panel.png)

**Models → Edit** is the only per-role configuration: *Orchestrator model*, *Orchestrator autonomy* (Medium), a checkbox **"Use same model as orchestrator for agents"** and an *Agent model*. The dialog says "Changes apply from the next turn and to new agents." I closed it with Done and changed nothing.

![Models dialog](screenshots/74-p3-models-edit.png)

Per-session settings on disk (`sessions/-home-ubuntu-Desktop-Factory-Test-Project/<id>.settings.json`) differ by role through a tag:
- orchestrator: `interactionMode: "mission"`, tag `mission-v2` with `kind: "orchestrator"`, `missionId` (= its own session id), `spaceId`
- agent: `interactionMode: "auto"`, tag `mission-v2` with `kind: "agent"` and the same `missionId` and `spaceId`
- both: `model: gpt-6.2-sol`, `reasoningEffort: high`, `autonomyLevel: medium`, `toolExecutionMode: "script_only"`, `allowSubagentsInScripts: false`, `providerLock: openai`, `cloudSync: "on"`.

---

## 4. How the orchestrator talks to agents

All communication is **tool calls and messages recorded in session transcripts**, plus **shared task records and shared documents**. There is no hidden side channel.

### 4.1 Orchestrator → agent
Tools the orchestrator used (counts from its transcript): `CreateTask` ×4, `UpdateTask` ×10, `SpawnAgent` ×4, `SendMessage` ×1, `ListTasks`/`ReadTask`, `WaitForScript`, plus normal `Read`/`LS`/`Script`. Most calls run inside a `Script` tool (JavaScript that can run `Promise.allSettled([...SpawnAgent...])`), which is how the two agents were started in the same instant.

`SpawnAgent` input: `{title: "Agent A: README summary", taskId: "TASK-2", prompt: "Workstream: … Put your final note at the exact requested path… publish the identical Markdown to the shared space … message the orchestrator when done or blocked… The orchestrator will manage task status and links. Do not touch other notes. You own the README summary…"}`. It returns `{sessionId}`.

`SendMessage` is the follow-up/redirect channel. Example: when Agent A discovered `droid` was not on PATH, it told the orchestrator. The orchestrator relayed the fix to Agent B (`SendMessage {sessionId: <B>, taskId: "TASK-3", message: "Agent A found that droid is not on PATH… use /usr/lib/factory-desktop/resources/bin/droid"}`). Agent B's tab shows this as a second **"Received message from orchestrator"**.

An agent's tab starts with a collapsed **"Received message from orchestrator"** (click to expand). The expanded text begins with the injected task header (`Task TASK-1: …`, `Status:`, `Notes:`, `Links:`) followed by the orchestrator's prompt.

![Review agent tab](screenshots/67-p3-review-agent-tab.png)
![Expanded handoff](screenshots/68-p3-agent-received-message.png)

### 4.2 Agent → orchestrator
Agents call `SendMessage` to the orchestrator's session id. In the agent tab this shows as **"Sent message back to ⚑ Multi-Agent Orchestration Demo"** (the orchestrator name is a link). In the orchestrator's transcript the message arrives as a normal **user-role message** and renders as **"Received message from <agent title>"**. Each agent sent two messages: an interim finding (for example the CLI path) and a final "done" summary.

### 4.3 Shared context
- **Tasks**: `~/.factory/spaces/<spaceId>/docs/tasks/TASK-n/task.json`. Fields: `id, title, notes, status, created_by_session_id, links[], status_history[]`. `links[]` holds both agent sessions (`{session_id}`) and documents (`{document:{path,label}}`), which is what the "Files" list in the task UI shows.
- **Documents**: the agents' deliverables were written to the project **and** published to the workstream's Shared File Space with `droid space doc write` (docs live under `docs/notes/…`). The orchestrator later "Verified the published inventory" by reading the shared copy. The shared `docs/` directory is a **read-only mirror** refreshed before each request.
- **Transcripts**: `spaces/<spaceId>/sessions/<id>.jsonl` (read-only copies); `sessions/index.json` records the tree (`parentSessionId` is null for the orchestrator and the orchestrator id for each agent). Agents' `session_start` also stores `callingSessionId`.
- **Agent registry**: `~/.factory/state/mission-agent-titles/<orchestratorId>.json` maps agent session id → `{title, spawnedAt}`.

### 4.4 Status sync
- **Agents do not set task status.** The agent prompt says "The orchestrator will manage task status and links." The orchestrator calls `UpdateTask` after receiving each agent's message (`TASK-3` done at 01:23:29, `TASK-2` done at 01:23:37, then `TASK-1` set `in_progress` at 01:23:37 and `done` at 01:24:20).
- The UI (Board, List, Agents panel) updates live from these records.

---

## 5. Roles, task graph, parallelism, failure/retry

### Roles
Roles are **conventions, not configuration**: the orchestrator picks titles ("Agent A: README summary", "Review agent: Compare notes") and writes the prompt. Agent names show in the Agents panel and tabs. The orchestrator's composer badge says **Orchestrator**; an agent's says **Agent**.

### Task graph and dependencies
Tasks are a **flat list with no dependency field**. The "review after A and B" dependency exists only as (a) text in TASK-1's notes ("Wait for the README summary and project file listing to finish") and (b) the orchestrator's own sequencing (it spawned the review agent only after both completions). Initial status: TASK-1 `todo`, TASK-2/3 `in_progress`. The board has five columns: **Waiting on you · In progress · To do · Done · Canceled**.

![Tasks list](screenshots/64-p3-tasks-list-view.png)
![Tasks list done](screenshots/65-p3-tasks-list-done.png)

Clicking a task opens a **task detail tab** (e.g. "TASK-1 Compare the summary and inventory") with the notes, **Status**, **Agent** (a link that opens the agent's tab), **Files** (linked documents: "README summary input", "Project file inventory input", "Comparison review") and Created date:

![Task detail](screenshots/66-p3-task-detail-review.png)

### Parallelism
Agents A and B were spawned within 0.2 s of each other (`spawnedAt` 1796260952089 and 1796260952259) from one `Script`, and both ran concurrently for about a minute. The review agent started only after both finished. The Agents panel groups agents by state (**Working / Idle**, filter "All") with relative times:

![Agents panel](screenshots/70-p3-agents-panel.png)

Agent tabs open on click and show the agent's own transcript: reads/searches, artifact cards (`agent-a-summary.md  Markdown +3` with an **Open in** button), and messages. Hovering an agent row shows a popover with the agent name, project and environment:

![Agent A](screenshots/71-p3-agent-a-tab.png)
![Agent B](screenshots/72-p3-agent-b-tab.png)

### Failure and retry
Two failures were observed.

1. **Organic soft failure.** Both Agent A and Agent B hit **"Publish the … — Command failed"** because the `droid` CLI is not on PATH. They investigated ("Locate the running Droid executable", "Locate the bundled Droid CLI"), found `/usr/lib/factory-desktop/resources/bin/droid` and retried successfully. The failed step stays visible in the transcript (see the Agent A and B screenshots above). The agent also told the orchestrator, which broadcast the fix to the other agent.
2. **Triggered failure.** I asked for a follow-up: *Agent C should read the non-existent `notes/missing.md`, report the failure, then retry with `notes/review.md` and write its first heading into `notes/retry-result.md`.* The orchestrator created **TASK-4 "Recover from a missing note"**, spawned **Agent C: Recover missing note** and linked `notes/review.md` as "Fallback source". The Agents panel showed **Working 1**, and the agent tab showed a **todo list widget** above the composer (2/3) and the Stop button:

![Follow-up running](screenshots/77-p3-followup-running-agents-panel.png)
![Agent C working](screenshots/78-p3-agent-c-tab.png)

The agent sent `ENOENT: no such file or directory` to the orchestrator *before* the fallback. The orchestrator wrote that into TASK-4's notes and told the user "Agent C reported that notes/missing.md was not found. I recorded the failure in TASK-4. The fallback is in progress." There is **no automatic retry mechanism or retry button in the UI**: retry is the agent's (or orchestrator's) own decision, driven by its prompt.

![Agent C done](screenshots/79-p3-agent-c-done.png)

The Board then shows four tasks under **Done** (the panel can be resized by dragging its left edge; at full width all five columns show):

![Board wide](screenshots/80-p3-tasks-board-wide.png)
![Board columns](screenshots/81-p3-tasks-board-4-columns.png)
![Orchestrator after follow-up](screenshots/82-p3-orchestrator-followup-final.png)

---

## 6. User controls

| Control | Evidence |
|---|---|
| **Message the orchestrator** any time | Composer "Message the orchestrator…" (or "Send follow-up · Ctrl+Enter to queue for later" while it runs) |
| **Stop** | Square button replaces the send arrow while running, on both orchestrator and agent tabs (screenshots 59, 78). I did not press it, to avoid breaking the run |
| **Message an agent directly** (redirect) | Each agent tab has its own composer, "Message this agent…", with **Medium Autonomy** and model chip (screenshots 67, 71) |
| **Open agent tabs** | Click an agent name in Activity, task detail ("Agent" link) or the Agents panel. Tabs persist along the top: `Multi-Agent Orchestration Demo | Compare the summary… | Review agent | Agent A | Agent B | Agent C` |
| **Open a task** | Click it in Tasks List or Board. It opens as a tab |
| **Edit tasks** | I did not find inline edit controls in the board. Task edits are made by the orchestrator via `UpdateTask` (ask it in chat). A "Waiting on you" column exists for requests and questions agents need answered ("Pull requests and questions land here first") but stayed empty, since nobody asked |
| **Approve** | Governed by **autonomy** (Low/Medium/High in the composer and Models dialog). At Medium, these local file writes and a CLI publish ran without any prompt |
| **Models / autonomy** | Settings → Models → Edit (applies from the next turn and to new agents) |
| **Right panel tools** | The panel's **+** menu: Settings, Tasks ("What the workstream is working on"), **Agents** ("Agents the orchestrator delegated"), PRs, Files, Terminal, Browser, Automations (not opened) |

![Right panel menu](screenshots/69-p3-right-panel-add-menu.png)

---

## 7. Persistence (leave and return)

Switching to the other workstream ("North Star Workstream", with its own settings, agents and tabs) and back restored everything: the transcript, the five tabs (orchestrator, task, three agents) and the right-panel selection. The panel state is per workstream, since the other workstream still showed its own Settings tab (usage Agents 1, Sessions 2 versus 3 and 4 here).

![Other workstream](screenshots/75-p3-switched-to-other-workstream.png)
![Returned](screenshots/76-p3-returned-persisted.png)

State persists on disk in `~/.factory` (sessions, spaces, settings) as listed below, so it also survives an app restart (not tested).

---

## 8. Files on disk (read-only inspection)

```
~/.factory/
  sessions/-home-ubuntu-Desktop-Factory-Test-Project/
      <sessionId>.jsonl            transcript (session_start, messages, tool_use/tool_result, todo_state, agent_turn_outcome)
      <sessionId>.settings.json    model, effort, autonomy, interactionMode, tags (kind=orchestrator|agent, missionId, spaceId), token usage
  spaces/<spaceId>/                the workstream ("mission") shared space
      docs/tasks/TASK-n/task.json  tasks (read-only mirror; edit via tools)
      docs/notes/*.md              published agent deliverables
      sessions/index.json          tree: parentSessionId
      sessions/<id>.jsonl          transcript copies
      .sync/{docs,sessions}.json, .sync/attachments/, .sync/rejected/tasks/…   cloud-sync metadata
  state/mission-agent-titles/<orchestratorId>.json   agent titles and spawn times
  artifacts/scripts/<sessionId>/call_*.log           output of Script tool calls
  settings.json                    only trustedFolders
  attention-outbox/, snapshots/, cache/session-index/ …
/home/ubuntu/Desktop/Factory-Test-Project/notes/
  agent-a-summary.md  agent-b-listing.md  review.md  retry-result.md   (agent deliverables)
```
Observations:
- The workstream space id is `3e7e2531-b5df-4617-bc36-a662d76bb45a`. Orchestrator session `147453e3-…`; Agent A `5b74e36e-…`, Agent B `7dca7e86-…`, Review `c7fb6656-…`, Agent C `85830e90-…`.
- `.sync/rejected/tasks/TASK-1/…` contains copies of tasks whose local numbering conflicted with the server's (task ids are assigned/re-assigned by the cloud). Treat local task ids as unstable.
- The on-disk mirror of TASK-4 still said `in_progress` after the UI showed Done, so the local `docs/` copy lags behind the UI (and is documented as read-only).
- The project itself holds **no Factory config files** (only the agents' notes).

---

## 9. Key findings for the extension team

**Instruction storage**
1. **No agent-instruction editor exists.** The only user-editable pieces are the goal (composer), the template/role at creation, and model/autonomy (Settings → Models → Edit, which also has "Use same model for agents").
2. **Each agent's real instructions are an orchestrator-written prompt** passed in `SpawnAgent {title, taskId, prompt}`. It is stored in the transcripts (orchestrator `tool_use`, agent's first message). To reproduce it, the extension needs a *spawn* tool that takes a title, prompt and task id, and a standard prompt preamble (workstream name, project root, no user questions, where to write, how to report back).
3. **Hidden system reminders** (template "feel", orchestrator rules, shared-folder rules, tool catalog) carry most of the orchestration behavior. Keep them in versioned prompt files in the extension, not in the UI.
4. State is per-session JSON(L) plus a per-workstream space on disk. Sessions are tagged (`kind: orchestrator|agent`, `missionId`, `spaceId`), and the tree is `parentSessionId` or `callingSessionId`.
5. No project-level Factory files are created; everything is user-level under `~/.factory`.

**Orchestrator ↔ subagent communication**
1. **Handoff = `SpawnAgent`** (with `taskId`, so the task title, notes, status and links are prepended to the agent's first message). **Redirect = `SendMessage`** to a session id. **Report = agents' `SendMessage`** back to the orchestrator id. Both directions appear as "Received message from X" / "Sent message back to Y".
2. **Task records are the shared status board** (`todo → in_progress → done`, `status_history`, links to sessions and docs). The **orchestrator owns status updates**; agents only report.
3. **Artifacts**: agents write real files in the project and also publish them to the shared space, where the orchestrator verifies them.
4. **Dependencies are not modeled**; sequencing is the orchestrator's judgment plus task-note text. Parallelism = multiple `SpawnAgent` in one script.
5. **Failure/retry is agent-driven** (no retry button). Failures show inline in the agent transcript ("Command failed") and propagate by message. The orchestrator records them in task notes.

**UI patterns to copy**
- Workstream tab plus **per-agent tabs** and **task tabs** along the top. Right panel with **Tasks (List/Board with Waiting on you · In progress · To do · Done · Canceled)**, **Agents (Working/Idle)**, and **Settings (Environment, Models, PRs, Usage)**. The panel is resizable.
- Orchestrator transcript collapses tool calls into **"Activity · N events"** groups with friendly labels, and shows a "**N agent(s) working ↗**" chip.
- Task detail: notes, status, agent link, linked files.
- Agent tab: collapsed "Received message from orchestrator", artifact cards with **Open in**, a todo-list widget, "Sent message back to …" and its own composer.
- Template flow prefills the goal; the tab "…" menu has Rename, Copy Session ID/Link, Copy as Markdown, and Open Machine Terminal.

**Gaps and caveats**
- I did not find inline task editing, a dependency editor or an agent-prompt editor, and did not press **Stop**. Cloud and Sharable environments were not run (Local only).
- Running multiple agents under **Cursor CLI** will need an equivalent of the `script_only` tool execution, the shared task store and the cross-session messaging layer. None of that exists in the CLI as a UI.
- Screenshot numbering skips 56 (a stale frame was discarded).
