---
status: active
area: Personal
---
# Friday Everywhere

Personal project. Hard requirement: zero crossover with CulturalPulse — no shared AWS accounts, billing, or infra (not the CulturalPulse AWS org, not their Qdrant instance). Entirely separate accounts/credentials.

## Goal
1. Make Friday reachable from anywhere (not just this Omarchy desktop) via an always-on Hermes gateway on cloud infra, with the desktop app and other devices connecting as a registered remote gateway.
2. Eventually run inference on own infrastructure via Ollama/an open model, separate from the gateway host.
3. Add a self-hosted "learning" memory store (long-term + short-term recall) — semantic, not just flat MEMORY.md/USER.md files.

## Hard constraint: AU data residency
Gateway host, inference host, and memory store must all be Australia-hosted. This ruled out several otherwise-obvious options (see below).

## Decisions made so far
- Memory: self-hosted **Honcho** (Docker Compose + Postgres/pgvector + Redis), **Ollama** local LLM (qwen2.5:7b-instruct) — both on this laptop (RTX 5080, 16GB) for now, maybe migrate to the 4050 box later.
- Two repos planned:
  - `friday-mem` — the Honcho/Ollama server stack, lives only on the host machine, under **ash-vectorx**.
  - Identity repo — **DONE** (2026-12-16): [[Friday]] / https://github.com/ashwin-vx/friday, under **ashwin-vx**. Contains `SOUL.md`, symlinked into `~/.hermes/SOUL.md` on this machine. Skills/config beyond SOUL.md not yet added — still just the identity file.
- Planned `/model` switcher: Claude default, "private" mode = local Ollama, same personality either way. Private mode disables web/browser/x_search/image_gen/video_gen.
- WhatsApp = another Hermes gateway client, needs an always-on host.
- Claude.ai project import deferred until Honcho is live (then import targeted: ISO compliance, AskGenie2, book — not a full dump).

## Gateway hosting research (AU options)
- **Vultr** — Sydney region, ~US$20/mo for 2 vCPU/4GB (vc2-2c-4gb). Best community-guide support.
- **Linode (Akamai)** — both Sydney (`ap-southeast`) and Melbourne (`au-mel`) regions.
- **Hostinger — RULED OUT.** No real AU datacenter, only a Sydney CDN edge node.
- Hermes supports remote gateways natively: Settings → Gateways → "Remote gateway," HTTP(S)/LAN/Tailscale/internet, session token or OAuth. Multiple gateways can stay connected simultaneously.

## Cloud memory research — AU residency is the blocker
Checked RetainDB, Honcho, Mem0 (Supermemory/OpenViking/Holographic not checked in depth). None publish AU-specific residency as a standard option — Mem0 only offers region control on custom/enterprise on-prem plans. **Conclusion: self-hosting is the only realistic path**, hence the Honcho decision above.

## Current state on disk (as of last check)
- `~/VectorX/friday-mem` exists but is an empty `git init` — no docker-compose.yml, no README, nothing committed, git identity not yet set to vectorx.com.au.
- No GitHub remote URL yet.
- Ollama not installed.
- Docker installed and healthy (v29.7.2).

## To resume
1. Fix git identity for `~/VectorX/friday-mem`.
2. Install Ollama locally.
3. Write docker-compose.yml / Honcho config / README, create the GitHub repo under ash-vectorx, push.

---
Migrated from ~/.hermes/notes/friday_everywhere_session_state.md. See [[Home]].
