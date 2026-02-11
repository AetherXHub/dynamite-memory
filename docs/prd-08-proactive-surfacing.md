# PRD-08: Proactive Surfacing

## Summary

Add a `context` command that returns memories relevant to the current moment — upcoming events, active tasks, unresolved issues, recent sessions — without requiring an explicit query.

## Background

All recall is pull-based today. The user or agent must formulate a specific query. There's no "what should I know right now?" capability. An agent starting a coding session has no way to ask "remind me of active context" without knowing what to search for.

This feature is pure query logic — no LLM calls needed. It composes targeted queries across known categories and ranks results by importance and recency.

## Design

### CLI Interface

```bash
# Default: show everything relevant
fmemory context

# Focus on a domain
fmemory context --focus project     # architecture, sessions, decisions
fmemory context --focus personal    # tasks, events, interactions, contacts
fmemory context --focus issues      # issues, errors, sessions with blockers

# Time window
fmemory context --hours 24          # next 24 hours of events + recent activity
fmemory context --hours 168         # next week

# Limit
fmemory context --limit 10
```

### Focus Domains

| Focus | Categories Queried |
|-------|-------------------|
| `project` | `architecture`, `sessions` (active), `decisions` (recent), `project`, `snippets` |
| `personal` | `tasks` (pending/in_progress), `events` (upcoming), `interactions` (recent), `contacts` |
| `issues` | `issues` (unresolved), `errors` (recent), `sessions` (blocked) |
| (default) | All of the above |

### Query Logic (No LLM)

1. **Events**: items in `events` where `date` falls within `[now, now + hours]`
   - Compare `date` attribute against time window
   - Sort by date ascending (soonest first)

2. **Tasks**: items in `tasks` where `status` is `pending` or `in_progress`
   - Client-side filter on `status` attribute
   - Sort by priority (urgent > high > medium > low), then due_date

3. **Issues**: items in `issues` where there's no `resolved: true`
   - Client-side filter: `item["resolved"] != true`
   - Sort by importance (if PRD-05 implemented), then recency

4. **Sessions**: items in `sessions` where `status` is `active` or `blocked`
   - Client-side filter on `status`
   - Show blockers prominently

5. **Recent activity**: items across all categories with `last_accessed` (PRD-05) or `created_at` within window
   - Only if no specific focus, to avoid noise

6. **Ranking**: Sort combined results by:
   - `importance` (PRD-05) or category default
   - Recency (last_accessed or created_at)
   - Priority (for tasks)

### Output Format

**Text (default):**
```
=== Active Sessions ===
  sessions/api-refactor [active] — Refactoring REST endpoints
    Branch: feature/api-v2, Files: src/api/*.rs

=== Upcoming Events ===
  events/team-standup — Team standup (in 2 hours)
  events/deploy-window — Production deploy window (tomorrow)

=== Pending Tasks ===
  tasks/write-tests [high] — Write integration tests for auth module
  tasks/update-docs [medium] — Update API documentation

=== Open Issues ===
  issues/auth-timeout — JWT tokens expire during long requests
```

**JSON (`--json`):**
```json
{
  "sections": [
    {
      "title": "Active Sessions",
      "items": [ { ... } ]
    },
    ...
  ],
  "generated_at": "2024-06-15T10:00:00Z",
  "focus": null,
  "hours": 24
}
```

### MCP Tool: `memory_context`

```json
{
  "name": "memory_context",
  "inputSchema": {
    "type": "object",
    "properties": {
      "focus": {
        "type": "string",
        "enum": ["project", "personal", "issues"],
        "description": "Domain focus (omit for all)"
      },
      "hours": {
        "type": "number",
        "default": 24,
        "description": "Time window in hours"
      },
      "limit": {
        "type": "number",
        "default": 20
      },
      "namespace": { "type": "string" }
    }
  }
}
```

## Implementation Plan

### 1. Context query engine (new: `context.rs` or section in `schema.rs`)

```rust
pub struct ContextQuery {
    pub focus: Option<Focus>,
    pub hours: u64,
    pub limit: usize,
}

pub enum Focus { Project, Personal, Issues }

pub struct ContextResult {
    pub sections: Vec<ContextSection>,
    pub generated_at: String,
}

pub struct ContextSection {
    pub title: String,
    pub items: Vec<Value>,
}

pub async fn build_context(
    backend: &MemoryBackend,
    query: &ContextQuery,
) -> Result<ContextResult, MemoryError>
```

Each section is a targeted query + client-side filter:
- Query the relevant category partition
- Filter items by attribute values (status, date, resolved)
- Sort by relevance criteria
- Truncate to limit

### 2. Date/time comparison helpers

```rust
fn is_within_hours(date_str: &str, hours: u64) -> bool
fn is_past_date(date_str: &str) -> bool
fn hours_until(date_str: &str) -> Option<f64>
```

Parse RFC 3339 / ISO 8601 dates from item attributes and compare against `now`.

### 3. CLI: Add `Context` subcommand (`cli.rs`)

```rust
Context {
    #[arg(long)]
    focus: Option<String>,
    #[arg(long, default_value = "24")]
    hours: u64,
    #[arg(long, default_value = "20")]
    limit: usize,
}
```

### 4. MCP: Add `memory_context` tool (`mcp.rs`)

New `ContextParams` struct and handler. Returns structured JSON sections.

### FerridynDB APIs Used

| Operation | DB API |
|-----------|--------|
| Fetch category items | `query(table, category, limit)` per relevant category |
| Filter by status (server-side) | `query` with `filter: Eq(Attr("status"), Literal("active"))` for sessions/tasks |
| Filter by numeric comparison | `query` with `filter: Gt(Attr("importance"), Literal(N))` for ranking |
| Date/resolved filtering | Client-side (no date comparison operator in filter expressions) |
| Combine filters | `filter: And([Eq(...), Gt(...)])` for multi-predicate queries |

### Files Changed

| File | Change |
|------|--------|
| `cli.rs` | Add `Context` subcommand with `--focus`, `--hours`, `--limit` |
| `schema.rs` or new `context.rs` | Context query engine, date helpers |
| `mcp.rs` | Add `ContextParams` struct, `memory_context` tool handler |

**Soft dependency:** Benefits from PRD-05 (importance scoring) for ranking. Works without it using category defaults.

## Acceptance Criteria

- [ ] `fmemory context` returns curated relevant memories grouped by section
- [ ] `--focus project` narrows to coding-related categories
- [ ] `--focus personal` narrows to PA-related categories
- [ ] `--focus issues` narrows to problems and blockers
- [ ] `--hours N` filters events/activity to the time window
- [ ] Results sorted by relevance/urgency within each section
- [ ] `--json` output is structured with sections array
- [ ] No LLM calls — pure query logic
- [ ] MCP `memory_context` tool works with structured input
- [ ] Empty sections are omitted from output
- [ ] Namespace parameter respected
