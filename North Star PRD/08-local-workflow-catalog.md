# Factory Desktop — Local workflow catalog (Pass 4)

Every **local-only** workflow type I exercised, with when to use it, how to configure it, and how it differs (chat vs workstream vs agent). All runs: Local environment, Medium Autonomy, signed in as Manoj Kolluri. Cloud Environments, Sharable and external SaaS were skipped. Companion doc: [07-pulseboard-e2e-build.md](07-pulseboard-e2e-build.md).

## Quick comparison

| Workflow | Entry point | Who does the work | Best for | State on disk |
|---|---|---|---|---|
| **Regular chat** | New Session → project | One agent (default model, Opus 5.5 High) | Questions, small edits | `~/.factory/sessions/-<cwd>/<id>.jsonl` |
| **Spec Mode chat** | "+" → Spec Mode or **Shift+Tab** | One agent, read-only until you approve | Plan first, then execute | Same, `interactionMode: spec`, `autonomyMode: spec` |
| **Side chat** | Panel "+" → Side chat | A read-only fork of the session | Questions without interrupting a running session | `~/.factory/sessions/btw/<id>.jsonl`, tags `btw-fork`, `read-only` |
| **/migrate** (skill) | Type `/migrate` in composer | Main agent plus an independent reviewer subagent | "Agreed plan → verified outcome" with evidence | `~/.factory/missions-m/<id>/` |
| **Workstream** | Workstreams "+" | Orchestrator plus spawned agents | Multi-part work, parallel agents | `~/.factory/spaces/<id>/` plus sessions |
| **Mission** | More → Mission Control | Orchestrator, workers, validators | Hours/days-long projects | `~/.factory/missions-*` (not run) |
| **Automations** | Sidebar | Trigger plus Droid session | Recurring jobs | Needs connectors (not used) |

## 1. New Session landing

"What should we work on?" with one composer. Controls: **+** menu, autonomy chip, model chip, mic, send, then a row with **Local** (environment) and the **project** picker.

![Landing](screenshots/151-p4-new-session-landing.png)

- **+** menu: Connectors (1), Skills (24), **Spec Mode (Shift+Tab)**, Add files and images.
- **Autonomy**: Low (edit files freely, ask before running commands), Medium (ask only for commands that can't be undone), High (run most commands without asking).
- **Model** menu: Recent (Opus 5.5, Fable 5.2, Gemini 4 Neon, GLM-5.3, GPT-6.2 Sol, Kimi K3.1 Pro, Auto Model), a "New" section, Droid Core, plus an **Effort** slider. Each row shows a cost multiplier.
- **Project** picker lists linked projects (`Extension-Test-Repo`, `Factory-Test-Project`) and **Add new project**.

![+ menu](screenshots/152-p4-plus-menu.png)
![Autonomy](screenshots/153-p4-autonomy-menu.png)
![Model](screenshots/154-p4-model-menu.png)
![Project](screenshots/155-p4-project-menu.png)

**Slash menu.** Typing `/` lists app commands first (Account, Billing, Connectors, Mcp, Model, Plugins, Settings, Skills, Stats), then **Built-in skills** (`migrate`, `install-code-review`, `review`, `simplify`, `fix-pull-request`, `session-navigation`, `pdf-document`, `powerpoint`, `excel`, `word-document`, `security-review`, `incident`, `wiki`, `visualize` and more). So skills are invoked as slash commands.

![Slash](screenshots/163-p4-slash-menu.png)
![Built-ins](screenshots/164-p4-slash-menu-builtins.png)
![More](screenshots/165-p4-slash-menu-more.png)

## 2. Regular chat

Header: `project / title` plus a **"…" menu**: Share, Copy view-only link, Pin, Rename, Archive, Open Machine Terminal, Copy Working Directory, Copy Session ID, Copy Session Link, Copy as Markdown. Right panel "+" offers Files, Terminal, Browser, Side chat.

![Title menu](screenshots/159-p4-chat-title-menu.png)
![Panel + menu](screenshots/160-p4-chat-plus-menu.png)

## 3. Spec Mode

Turn on with Shift+Tab or **+** → Spec Mode; a **Spec** chip appears next to autonomy. I asked for a spec only (Clear Done button for a kanban app).

![Spec on](screenshots/156-p4-spec-mode-on.png)

The agent explored the workspace read-only, then produced a **spec card** ("Clear Done button – Not reviewed") and opened a **Plan** tab in the right panel (Goal, Assumptions, Behavior, Implementation, Tests, Out of scope; download and expand icons). The footer has an **Autonomy** selector, **Keep Iterating**, and **Approve Spec**. The Approve arrow offers **This chat** (keep the conversation) or **New chat** ("start fresh with only the approved spec", with a context-savings hint). I did not approve.

![Spec plan](screenshots/157-p4-spec-mode-sent.png)
![Approve options](screenshots/158-p4-approve-spec-options.png)

Observed: Spec session settings have `interactionMode: spec`, `autonomyMode: spec`. The agent stated the workspace had no kanban code, so it explicitly wrote its assumptions into the spec. The composer showed a stop button while the plan waited.

## 4. Side chat

Panel "+" → Side chat. Empty state: "Ask about this session. Read-only: sees this session so far but can't change files. The main session doesn't see this chat." I asked what the session was planning and got a correct one-sentence answer. The tab title becomes the question; the answer has copy/reply/open-in actions.

![Side chat empty](screenshots/161-p4-side-chat.png)
![Side chat answer](screenshots/162-p4-side-chat-answer.png)

On disk this is a hidden `/btw side conversation` in `~/.factory/sessions/btw/`, a fork of the main session (tags `btw-fork`, `read-only`, spec settings inherited).

## 5. /migrate

Choosing `/migrate` turns into a **chip** in the composer, and the rest of the text is the "agreed plan". I used a tiny plan: create `notes/hello-migrate.txt` in `Factory-Test-Project` containing `hello migrate`.

![Slash](screenshots/166-p4-migrate-slash.png)
![Chip plus plan](screenshots/167-p4-migrate-typed.png)

What happened:
1. The agent replied "/migrate activated", read the system clock and wrote **`promise.md`** (objective, required properties, scope, non-goals, sources of truth, user decisions) and **`plan.md`** to `~/.factory/missions-m/<sessionId>/`.
2. An **Ask User** card asked: *Approve plan and start execution / Revise the plan / type your own answer*. The footer shows a **Migration** badge. It won't create anything before approval.
3. After approval it snapshotted the notes folder, wrote the file, and wrote `verification.md` and `validation-strategy.md`.
4. It spawned **"Independent delivery review"** (an Explorer · Light subagent, read-only, `auto-low`), which re-ran the checks and wrote `evidence/review.md`. The main agent then summarised how it checked and the limits (the folder isn't a git repo, so checksums were the only proof other files were untouched).

![Plan and approval question](screenshots/168-p4-migrate-running.png)
![Executing, reviewer spawned](screenshots/169-p4-migrate-approved.png)
![Final summary](screenshots/170-p4-migrate-done.png)

Ids: session `6805f4b2-ec22-4836-aa37-c646d44512a7` (the mission folder uses the same id); reviewer `f76a44cf-00b8-49a5-bdb7-dfbdcb726fd9`.

## 6. Workstream

Created as in doc 07. The workstream tab has a gear (settings) button and agent tabs. Right-click or "…" on the sidebar row gives: Mark as Unread, Open in New Window, Rename, Settings, Archive, Copy Session ID (I did not archive).

![Context menu](screenshots/142-p4-workstream-context-menu.png)

**Workstream Settings panel**: *Environment* (orchestrator machine Local, working directory, branch), *Models* (orchestrator model with autonomy, agent model), *PRs* (auto-fix, include draft PRs, auto-fix updates), *Usage* (agents 4, sessions 5). Environment **Edit** opens a "Machines" dialog (only this computer; adding a machine needs Remote Control registration). Models **Edit** has Orchestrator model, Orchestrator autonomy, and a "Use same model as orchestrator for agents" checkbox; changes apply from the next turn and to new agents.

![Settings panel](screenshots/139-p4-workstream-settings-usage.png)
![Machines dialog](screenshots/140-p4-environment-edit-dialog.png)
![Models dialog](screenshots/141-p4-models-edit-dialog.png)

**Panel tools** (from "+"): Settings, Tasks (List / Board; columns Waiting on you, In progress, To do, Done, Canceled), Agents, PRs, Files, Terminal, Browser, Automations. See doc 07 for each.

## 7. Search, Automations, More

- **Search** palette: tabs All / Sessions / Transcripts / Pages / Settings / Actions with 7d/30d/90d/All look-back. Works locally.

![Search](screenshots/117-p4-search-tab.png)
![Settings tab](screenshots/118-p4-search-settings-tab.png)
![Actions tab](screenshots/119-p4-search-actions-tab.png)

- **Automations**: opens with a 3-step welcome (trigger, Droid session, result lands elsewhere). Private/Shared tabs, "New automation" and "Create with Droid". The templates page (16 automation templates, 5 CI workflows) is built around Slack, GitHub, Linear, Jira, Notion, Datadog, Sentry connectors. **Skipped deep use: needs external connectors.**

![Automations](screenshots/143-p4-automations-page.png)
![Intro 2](screenshots/144-p4-automations-intro-2.png)
![Intro 3](screenshots/145-p4-automations-intro-3.png)
![Templates](screenshots/146-p4-automations-templates.png)

- **More** menu: **Mission Control** and **Code Review** (marked New).
  - Mission Control lists missions (Running/Paused/Completed). *New Mission* shows a warning dialog: not for simple tasks, runs for hours, higher token use, plus "Repository not agent-ready" if the folder isn't a git repo. I cancelled.
  - Code Review is a GitHub PR inbox (Review requests / Team reviews / My PRs / All). It needs GitHub, so skipped.

![More](screenshots/147-p4-more-menu.png)
![Mission Control](screenshots/148-p4-mission-control.png)
![New Mission warning](screenshots/149-p4-new-mission.png)
![Code Review](screenshots/150-p4-code-review.png)

## 8. Settings app (bottom-left gear)

Full-screen app with **Back to App**, a settings search box and three groups: PERSONAL (General, Connectors, Limits, Appearance, Configuration, Session History), CLOUD (Agent Profiles, Cloud Environments, Secrets), TOOLS & SUPPORT (BYOK, Worktrees, Support, Delegations, Billing).

Most useful for local agent behavior is **Configuration**:
- **Sessions** tab: default model and reasoning, interaction mode, autonomy, Spec Mode model and save directory, compaction, **Subagent Task Models** (Light/Medium/Heavy, subagent autonomy "Inherit"), and **Your custom delegation instructions** (user-level free text, the nearest thing to a global agent-instruction field).
- **Missions** tab: orchestrator, worker and validator models, skip-scrutiny / skip-user-testing.
- **Workstreams** tab: remote delegation, orchestrator compaction budget (300K), default machine, PR auto-fix.

![General](screenshots/123-p4-settings-general.png)
![Configuration](screenshots/124-p4-settings-configuration.png)
![Configuration scrolled](screenshots/125-p4-settings-configuration-scrolled.png)
![Missions](screenshots/126-p4-settings-config-missions.png)
![Workstreams](screenshots/127-p4-settings-config-workstreams.png)
![Subagent models and delegation text](screenshots/128-p4-settings-config-subagent-models.png)
![Agent profiles](screenshots/129-p4-settings-agent-profiles.png)
![Appearance](screenshots/130-p4-settings-appearance.png)
![Session history](screenshots/131-p4-settings-session-history.png)
![Limits](screenshots/132-p4-settings-limits.png)
![Worktrees](screenshots/133-p4-settings-worktrees.png)
![Delegations (Slack/Teams/Chat/Linear/Jira, org setup)](screenshots/134-p4-settings-delegations.png)
![Connectors (80 integrations, Slack connected)](screenshots/135-p4-settings-connectors.png)

Local-only versus cloud: Appearance, Configuration, Session History, Limits and Worktrees (dir `~/.factory/worktrees`, ephemeral limit 15) are local. Connectors, Delegations, Agent Profiles, Cloud Environments, Secrets and Billing need accounts or an org. Emails are blurred in 123 and 128.

## 9. When to use which (for the extension)

- Reach for a **chat** by default; add **Spec Mode** when the plan should be reviewed before edits; use **side chat** for read-only questions.
- Use **/migrate** when you want a written promise, an approval gate and an independent reviewer with evidence.
- Use a **workstream** when work splits into parallel deliverables with a shared contract and shared files. Cost: orchestrator tokens plus N agents, and one approval for High-Risk scripts at Medium autonomy.
- A **mission** is the heavy-duty mode (not run here).
