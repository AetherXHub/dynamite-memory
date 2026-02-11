# PRD-09: Staleness Detection

## Summary

Track when memory content was last verified as accurate, flag items that may be outdated based on configurable per-category thresholds, and provide a `verify` command to mark items as current.

## Background

Memories have `created_at` but no concept of "this information may be stale." An architecture note from 6 months ago appears equally valid as one from yesterday. Over time, codebase changes invalidate architectural knowledge, tool configurations change, and contact information becomes outdated.

FerridynDB now supports `update_item_returning_new` for atomic partial updates and filter expressions for queries, enabling efficient staleness checking and verification.

## Design

### Auto-Injected Attribute

Every `memory_store` / `remember` auto-injects:

| Attribute | Type | Default | Description |
|-----------|------|---------|-------------|
| `last_verified` | STRING | Same as `created_at` | RFC 3339 timestamp of last verification |

### Staleness Thresholds (Per-Category)

| Category | Stale After | Rationale |
|----------|-------------|-----------|
| `sessions` | 7 days | Working context expires fast |
| `scratchpad` | 3 days | Ephemeral by nature |
| `errors` | 14 days | Error patterns may change with code |
| `architecture` | 30 days | Code structure evolves |
| `snippets` | 60 days | Code patterns age slowly |
| `tools` | 90 days | Tool configs change infrequently |
| `issues` | 30 days | Open issues need re-evaluation |
| `project` | 60 days | Domain knowledge drifts |
| `decisions` | 90 days | Decisions are relatively stable |
| `contacts` | 180 days | People info changes slowly |
| `preferences` | 180 days | Preferences are stable |
| `events` | 1 day | Past events are inherently stale |
| `tasks` | 14 days | Active tasks need regular review |
| `interactions` | 30 days | Conversation context fades |
| `notes` | 90 days | General notes (default) |

Thresholds are configurable via a constants table in code (future: user-configurable via config file).

### CLI Interface

```bash
# List all stale items across all categories
fmemory stale

# List stale items in a specific category
fmemory stale --category architecture

# Mark an item as verified (still accurate)
fmemory verify --category architecture --key api-design

# Verify all items in a category (bulk)
fmemory verify --category architecture --all

# Show stale count per category (summary)
fmemory stale --summary
```

### Staleness in Read Responses

**Text output:**
```
  [stale] architecture/api-design — REST API structure (last verified 45 days ago)
  architecture/auth-flow — Authentication flow (verified 5 days ago)
```

**JSON output:**
```json
{
  "category": "architecture",
  "key": "api-design",
  "stale": true,
  "last_verified": "2024-05-01T10:00:00Z",
  "days_since_verified": 45,
  "staleness_threshold_days": 30,
  ...
}
```

### MCP Integration

All read operations (`memory_get`, `memory_query`, `memory_context`) include staleness information:
- `stale: boolean`
- `last_verified: string`
- `days_since_verified: number`

New MCP tool: `memory_verify`
```json
{
  "name": "memory_verify",
  "inputSchema": {
    "type": "object",
    "properties": {
      "category": { "type": "string" },
      "key": { "type": "string" },
      "namespace": { "type": "string" }
    },
    "required": ["category", "key"]
  }
}
```

## Implementation Plan

### 1. Staleness module (new section in `schema.rs` or `staleness.rs`)

```rust
/// Staleness threshold in days per category.
pub fn staleness_threshold_days(category: &str) -> u64

/// Check if an item is stale based on its last_verified and category threshold.
pub fn is_stale(item: &Value) -> bool

/// Compute staleness metadata to inject into responses.
pub fn staleness_info(item: &Value) -> StaleInfo

pub struct StaleInfo {
    pub stale: bool,
    pub last_verified: Option<String>,
    pub days_since_verified: u64,
    pub threshold_days: u64,
}
```

### 2. Auto-inject `last_verified` on store (`cli.rs`, `mcp.rs`)

In both `remember` and `memory_store` handlers, set `last_verified` to `created_at` value.

### 3. Annotate read responses with staleness (`cli.rs`, `mcp.rs`)

After fetching items in `recall`, `discover`, `memory_get`, `memory_query`:
- Compute `is_stale()` for each item
- In text mode: prefix stale items with `[stale]`
- In JSON mode: inject `stale`, `days_since_verified`, `staleness_threshold_days` fields

### 4. CLI: Add `Stale` subcommand (`cli.rs`)

```rust
Stale {
    #[arg(long)]
    category: Option<String>,
    #[arg(long)]
    summary: bool,
}
```

Implementation: query all (or specified) categories, filter to items where `is_stale()` is true, display.

Summary mode: count stale items per category, display as table.

### 5. CLI: Add `Verify` subcommand (`cli.rs`)

```rust
Verify {
    #[arg(long)]
    category: String,
    #[arg(long)]
    key: Option<String>,
    #[arg(long)]
    all: bool,
}
```

Uses `update_item` (PRD-03) to set `last_verified` to current timestamp.

For `--all`: query the category, update each item. Use batch if many items.

### 6. MCP: Add `memory_verify` tool and annotate responses (`mcp.rs`)

New handler that updates `last_verified` via partial update.

Update `memory_get` and `memory_query` response construction to include staleness fields.

### FerridynDB APIs Used

| Operation | DB API |
|-----------|--------|
| Auto-inject on store | Attribute in `put_item` document |
| Update last_verified | `update_item_returning_new` with `set("last_verified", now_rfc3339())` |
| Find stale items | `query(table, category, limit)` + client-side `is_stale()` filter |
| Bulk verify | Multiple `update_item_returning_new` calls (or future batch update) |

### Files Changed

| File | Change |
|------|--------|
| `schema.rs` or new `staleness.rs` | `staleness_threshold_days()`, `is_stale()`, `staleness_info()` |
| `cli.rs` | Auto-inject `last_verified` in `remember`, add `Stale` and `Verify` subcommands, annotate read output |
| `mcp.rs` | Auto-inject `last_verified` in `memory_store`, add `memory_verify` tool, annotate `memory_get`/`memory_query` responses |
| `backend.rs` | Uses `update_item()` from PRD-03 |

**Dependency:** PRD-03 (Incremental Update) for the `verify` command's partial update.

## Acceptance Criteria

- [ ] `last_verified` auto-set to `created_at` on item creation
- [ ] `fmemory stale` lists items past their staleness threshold
- [ ] `fmemory stale --category C` filters to one category
- [ ] `fmemory stale --summary` shows count per category
- [ ] `fmemory verify --category C --key K` updates `last_verified` to now
- [ ] `fmemory verify --category C --all` bulk-updates all items
- [ ] Staleness thresholds are per-category
- [ ] Stale items flagged with `[stale]` in text output
- [ ] JSON output includes `stale`, `days_since_verified`, `staleness_threshold_days`
- [ ] MCP `memory_verify` tool works
- [ ] MCP `memory_get`/`memory_query` include staleness info
- [ ] Namespace parameter respected
