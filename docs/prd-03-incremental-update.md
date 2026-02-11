# PRD-03: Incremental Update Command

## Summary

Add a CLI `update` subcommand and MCP `memory_update` tool for modifying individual attributes on existing memories without full-document replacement.

## Background

Today, modifying a single attribute requires fetching the entire document and re-storing it via `remember`. There's no way to say "mark this issue as resolved" or "increment this error's frequency counter" without overwriting the whole item.

FerridynDB now supports atomic partial updates via `update_item_returning_new()` with `set`, `remove`, and `add` (numeric increment) actions, including nested path support (dot notation). This eliminates the need for get-modify-put and the race conditions it introduces.

## Design

### CLI Interface

```bash
# Set one or more attributes
fmemory update --category issues --key auth-bug --set resolved=true
fmemory update --category contacts --key alice --set role="Tech Lead" --set company="Acme"

# Remove attributes
fmemory update --category project --key api-design --remove temporary_flag

# Increment numeric attributes
fmemory update --category errors --key null-ref --increment frequency=1

# Append to string attributes (application-level: get + set concatenation)
fmemory update --category notes --key meeting-notes --append content=" and also discussed budgets"

# Combined operations
fmemory update --category errors --key null-ref --set fix="Added null check" --increment frequency=1
```

**Value type inference for `--set`:**
- `true`/`false` -> JSON boolean
- Purely numeric string -> JSON number
- Everything else -> JSON string

### MCP Tool: `memory_update`

```json
{
  "name": "memory_update",
  "inputSchema": {
    "type": "object",
    "properties": {
      "category": { "type": "string" },
      "key": { "type": "string" },
      "set": {
        "type": "object",
        "description": "Attributes to set (key-value pairs)"
      },
      "remove": {
        "type": "array",
        "items": { "type": "string" },
        "description": "Attribute names to remove"
      },
      "increment": {
        "type": "object",
        "description": "Numeric attributes to increment (key-amount pairs)"
      },
      "namespace": { "type": "string" }
    },
    "required": ["category", "key"]
  }
}
```

Returns the full updated document.

## Implementation Plan

### 1. Backend: Add `update_item` method (`backend.rs`)

```rust
use ferridyn_server::client::UpdateActionInput;

pub async fn update_item(
    &self,
    category: &str,
    key: &str,
    actions: &[UpdateActionInput],
) -> Result<Option<Value>, MemoryError>
```

Maps to `FerridynClient::update_item_returning_new()`:
```rust
client.update_item_returning_new(
    &self.table_name,
    json!(category),        // partition_key
    Some(json!(key)),       // sort_key
    actions,
).await
```

For `Direct` test backend: implement as get-modify-put since `ferridyn_core` may not expose `update_item` directly.

### 2. CLI: Add `Update` subcommand (`cli.rs`)

New variant in the `Command` enum:
```rust
Update {
    #[arg(long)]
    category: String,
    #[arg(long)]
    key: String,
    #[arg(long, value_parser = parse_key_value, num_args = 1..)]
    set: Vec<(String, Value)>,
    #[arg(long, num_args = 1..)]
    remove: Vec<String>,
    #[arg(long, value_parser = parse_key_number, num_args = 1..)]
    increment: Vec<(String, f64)>,
    #[arg(long, value_parser = parse_key_value_string, num_args = 1..)]
    append: Vec<(String, String)>,
}
```

Helper parsers:
- `parse_key_value("resolved=true")` -> `("resolved", Value::Bool(true))`
- `parse_key_number("frequency=1")` -> `("frequency", 1.0)`
- `parse_key_value_string("content= more text")` -> `("content", " more text")`

The `--append` operation is application-level: fetch current value, concatenate, then include as a `set` action.

### 3. MCP: Add `memory_update` tool (`mcp.rs`)

New `UpdateParams` struct and handler method following the existing pattern. Converts `set`/`remove`/`increment` maps into `UpdateActionInput` actions.

### FerridynDB APIs Used

| Operation | DB API | Protocol |
|-----------|--------|----------|
| Set attribute | `UpdateActionInput { action: "set", path, value }` | `update_item` with `return_values: "ALL_NEW"` |
| Remove attribute | `UpdateActionInput { action: "remove", path, value: None }` | Same |
| Increment | `UpdateActionInput { action: "add", path, value }` | Same |

### Files Changed

| File | Change |
|------|--------|
| `backend.rs` | Add `update_item()` method |
| `cli.rs` | Add `Update` subcommand with `--set`, `--remove`, `--increment`, `--append` flags |
| `mcp.rs` | Add `UpdateParams` struct and `memory_update` tool handler |
| `error.rs` | Add `NotFound` variant if not already present |

## Acceptance Criteria

- [ ] `fmemory update --category C --key K --set attr=val` modifies one attribute
- [ ] `--set` with multiple values modifies all specified attributes
- [ ] `--remove attr` deletes the attribute from the document
- [ ] `--increment attr=N` atomically adds N to a numeric attribute
- [ ] `--append attr="text"` appends to a string attribute
- [ ] Updated item is displayed after modification (text and `--json`)
- [ ] Nonexistent item returns a clear error
- [ ] MCP `memory_update` tool works with structured JSON input
- [ ] Uses `update_item_returning_new` — no get-modify-put in production path
- [ ] Namespace parameter respected in both CLI and MCP
