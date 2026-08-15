# Chronicler

**Self-hosted session intelligence for tabletop RPGs.**

Chronicler automatically captures, transcribes, and archives TTRPG sessions — then makes them searchable and queryable through an AI assistant. Built for long-running campaigns where the story is too good to lose.

> Active development. All screenshots show a live production instance running a Pathfinder 2e Kingmaker campaign.

---

## What it does

A session starts. Chronicler picks it up automatically: audio from OBS and Discord, chat from Foundry VTT. When the session ends, a pipeline kicks off overnight — audio gets transcribed with Whisper AI tuned to the campaign's vocabulary, everything lands in a structured database, and the AI assistant wakes up ready to answer questions about what happened.

Chronicler is designed to be local-first. Session data stays on your own hardware — audio, transcripts, and campaign history never leave your network or pass through a public LLM. Sage runs against a local model by default, keeping everything private. A planned feature will allow optionally exposing all or part of session data to a public LLM for those who want it.

---

## Sessions

![Sessions](assets/screenshots/Sessions.png)

The main view: live capture source health (Discord, OBS, Scribe, Tome), active session status, and the full session history table in one place. Chronicler knows when Foundry's world loads, starts the session automatically, and tracks every capture source independently. Every past session is catalogued with participants, duration, campaign, and pipeline status. A collapsible service log shows live output from the Chronicler process.

---

## Primers

![Primers](assets/screenshots/Primers.PNG)

Two separate systems in one tab. The **Transcription Corpus** is a layered word list (System → Setting → Campaign) merged into the Whisper vocabulary before each transcription run. The default corpus ships with 22,000+ pf2e system terms and 3,000+ Golarion setting proper nouns — swap in a different system or setting corpus for other games (DnD 5e, Greyhawk, etc.). Each campaign adds its own layer — PC and NPC names, key locations, faction names — with a static or dynamic update mode. The **Sage Primers** are markdown documents the AI assistant reads for campaign context: one for the campaign as a whole, one per character, and optional setting lore entries.

---

## Settings

![Settings](assets/screenshots/Settings.png)

All capture sources, session behaviour, pipeline scheduling, and campaign configuration in one place. Chronicler watches for the active Foundry world ID and switches campaigns automatically when you start a different game.

---

## Docs

![Docs — Architecture](assets/screenshots/DocsOverviewArchitecture.png)

![Docs — Session Flow](assets/screenshots/DocsOverviewSessionFlow.png)

The full setup guide and technical reference is built into the dashboard itself. The Overview tab renders an interactive architecture diagram — Gaming PC components on the left, Docker host components on the right — with live ACTIVE/PLANNED status badges and a step-by-step session flow view. Other sections cover setup, pipeline scripts, troubleshooting, and agent handoff procedures.

---

## Features

- **Auto session start/stop** — Chronicler detects when Foundry VTT loads a world and starts the session automatically; stops on world unload
- **Campaign auto-switching** — each Foundry world ID maps to a campaign; Chronicler switches context without any manual intervention
- **Multi-source capture** — OBS records session audio; SkaldEmitter (Vencord plugin) tags each voice line by speaker in real time; FLC Scribe streams every dice roll, chat message, and combat action from Foundry
- **Per-speaker attribution** — audio is segmented by speaker before transcription, so the transcript knows who said what
- **OBS mic mute sync** — when you self-mute in Discord, OBS mutes the mic source automatically via SkaldEmitter
- **Layered vocabulary corpus** — Whisper runs with a merged word list built from a system corpus (default: 22,000+ pf2e terms), a setting corpus (default: 3,000+ Golarion proper nouns), and a per-campaign primer of PC/NPC names and locations; swap in any system or setting corpus for other games
- **Post-session pipeline** — five-stage pipeline (Align → Transcribe → Transcript → Distill → Ingest) runs overnight or on demand; each stage is tracked independently and can be re-run
- **Structured archive** — every event (speech, roll, chat, world change) lands in PostgreSQL with pgvector embeddings for semantic search across the full campaign history
- **Sage AI assistant** — MCP server answers plain-language questions about past sessions, grounded in real event data with timestamps and references; GM and player views enforced separately
- **In-dashboard docs** — interactive architecture diagram, session flow walkthrough, setup guide, and troubleshooting all built into the app

---

## Scripts

| Script | Where it runs | What it does |
|--------|--------------|--------------|
| `sink.py` | Docker host | Core Chronicler service — dashboard, event intake, session lifecycle, config |
| `process_session.py` | Gaming PC | Post-session pipeline — Whisper transcription, diarization, event merge, Tome ingest |
| `chronicler_agent.py` | Gaming PC | Windows background agent — polls for pending sessions, triggers pipeline on schedule |
| `merge_primers.py` | Gaming PC | Merges corpus layers (system + setting + campaign) into `corrections.json` before each Whisper run |
| `rip-foundry.py` | Any | Builds the default system corpus from the pf2e Foundry repo (22,000+ entity names); adapt for any Foundry system |
| `rip-wiki.py` | Any | Builds the default setting corpus from PathfinderWiki (3,000+ Golarion proper nouns); adapt for any wiki or setting reference |
| `build.py` | Any | Assembles rip outputs into staged primer files ready to deploy |

---

## System overview

```
Gaming PC                          Home Server (Unraid)
─────────────────────              ─────────────────────────────────────
Skald (Audio)                      Chronicler (sink.py)
  └─ OBS recording         ──────▶   └─ session capture & storage
  └─ SkaldEmitter plugin             
     (Discord voice events)
  └─ Craig bot fork        ──────▶ (per-speaker Discord audio tracks)
     (Docker container)
                                   Tome (FastAPI + PostgreSQL)
Foundry VTT                          └─ session archive & vector store
  └─ FLC Scribe plugin    ──────▶    └─ campaign data
     (chat + world events)
                                   Sage (MCP server)
                                     └─ AI assistant over session history

Windows Agent
  └─ post-session pipeline
       ├─ primer merge (corpus → corrections.json)
       ├─ Whisper transcription (TASMAS)
       └─ Tome ingest
```

---

## Components

| Component | Role |
|-----------|------|
| **Chronicler** | Core service: session lifecycle, capture coordination, dashboard |
| **Skald** | Audio capture subsystem — three modes: OBS-only recording, OBS + SkaldEmitter (Vencord plugin, per-speaker attribution and Discord mic mute sync), or Discord Bot (joins the voice channel and records per-speaker tracks without OBS) |
| **Tome** | Storage layer: PostgreSQL + pgvector for sessions and embeddings |
| **Sage** | MCP-based AI assistant — answers questions about past sessions |
| **Scribe** | Foundry VTT plugin that captures chat logs and game events |
| **Craig bot fork** | Self-hosted Discord bot (Docker container) that joins the voice channel and records each speaker as a separate audio track — used as the Discord Bot mode in Skald |

---

## Status

Active development. Running live on a home Unraid server.

- Session capture and auto-start: **working**
- Whisper transcription with vocabulary corpus: **working**
- Foundry VTT chat log ingest: **working**
- Tome storage and API: **working**
- Dashboard: **working**
- Sage AI assistant: **deployed, testing**
- Post-transcription vocabulary backfeed: **in progress**
