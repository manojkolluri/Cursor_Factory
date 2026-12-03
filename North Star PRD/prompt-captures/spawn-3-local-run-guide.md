# SpawnAgent: Local run guide

- taskId: `TASK-3`

## Prompt

Workstream: PulseBoard Build. Repo: /home/ubuntu/Desktop/Extension-Test-Repo on cursor, shared with other agents; follow AGENTS.md. Build an offline-friendly static kanban (no install, dependencies, CDN, backend, or external calls). No commit, push, or unrelated edits. Do your assignment directly; do not delegate or ask the user questions.
Shared HTML/JS/CSS contract:
- Load styles.css and app.js locally; use a classic script with defer.
- Add form #add-card-form, labeled required text input #card-title (maxlength 120), native submit button. Add places a card in To Do; moves use per-card native buttons (one for each other destination), and Delete uses a native button.
- Board .board contains .column sections for To Do, Doing, Done in that order. Use ul.card-list with IDs #todo-list, #doing-list, #done-list mapped to state keys todo, doing, done. The HTML owns adjacent empty messages (.empty-state) with IDs #todo-empty, #doing-empty, #done-empty; JS toggles their hidden property.
- Each rendered card is li.card with .card-title and .card-actions; movement buttons .move-card and deletion button .delete-card, type=button. Static label for input, unique column heading IDs as needed. HTML provides empty live region #board-status.status (role=status, polite and atomic) for JS feedback. Keep feedback accessible; style focus and ensure hidden messages remain hidden.
- Start on an empty board. Use storage key pulseboard.board.v1; prefer clear focus behavior after add/move/delete, safe text rendering and clear feedback if storage is unavailable. Keep any other selectors owned by one agent only.
Only touch your assigned repo files. The review agent will take over when all three assignments are done. Publish your assigned deliverable to this workstream's Shared File Space; documents use droid space doc write 2c08bbdd-9ba6-4102-bb12-b3cc3d16fc96 <path> --file <absolute-file>. Zip files not suitable as standalone shared documents. Report when done or blocked, listing repo and shared document paths, and any checks actually run. Leave task completion to the orchestrator after review.

Your assignment: Edit only README.md. Give the exact python3 -m http.server 8765 --bind 127.0.0.1 command from the repo root and link to http://127.0.0.1:8765/. Add a short smoke checklist for keyboard add, moves, refresh retention, delete and refresh. Explain local browser storage and origin without jargon. Publish deliverables/README.md.
