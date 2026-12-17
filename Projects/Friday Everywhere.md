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
4. Reminders and proactive push notifications via messaging (Telegram preferred if WhatsApp setup proves difficult; WhatsApp still first choice): both explicit ("remind me about X at 3pm", via the `cronjob` tool) and proactive/autonomous (Friday noticing things worth surfacing unprompted, e.g. a stalled project or upcoming deadline, and pinging without being asked).
5. Later addition: voice, both understanding (STT) and response (TTS), for the messaging channel in #4.

## Hard constraint: AU data residency
Gateway host, inference host, and memory store must all be Australia-hosted. This ruled out several otherwise-obvious options (see below).

## Decisions made so far
- **Hardware placement decided (2026-12-17 or so):** homelab has 3 Windows machines.
  - Machine 1 (i7/16GB/RTX 4050, laptop) — stays Windows. Office + light CapCut editing. No build needed.
  - Machine 2 (i9-12900H/32GB/RTX 3080 Ti 16GB, laptop) — deferred. Will wipe to Linux later as overflow/second node once Machine 3 is proven.
  - **Machine 3 (i9-9900KF/32GB/RTX 3080 Ti 12GB, desktop) — THE BUILD.** Wipe to Omarchy (same Hyprland/Arch setup as this machine, for consistency). Becomes the 24/7 host for: Hermes gateway (always-on, reachable from any device), Honcho memory server, Ollama. Desktop form factor chosen deliberately over the laptops for 24/7 reliability (no battery/sleep/thermal issues under sustained load). **Headless server only, no gaming on this machine** (GPU contention with Ollama inference, don't want game sessions/reboots dropping the always-on gateway). Steam/gaming happens on Machine 1 (Windows, native Steam) or Machine 2 once wiped (Proton/Linux, stronger GPU for gaming at 16GB VRAM).
  - Status as of last check: user backing up Machine 3 before wipe. Physically accessible, walking through USB-installer steps live.
- Memory: self-hosted **Honcho** (Docker Compose + Postgres/pgvector + Redis), **Ollama** local LLM (qwen2.5:7b-instruct) — now targeted at Machine 3 (the new desktop host) instead of this laptop.
- Two repos planned:
  - `friday-mem` — the Honcho/Ollama server stack, lives only on the host machine, under **ash-vectorx**.
  - Identity repo — **DONE** (2026-12-16): [[Friday]] / https://github.com/ashwin-vx/friday, under **ashwin-vx**. Contains `SOUL.md`, symlinked into `~/.hermes/SOUL.md` on this machine. Skills/config beyond SOUL.md not yet added — still just the identity file.
- Planned `/model` switcher: Claude default, "private" mode = local Ollama, same personality either way. Private mode disables web/browser/x_search/image_gen/video_gen.
- Messaging platform choice: WhatsApp preferred, **Telegram as the fallback if WhatsApp's setup proves too difficult** (Telegram is generally the simpler Hermes integration, bot-token based vs WhatsApp's more involved Business API/session setup). Decision deferred until actually attempting the WhatsApp connection on Machine 3 — try WhatsApp first, fall back to Telegram if it's a slog.
- WhatsApp (or Telegram, see above) = another Hermes gateway client, needs an always-on host (Machine 3 solves this). **This is now also the delivery channel for reminders/push notifications** — cron jobs need `deliver` set to a gateway-connected platform to actually reach the user; cron jobs run from a plain CLI session are local-only and won't deliver anywhere without this.
- Claude.ai project import deferred until Honcho is live (then import targeted: ISO compliance, AskGenie2, book — not a full dump).
- Architecture note: once Machine 3 is live, this laptop (and Machine 1/2) become thin clients connecting to it as a remote gateway (Settings → Gateways → Remote gateway) rather than running Hermes in-process. Conversation history/memory/sessions move to Machine 3. If Machine 3 is down, Friday is unreachable from anywhere — tradeoff of centralizing for cross-device continuity.
- Reminders/proactive notifications design (2026-12-18): explicit reminders use the `cronjob` tool (duration/`"every monday 9am"`/5-field cron/ISO timestamp schedules), delivered to WhatsApp/Telegram once Machine 3's gateway has the platform connected. Proactive/autonomous surfacing (Friday noticing something worth flagging without being asked) needs a scheduled job that reviews state (open project notes, overdue "to resume" items, etc.) and only messages when something's actually worth surfacing — not built yet, design TBD once the gateway + messaging connection exist to test against.
- Voice (2026-12-18, later phase, not blocking the initial build): STT (voice-to-text, user speaking to Friday) + TTS (text-to-voice, Friday responding in voice) on top of whichever messaging platform is connected. Hermes supports both natively — `stt.provider` (local faster-whisper is free/no API key) and `tts.provider` (Edge TTS is free/no API key) in config.yaml. Sequencing: get text-based WhatsApp/Telegram working first, add voice once that's stable.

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
- All of the above is still on THIS laptop — none of it has moved to Machine 3 yet, Machine 3 isn't wiped/installed yet.

## To resume
1. Confirm Machine 3 backup complete (in progress as of last check).
2. Wipe Machine 3, install Omarchy (user physically present, walk through USB-installer steps live).
3. Once Omarchy's up on Machine 3: fix git identity for `~/VectorX/friday-mem` (there, not this laptop), install Ollama, write docker-compose.yml / Honcho config / README, create the GitHub repo under ash-vectorx, push.
4. Set up Hermes gateway on Machine 3, register it as a remote gateway from this laptop/other devices.
5. Connect WhatsApp to the Machine 3 gateway, fall back to Telegram if WhatsApp setup is too difficult (needed for reminder/notification delivery — see messaging platform note above).
6. Build the proactive/autonomous notification logic (design TBD, see above).
7. Later: add voice (STT + TTS) on top of the working messaging channel, once text-based reminders/notifications are stable.

---
Migrated from ~/.hermes/notes/friday_everywhere_session_state.md. See [[Home]].
