# CodexKeeper

The first **Curate** plugin for BlackHole. Manages personal book collections by subscribing to Toadstool plugin events.

**Purpose:** Automatically identify and curate book-related content captured through BlackHole.

**How it works:**
1. Subscribe to Toadstool plugin events where `event_type = "book"`
2. Evaluate confidence scores
3. Enrich book metadata from external APIs (Google Books, ISBN databases, etc.)
4. Store in user's book collection
5. Flag low-confidence events for manual review

## Quick Start

1. Read **CLAUDE.md** in this folder for development guidelines
2. Read **../blackhole-private/CLAUDE_SHARED.md** for shared working agreements
3. See **../blackhole-private/platform-docs/design/DESIGN_p0.0.md** for architecture

## Structure

```
codexkeeper/
├── src/               (Source code)
├── tests/             (Tests)
├── docker-compose.yml (Local dev setup with Toadstool)
├── Dockerfile
└── package.json (or go.mod)
```

## Current Phase

**Deferred** until Phase 0.6+ (after Toadstool plugin event system is implemented).

CodexKeeper serves as a **template** for future plugins. See CLAUDE.md for the plugin architecture pattern.

## Plugin Architecture

CodexKeeper demonstrates how Curate plugins work:
- Subscribe to typed events from Toadstool
- Process based on confidence scores
- Enrich with external data
- Graceful error handling
- Never block the pipeline

Future plugins (media, gifts, research, etc.) follow the same pattern.

---

For development context, see **CLAUDE.md**.
