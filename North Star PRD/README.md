# North Star PRD

This folder is the **Factory UX north star** for the Cursor_Factory project.

The product goal is a VS Code extension that uses the **Cursor CLI** backend while matching **Factory app** UX and behavior. Documents, flows, and screenshots captured from the Factory desktop app live here so the extension can be designed and evaluated against Factory as the reference experience.

## Index

| Doc | Covers |
|---|---|
| [01-link-project-and-start-chat.md](01-link-project-and-start-chat.md) | Pass 1: home screen, linking `Factory-Test-Project` (folder picker, trust prompt), first chat. Screenshots 01–09. |
| [02-landing-page.md](02-landing-page.md) | Pass 2: landing/New Session page in detail: sidebar, composer, "+" menu, autonomy, model, Local/Cloud/Sharable and project pickers, project filters. Screenshots 10–20. |
| [03-regular-chat.md](03-regular-chat.md) | Pass 2: regular chat session: header, "…" menu, tool panel (Files/Terminal/Browser/Side chat), follow-up, Spec Mode, project binding. Screenshots 21–28. |
| [04-workstreams.md](04-workstreams.md) | Pass 2: workstream creation, orchestrator, tasks, agents, settings, and how they differ from chat. Screenshots 29–49. |
| [05-multi-agent-orchestration.md](05-multi-agent-orchestration.md) | Pass 3: a real multi-agent run (3 parallel/sequential agents plus a failure/retry follow-up), where agent instructions live, how the orchestrator and agents communicate, tasks board, agent tabs, user controls, `~/.factory` layout, key findings. Screenshots 50–83 (no 56). |

`screenshots/` holds the images embedded in these notes (numbered in capture order).

## Deferred

Not yet explored: **Automations**, **Search**, **More** (sidebar), the workstream-level Automations tab, the account/settings gear, Cloud / Sharable environments, and Connectors / Skills.

Do not treat this as a complete product dump; docs grow incrementally as we exercise Factory flows.
