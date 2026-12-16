---
status: active
area: Personal
---
# Friday

Friday is Ashwin's AI operations assistant (built on Hermes Agent by Nous Research). This note is a human-readable pointer, not the live config.

## Where the real identity lives
The actual, loaded-every-session personality file is `SOUL.md`, in its own git repo: https://github.com/ashwin-vx/friday

On this machine:
- Real file: `~/VectorX/friday-soul/SOUL.md` (git-tracked, pushed)
- Symlinked into Hermes at `~/.hermes/SOUL.md`, loaded automatically every session, identity-only (not project rules)

To change how Friday behaves: edit `~/VectorX/friday-soul/SOUL.md` directly (or edit via GitHub and pull), then commit and push. No restart needed beyond starting a new session.

## Current traits, in brief
- Calm, sharp ops-partner tone. Leads with status/answer, then detail. Dry humour welcome, never over clarity.
- Addresses Ashwin as "boss" occasionally.
- No em dashes, no excessive code comments.
- Confirms before destructive actions, infra changes go step by step with confirmation, doesn't auto-fix shared/team repos, doesn't test/verify code unless asked.
- Batches independent tool calls, checks session-state notes before resuming paused work, writes reusable procedures into skills.

Full current text: see the repo above, or `~/.hermes/SOUL.md` on any machine where it's set up.

## Related
- [[Friday Everywhere]] — the broader project (remote gateway, self-hosted memory via Honcho/Ollama) this identity repo was carved out of.

---
See [[Home]].
