# Chronicler — Roadmap

Versions widen who the system serves: the person running it, then their players, then anything beyond the home network. Work sharing an audience shares a threat model, so it ships together.

Deliberately slow. Most work is a patch; minor versions are rare by design, so **1.0** still means something when it arrives.

**1.0 = Chronicler runs a session end to end, unattended, on a machine set up from the documentation alone** — no hardcoded paths, no manual pipeline steps, no undocumented patches.

---

## Done

Capture and pipeline are working and in weekly use.

- **Per-speaker voice capture** — one audio stream per participant, so attribution needs no guesswork. Verified across a 3.6-hour session with six speakers and no contested segments
- **Automatic session detection** — starts and stops with the virtual tabletop, with grace periods and an inactivity watchdog for the times it does not stop cleanly
- **The overnight pipeline** — align, transcribe, correct, merge, ingest; unattended and re-runnable
- **Silence stripping** — cuts processing time and the hallucinations that long silences cause
- **Layered transcription vocabulary** — system, setting and campaign, with a spoiler rule on the campaign layer
- **Hallucination filtering** — judged per segment, thresholds measured rather than guessed
- **Campaign-scoped storage** — every event tagged, with name matching that cannot cross between campaigns
- **Nightly backups with a verified restore** — the dump is restored into a scratch database and compared row by row
- **Identity tracking** — people by stable account id rather than display name, with rename detection, aliases, and per-campaign roles
- **A dashboard for all of it** — capture health, session history, pipeline control, primers, settings
- **A drift report** — compares what is deployed against what is committed, and never fixes anything itself

## Next — capture is trustworthy, the system is configurable

- Campaign vocabulary generated from the sessions themselves
- Externalise remaining hardcoded paths and hardware assumptions
- A setup script, so a new machine is a documented procedure rather than a memory exercise
- Review and edit a transcript before it is committed to the database
- Session and campaign metadata editing
- Filter events the GM marked secret

## Then — the assistant answers usefully

Currently a measurement problem more than a building one. A capability probe runs the same questions across configurations — as deployed, at the limits of a mid-range GPU, and at the limits of a large one — so decisions about what to build come from evidence rather than intuition.

Known and being worked:

- **Retrieval depth** — answering from a handful of excerpts cannot summarise a session
- **Grounding** — the assistant will invent campaign history when asked about something that does not exist. This outranks everything else, because it makes the correct answers untrustworthy too
- **Chunked summarisation** — a session is far larger than any current context window, so recaps must be built in passes
- Real campaign and character primers, which measurably improve every answer
- Session summaries and reports worth publishing

## Then — assets and a wiki

- Retrieve the images shown during play: maps, tokens, portraits, handouts. The events and the paths are already captured; fetching the files is not working yet
- Export campaign history to a personal wiki

## Then — players

- Scoped access, so a player sees their campaign and what their character would know
- Session summaries delivered where the group already talks
- Security review — this is the version where the threat model changes

## Then — 1.0

- Installable and unattended, from the documentation alone
- Test coverage of the paths that have so far only ever run by hand

## Later

- Sync to external note tools
- Campaign management: archiving, merging, handing a finished campaign to a player
- An alternative capture path for groups not using the primary one
- Separating adventure content from group history, so two groups can run the same adventure without leaking each other's discoveries

---

## Principles

**Silence is the failure mode.** Nearly every expensive bug here looked fine. Work is judged by whether it makes wrongness announce itself.

**Nothing is applied without confirmation.** Where Chronicler infers something about people or campaigns, it proposes and waits.

**One machine is the target.** Most people will not have a dedicated server, so a mid-range GPU is the case that matters — not the compromise.

**The source can outlive the recording.** Once the audio is deleted, the database is the only copy.
