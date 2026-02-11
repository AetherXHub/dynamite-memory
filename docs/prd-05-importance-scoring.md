# PRD-05: Importance Scoring and Access Tracking

## Summary

Track importance, access frequency, and last-access time on every memory item to enable relevance-ranked recall and automatic decay of unused memories.

## Background

All memories are equally weighted today. A critical architecture decision has the same retrieval priority as a random scratchpad note. There's no way to surface the most important or frequently-used items first.

FerridynDB now supports `update_item_returning_new` with `add` (atomic increment) and `set` actions, plus server-side filter expressions on queries. This enables efficient access tracking without full-document replacement.

## Design

### Auto-Injected Attributes

Every `memory_store` / `remember` operation auto-injects:

| Attribute | Type | Default | Description |
|-----------|------|---------|-------------|
| `importance` | NUMBER | Category default (see below) | 0-10 scale |
| `access_count` | NUMBER | 0 | Incremented on each read |
| `last_accessed` | STRING | `created_at` value | RFC 3339, updated on each read |

### Category Default Importance

| Category | Default | Rationale |
|----------|---------|-----------|
| `scratchpad` | 2 | Ephemeral by nature |
| `notes` | 4 | General notes |
| `events` | 5 | Medium (default) |
| `sessions` | 3 | Short-lived context |
| `interactions` | 4 | Conversation records |
| `contacts` | 6 | People are important |
| `project` | 6 | Domain knowledge |
| `tools` | 5 | Tool configuration |
| `preferences` | 7 | High — affects all behavior |
| `decisions` | 7 | Architectural weight |
| `issues` | 6 | Active problems |
| `architecture` | 8 | Structural knowledge |
| `errors` | 5 | Varies by frequency |
| `snippets` | 4 | Reusable but replaceable |
| `tasks` | 6 | Action items |

### Explicit Importance Setting

**CLI:**
```bash
fmemory remember --importance 9 --category decisions "We chose PostgreSQL for..."
fmemory update --category decisions --key db-choice --set importance=9
```

**MCP:** Include `importance` in the `attributes` object of `memory_store`, or use `memory_update` with `--set importance=N`.

### Access Tracking

On every `get_item` and `query` hit in the ferridyn-memory layer:

1. Increment `access_count` by 1 via `update_item_returning_new` with `add("access_count", 1)`
2. Set `last_accessed` to current timestamp via `set("last_accessed", now_rfc3339)`

This fires as a background update — it must not block the read response. If the update fails (e.g., network issue), the read still succeeds.

### Decay Command

```bash
# Reduce importance by 1 for items not accessed in 30+ days
fmemory decay --older-than 30d --amount 1

# Dry run
fmemory decay --older-than 30d --amount 1 --dry-run

# Category-specific
fmemory decay --category notes --older-than 14d --amount 2
```

Implementation: scan items, filter where `last_accessed < threshold`, issue `update_item` with `add("importance", -amount)`. Clamp at 0.

### Relevance Scoring in Recall

When returning query results, compute a `relevance_score`:

```
relevance_score = importance * recency_factor * access_factor
```

Where:
- `recency_factor = 1.0 / (1.0 + days_since_last_access * 0.1)` (decay curve)
- `access_factor = 1.0 + log2(access_count + 1) * 0.2` (diminishing boost)

Sort results by `relevance_score` descending. Include in `--json` output.

## Implementation Plan

### 1. Store: Auto-inject importance and tracking attributes (`schema.rs`, `mcp.rs`, `cli.rs`)

In both the CLI `remember` handler and MCP `memory_store`:
- Set `importance` to explicit value, or category default from a lookup table
- Set `access_count` to 0
- Set `last_accessed` to `created_at` value

Add a `fn default_importance(category: &str) -> u8` helper in `schema.rs`.

### 2. Backend: Add access tracking method (`backend.rs`)

```rust
pub async fn track_access(&self, category: &str, key: &str) -> Result<(), MemoryError>
```

Uses two `UpdateActionInput` actions:
- `add("access_count", 1)`
- `set("last_accessed", now_rfc3339())`

Call this from `get_item` and after query result iteration. Fire-and-forget via `tokio::spawn` so reads aren't blocked.

### 3. CLI: Add `--importance` flag and `decay` subcommand (`cli.rs`)

- Add `--importance N` to `Remember` subcommand
- Add `Decay` subcommand with `--older-than`, `--amount`, `--dry-run`, `--category`

### 4. Relevance scoring module (new: `relevance.rs` or inline in `schema.rs`)

```rust
pub fn compute_relevance(item: &Value) -> f64
pub fn sort_by_relevance(items: &mut Vec<Value>)
```

Attach `relevance_score` to items in JSON output mode.

### 5. MCP: Update `memory_get` and `memory_query` responses

- `memory_get`: fire access tracking, include `relevance_score`
- `memory_query`: fire access tracking for returned items, sort by relevance, include scores

### FerridynDB APIs Used

| Operation | DB API |
|-----------|--------|
| Auto-inject on store | Attributes in `put_item` document |
| Increment access_count | `update_item_returning_new` with `add("access_count", 1)` |
| Update last_accessed | `update_item_returning_new` with `set("last_accessed", ts)` |
| Find stale items for decay | `query` + client-side filter on `last_accessed` (or server-side filter when available) |
| Reduce importance | `update_item_returning_new` with `add("importance", -N)` |

### Files Changed

| File | Change |
|------|--------|
| `schema.rs` | Add `default_importance()` helper, category default table |
| `backend.rs` | Add `update_item()` (from PRD-03), add `track_access()` wrapper |
| `cli.rs` | Add `--importance` flag to `Remember`, add `Decay` subcommand |
| `mcp.rs` | Auto-inject importance/tracking in `memory_store`, add tracking to `memory_get`/`memory_query` |

**Dependency:** PRD-03 (Incremental Update) must be implemented first — `track_access` and `decay` both use `update_item`.

## Acceptance Criteria

- [ ] `importance`, `access_count`, `last_accessed` auto-injected on every store
- [ ] `access_count` increments on `memory_get` and `memory_query` hits
- [ ] `last_accessed` updates on read operations
- [ ] `--importance N` flag overrides category default
- [ ] Category-specific default importance values applied
- [ ] `fmemory decay` reduces importance of stale items
- [ ] `--dry-run` shows what would be decayed without changes
- [ ] Recall results include `relevance_score` in `--json` output
- [ ] Results sorted by relevance score by default
- [ ] Access tracking is non-blocking (doesn't slow reads)
