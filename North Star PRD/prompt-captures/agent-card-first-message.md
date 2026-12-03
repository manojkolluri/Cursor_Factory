<system-reminder>
# The commands below ran once at session start to capture the workspace state. Don't repeat them unless you think the directory or git state has changed.

% ls
AGENTS.md
README.md

% git status --short --branch
## master

% git log --oneline -5
0d43394 chore: seed AGENTS.md for PulseBoard local app

% git show-ref --verify --quiet refs/heads/master && echo "Default branch is master"
Default branch is master
</system-reminder>