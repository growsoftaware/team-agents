# Team Task Log

- task_id: fix-tmux-agent-workflow
- started_at: 2026-06-20T01:31:06-03:00
- ended_at: 2026-06-20T01:32:36-03:00
- status: completed
- lead_agent: team-lead
- lead_agent_id: 0
- selected_agent: team-lead
- selected_agent_id: 0
- selected_model: openai/gpt-5.5-fast
- requested_agent: n/a
- requested_model: n/a
- override_reason: n/a
- worktree: /home/ndr/learn/image-gen
- branch: master

## Input

User clarified that opening all agents as tmux windows is not the desired workflow. The expectation is that the team-lead makes the calls/delegates, not that the user manually goes to each open agent and assigns work.

## Decision

Execute directly as team-lead because this is a tooling/workflow adjustment. Use `openai/gpt-5.5-fast` category because it is a bounded script/documentation change. Change default tmux behavior to open only the lead session, with optional profiles and on-demand agent windows.

## Output

Updated `scripts/opencode-team` so the default profile opens only `lead` (`team-lead`). Added optional profiles and on-demand agent windows:

- `scripts/opencode-team start` or `start lead`: lead only.
- `scripts/opencode-team start core`: lead + product + scrum + tech.
- `scripts/opencode-team start workers`: lead + frontend + backend + qa.
- `scripts/opencode-team start full`: all agents.
- `scripts/opencode-team open <agent-or-window>`: opens one agent window on demand, creating lead first if needed.

Updated `README.md` to document that agents should not all sit open waiting for manual input; the intended flow is user -> `team-lead` -> delegation/on-demand agents.

Important: the existing live `img-gen-team` session still has 10 windows because it was created before this change. It was not killed or restarted to avoid disrupting the user's current session.

## Evidence

- `scripts/opencode-team status` before change showed the default session had 10 tmux windows: lead, product, scrum, tech, ux, platform, domain, frontend, backend, qa.
- `bash -n scripts/opencode-team`: no syntax errors.
- `OPENCODE_TEAM_SESSION=img-gen-team-profile-test scripts/opencode-team --dry-run --no-attach start`: printed only the `lead` window for default profile.
- `OPENCODE_TEAM_SESSION=img-gen-team-profile-test scripts/opencode-team --dry-run --no-attach start core`: printed `lead`, `product`, `scrum`, `tech`.
- `OPENCODE_TEAM_SESSION=img-gen-team-profile-test scripts/opencode-team --dry-run --no-attach start full`: printed all 10 agent windows.
- `OPENCODE_TEAM_SESSION=img-gen-team-profile-test scripts/opencode-team --dry-run --no-attach open frontend`: printed creation of lead plus on-demand `frontend` window.
- `OPENCODE_TEAM_SESSION=img-gen-team-profile-real-test scripts/opencode-team --no-attach start && OPENCODE_TEAM_SESSION=img-gen-team-profile-real-test scripts/opencode-team --no-attach open frontend && OPENCODE_TEAM_SESSION=img-gen-team-profile-real-test scripts/opencode-team status && OPENCODE_TEAM_SESSION=img-gen-team-profile-real-test scripts/opencode-team kill`: created temporary session with `lead`, opened `frontend`, listed both windows, and killed the temp session.
- `README.md` grep confirmed documentation for on-demand workflow and profiles.
- `scripts/opencode-team status` after change confirmed the existing live `img-gen-team` session still has 10 windows and was left untouched.
- Completion timestamp from `date --iso-8601=seconds`: `2026-06-20T01:32:36-03:00`.
