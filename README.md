# moonlet

Lua runtime with plugin system for the rhi ecosystem.

## Crates

| Crate | Description |
|-------|-------------|
| `moonlet-core` | Core runtime infrastructure |
| `moonlet-lua` | Lua runtime with Integration trait |

### Plugins

| Crate | Description |
|-------|-------------|
| `moonlet-fs` | Filesystem access with capability-based security |
| `moonlet-llm` | Multi-provider LLM completions |
| `moonlet-embed` | Multi-provider vector embeddings |
| `moonlet-libsql` | LibSQL/SQLite with vector support |
| `moonlet-normalize` | [normalize](https://github.com/rhi-zone/normalize) code intelligence: view, search, analyze, edit |
| `moonlet-sessions` | Session parsing |
| `moonlet-tools` | Linters, formatters, type checkers, test runners |
| `moonlet-ecosystems` | Package ecosystem queries and auditing |
| `moonlet-package-index` | Package registry metadata lookups |

## Usage

```bash
moonlet init          # Create .moonlet/config.toml
moonlet run           # Run the entry script
```

Enable plugins under `[plugins]` in `.moonlet/config.toml` and configure their capabilities under `[caps.<plugin>]`. Scripts reach them as `caps.<plugin>.<name>`, e.g. `caps.normalize.project:view(path)`.

## Development

```bash
nix develop        # Enter dev shell
cargo test         # Run tests
cargo clippy       # Lint
```

## License

MIT OR Apache-2.0
