# openclaw-autodream

**Nightly memory consolidation for OpenClaw-style file-based memory systems.**

AutoDream is a cron-driven maintenance loop that reviews recent sessions, mines short-lived notes before they go stale, and keeps structured memory files clean, current, and compact.

It is designed for assistants that rely on markdown memory files, daily logs, and session transcripts, where memory quality degrades gradually unless someone actively consolidates and prunes it.

---

## Why AutoDream exists

File-based memory systems rot slowly.

Over time:
- important decisions get buried in daily logs
- status changes never make it into canonical files
- stale facts remain in place long after reality moved on
- the memory index grows noisier and less trustworthy
- transcripts contain signal that is never promoted into durable memory

AutoDream exists to stop that decay.

---

## What it does

AutoDream runs on a schedule, usually overnight, and performs four core jobs:

1. read recent session transcripts
2. read the current structured memory state
3. mine recent daily logs for durable signal
4. rewrite structured memory so the durable layer stays accurate and usable

This is not simple append-only note taking. AutoDream is meant to **promote, update, prune, and compress**.

---

## Typical memory layout

```text
MEMORY.md                 index / map
memory/*.md               structured topic files
memory/YYYY-MM-DD.md      daily logs
session transcripts       raw conversational source material
```

AutoDream moves useful signal out of daily logs and transcripts into the structured memory layer before that signal fades.

---

## Core workflow

### 1. Gather recent session history
Review the last 24 to 48 hours of meaningful sessions.

### 2. Read the current memory state
Open the structured memory files plus the most recent daily logs.

### 3. Mine daily logs aggressively
Daily logs are rich but short-lived. Extract:
- decisions
- new facts
- important status changes
- durable preferences
- follow-ups worth promoting into structured memory

### 4. Consolidate and prune
Update structured memory files, remove stale content, resolve contradictions, and keep the index thin.

---

## Promotion rules

Not everything deserves promotion into durable memory.

AutoDream should promote:
- explicit human decisions
- recurring preferences
- stable facts
- meaningful status changes
- durable project direction

AutoDream should avoid promoting:
- one-off speculation
- passing chatter
- half-formed ideas that never became decisions
- low-confidence interpretations stated by the assistant alone

---

## Conflict resolution

When sources disagree, do not use blind recency alone.

Prefer, in order:
1. explicit human decisions
2. canonical structured memory files
3. recent transcripts and daily logs
4. assistant inference

Newer content matters, but authority matters too.

---

## Recall signal integration

AutoDream can also support a utility-weighted retrieval loop.

If your memory system tracks snippet usefulness in a separate recall-stats store, AutoDream can:
- detect when a retrieved snippet clearly helped
- increment that snippet's hit count
- apply decay so old wins do not dominate forever

That makes AutoDream the maintenance side of a broader skeptical-retrieval architecture.

For the companion pattern, see the separate `memory-recall-stats` concept repo.

---

## Example cron shape

```json
{
  "name": "Nightly AutoDream",
  "schedule": {
    "kind": "cron",
    "expr": "0 3 * * *",
    "tz": "Your/Timezone"
  },
  "sessionTarget": "isolated",
  "payload": {
    "kind": "agentTurn",
    "message": "<autodream-prompt>",
    "timeoutSeconds": 0
  },
  "delivery": {
    "mode": "none"
  }
}
```

---

## Repo contents

- `README.md` — overview and usage notes
- `autodream-prompt.md` — production prompt template

---

## Safety notes

Keep public examples sanitized.
Do not publish:
- private hostnames or IPs
- usernames
- internal paths
- secrets or tokens
- command history from your own environment

---

## License

MIT
