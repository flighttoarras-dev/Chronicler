# Chronicler

**Self-hosted session intelligence for tabletop RPGs.**

Chronicler captures, transcribes, and archives TTRPG sessions automatically — then makes them searchable and queryable through a local AI assistant. Built for long-running campaigns where the story is too good to lose.

> Active development against a live instance running four concurrent Pathfinder 2e campaigns.

---

## What it does

A session starts and Chronicler picks it up on its own: per-speaker audio from Discord, a backup recording from OBS, chat and dice from Foundry VTT. When the session ends, an overnight pipeline transcribes the audio with speech recognition tuned to the campaign's vocabulary, merges everything onto one timeline, and files it in a searchable database. By morning the assistant can answer questions about what happened.

**Local-first, and meant literally.** Audio, transcripts and campaign history stay on your own hardware. The assistant runs against a local model by default; nothing is sent to a public LLM unless you explicitly choose to.

---

## How capture works

Three sources, captured independently, so no single failure loses a session.

**Per-speaker voice.** A Discord client plugin taps each participant's audio stream separately, giving one file per person rather than one mixed recording. Speaker attribution then needs no guesswork — the transcript knows who spoke because the audio was already separated. Proven over a 3.6-hour session with six speakers and zero contested segments.

**A backup recording.** OBS records in parallel, mic-only when per-speaker capture is active. It catches the one voice Discord never returns to a plugin: your own.

**Chat and dice.** A Foundry VTT module streams chat messages, attack rolls, damage, saves, spells and combat events as structured data — so the record carries what was actually rolled, not just what people said about it.

Silence is stripped before transcription. A typical session is mostly quiet, and removing it cuts both processing time and the hallucinations that long silences provoke.

---

## The pipeline

Everything after "session ended" runs unattended overnight.

1. **Align** — voice activity from the capture plugin is matched to the recording's timeline
2. **Transcribe** — speech recognition on a local GPU, with the campaign's own vocabulary loaded
3. **Correct** — proper nouns repaired against a layered corpus
4. **Merge** — voice, chat and dice interleaved into one chronological record
5. **Ingest** — every utterance and event stored with timestamps and vector-indexed for search
6. **Back up** — the database dumped nightly, and the restore verified by actually performing it

Each stage is idempotent, so a failed run can be repeated without duplicating anything.

---

## Transcription quality

Session audio is a hard case: overlapping speakers, invented proper nouns, hours of near-silence, and table talk mixed with in-character dialogue.

**A layered vocabulary** feeds the recogniser terms it would otherwise mangle — a system layer, a setting layer, and a campaign layer. The defaults ship with 22,000+ Pathfinder 2e system terms and 3,000+ Golarion setting names, and the layers can be swapped for a different game. Each campaign adds its own: the party's names, the places they have been, the factions they have annoyed.

**A spoiler rule governs the campaign layer.** A name enters a group's vocabulary when that group encounters it, never because another group did.

**Hallucination filtering** removes the repetition loops speech recognition produces on quiet passages. Each segment is judged on its own text, and the thresholds come from measurement — a person repeating themselves at the table is not a hallucination, and losing real speech costs far more than keeping a stray line.

---

## Sage — the assistant

Sage answers questions about the campaign from the sessions themselves, running against a local model.

It reads **primers** — markdown you write for campaign context, one per character, plus setting notes — and an **identity record** that tells it who is a person and who is a character. That distinction matters more than it sounds: without it, a summary will cheerfully narrate a player's screen name as though it were a character who acted in the story.

Identity is tracked by stable account identifier rather than display name, because display names change. When one does, Chronicler proposes the change for review rather than silently splitting one person in two, and keeps the former name as an alias so older sessions stay connected. Roles are recorded per campaign — the same person runs one table and plays a character at another.

**Recaps are built by reading the whole session in passes**, not by retrieving a handful of excerpts. A three-hour session is far larger than any current model's context window, so summarising one is a different job from answering a question about it, and Chronicler treats them differently.

---

## Design principles

**Silence is the failure mode.** Nearly every expensive bug in this project looked fine: a correctly-sized file with nothing in it, a check that passed while nothing was recording, a chat log from another table that merged into a perfectly plausible transcript. Chronicler is built to make wrongness announce itself — assertions that fail loudly, a drift report comparing what is deployed against what is committed, and tests written from the bug that motivated them.

**Nothing is applied without confirmation.** Where Chronicler infers something about people or campaigns, it proposes and waits. A wrong guess propagates silently and looks exactly like a fact.

**Unknown is written down as unknown.** An empty field invites a language model to invent an answer. Chronicler fills gaps with the word instead of leaving them blank.

**The source can outlive the recording.** Audio is deleted once ingested *and backed up*, never merely once ingested — for those sessions the database is the only remaining copy, and a backup that has never been restored is not a backup.

---

## Requirements

- A machine to record on — the one you already play on is fine
- A GPU for transcription and local inference. Developed against a 12 GB card, which is the target rather than the minimum ambition; larger cards allow bigger models and longer context
- Docker for the services
- Foundry VTT, for chat and dice capture
- Discord, for voice

Everything runs on a single machine if that is what you have. A separate server is supported, not required.

---

## Status

Working and in weekly use: automatic session detection and capture, per-speaker transcription, the full overnight pipeline, campaign-scoped storage and search, nightly verified backups, and the dashboard that drives all of it.

In progress: making the assistant genuinely useful — currently a measurement problem more than a building one.

See [TASKS.md](TASKS.md) for the roadmap.

---

## License

See [LICENSE](LICENSE).
