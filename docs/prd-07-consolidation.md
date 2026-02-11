# PRD-07: Consolidation / Summarization

## Summary

Add a `consolidate` command that merges multiple related memories into a single summary using LLM synthesis, preventing unbounded memory growth.

## Background

Memories accumulate indefinitely. Over time, a category may have hundreds of items, many partially overlapping. There's no way to merge or summarize. For example, 20 separate notes about "Rust ownership" could be consolidated into one comprehensive reference.

FerridynDB now supports batch operations (`batch_write_item` with up to 25 atomic put/delete ops) and server-side filter expressions, enabling efficient bulk cleanup after consolidation.

## Design

### CLI Interface

```bash
# Consolidate by topic within a category
fmemory consolidate --category notes --topic "rust ownership"

# Consolidate old items
fmemory consolidate --category notes --older-than 30d

# Dry run — show what would be consolidated
fmemory consolidate --category notes --topic "rust ownership" --dry-run

# Delete originals after consolidation (default: keep)
fmemory consolidate --category notes --topic "rust ownership" --delete-originals
```

### Consolidation Flow

1. **Select items** matching criteria:
   - `--topic`: query the category, use LLM to score relevance of each item to the topic (or simple keyword match on key + attributes)
   - `--older-than`: filter by `created_at` timestamp
   - Minimum 2 items required to consolidate

2. **Group items** (for `--older-than` without `--topic`):
   - Use LLM to cluster items by semantic similarity
   - Or group by sort key prefix (cheaper, deterministic)

3. **Synthesize** each group:
   - Send items to LLM with synthesis prompt
   - System prompt: "Synthesize these N memories into a single comprehensive document. Preserve all important details, key facts, and actionable information. Omit redundancies and outdated information."
   - Response: a single merged document with the union of important attributes

4. **Store the synthesis**:
   - New item with key derived from topic or timestamp (e.g., `consolidated-rust-ownership-20240615`)
   - Auto-injected metadata:
     - `consolidated: true`
     - `consolidated_from: N` (count of source items)
     - `consolidated_keys: "key1,key2,key3"` (source keys for traceability)
   - Importance: max importance of source items

5. **Handle originals** (if `--delete-originals`):
   - Delete source items using `batch_write_item` for efficiency
   - If keeping originals, tag them with `consolidated_into: "category/consolidated-key"`

6. **Report**: "Consolidated N items into M summaries"

### MCP Tool: `memory_consolidate`

```json
{
  "name": "memory_consolidate",
  "inputSchema": {
    "type": "object",
    "properties": {
      "category": { "type": "string" },
      "topic": { "type": "string", "description": "Topic to consolidate around" },
      "older_than_days": { "type": "number", "description": "Consolidate items older than N days" },
      "delete_originals": { "type": "boolean", "default": false },
      "dry_run": { "type": "boolean", "default": false },
      "namespace": { "type": "string" }
    },
    "required": ["category"]
  }
}
```

**Note:** This is the only MCP tool that uses LLM calls (for synthesis). Document this clearly — it has higher latency and requires `ANTHROPIC_API_KEY`.

## Implementation Plan

### 1. LLM: Add synthesis prompt and function (`schema.rs`)

```rust
pub async fn synthesize_memories(
    items: &[Value],
    topic: Option<&str>,
    llm: &dyn LlmClient,
) -> Result<Value, LlmError>
```

System prompt template:
```
You are a memory consolidation engine. Given N memory items, produce a single
comprehensive summary that preserves all important facts, decisions, and details.

Format: Return a JSON object with the most relevant attributes from the source items.
Merge overlapping content. Remove redundancies. Keep the tone factual.

Topic: {topic or "general"}
Category: {category}
```

### 2. Backend: Add `batch_delete` method (`backend.rs`)

```rust
pub async fn batch_delete(
    &self,
    items: &[(String, String)],  // (category, key) pairs
) -> Result<usize, MemoryError>
```

Uses `batch_write_item` with `BatchWriteInput::Delete` entries. Chunks into groups of 25 for the batch limit.

### 3. CLI: Add `Consolidate` subcommand (`cli.rs`)

```rust
Consolidate {
    #[arg(long)]
    category: String,
    #[arg(long)]
    topic: Option<String>,
    #[arg(long)]
    older_than: Option<String>,  // TTL format: "30d"
    #[arg(long)]
    delete_originals: bool,
    #[arg(long)]
    dry_run: bool,
}
```

### 4. MCP: Add `memory_consolidate` tool (`mcp.rs`)

New handler that calls `synthesize_memories`. Requires injecting an `LlmClient` into the MCP server (currently it has none — this is the one exception to the "no LLM in MCP" rule, or it can be excluded from MCP and remain CLI-only).

**Decision point:** Keep consolidation CLI-only (simpler, maintains "no LLM in MCP" invariant) or expose via MCP (more capable but breaks the pattern). Recommend: CLI-only initially, add MCP later if agents need it.

### FerridynDB APIs Used

| Operation | DB API |
|-----------|--------|
| Fetch candidate items | `query(table, category, limit)` |
| Store consolidated item | `put_item(table, doc)` |
| Delete originals (batch) | `batch_write_item([Delete, Delete, ...])` |
| Tag originals (keep mode) | `update_item_returning_new` with `set("consolidated_into", path)` |

### Files Changed

| File | Change |
|------|--------|
| `schema.rs` | Add `synthesize_memories()` function and LLM prompt |
| `backend.rs` | Add `batch_delete()` method using `batch_write_item` |
| `cli.rs` | Add `Consolidate` subcommand |
| `mcp.rs` | Optional: add `memory_consolidate` tool |

**Dependencies:** PRD-03 (for tagging originals with `consolidated_into` via update).

## Acceptance Criteria

- [ ] `--topic` consolidates items matching a topic within a category
- [ ] `--older-than` consolidates items by age
- [ ] LLM produces coherent synthesis preserving key details
- [ ] `--dry-run` shows plan without making changes (item count, groups)
- [ ] `--delete-originals` removes source items after consolidation
- [ ] Consolidated items marked with `consolidated: true`, `consolidated_from: N`, `consolidated_keys`
- [ ] Originals (if kept) tagged with `consolidated_into`
- [ ] Batch delete uses `batch_write_item` for efficiency
- [ ] Minimum 2 items required to trigger consolidation
- [ ] Works for all categories
- [ ] `--json` output shows consolidation results
