# PRD-06: Memory Relationships / Links

## Summary

Allow memories to reference other memories via a `relates_to` attribute, enabling traversal of related concepts across categories.

## Background

Memories are isolated documents today. There's no way to express "this decision relates to that project" or "this issue was caused by that architecture choice." Knowledge is flat — you can query within a category but can't follow connections between items.

FerridynDB now supports server-side filter expressions on queries and scans, making it feasible to find incoming links (items that reference a given target) without full client-side scans.

## Design

### Link Format

Links use a simple `{category}/{key}` path format stored as a comma-separated string:

```json
{
  "category": "issues",
  "key": "auth-timeout",
  "relates_to": "decisions/jwt-auth, architecture/api-gateway",
  "symptom": "JWT tokens expire during long requests"
}
```

### CLI Interface

**Storing with links:**
```bash
fmemory remember --category issues --relates-to "decisions/jwt-auth,architecture/api-gateway" "auth timeout bug..."

# Add a link to an existing item (uses update from PRD-03)
fmemory update --category issues --key auth-timeout --set relates_to="decisions/jwt-auth,architecture/api-gateway"
```

**Finding related items:**
```bash
fmemory related --category decisions --key jwt-auth
# Output:
# === Outgoing links from decisions/jwt-auth ===
#   -> architecture/api-gateway
#
# === Items linking to decisions/jwt-auth ===
#   issues/auth-timeout
#   notes/auth-review-2024
```

### `related` Command Flow

1. Fetch the target item (`decisions/jwt-auth`)
2. Parse its `relates_to` field for outgoing links
3. Fetch each outgoing link target (validate they exist)
4. Scan all categories for items whose `relates_to` contains the target path (incoming links)
5. Return combined results grouped as "outgoing" and "incoming"

For step 4: FerridynDB filter expressions support `Eq`, `Gt`, and `And` operators — but not substring `Contains`. Since `relates_to` is a comma-separated string, incoming link discovery requires scanning each category's partition and filtering client-side on `relates_to.contains("decisions/jwt-auth")`.

To optimize this, use `batch_get_item` for outgoing link resolution (fetch multiple targets in one call) and limit incoming link scans to categories that are likely to link to the target (e.g., `issues` and `notes` commonly link to `decisions`).

### MCP Interface

**`memory_store`**: Already accepts arbitrary attributes — agents include `relates_to` in the `attributes` object. No schema change needed.

**`memory_related`** (new tool):
```json
{
  "name": "memory_related",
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

Returns:
```json
{
  "target": "decisions/jwt-auth",
  "outgoing": [
    { "path": "architecture/api-gateway", "item": { ... } }
  ],
  "incoming": [
    { "path": "issues/auth-timeout", "item": { ... } }
  ]
}
```

## Implementation Plan

### 1. CLI: Add `--relates-to` flag to `Remember` (`cli.rs`)

New optional flag `--relates-to` that sets the `relates_to` attribute on the stored document. Validate link format: each entry must be `{category}/{key}` with no spaces around commas.

### 2. CLI: Add `Related` subcommand (`cli.rs`)

```rust
Related {
    #[arg(long)]
    category: String,
    #[arg(long)]
    key: String,
}
```

### 3. Backend: Add `scan_with_filter` or reuse query for incoming links (`backend.rs`)

Add a method to scan a partition with client-side filtering (initially):

```rust
pub async fn query_with_attribute_contains(
    &self,
    category: &str,
    attr_name: &str,
    search_value: &str,
    limit: usize,
) -> Result<Vec<Value>, MemoryError>
```

Implementation: query the partition, filter client-side for `item[attr_name].as_str().contains(search_value)`.

Future optimization: use FerridynDB scan filter when substring matching is supported.

### 4. Link resolution logic (`schema.rs` or new `links.rs`)

```rust
pub fn parse_relates_to(item: &Value) -> Vec<(String, String)>  // -> Vec<(category, key)>
pub fn format_link(category: &str, key: &str) -> String          // -> "category/key"
```

### 5. MCP: Add `memory_related` tool (`mcp.rs`)

New `RelatedParams` struct and handler following the existing pattern.

### 6. LLM prompt updates (`schema.rs`)

Update the NL parsing system prompt to instruct the LLM to preserve `relates_to` values when parsing natural language input containing link references.

### FerridynDB APIs Used

| Operation | DB API |
|-----------|--------|
| Fetch target item | `get_item(table, category, key)` |
| Fetch outgoing links (batch) | `batch_get_item(table, [(cat1, key1), (cat2, key2), ...])` |
| Find incoming links | `query(table, category, limit)` per category + client-side `contains` filter |

### Files Changed

| File | Change |
|------|--------|
| `cli.rs` | Add `--relates-to` flag to `Remember`, add `Related` subcommand |
| `backend.rs` | Add `query_with_attribute_contains()` or similar |
| `schema.rs` | Add `parse_relates_to()`, `format_link()`, update LLM prompts |
| `mcp.rs` | Add `RelatedParams` struct, `memory_related` tool handler |

## Acceptance Criteria

- [ ] `--relates-to "cat/key,cat2/key2"` stores comma-separated links
- [ ] `fmemory related --category C --key K` shows outgoing and incoming links
- [ ] Invalid link targets (nonexistent items) produce warnings, not errors
- [ ] Links are included in `--json` output of all read operations
- [ ] MCP `memory_store` accepts `relates_to` in attributes (no change needed)
- [ ] MCP `memory_related` tool returns structured outgoing/incoming links
- [ ] LLM system prompts preserve `relates_to` during NL parsing
- [ ] Namespace parameter respected
