# Factory Desktop UX — Link a Project and Start a Chat (North-Star Capture)

This is a Factory UX north-star capture for the VS Code extension. It records the exact flow in Factory desktop (v1.25.0, Linux, signed in as **Manoj Kolluri**) for linking a local folder as the working project and starting a trivial chat. Scope stops once the folder is linked and the first chat has replied.

- Project folder: `/home/ubuntu/Desktop/Factory-Test-Project`
- Prompt sent: `Say hello in one sentence.`

## 1. Home / new-session screen

![Factory home](screenshots/01-factory-home.png)

- Window menu bar: **File, Edit, View, Window, Help**. Top-left window controls (close, minimise, sidebar toggle).
- Left sidebar: **New Session**, **Automations**, **Search**, **More** (orange dot = unseen item); **Workstreams** (`…` and `+` icons) with **New Workstream**; **Projects** (filter and add-folder icons) showing **"No sessions"**. Footer: user avatar and name **Manoj Kolluri** plus a settings gear.
- Centre: Factory logo and heading **"What should we work on?"**.
- Composer: placeholder **"Describe a task or ask a question"**; `+` (attach), **Medium Autonomy** (autonomy picker), **Opus 5.5 · High** (model and reasoning level), a small icon button, and a send button (disabled while empty).
- Below the composer are two pickers: **Local** (execution environment) and the project picker, which defaults to **`ubuntu`** (the home folder).
- Footer strip: **"Connect your tools — Bring their context into every session"** with integration icons.

## 2. Open the project picker

![Project picker dropdown](screenshots/02-open-or-link-project.png)

Clicking the **`ubuntu ▾`** picker opens a popover with a **Search** field, the empty-state text **"Nothing matches your search"** (no projects are registered yet), and a footer action **"+ Add new project"**.

## 3. "Add new project" opens a native file chooser

![Select Working Directory dialog](screenshots/03-select-working-directory-dialog.png)

Clicking **+ Add new project** opens a native GTK dialog titled **"Select Working Directory"**.
- Sidebar: Recent, Home, Desktop, agent, Other Locations.
- It opens at Home (`ubuntu`) and lists `Desktop` and `go`.
- Buttons: **Select Folder** (a filter dropdown), **Cancel**, **Open**.

## 4. Enter the path directly

![Path typed in the dialog](screenshots/04-path-entered.png)

Pressing **Ctrl+L** turns the breadcrumb into a location text field. Typing `/home/ubuntu/Desktop/Factory-Test-Project` autocompletes with a trailing `/`. I removed the slash and clicked **Open**.

## 5. "Trust this folder?" prompt

![Trust this folder prompt](screenshots/05-trust-folder-prompt.png)

After **Open**, the main window dims behind a modal, **"Trust this folder?"**:
- It shows the monospace path `/home/ubuntu/Desktop/Factory-Test-Project`.
- Its text reads: *"Droid may read, write, or execute files in this folder and load project configuration defined here, including hooks and MCP servers. Only proceed if you trust this folder."*
- Buttons: **Don't trust** (secondary), **Trust folder** (primary, orange), plus a close **×**.

I clicked **Trust folder**.

## 6. Project linked

![Project linked](screenshots/06-project-linked.png)

- The project picker now reads **`Factory-Test-Project ▾`** instead of `ubuntu`.
- The composer, **Local**, and the autonomy and model controls are unchanged (**Medium Autonomy**, **Opus 5.5 High**).
- The sidebar **Projects** list still says "No sessions" because no session exists yet.

## 7. Type the prompt

![Prompt typed](screenshots/07-prompt-typed.png)

Clicked into the composer and typed `Say hello in one sentence.` The send button turns **orange (enabled)**.

## 8. Send — session created and streaming

![Chat streaming](screenshots/08-chat-streaming.png)

Pressing **Enter** sends the message, and the view switches to a session view:
- Breadcrumb header: **`Factory-Test-Project / Say hello in one sentence.`** (with a `…` menu). The session name is auto-derived from the first prompt.
- The sidebar **Projects** now shows a **`Factory-Test-Proj…`** project row with the session **"Say hello in one s…"** under it, plus a running indicator.
- The user message appears in a bordered block, followed by a muted **"Streaming"** status.
- The composer moves to the bottom with the placeholder **"Send follow-up · Ctrl+Enter to queue for later"**. The send button becomes a **stop (■)** button. **Medium Autonomy** and **Opus 5.5 High** remain visible.

## 9. Chat started — response complete

![Chat reply](screenshots/09-chat-started.png)

- The assistant replied: **"Hello, I'm Droid, and I'm ready to help with your project."** Droid is Factory's agent.
- The composer placeholder returns to **"Type your message…"**, and the send button is disabled again.
- A **share/export icon** appears in the top-right of the header.
- The sidebar session row shows a relative time label ("now") in place of the spinner.

## Notes for the extension

- Project linking is a **working-directory picker**: a popover (search, existing projects, "Add new project"), then a native folder chooser, then a **trust gate**. Trust is explicit and carries a clear warning about hooks and MCP servers.
- The picker label is the folder basename, and sessions are grouped under the project in the sidebar.
- The session title is auto-named from the first prompt.
- The composer always exposes **autonomy level** and **model and reasoning level** inline, and the same slot becomes the stop button while streaming.
- The UI repaint lagged slightly behind actions in the VM. Screenshots taken right after an action sometimes showed the previous state.

## Out of scope for this pass

Automations, Workstreams, Search, More, the Connect-your-tools integrations, changing the model or autonomy level, the Local vs. remote/cloud environment picker, session actions (`…` menu, share), file edits and tool calls, and settings.
