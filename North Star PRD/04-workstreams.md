# Factory Desktop — Workstreams (Pass 2)

Factory UX north-star capture, window maximized, signed in as Manoj Kolluri. Workstreams are a separate sidebar section above **Projects**. Automations, Search and More were not opened. I did not open the workstream-level **Automations** tab either.

## 1. Creating a workstream

### Entry points
**+ New Workstream** (a row) or the **+** icon in the **Workstreams** header.

![New workstream templates](screenshots/29-workstream-new-templates.png)

A new tab opens in the main area with the title **"New workstream"** (orange flag icon). The page says **"Start your workstream as `Engineering` ▾"** and shows a horizontal row of **template cards**:
- **Core Development Partner**
- **Vulnerability Discovery & Remediation**
- **Migration**
- another card that is cut off ("Auto… Disc…")

Below the cards is a wide row, **"+ Start blank and set the goal in chat"**.

![Role picker](screenshots/30-workstream-role-picker.png)

The **Engineering ▾** link is a role selector (the templates follow the role): **Engineering** (marked "Your role"), Security, Data, Product, Design, Other.

### Setup form (blank start)
![Welcome and setup](screenshots/31-workstream-welcome-setup.png)

Choosing "Start blank" shows an intro banner, **"Welcome to Workstreams"**: *"Give the orchestrator a goal. It plans the work, puts droids on each piece, and keeps them in sync. Automations feed it new signals, and it asks you only when a decision is yours."* An illustration shows an **Orchestrator** node ("CLI reliability") connected to integrations, agents, folders and PRs. The banner has a dismiss **×** and a **How it works** button.

Below the banner:
- **Type: Custom** (with a pencil to edit)
- **"What should we call it?"**, a text field (default "New workstream") with a flag icon, and **Reset** and **Continue** buttons.

![How it works](screenshots/32-workstream-how-it-works.png)

**How it works** opens a card, **"How this workstream works"**, with two panels:
- **Agents work on their own**: "Each owns a piece of the work and reports back to me. Answer their questions here." (an **Agents ↗** link)
- **Pull requests**: "PRs the agents open show up with their CI status." (a **PRs ↗** link)

![Named](screenshots/33-workstream-named.png)

I named it **North Star Workstream**.

![Where should it run](screenshots/34-workstream-after-continue.png)

After **Continue**, the form adds **Title: North Star Workstream** (editable) and **"Where should it run?"**:
- **WHERE IT RUNS** dropdown: **Local**.
- An info banner, *"Run this workstream in the cloud. Set up an environment with your repo so agents run on cloud computers that keep working after you close your laptop."* with **Not now** and **Set up an environment** buttons.
- **WORKING DIRECTORY** dropdown, which defaults to `ubuntu`, with the caption "The orchestrator starts in /home/ubuntu. Agents on this machine start there too."
- **Reset** and **▷ Create workstream** buttons.

![Working directory picker](screenshots/35-workstream-working-directory-picker.png)

The working-directory dropdown has a search field, the registered project(s), and **+ Add new project**. I picked **Factory-Test-Project**.

![Ready to create](screenshots/36-workstream-ready-to-create.png)

The caption became "The orchestrator starts in /home/ubuntu/Desktop/Factory-Test-Project. Agents on this machine start there too."

## 2. The workstream view (before a goal)

![Created](screenshots/37-workstream-created.png)

After **Create workstream**:
- The sidebar **Workstreams** list now shows **North Star Workst…** (flag icon), highlighted. The tab title is **North Star Workstream** with an orange flag.
- The main area shows a header card: **North Star Workstream**, then **Type: Custom** and **Runs on: Local · Factory-Test-Project**.
- The composer placeholder is **"Message the orchestrator…"**. Its controls are **+**, **Medium Autonomy**, an orange **Orchestrator** chip, and a model of **GPT-6.2 Sol · High** (not the Opus 5.5 default). The model default differs from regular chat.
- A **settings gear** and a **panel toggle** sit at the top-right.

![Right panel](screenshots/38-workstream-right-panel.png)

The panel's empty state lists workstream-specific tools (note these differ from a chat's Files/Terminal/Browser/Side chat):
- **Settings**: Settings and usage for this workstream
- **Tasks**: What the workstream is working on
- **Agents**: Agents the orchestrator delegated
- **PRs**: Every PR opened by the workstream
- **Files**: Workstream files and outputs
- **Terminal**: A shell on the workstream computer
- **Browser**: Workstream sites and previews
- **Automations**: Scheduled and triggered runs for this workstream (not opened)

![Tasks tab, error](screenshots/39-workstream-tasks-tab.png)

Opening **Tasks** at first showed an error state, **"Tasks couldn't load. The shared folder can't be reached right now. We'll try again shortly."** It recovered once the first goal was sent. This looks like a transient error on a brand-new workstream.

## 3. Giving the orchestrator a goal

![Goal typed](screenshots/40-workstream-goal-typed.png)

Sent: `Goal: confirm the README.md in this project exists and summarize it in one sentence. Do not modify any files.`

![Goal sent](screenshots/41-workstream-goal-sent.png)

- The orchestrator replied in prose: *"I'm running on cursor in `/home/ubuntu/Desktop/Factory-Test-Project`. I'll verify that `README.md` exists…"*
- It issued a **Create Task** tool call ("Verify and summarize the project readme"), then showed **Planning…**.
- The **Tasks** panel populated at once, with **Filter**, a **Search tasks** box and a **List / Board** toggle. It had an **In progress (1)** group containing **"Verify and summarize the project readme"** (with the date).
- The sidebar row showed a spinner. The composer became a stop (■) button.

![Working](screenshots/42-workstream-orchestrator-working.png)

The status line changed to **"Working · 10 events"**, and the task moved to **Done (1)**.

![Complete](screenshots/43-workstream-complete.png)

Final status line: **"Activity · 10 events"**, followed by the answer: *"`README.md` exists and describes Factory Test Project as a simple scratch project for Factory UX documentation."*

![Activity expanded](screenshots/44-workstream-activity-expanded.png)

Expanding **Activity** shows the orchestrator's trace:
1. Create Task: Verify and summarize the project readme
2. Explored 1 search
3. **Started 1 agent**: *Verify project readme*
4. Update Task: TASK-1
5. Explored 1 search
6. Listed available agents
7. Explored 1 file
8. **Received message from** Verify project readme
9. Update Task: TASK-1

## 4. Right-panel tabs after work

![Board](screenshots/45-workstream-tasks-board.png)

The **Board** toggle switches Tasks to a kanban layout. The first column is **Waiting on you (0)**, with the empty state "Nothing is waiting on you. Pull requests and questions land here first." The next column is **In progress**. The panel is narrow, so the other columns are clipped.

![New tab menu](screenshots/46-workstream-new-tab-menu.png)

The **+** beside the panel's tab strip lists all the panel tools (Tasks is marked **OPEN**).

![Agents](screenshots/47-workstream-agents-tab.png)

**Agents** shows a search box, then an **Idle (1)** group with an "All" time filter. It lists **"Verify project readme"** with a relative time (1m).

![Agent session](screenshots/48-workstream-agent-session.png)

Clicking the agent opens it as a **second main tab** next to the workstream tab (`North Star Workstream` and `Verify project readme`). A hover card shows its name, project (Factory-Test-Project) and Local. Its transcript shows "Received message from orchestrator", an **Open ↗** link, "Explored 2 searches", **"Sent message back to ⚑ North Star Workstream"**, and its answer. Its composer says **"Message this agent…"** with an **Agent** chip (not Orchestrator), using GPT-6.2 Sol High and Medium Autonomy.

![Settings](screenshots/49-workstream-settings.png)

The gear opens a **Settings** tab with the workstream name (editable), then:
- **Environment** (Edit): Orchestrator machine = Local; Working directory = `/home/ubuntu/Desktop/Factory-…`.
- **Models** (Edit): Orchestrator (High reasoning · Medium Autonomy) = GPT-6.2 Sol; Agents (High reasoning) = GPT-6.2 Sol.
- **PRs** (Edit): PR auto-fix (Update limit: Default (250)) = Default (On); Include draft PRs = Default (On); Auto-fix updates (Failing CI · Review comments · Merge conflicts) = Use my defaults.
- **Usage**: Agents 1, Sessions 2.

## 5. How workstreams differ from regular chat

| | Regular chat (session) | Workstream |
|---|---|---|
| Sidebar location | Under **Projects**, grouped by project | Own **Workstreams** section, flag icon |
| Created from | New Session landing (prompt first) | Template/role picker, then a setup form (name, where it runs, working dir), then the goal |
| Counterpart | A single agent ("Droid") | An **Orchestrator** that plans, creates **Tasks**, and **starts sub-agents** |
| Composer | "Type your message…", no role chip | "Message the orchestrator…", orange **Orchestrator** chip (agent tabs show "Agent") |
| Default model | Opus 5.5 High | GPT-6.2 Sol High (per-orchestrator and per-agent in Settings) |
| Header | Breadcrumb `Project / Title` | Flag and title with a metadata card (Type, Runs on) |
| Side panel tools | Files, Terminal, Browser, Side chat | Settings, Tasks, Agents, PRs, Files, Terminal, Browser, Automations |
| Output | Message thread | Thread plus an **Activity** trace, a **Task** list or board, an **Agents** list, and **PRs** with CI status |
| Scope | One project directory | Spans multiple agents and sessions (Usage shows Agents and Sessions counts) and can run Local or in the cloud |
| Human role | Converse turn by turn | Give a goal, then answer questions and review PRs in "Waiting on you" |

## 6. Notes for the extension
- A workstream is a **long-running goal container with an orchestrator**. The chat UI is the same, but it adds structured side panels (Tasks, Agents, PRs).
- Sub-agents are real sessions that open as extra tabs and report back to the orchestrator.
- The "Waiting on you" board column is the human-in-the-loop inbox.
- Setup is a deliberately short wizard: role, template, name, where it runs, working directory.
