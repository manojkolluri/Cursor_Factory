# North Star PRD

This folder is the **Factory UX north star** for the Cursor_Factory project.

The product goal is a VS Code extension that uses the **Cursor CLI** backend while matching **Factory app** UX and behavior. Documents, flows, and screenshots captured from the Factory desktop app live here so the extension can be designed and evaluated against Factory as the reference experience.

**Preference:** always maximize the Factory window before exploring or documenting.

## Index

| Doc | Covers |
|---|---|
| [01-link-project-and-start-chat.md](01-link-project-and-start-chat.md) | Pass 1: home screen, linking `Factory-Test-Project`, first chat. Screenshots 01–09. |
| [02-landing-page.md](02-landing-page.md) | Pass 2: landing/New Session detail. Screenshots 10–20. |
| [03-regular-chat.md](03-regular-chat.md) | Pass 2: regular chat controls. Screenshots 21–28. |
| [04-workstreams.md](04-workstreams.md) | Pass 2: workstream create/open vs chat. Screenshots 29–49. |
| [05-multi-agent-orchestration.md](05-multi-agent-orchestration.md) | Pass 3: multi-agent run, instruction layers, SpawnAgent/SendMessage, `~/.factory`. Screenshots 50–83. |
| [06-research-factory-local-docs.md](06-research-factory-local-docs.md) | Pass 4: research note from official Factory local/workstream docs. |
| [07-pulseboard-e2e-build.md](07-pulseboard-e2e-build.md) | Pass 4: end-to-end PulseBoard app build via Local workstream. Screenshots 84+. |
| [08-local-workflow-catalog.md](08-local-workflow-catalog.md) | Pass 4: catalog of local workflow types (chat, Spec, side chat, /migrate, workstream, Search, Automations, More, Settings). |
| [09-prompt-capture-and-comms-analysis.md](09-prompt-capture-and-comms-analysis.md) | Pass 4: captured orchestrator/agent prompts + comms analysis (`prompt-captures/`). |
| [10-what-makes-factory-powerful.md](10-what-makes-factory-powerful.md) | Pass 4: analysis — Factory vs regular agent harnesses. |
| [11-local-feature-atlas.md](11-local-feature-atlas.md) | Pass 4: atlas of local features exercised + honest backlog. |

Supporting:

- `screenshots/` — embedded images (01–171 range; some numbers skipped)
- `prompt-captures/` — SpawnAgent/SendMessage JSON + markdown exports from PulseBoard Build

## Local test projects (helper VM)

- `/home/ubuntu/Desktop/Factory-Test-Project` — early UX + notes demos
- `/home/ubuntu/Desktop/Extension-Test-Repo` — **PulseBoard** static kanban (`index.html`, `styles.css`, `app.js`); run: `python3 -m http.server 8765 --bind 127.0.0.1`

## Deferred / external

Cloud Environments, Sharable, Connectors, GitHub Code Review inbox, running SaaS-backed Automations, multiplayer/agent-profile workstreams.
