# Chronicler — Task List

Work is grouped A–E. Items marked ✅ are complete; 🔒 means blocked on a prerequisite.

---

## A — Primers & Campaign Data

- [ ] **A1** Fill in `campaign.md` and PC primer stubs for all 4 campaigns; spot-check each with a live Sage query
- [x] **A2** Primer import — file upload (`.txt` / `.md`) to dashboard Tome tab; optional Ollama restructuring pass that splits raw notes into structured primer sections; covers Google Doc exports and existing notes
- [ ] **A3** Campaign archive/restore — seal inactive campaigns, remove from active views in dashboard and Sage query dropdown

---

## B — Dashboard

- [x] **B1** Pipeline log panel — streams `process_session.py` stdout/stderr to `pipeline_log.json` via the Windows agent; `GET /pipeline-log` in sink.py; collapsible panel in Sessions tab, auto-opens when a run starts
- [ ] **B2** Audio file management — Sessions tab lists and allows deletion of OBS audio files
- [ ] **B3** Tome API health dot + service uptime — probe `TOME_API_URL` on 30 s loop, show uptime counter in status bar
- [ ] **B4** OBS audio fixes
  - Manual: disable Desktop Audio, add Application Audio Capture (Discord process only)
  - Code: SkaldEmitter reads initial mute state from `VoiceStateStore` on `start()` so OBS mic syncs without a toggle
- [ ] **B5** SkaldEmitter: in-session Discord chat capture — `MESSAGE_CREATE` events via FluxDispatcher; opt-in toggle per campaign; channel ID configurable per campaign in `chronicler_config.json`; new `discord_message` event type in sink.py
- [ ] **B6** Between-session Discord archive — continuous capture via Discord bot (not Vencord plugin); dedup by snowflake message ID; images downloaded at capture time (CDN URLs expire); story vs. chatter filtering deferred to Sage RAG at query time. Design before building.

---

## C — Sage AI

- [ ] **C1** Sage access tiers — enforce local Ollama as default; cloud AI opt-in only via config flag; remove `OPENAI_API_KEY` from required environment
- [ ] **C2** LLM distillation agent — Ollama/Qwen reads raw events after ingest and writes structured primer content back to Tome
- [ ] **C3a** Auto-gen pipeline: Session Summary (Narrative + RP Stats, in-world dates) — runs last in the overnight pipeline, scoped to `session_id` via direct event retrieval (not RAG)
- [ ] **C3b** Auto-gen pipeline: Session Summary (Combat + Combat Stats) — same pipeline, separate prompt
- [ ] **C3c** 🔒 Auto-gen pipeline: Obsidian Wiki update — player-facing markdown written to vault. Blocked on: Obsidian installed + `obsidian_vault_path` in `chronicler_config.json` + vault folder structure defined
- [ ] **C4** Post-transcription vocabulary backfeed — Ollama reads transcripts, proposes proper noun additions to Whisper vocabulary list
- [ ] **C5** PC primer generation via Sage — player submits character info through a dashboard form; Sage/Ollama generates a structured primer locally and saves it to Tome
- [ ] **C6** Campaign primer prompt export — generates a ready-to-paste prompt template for use with Claude.ai or ChatGPT against published adventure path content (public material only); resulting primer imported back into Tome. This is the only sanctioned cloud AI path.

---

## D — Infrastructure & Setup

- [ ] **D1** Document all hardcoded path dependencies in `process_session.py` and `chronicler_agent.py` (TowerVAC hostname, NVIDIA UUID, SMB mount path, etc.)
- [ ] **D2** 🔒 Externalize hardcoded values into `chronicler_config.json`. Blocked on D1.
- [ ] **D3** Windows setup script (`setup-windows.ps1`) — one-time setup for a new Chronicler install
  - [ ] **D3a** Z: drive persistent mapping (`net use /persistent:yes`)
  - [ ] **D3b** `netsh portproxy` — `127.0.0.1:9876` → Docker host (required for SkaldEmitter)
  - [ ] **D3c** ChroniclerAgent startup shortcut (`pythonw.exe` → Startup folder)
  - [ ] **D3d** SSH known_hosts check — verify passwordless SSH to Docker host before first pipeline run
  - [ ] **D3e** 🔒 Machine-specific values (NVIDIA UUID, hostnames, paths). Blocked on D2.
- [ ] **D4** Dev script: `build-skald.ps1` — `pnpm build` + copy `renderer.js` to Vencord dist (dev workflow only)

---

## E — End of Project

- [ ] **E1** Final audit — confirm all config values are in `chronicler_config.json`, no orphan hardcodes remain, `SETUP.md` reflects actual working state
