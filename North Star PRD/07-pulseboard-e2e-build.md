# Factory Desktop — PulseBoard end-to-end build (Pass 4)

Goal: use Factory's own workflow to build a small real local app from a repo's `AGENTS.md`, then check that it works. Window maximized, signed in as Manoj Kolluri, Factory 1.25.0, **Local** environment, **Medium Autonomy**, orchestrator and agents on **GPT-6.2 Sol / High**.

**Result: it worked.** One orchestrator, four agents, three tasks, about 10 minutes of wall time, one approval click. The app runs and persists cards across reloads.

- Repo: `/home/ubuntu/Desktop/Extension-Test-Repo` (git, branch `master`). Seed `AGENTS.md` defines PulseBoard: static HTML/CSS/JS kanban, To Do / Doing / Done, `localStorage` prefix `pulseboard.`, serve with `python3 -m http.server 8765 --bind 127.0.0.1`.
- Files Factory wrote: `index.html` (2388 B), `styles.css` (4198 B), `app.js` (4009 B) and a modified `README.md` (1347 B). None are committed (`git status`: ` M README.md`, `?? app.js index.html styles.css`).
- Run: `cd /home/ubuntu/Desktop/Extension-Test-Repo && python3 -m http.server 8765 --bind 127.0.0.1`, then open <http://127.0.0.1:8765/>.

## 1. Binding the new folder to Factory

Start state, then **+** next to Workstreams opens the template picker; I chose *Start blank*, named it **PulseBoard Build**:

![Start](screenshots/84-p4-start-state.png)
![Picker](screenshots/85-p4-new-workstream-picker.png)
![Blank setup](screenshots/86-p4-blank-setup.png)
![Name and continue](screenshots/87-p4-name-continue.png)

The working-directory dropdown only lists already-linked projects plus **Add new project**. The new folder was not linked yet, so I added it:

![Dropdown](screenshots/88-p4-workdir-dropdown.png)
![Add project dialog](screenshots/89-p4-add-project-dialog.png)
![Path typed in the GTK folder dialog](screenshots/90-p4-folder-path-typed.png)

Notes:
- The GTK folder dialog needs the **Open** button, not Enter.
- A **Trust folder** dialog follows. After that the form shows a **branch** picker (`master`).

![Trust](screenshots/91-p4-after-open-folder.png)
![Trusted form with branch](screenshots/92-p4-trusted-form.png)
![Workstream created](screenshots/93-p4-workstream-created.png)

## 2. The goal (first orchestrator message)

Sent verbatim (session `d2c3801a-…`):

> Build PulseBoard per AGENTS.md in this repo: a local-first static kanban (To Do / Doing / Done) in vanilla HTML/CSS/JS with localStorage (key prefix pulseboard.), no CDN, no cloud APIs, no backend. Create a task for each deliverable and run these agents IN PARALLEL: (1) UI agent writes index.html shell and styles.css …; (2) Logic agent writes app.js …; (3) Docs agent writes README.md with run instructions … and a short smoke checklist. Agree on element ids and class names up front by writing them into each agent prompt so the files fit together. Then run a review agent that verifies all files exist and are coherent … Do not ask me clarifying questions; proceed and verify by listing the files.

![Goal typed](screenshots/94-p4-goal-typed.png)
![Goal sent, 3 tasks in progress](screenshots/95-p4-goal-sent.png)

What the orchestrator did on its own (from its transcript):
1. `CreateTask` ×3: TASK-1 *Build the board interface*, TASK-2 *Implement persistent card actions*, TASK-3 *Document local use and smoke checks*.
2. One `Script` tool call that ran `Promise.allSettled` over three `SpawnAgent` calls: **Board interface**, **Card behavior**, **Local run guide**.
3. It wrote a **shared contract** into every agent prompt (the "agree on ids up front" instruction): form `#add-card-form`, input `#card-title`, lists `#todo-list #doing-list #done-list`, empty states `#todo-empty …`, live region `#board-status`, card classes `.card .card-title .card-actions .move-card .delete-card`, storage key `pulseboard.board.v1`.
4. Told each agent how to publish its output to the workstream's **Shared File Space** with the bundled CLI (`/usr/lib/factory-desktop/resources/bin/droid space doc write <spaceId> <path> --file <file>`). `droid` is not on PATH, which two agents noticed and worked around.
5. When all three reported, a second `Script` spawned the **Review the integrated board** agent (linked to TASK-2) and linked its session to all tasks.
6. At the end the orchestrator marked all three tasks Done and replied with a run command.

## 3. Watching it work

The right panel is opened with **+**: Settings, Tasks, Agents, PRs, Files, Terminal, Browser, Automations.

![Panel add menu](screenshots/96-p4-panel-add-menu.png)
![Agents working: live status text per agent](screenshots/97-p4-agents-working.png)
![An agent's tab](screenshots/98-p4-ui-agent-tab.png)

Agents each get a tab next to the orchestrator tab; opening one shows its own transcript. The panel can be resized by dragging its left divider:

![Panel resized; file-write chips](screenshots/99-p4-panel-resized.png)

File edits show as chips in the transcript (`Write 61 lines index.html +61`); clicking expands an inline diff:

![Inline diff](screenshots/100-p4-diff-view-index-html.png)
![Orchestrator mid-run](screenshots/101-p4-orchestrator-mid.png)

### Approval gate (the one human click)

At Medium Autonomy the orchestrator's `Script` call was classified **High Risk**. The tasks moved to the **Waiting on you** column and a "Needs approval to run Script" card appeared. The agent tab shows a three-option prompt: **1 Yes, allow / 2 Yes, and always allow high-impact commands / 3 No, cancel.**

![Waiting on you](screenshots/120-p4-waiting-on-you.png)
![Approval prompt](screenshots/121-p4-approval-agent-tab.png)
![Approved](screenshots/122-p4-approved.png)

## 4. Shared files, terminal, browser (all local)

**Files** tab = the workstream's Shared File Space (`~/.factory/spaces/<id>/docs`). It contains `deliverables/` with `board-interface.zip`, `card-logic.zip`, `README.md` and `verification.md`. Preview works for text and zips; there is a list/grid toggle. (Screenshot 105 still shows the zip viewer, not the README render.)

![Files tab](screenshots/103-p4-files-tab.png)
![Shared files expanded](screenshots/104-p4-files-shared-expanded.png)
![Preview](screenshots/105-p4-files-readme-preview.png)
![Orchestrator late, deliverables listed](screenshots/106-p4-orchestrator-late.png)

**Terminal** tab = a real local shell in the working directory (Ctrl+J toggles). I started the http server from a separate tmux session; the in-app terminal was used to run a few shell commands in the repo:

![Terminal](screenshots/108-p4-terminal-panel.png)
![Terminal commands](screenshots/109-p4-terminal-commands.png)

**Browser** tab = an in-app browser with a URL bar. I loaded `http://127.0.0.1:8765/`:

![Browser empty](screenshots/111-p4-browser-panel-empty.png)
![PulseBoard running](screenshots/112-p4-in-app-browser-pulseboard.png)
![Cards added](screenshots/113-p4-pulseboard-cards-added.png)
![Card moved to Doing](screenshots/114-p4-pulseboard-card-moved.png)
![After reload, state persisted](screenshots/115-p4-pulseboard-after-reload.png)

Behavior seen: dark UI, three columns, add form, per-card *Move to …* and *Delete* buttons, a polite `aria-live` status line ("Added "Second card" to To Do."), state survives reload.

## 5. Tasks, Agents, Done

![Tasks board while review ran](screenshots/116-p4-tasks-board-review.png)
![Tasks board narrow panel (Done column is off-screen)](screenshots/137-p4-tasks-board-all-done.png)
![Tasks list: Done 3](screenshots/171-p4-tasks-list-done.png)
![Final orchestrator summary, 4 idle agents](screenshots/136-p4-back-to-app.png)

The Agents panel groups agents **Working / Waiting on you / Idle** with elapsed time. At the end all four were Idle.

## 6. Verification (what the agents actually ran)

- UI agent: browser checks at 1280 px and 320 px, no overflow with a 120-char title, contrast sampled ≥ 7:1.
- Logic agent: `node --check app.js` plus a Node DOM/storage harness (six move routes, malformed or denied storage).
- Docs agent: `git diff --check`, `python3 -m http.server --help`.
- Review agent: coherence check of all nine ids, then a **real headed-Chrome keyboard smoke** with a fresh temp profile at the documented URL (Tab/Enter/Space add, move To Do → Doing → Done, reload, delete, reload). It published `deliverables/verification.md`. No fixes were needed.
- Me: HTTP 200 on the server, and manual add/move/reload in the in-app browser.

## 7. Prompt-capture material

| Role | Title | Session id | Notes |
|---|---|---|---|
| Orchestrator | PulseBoard Build | `d2c3801a-a56d-446e-beb5-989fc39bfabb` | `interactionMode: mission`, tag `mission-v2` kind `orchestrator` |
| Agent | Card behavior (TASK-2) | `36ea2eda-895e-41ae-8722-215ff274c583` | spawned ~01:46:40 UTC |
| Agent | Board interface (TASK-1) | `78603749-2ac3-41de-a9d0-d042f70e9d6c` | |
| Agent | Local run guide (TASK-3) | `b45af04d-c2d8-4d97-8848-3ca8616a5da5` | |
| Agent | Review the integrated board | `bbbd2162-f643-4f78-ad06-07ddb27e5f05` | spawned ~01:51 UTC, after the approval |

- Space id: `2c08bbdd-9ba6-4102-bb12-b3cc3d16fc96` (`~/.factory/spaces/<id>/docs/{tasks,deliverables}`, `sessions/index.json`).
- Transcripts: `~/.factory/sessions/-home-ubuntu-Desktop-Extension-Test-Repo/<id>.jsonl` and `.settings.json`. Agent titles and spawn times: `~/.factory/state/mission-agent-titles/d2c3801a-….json`.
- The full `SpawnAgent` prompts (shared contract text above) and the review agent's prompt are in the orchestrator JSONL as `Script` tool inputs.
- Agent settings: `model gpt-6.2-sol`, `reasoningEffort high`, `autonomyMode auto-medium`, `interactionMode auto`; every agent session has `callingSessionId` = the orchestrator.

## 8. Findings and mismatches

- **Local `task.json` lags the UI.** The UI shows all three tasks Done, but `docs/tasks/TASK-n/task.json` still says `in_progress` (last updated 01:51:08Z). The UI state likely comes from a synced store. I'm not sure which is the source of truth. An extension that reads the files would show stale status.
- Agents' sandbox lacked `droid` and `agent-browser` on PATH; they used the bundled binary or a Node harness instead.
- Spawned agents inherited **Medium Autonomy**; only the orchestrator's `Script` needed approval.
- Orchestrator message to me ended with a ready-to-use run command and link, which is a good pattern to copy.
- Not in the repo: my test cards live in the in-app browser's `localStorage` only.
