# TODO

## For Iris (zone)

Iris needs these capabilities for agent-authored insights:

- [x] `moonlet-embed` - Embedding generation integration
  - Providers: OpenAI, Azure, Gemini, Cohere, Mistral, Ollama, Together
  - API: `embed.generate(provider, model?, texts)` -> array of float vectors
  - Async: `embed.start_generate(provider, model?, texts)` -> Handle
  - Uses rig-core EmbeddingModel trait

- [x] `moonlet-libsql` - LibSQL/SQLite with native vector support
  - API: `libsql.open(path)`, `libsql.open_memory()` -> Connection
  - Connection: `conn:execute(sql, params?)`, `conn:query(sql, params?)`
  - Vector helpers: `libsql.vector32(array)`, `libsql.vector64(array)`
  - Native vector similarity via `vector_distance_cos()`, `vector_top_k()`
  - DiskANN indexes for fast KNN queries

- [x] `moonlet-sessions` - Session parsing integration
  - Wraps normalize-sessions for Lua access
  - API: `sessions.parse(path)` -> session data, `sessions.list()`, `sessions.formats()`, `sessions.detect(path)`
  - Formats: Claude Code, Gemini CLI, Codex
  - Analysis is done in Lua (not Rust)

## CLI

- [x] `moonlet` crate - CLI binary that:
  - Reads `.moonlet/config.toml`
  - Sets up Lua runtime with requested integrations
  - Runs the entry point script
  - Commands: `moonlet run [path]`, `moonlet init [path]`

## Architecture

- [x] Move LLM client from moonlet-core to moonlet-llm integration
- [x] moonlet-core should be minimal (just runtime infrastructure)
- [ ] **Abstract LLM APIs to reduce rig coupling** - moonlet-llm and moonlet-embed currently use rig-core traits directly. Consider abstracting the Lua-facing API to avoid tight coupling to rig's evolution. This would allow swapping LLM backends or upgrading rig without breaking Lua scripts.

## Integrations

- [x] `moonlet-libsql` - Direct libsql/SQLite access from Lua (with vector support)
- [ ] `moonlet-reed` - S-expression parsing/codegen (deferred: unclear value with single frontend/backend)
- [ ] `moonlet-nanites` - Nanites orchestration substrate (construct/inspect/run task graphs from Lua)
- [ ] `moonlet-unshape` - Unshape media generation (node graph construction/evaluation from Lua)
- [ ] `moonlet-tiltshift` - Tiltshift binary structure extraction
- [ ] `moonlet-paraphase` - Paraphase format conversion routing
- [ ] `moonlet-rescribe` - Rescribe document conversion
- [ ] `moonlet-gels` - Gels grammar inference
- [ ] `moonlet-dew` - Dew expression evaluation

## Distribution

- [x] Modular flake packaging
  - [x] Expose each integration as a separate flake output (cffi-based plugins can be built independently)
  - [x] Add `moonlet-full` package that depends on all integrations
  - [ ] Consider: config attrset to select which modules to include in a custom build

## moonlet-normalize integration

### Implemented

- [x] `cap:security()` - Security analysis (runs bandit for Python, graceful fallback if not installed)
- [x] `cap:docs(limit?)` - Documentation coverage analysis (per-language breakdown, worst files)
- [x] `cap:files(limit?)` - Large files analysis (by lines, by language)
- [x] `cap:duplicates(opts?)` - Duplicate function detection
- [x] `cap:hotspots()` - Git churn hotspot analysis
- [x] `cap:stale_docs()` - Find stale documentation
- [x] `cap:check_refs()` - Check documentation references
- [x] `cap:ast(path, opts?)` - AST inspection (sexp, json, or tree format)
- [x] `cap:query(pattern, opts?)` - Tree-sitter/ast-grep queries
- [x] `cap:trace(symbol, opts?)` - Value provenance tracing
- [x] `cap:callers(symbol)` - Find callers (requires normalize index)
- [x] `cap:callees(symbol)` - Find callees (requires normalize index)

### Future considerations

- Batch edit support (`normalize.edit.batch()`) - normalize has BatchEdit for atomic multi-file edits
