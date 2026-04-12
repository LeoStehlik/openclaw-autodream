# openclaw-autodream

**Nightly memory consolidation for OpenClaw-style file-based memory systems.**

AutoDream is a cron-driven maintenance loop that reviews recent sessions, mines short-lived notes before they go stale, and keeps structured memory files clean, current, and compact.

---

## What it does

AutoDream runs on a schedule, usually overnight, and performs four core jobs:

1. read recent session transcripts
2. read current structured memory files
3. mine recent daily logs for durable signal
4. rewrite memory so the durable layer stays accurate and usable

This helps prevent slow memory rot caused by stale notes, buried decisions, and contradictory status scattered across files.

---

## Typical memory layout

```text
MEMORY.md                 index / map
memory/*.md               structured topic files
memory/YYYY-MM-DD.md      daily logs
session transcripts       raw conversational source material
```

AutoDream exists to move useful signal out of daily logs and transcripts into the structured memory layer.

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
Update structured memory files, remove stale content, and keep the index thin.

---

## Recall signal integration

AutoDream can also support a utility-weighted retrieval loop.

If your memory system tracks snippet usefulness in a separate recall-stats store, AutoDream can:
- detect when a retrieved snippet clearly helped
- increment that snippet's hit count
- apply decay so old wins do not dominate forever

That makes AutoDream the maintenance side of a broader skeptical-retrieval architecture.

For the companion pattern, see the separate memory-recall-stats concept repo.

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

- README.md — overview and usage notes
- autodream-prompt.md — production prompt template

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
