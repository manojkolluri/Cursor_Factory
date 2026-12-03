# Local Feature Atlas — No Stone Unturned (Pass 4)

Inventory of Factory desktop surfaces exercised or probed while remaining **Local-only** (no Cloud Environment / Sharable / billed external integrations required). Screenshots primarily 84–171; earlier passes 01–83 still apply.

## A. Shell & chrome

| Feature | Local? | Notes | Docs / shots |
|---|---|---|---|
| Maximize / window chrome | Yes | Preference: always maximize before documenting | All passes |
| Menu bar File/Edit/View/Window/Help | Yes | Present on all main windows | 01+ |
| Sidebar collapse | Yes | Top-left control | 02 |
| Account footer (avatar, name, gear) | Yes | Opens settings app | 08 |

## B. Project binding

| Feature | Local? | Notes |
|---|---|---|
| Working directory picker | Yes | Landing + workstream create |
| Add new project / Select Working Directory | Yes | GTK dialog; Ctrl+L path entry |
| Trust this folder | Yes | Explicit modal; stored in `~/.factory/settings.json` → `trustedFolders` |
| Branch / worktree options | Yes (UI) | Docs: Run in a worktree; PulseBoard used plain checkout |
| AGENTS.md honor | Yes | Seeded in Extension-Test-Repo; referenced in SpawnAgent briefs |

## C. Regular chat (New Session)

| Feature | Local? | Notes |
|---|---|---|
| Landing “What should we work on?” | Yes | [02](02-landing-page.md) |
| Local / Cloud / Sharable picker | Local option yes | Cloud/Sharable not used |
| Autonomy Low/Med/High | Yes | |
| Model + Effort | Yes | |
| `+` menu: Connectors / Skills / Spec Mode / Add files | Partially | Spec Mode + files local; Connectors need external accounts |
| Spec Mode (Shift+Tab) | Yes | Plan tab; Keep Iterating / Approve Spec → This chat or New chat |
| Session title `…` menu | Yes | Share, Pin, Rename, Archive, Open Machine Terminal, Copy\* |
| Right panel: Files / Terminal / Browser / Side chat | Yes | Side chat = read-only fork under `~/.factory/sessions/btw/` |
| Follow-ups / Stop | Yes | |
| Diffs / Open in | Yes when agents edit | Seen in workstream agent tabs |

## D. Workstreams

| Feature | Local? | Notes |
|---|---|---|
| New Workstream templates / roles | Yes | Core Development Partner, blank, etc. |
| Local machine + working directory | Yes | Required for this pass |
| Rename / Pin / Archive / Copy Session ID | Yes | Tab `…` menu |
| Orchestrator composer | Yes | “Message the orchestrator…” |
| Activity · N events | Yes | Collapsed tool timeline |
| Tasks List / Board | Yes | Waiting on you, In progress, To do, Done, Canceled |
| Task detail tabs | Yes | Notes, links, agent link |
| Agents panel | Yes | Waiting / Working / Idle |
| Per-agent tabs + composers | Yes | |
| Settings: Environment / Models / PRs / Usage | Yes | Models Edit dialog |
| Files / shared space | Yes | `droid space doc write` |
| Terminal / Browser tools | Yes | Browser used to smoke PulseBoard |
| High Risk approval | Yes | Medium autonomy still gated Script once |
| `/migrate` skill | Yes | Plan files under `~/.factory/missions-m/` |
| Slash skill palette (`/`) | Yes | |

## E. Settings gear (app-level)

| Area | Local depth | Notes |
|---|---|---|
| Configuration | High | Subagent task models, Missions models, **custom delegation instructions** |
| Workstream Defaults | Partial | Remote delegation / default machine lean cloud; note existence |
| Connectors | Skip deep | Needs external services |
| Delegations / Agent Profiles | Skip deep | Org/cloud oriented |
| Cloud Environments / Droid Computers | Skip | Explicitly out of local scope |
| Secrets / Billing | Skip | |

## F. Search / Automations / More

| Surface | Finding |
|---|---|
| **Search** | Works locally for sessions/workstreams content |
| **Automations** | Intro + templates only; templates assume Slack/GitHub/Linear/Jira — not local-runnable without integrations |
| **More → Mission Control** | New Mission warned repo not agent-ready; cancelled |
| **More → Code Review** | GitHub PR inbox — skipped |

## G. On-disk atlas (`~/.factory`)

```
~/.factory/
  settings.json                 trustedFolders
  sessions/<cwd-slug>/          *.jsonl + *.settings.json
  sessions/btw/                 side-chat forks
  spaces/<spaceId>/             workstream shared docs/tasks/sessions
  missions-m/<id>/              /migrate plan artifacts
  artifacts/scripts/<sid>/      Script tool logs
  state/                        mission-agent-titles, prefs, background-tasks
  host.json, org-managed-settings.cache.json, …
```

Project tree holds product files only (no Factory config required). PulseBoard:

`/home/ubuntu/Desktop/Extension-Test-Repo/{index.html,styles.css,app.js,README.md,AGENTS.md}`

## H. Still not exhausted (honest backlog)

- Pressing **Stop** mid-flight and recovering
- Low vs High autonomy side-by-side comparison
- Git worktree parallel edits on the same files
- Authoring a project `.factory/skills` + hooks and watching them fire
- Completing Approve Spec → implement path
- Running a fully local automation if one exists without SaaS
- Multiplayer / agent-profile workstreams
- Org policy caps

These are the next stones if a Pass 5 is ordered.
