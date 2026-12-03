# Factory Desktop — Landing / New-Session Page (Pass 2)

Part of the Factory UX north-star capture. Window **maximized** (1920x1200), signed in as **Manoj Kolluri**, project `Factory-Test-Project` linked (see [01](01-link-project-and-start-chat.md)). The landing page is what **New Session** (Ctrl+N) shows.

> Automations, Search and More exist in the sidebar but were **not opened** (deferred).

## 1. Overall layout

![Landing, maximized](screenshots/11-landing-maximized.png)

Three regions:
1. **Left sidebar** (about 115 px wide at 1024-px scale, fixed).
2. **Main canvas**: a centred, narrow column with the Factory logo, the heading **"What should we work on?"**, the composer, and the **Local** and project pickers below it.
3. **Top-right**: a single panel-toggle icon. The right panel is empty on the landing page.

The title bar has **File, Edit, View, Window, Help** menus, plus close, minimise and sidebar-toggle buttons at the top-left. For reference, the same window just before **New Session** was clicked:

![Maximized existing session before New Session](screenshots/10-maximized-existing-session.png)

### Sidebar, top to bottom
- **Primary nav:** **New Session** (hover shows the **Ctrl+N** hint), **Automations** (pin icon), **Search** (pin icon), **More** (orange dot). These were not opened.
- **Workstreams** header:
  - `…` opens a one-item menu, **Hide**. I did not click Hide.

![Workstreams section menu](screenshots/20-landing-workstreams-menu.png)

  - `+` creates a workstream.
  - The list shows **+ New Workstream** (the empty state).
- **Projects** header:
  - A filter icon opens the filter menu (see below).
  - A folder-plus icon opens the native **Select Working Directory** dialog (the same one used to add a project):

![Projects add-folder dialog](screenshots/18-landing-projects-add-folder-dialog.png)

  - The list shows the project **`Factory-Test-Proj…`** (a folder icon, name truncated) with its sessions indented underneath. For example, `Say hello in one s…` carries a relative time ("7m").
  - Clicking the project row **collapses/expands** its sessions. It does not change the main view:

![Project row collapse/expand](screenshots/19-landing-project-row-clicked.png)

- **Footer:** avatar and **Manoj Kolluri**, plus a settings gear. I did not open settings.

### Projects filter menu
![Projects filter](screenshots/17-landing-projects-filter.png)

It has a **FILTERS** section: Last activity (30 days), Type (2 selected), Project (All), Computer (All), Status (All), PR (All). Below that are **Group by** (Project), **Sort by** (Recent · Manual) and **Show** (1 selected). The **View** row is currently None, and **+ New Section** sits at the bottom. This shows the sidebar's grouping, sorting and filtering is user-configurable.

## 2. Composer (the main CTA)

- Placeholder: **"Describe a task or ask a question"**.
- Bottom row, left to right:
  - **+** (attach and tools menu)
  - **Medium Autonomy** (with a three-bar icon)
  - Right side: **Opus 5.5 · High** (model and effort), a mic icon, and a send arrow. The send arrow is disabled until text is entered, then turns orange.
- Below the composer are two **context pickers**: **Local ▾** and **`Factory-Test-Project` ▾**.

### "+" menu
![Plus menu](screenshots/16-landing-plus-menu.png)

- **Connectors** (count 1)
- **Skills** (count 24)
- **Spec Mode** (shortcut Shift+Tab)
- **Add files and images**

### Autonomy picker
![Autonomy picker](screenshots/14-landing-autonomy-picker.png)

It opens upward with the header **"Autonomy level"** and a **Learn more** link, then three options (the current one has a check mark):
- **Low Autonomy**: Edit files freely, ask before running commands.
- **Medium Autonomy** (selected): Only ask for commands that can't be undone.
- **High Autonomy**: Run most commands without asking.

### Model picker
![Model picker](screenshots/15-landing-model-picker.png)

It opens upward with a **Search models** field and a settings gear. The sections are:
- **RECENT**: Opus 5.5 (1.6×, selected), Fable 5.2 (3.2×), Gemini 4 Neon (0.84×), GLM-5.3 (0.56×), GPT-6.2 Sol (0.8×), Kimi K3.1 Pro (0.8×), Auto Model (Dynamic).
- **NEW**: Amazon Ergo 1.0 (0.4×).
- **ALL MODELS**: the heading **Droid Core** is followed by Auto Model (Dynamic) and more (scrollable).
- A bottom **Effort** slider (about 5 stops) with the current value **High**.

The numbers are cost multipliers.

### Local picker (execution environment)
![Local picker](screenshots/12-landing-local-picker.png)

- **Local**: "Use this machine's files and tools" (selected)
- **Cloud**: "An environment or Droid Computer"
- **Sharable**: "Teammates can join by link"

### Project picker
![Project picker](screenshots/13-landing-project-picker.png)

A **Search** field lists registered projects (`Factory-Test-Project` with an orange dot for the current one), then **+ Add new project** at the bottom.

## 3. Lists and empty states
- **Workstreams** empty state: a single **+ New Workstream** row.
- **Projects** with no sessions (before chat): the earlier capture showed "No sessions" ([01](screenshots/01-factory-home.png)).
- **Main canvas** has no recent-sessions list. History lives only in the sidebar.
- **Footer of the earlier un-maximized view** showed **"Connect your tools — Bring their context into every session"**. That strip is hidden when the window is maximized.

## 4. Notes for the extension
- The landing page is a minimal "prompt-first" canvas: one input, with **environment (Local/Cloud/Sharable)** and **project** chosen *before* sending.
- Every composer setting (autonomy, model and effort, Spec Mode, attachments) sits in one row with a popover each, and popovers open upward.
- Project binding is explicit and visible on landing. History is a sidebar tree grouped by project, with filter, group and sort controls.
- The display in this VM repaints late. Screenshots taken straight after a click can show the previous state.
