# CLAUDE.md — CodexKeeper Component

This file defines the CodexKeeper component within BlackHole. Start every session by reading **CLAUDE_SHARED.md** in blackhole-private/, then read this file.

---

## What CodexKeeper Is

CodexKeeper is a **Curate plugin** for BlackHole. It's the first example of the plugin architecture.

**Purpose:** Subscribe to Toadstool plugin events, identify book-related content, and manage a personal book collection.

**How it works:**
1. Toadstool classifies captured content and emits a `PluginEvent` with event_type, confidence, and metadata
2. CodexKeeper subscribes to events where `event_type = "book"`
3. For high-confidence book events, CodexKeeper automatically adds them to the user's "books to read" collection
4. For low-confidence events, CodexKeeper flags them for manual review
5. CodexKeeper enriches book metadata (ISBN, author, cover image, reading time) via APIs or scraping

---

## Current State

**Status:** Deferred until later phases (currently v1 out-of-scope)

CodexKeeper is **not being built in phase 0.1–0.3**. Priority is Toadstool's skeleton and AnotherCastle routing. CodexKeeper becomes active once the plugin event system is implemented (phase 0.4+).

**Why it exists now:**
- Defines the plugin architecture pattern
- Shows how other plugins will subscribe to Toadstool events
- Provides a template for future plugins (media, gifts, research, etc.)

---

## Architecture & Design

### Plugin Event Contract

CodexKeeper subscribes to events from Toadstool via the plugin event bus (Redis Streams or similar):

**Event format (from Toadstool):**
```json
{
  "event_id": "uuid",
  "event_type": "book",
  "schema_version": "1.0",
  "user_id": "uuid",
  "snapshot_id": "uuid",
  "confidence": 0.92,
  "metadata": {
    "title": "The Psychology of Money",
    "description": "A collection of short essays about finance, spending, and happiness.",
    "url": "https://example.com/book-review",
    "extracted_text": "Full article text or summary...",
    "tags": ["finance", "psychology", "personal-development"]
  },
  "emitted_at": "2026-07-07T14:30:00Z"
}
```

### Processing Flow

1. **Subscribe** to `event_type = "book"` on the plugin event bus
2. **Evaluate confidence:**
   - **High confidence (>= 0.85):** Process automatically
   - **Medium confidence (0.65–0.84):** Flag for review
   - **Low confidence (< 0.65):** Archive, don't process
3. **Extract book metadata:**
   - Parse title, author, ISBN from extracted_text or metadata
   - Query Google Books API or ISBN database for enrichment
   - Fetch cover image and metadata
4. **Store in collection:**
   - Add to "Books to Read" collection in Toadstool
   - Link back to original snapshot
   - Store confidence score and extraction timestamp
5. **Handle errors gracefully:**
   - Failed enrichment = store what we have, flag for review
   - Never block; pipeline always succeeds

### User Workflows (Product Design)

**Workflow 1: Automatic book capture**
1. User bookmarks an Amazon product page → AnotherCastle ingests URL
2. Toadstool extracts title and description
3. Classifier recognizes book with 0.91 confidence
4. CodexKeeper receives event, enriches from Google Books API
5. Book added to "Books to Read" automatically
6. User checks Toadstool UI later, sees new book in collection

**Workflow 2: Reddit discussion**
1. User saves a Reddit thread → AnotherCastle ingests
2. Thread discusses a book; Toadstool extracts the discussion
3. Classifier recognizes book mention with 0.72 confidence
4. CodexKeeper flags for review (medium confidence)
5. User reviews in Toadstool UI, accepts or rejects
6. If accepted, book added to collection

**Workflow 3: Manual note**
1. User manually writes a note: "Reading 'Atomic Habits' right now. Found chapter 3 eye-opening."
2. Toadstool ingests as note, classifier recognizes book mention (0.68 confidence)
3. CodexKeeper flags for review
4. User confirms, CodexKeeper enriches and adds to collection

---

## Repository Structure

```
codexkeeper/
├── CLAUDE.md                  (This file)
├── src/                       (Source code)
│   ├── subscriber.ts          (subscribes to Toadstool events)
│   ├── book-enricher.ts       (queries Google Books, ISBN APIs)
│   └── storage.ts             (writes to Toadstool collection API)
├── tests/
├── docker-compose.yml         (local dev setup, runs with toadstool)
├── Dockerfile
├── package.json (or go.mod)
└── README.md
```

CodexKeeper is a **standalone service** that runs alongside Toadstool. It communicates via:
- Plugin event bus (Redis Streams, subscribe to book events)
- Toadstool collection API (create/update book records)

---

## Tech Stack

### Language & Framework
- **Language:** Node.js + TypeScript (matches Toadstool if that choice is made)
- **Event bus client:** Redis client library (ioredis recommended)
- **HTTP client:** node-fetch or axios (for Google Books API, enrichment)
- **Database:** No local DB; writes to Toadstool via API

### External APIs (Optional, User-Provided)
- **Google Books API** — fetch book metadata by ISBN or title
- **OpenLibrary API** — free alternative for book metadata
- **ISBN.com or similar** — ISBN validation and enrichment

### Dependencies (Minimal)
- Redis client (subscribe to events)
- HTTP client (enrich metadata)
- JSON schema validator (validate plugin events)
- Logger (structured logging)

---

## Current Phase & Roadmap

**Phase 0.1–0.3:** Not active. Waiting on Toadstool plugin event system.

**Phase 0.4: Plugin Event System**
- Toadstool implements plugin event bus
- Publishes `event_type = "book"` events
- CodexKeeper scaffold created

**Phase 0.5: CodexKeeper v1**
- Subscribe to book events
- Parse book metadata from extracted text
- Query Google Books API for enrichment
- Automatically add high-confidence books to collection
- Flag low-confidence events for review

**Phase 0.6: Enrichment & UX**
- Cover image fetching
- Reading time estimation
- Integration with Goodreads (optional, if user provides key)
- Review queue UI in Toadstool

---

## Code Style & Patterns

### Node.js + TypeScript
- **Event processing:** Use async/await; handle errors gracefully
- **Confidence thresholds:** Make them configurable via environment variables
- **Logging:** Log every event processed, with confidence and action taken
- **Retries:** Retry failed enrichment requests (exponential backoff)
- **Testing:** Unit tests for confidence logic; integration tests for full event flow

### API Integration
- **Rate limiting:** Respect API rate limits; queue requests if needed
- **Error handling:** Distinguish between permanent (invalid ISBN) and transient (network) errors
- **Caching:** Cache enriched book data locally to reduce API calls
- **Fallback:** If enrichment fails, store what we have from extracted_text

### Commits
- Conventional messages: `feat:`, `fix:`, `chore:`
- Example: `feat: add Google Books enrichment` or `fix: handle missing ISBN gracefully`

---

## Key Rules for CodexKeeper Development

1. **Plugin event contract is sacred** — Never assume a different event shape. Validate incoming events.

2. **Confidence scores matter** — Use them to decide what to process automatically vs. flag for review.

3. **Never block Toadstool** — CodexKeeper is independent. Toadstool doesn't wait for plugin responses.

4. **Graceful degradation** — If enrichment fails (API down, invalid ISBN), store what we have. Don't discard the book.

5. **Pluggable enrichment** — The "query Google Books" logic should be swappable. Define an interface.

---

## What to Ask Before Doing

- **Changing the confidence thresholds:** Ask. These affect which books are auto-processed.
- **Adding a new external API source:** Ask. Design how errors are handled.
- **Storing local state (cache, logs):** Ask. Design the database schema.
- **Changing the event subscription logic:** Ask. This affects what events CodexKeeper receives.
- **Adding user configuration options:** Ask. Design how they're stored and accessed.

---

## What NOT to Do

- Do not hardcode API keys—use environment variables
- Do not block on enrichment—store the book even if enrichment fails
- Do not assume the book event will always have the same metadata shape
- Do not skip logging—you need visibility into what's being processed
- Do not assume Toadstool is always running—handle connection errors gracefully

---

## Template for Future Plugins

CodexKeeper is the **first plugin**. Future plugins (media, gifts, research) will follow the same pattern:

1. Subscribe to typed events from Toadstool
2. Evaluate confidence and decide: auto-process or flag for review
3. Enrich metadata from external APIs or local processing
4. Write collection data back to Toadstool
5. Handle errors gracefully; never block the pipeline

See **blackhole-private/platform-docs/BLACKHOLE.md** for the plugin event contract specification.

---

## Context & References

- **CLAUDE_SHARED.md** — Shared principles and working agreement
- **blackhole-private/platform-docs/BLACKHOLE.md** — System architecture and plugin contract
- **blackhole-private/platform-docs/DESIGN_p0.0.md** — Phase strategy
- **toadstool/CLAUDE.md** — How Toadstool implements the plugin event system

---

*Update this file when the plugin event contract changes or when development begins in later phases.*
