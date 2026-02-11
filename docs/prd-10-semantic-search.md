# PRD-10: Semantic Search via Embeddings

## Summary

Store vector embeddings alongside memories and support similarity-based recall using FerridynDB's native HNSW vector indexes, enabling fast and accurate retrieval by meaning rather than keyword — without an LLM call per query.

## Background

Every recall query currently goes through Claude Haiku for query resolution (`resolve_query`), costing an API call and ~1-2 seconds. Recall quality depends entirely on the LLM's ability to map the query to the right index/key — it can miss items that are semantically relevant but don't match the exact category or key pattern the LLM generates.

FerridynDB now provides native in-memory HNSW-based approximate nearest neighbor (ANN) search with:
- Configurable distance metrics: cosine, euclidean, dot product
- Post-ANN attribute filtering with oversampling
- Sidecar persistence (`.vec` file) for warm restarts
- Brute-force fallback for datasets under 100 items

This eliminates the need for client-side similarity computation entirely.

## Design

### Embedding Provider Abstraction

```rust
#[async_trait]
pub trait EmbeddingClient: Send + Sync {
    async fn embed(&self, text: &str) -> Result<Vec<f32>, EmbeddingError>;
    fn dimensions(&self) -> usize;
}
```

**Implementations (in order of priority):**

1. **`FastEmbedClient`** (local, no API key needed) — uses `fastembed-rs` crate with `BAAI/bge-small-en-v1.5` (384 dimensions, ~33MB model). Default choice.
2. **`VoyageClient`** (API) — Voyage AI `voyage-3-lite` (512 dimensions). For higher quality when API key is available.
3. **`MockEmbeddingClient`** — For tests. Returns deterministic vectors based on text hash.

Configuration via env vars:
- `FMEMORY_EMBEDDING_PROVIDER=local|voyage` (default: `local`)
- `VOYAGE_API_KEY` (required if `voyage`)

### Vector Index Setup

On `fmemory init` (and auto-init), create a vector index on the memories table:

```rust
client.create_vector_index(
    &table_name,          // e.g. "memories" or "memories_myproject"
    "embedding-idx",      // index name
    "_embedding",         // attribute containing the vector
    384,                  // dimensions (matches embedding provider)
    "cosine",             // distance metric
).await?;
```

The vector index lives alongside the existing partition schemas and secondary indexes. The dimensions must match the configured embedding provider.

### On Store: Compute and Persist Embedding

When storing an item, compute embedding of a text representation:

```rust
fn embedding_text(item: &Value) -> String {
    // Concatenate key + important string attributes
    // e.g., for decisions: "{key} {rationale} {alternatives}"
    // Generic fallback: "{key} {all_string_values_joined}"
}
```

Store as `_embedding: [f32; N]` attribute (prefixed with `_` to indicate internal). FerridynDB's vector index automatically picks up items with this attribute.

### On Recall: Native ANN Search

```bash
# Semantic search (vector similarity)
fmemory recall --semantic "how does authentication work in this project?"

# Semantic search scoped to a category
fmemory recall --semantic "error handling patterns" --category architecture

# Hybrid: semantic + category filter
fmemory recall --semantic "JWT token issues" --category issues
```

**Flow:**
1. Compute embedding of the query text via the configured embedding provider
2. Call `query_vector_index` with the query vector and `top_k`
3. If `--category` is specified, apply post-ANN filter: `Eq(Attr("category"), Literal(category))`
4. Return results sorted by similarity score (DB returns them pre-sorted)
5. Include `similarity_score` in JSON output
6. Strip `_embedding` from display output (too large)

**FerridynDB call (no category filter):**
```rust
let results: Vec<ScoredItemInfo> = client.query_vector_index(
    &table_name,
    "embedding-idx",
    &query_embedding,   // Vec<f32>
    top_k,              // e.g. 10
    None,               // no filter
    None,               // no oversampling
).await?;
```

**With category filter and oversampling:**
```rust
let results = client.query_vector_index(
    &table_name,
    "embedding-idx",
    &query_embedding,
    top_k,
    Some(FilterExpr::eq(
        FilterExpr::attr("category"),
        FilterExpr::Literal(json!(category)),
    )),
    Some(3),  // oversampling: retrieve 3x candidates before filtering
).await?;
```

Each `ScoredItemInfo` contains:
- `item: Value` — the full document
- `score: f64` — similarity score (higher = more similar for cosine)

### Hybrid Mode

| Flag | Behavior |
|------|----------|
| `--semantic "query"` | Pure vector search via DB vector index |
| `--query "query"` | Current LLM-powered resolution (unchanged) |
| (no flag, via `-p`) | Try semantic first; if best score < 0.5, fall back to LLM |

### MCP Tool

Extend `memory_query` with optional `semantic` parameter:

```json
{
  "name": "memory_query",
  "inputSchema": {
    "properties": {
      "category": { "type": "string" },
      "semantic": {
        "type": "string",
        "description": "Semantic search query (uses embedding similarity via HNSW vector index)"
      },
      "prefix": { "type": "string" },
      "limit": { "type": "number" },
      "namespace": { "type": "string" }
    }
  }
}
```

When `semantic` is provided, use `query_vector_index` instead of partition query.

### Embedding Backfill

Existing items won't have embeddings. Provide a backfill command:

```bash
# Compute embeddings for all items that don't have one
fmemory embed --backfill

# Backfill a specific category
fmemory embed --backfill --category architecture

# Show embedding status
fmemory embed --status
```

After backfill, the vector index automatically includes newly-embedded items on next query.

## Implementation Plan

### 1. Embedding client trait and implementations (new: `embedding.rs`)

```rust
pub trait EmbeddingClient { ... }
pub struct FastEmbedClient { model: TextEmbedding }
pub struct VoyageClient { api_key: String, client: reqwest::Client }
pub struct MockEmbeddingClient { dimensions: usize }
```

FastEmbed: use `fastembed` crate. Model downloads on first use to `~/.cache/fastembed/`.

Voyage: HTTP POST to `https://api.voyageai.com/v1/embeddings`.

### 2. Backend: Add vector index methods (`backend.rs`)

```rust
pub async fn create_vector_index(
    &self,
    name: &str,
    attribute: &str,
    dimensions: usize,
    metric: &str,
) -> Result<(), MemoryError>

pub async fn query_vector_index(
    &self,
    index_name: &str,
    vector: &[f32],
    top_k: usize,
    filter: Option<FilterExpr>,
    oversampling_factor: Option<usize>,
) -> Result<Vec<ScoredItem>, MemoryError>

pub async fn drop_vector_index(&self, name: &str) -> Result<(), MemoryError>
pub async fn list_vector_indexes(&self) -> Result<Vec<VectorIndexInfo>, MemoryError>
```

Maps directly to `FerridynClient::create_vector_index`, `query_vector_index`, etc.

For `Direct` test backend: use `FerridynDB::create_vector_index` and `query_vector_index` from `ferridyn_core` directly.

### 3. Vector index initialization (`schema.rs` or `backend.rs`)

Add to `ensure_predefined_schemas()` or create a separate `ensure_vector_index()`:

```rust
pub async fn ensure_vector_index(&self, dimensions: usize) -> Result<(), MemoryError> {
    let indexes = self.list_vector_indexes().await?;
    if indexes.iter().any(|i| i.name == "embedding-idx") {
        return Ok(());
    }
    self.create_vector_index("embedding-idx", "_embedding", dimensions, "cosine").await
}
```

Called during `fmemory init` and auto-init when embeddings feature is enabled.

### 4. Store: Compute and attach embedding (`cli.rs`, `mcp.rs`)

In `remember` and `memory_store`:
1. Build `embedding_text()` from item attributes
2. Call `embedding_client.embed(text)`
3. Attach `_embedding` to document before `put_item`

Make embedding optional — if provider is unavailable, store without embedding and log a warning.

### 5. Recall: Add `--semantic` flag (`cli.rs`)

In the `Recall` subcommand, add:
```rust
#[arg(long, help = "Semantic search query")]
semantic: Option<String>,
```

When present:
1. Compute query embedding
2. Call `backend.query_vector_index("embedding-idx", &embedding, limit, filter, oversampling)`
3. Map `ScoredItem` results to display format
4. Strip `_embedding` from output

### 6. MCP: Add `semantic` parameter to `memory_query` (`mcp.rs`)

Add `semantic: Option<String>` to `QueryParams`. When present, use vector search path.

### 7. Backfill command (`cli.rs`)

```rust
Embed {
    #[arg(long)]
    backfill: bool,
    #[arg(long)]
    category: Option<String>,
    #[arg(long)]
    status: bool,
}
```

Backfill: query all items, filter to those without `_embedding`, compute embedding, update via `update_item_returning_new` with `set("_embedding", vec)`.

Status: count items with/without embeddings per category.

### Dependencies

New crate dependencies:
- `fastembed` — local embedding model (optional feature flag)
- `reqwest` — already present for LLM client; reuse for Voyage API

### FerridynDB APIs Used

| Operation | DB API | Protocol |
|-----------|--------|----------|
| Create vector index | `create_vector_index(table, name, attr, dims, metric)` | `{"op":"create_vector_index",...}` |
| Store with embedding | `put_item(table, doc_with_embedding)` | Standard put_item |
| Semantic search | `query_vector_index(table, idx, vector, top_k, filter, oversampling)` | `{"op":"query_vector_index",...}` |
| Search + category filter | Same, with `filter: Eq(Attr("category"), Literal(cat))` | Same + `"filter":{...}` |
| List vector indexes | `list_vector_indexes(table)` | `{"op":"list_vector_indexes",...}` |
| Drop vector index | `drop_vector_index(table, name)` | `{"op":"drop_vector_index",...}` |
| Backfill embedding | `update_item_returning_new` with `set("_embedding", vec)` | Standard update_item |

### Files Changed

| File | Change |
|------|--------|
| New `embedding.rs` | `EmbeddingClient` trait, `FastEmbedClient`, `VoyageClient`, `MockEmbeddingClient`, `embedding_text()` |
| `backend.rs` | Add `create_vector_index()`, `query_vector_index()`, `drop_vector_index()`, `list_vector_indexes()` |
| `cli.rs` | Add `--semantic` to `Recall`, add `Embed` subcommand |
| `mcp.rs` | Add `semantic` param to `QueryParams`, vector search in `memory_query` |
| `schema.rs` | Add `ensure_vector_index()` to init flow |
| `Cargo.toml` | Add `fastembed` dependency (behind feature flag) |

**Dependency:** PRD-03 (Incremental Update) for the backfill command's partial updates.

### Feature Gating

Use a Cargo feature flag `embeddings` (default: off) to avoid pulling in the `fastembed` dependency (~33MB model) for users who don't need semantic search:

```toml
[features]
default = []
embeddings = ["dep:fastembed"]
```

When the feature is disabled, `--semantic` and `embed` commands return a clear error message. The vector index is not created during init.

### Dimension Consistency

The vector index dimensions must match the embedding provider's output dimensions. If the provider changes (e.g., switching from fastembed/384 to voyage/512), the vector index must be dropped and recreated, and all items must be re-embedded via backfill. The `embed --status` command should warn if there's a dimension mismatch.

## Acceptance Criteria

- [ ] Embedding computed and stored on `remember` / `memory_store` (when embedding provider available)
- [ ] `fmemory init` creates vector index `embedding-idx` when embeddings feature is enabled
- [ ] `--semantic "query"` uses `query_vector_index` for ANN recall
- [ ] `--semantic --category C` applies post-ANN filter for category scoping
- [ ] Results include `similarity_score` in JSON output
- [ ] `_embedding` field stripped from display output (too large)
- [ ] Embedding provider configurable via `FMEMORY_EMBEDDING_PROVIDER`
- [ ] Local embedding (fastembed) works without API key
- [ ] API embedding (Voyage) works with `VOYAGE_API_KEY`
- [ ] `fmemory embed --backfill` computes embeddings for existing items
- [ ] `fmemory embed --status` shows per-category embedding coverage and dimension info
- [ ] Graceful degradation: if embedding unavailable, store proceeds without embedding
- [ ] Hybrid mode: `-p` tries semantic first, falls back to LLM
- [ ] `embeddings` feature flag controls dependency inclusion and vector index creation
- [ ] Dimension mismatch detected and warned about in `embed --status`
