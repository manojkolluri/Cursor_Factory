# Factory Desktop — Regular Chat Session (Pass 2)

Factory UX north-star capture, window maximized, signed in as Manoj Kolluri. Session: **"Say hello in one sentence."** in project `Factory-Test-Project` (created in [01](01-link-project-and-start-chat.md)). Automations, Search and More were not touched.

## 1. Opening an existing session

![Existing session](screenshots/21-chat-existing-session.png)

Clicking the session under the project in the sidebar opens it. The row is highlighted and shows a relative time.
- **Header breadcrumb:** folder icon, then `Factory-Test-Project` (the project binding), `/`, then the **session title**, then a **`…`** menu. At the right are a **share/export** icon and a **panel toggle**.
- **Transcript** is a centred column:
  - User messages are in a bordered card.
  - Assistant replies are plain text with no card or avatar. Inline code uses a boxed monospace style.
- **Composer** is pinned to the bottom with the placeholder **"Type your message…"**. Its controls are the same as the landing page's: **+**, **Medium Autonomy**, **Opus 5.5 High**, mic and send. See [02-landing-page.md](02-landing-page.md).
- There is no environment or project picker here. The project is fixed by the session.

## 2. Session "…" menu

![Title menu](screenshots/22-chat-title-menu.png)

Items:
- Share
- Copy view-only link
- Pin
- Rename
- Archive
- Open Machine Terminal
- Copy Working Directory
- Copy Session ID
- Copy Session Link
- Copy as Markdown

I did not click any of these.

## 3. Right-hand tools panel

![Right panel](screenshots/23-chat-right-panel.png)

The top-right panel toggle opens a split view with a blank panel tab bar and a **+** to add tabs. The empty state is **Tools**:
- **Files** (Ctrl P)
- **Terminal** (Ctrl J)
- **Browser** (Shift Ctrl B)
- **Side chat** (Alt Ctrl S)

Below that is **Recent**: "Files, links, and pull requests from this session show up here." Panel icons also let you expand it full-width.

### Files tool
![Files tool](screenshots/24-chat-files-tool.png)

A **Files** tab opens showing the project root (`Factory-Test-Project`) with a file tree on the right (`README.md`). The panel has a search box, an **Open** split button with a VS Code icon (open in an external editor), and a settings gear. The left area shows **"Open file — Select a file from the workspace tree"**. This confirms the session is bound to `/home/ubuntu/Desktop/Factory-Test-Project`.

## 4. Follow-up message

![Follow-up typed](screenshots/25-chat-followup-typed.png)

Typed `List the files in this project in one line.` The send arrow turns **orange**.

![Follow-up answered](screenshots/26-chat-followup-running.png)

The reply came back within seconds: **"The project contains one file: `README.md`."**, with `README.md` in inline code. In this simple case no tool-call card was shown. The sidebar row's time changed to "now", and the composer returned to its idle placeholder.

![Follow-up done](screenshots/27-chat-followup-done.png)

(Captured a few seconds later, with the same final state.) Messages stack top to bottom in one continuous thread. A running turn shows a **stop (■)** button and the placeholder **"Send follow-up · Ctrl+Enter to queue for later"** (see [01](01-link-project-and-start-chat.md)).

## 5. Modes: Spec Mode

![Spec mode](screenshots/28-chat-spec-mode.png)

With the composer focused, **Shift+Tab** (the shortcut shown in the "+" menu) adds a **Spec** chip beside Medium Autonomy, separated by a thin divider. The send arrow is disabled while empty. I pressed Shift+Tab again to switch it back off. I did not send anything in Spec Mode.

## 6. Summary of the chat model
- A chat is **one agent thread** ("session") bound to **one project directory** and **one execution environment** (Local here).
- The model, effort and autonomy are chosen per message through the composer.
- Sessions live in the sidebar under their project. A session can be shared, pinned, renamed, archived, or have its working directory, ID or link copied.
- The right panel is a per-session tool dock: Files, Terminal, Browser, Side chat.
- Compare with workstreams: [04-workstreams.md](04-workstreams.md).
