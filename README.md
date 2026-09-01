# Weavatrix SEO MCP

[![MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![MSRV](https://img.shields.io/badge/MSRV-1.88-blue.svg)](Cargo.toml)

Bounded **MCP** host for [Weavatrix SEO](https://github.com/Weavatrix/weavatrix-seo). Transport is [mcport](https://github.com/Weavatrix/mcport). The engine stays read-only. This repo is the installable agent surface; crawl, graph, and rules live in `weavatrix-seo`.

```bash
cargo install --git https://github.com/Weavatrix/weavatrix-seo-mcp --locked
weavatrix-seo-mcp --allow-root PATH
```

Or from a checkout:

```bash
cargo install --path . --locked
```

`weavatrix-seo mcp` in the CLI is the same host.

Paths a tool accepts are confined to `--allow-root` (cwd when omitted). Missing evidence is `unmeasured`, never green.

## Tools

`seo_inventory`, `seo_audit`, `seo_opportunities`, `seo_plan`, `seo_compare`, `seo_links`, `seo_vectors`, `seo_diff`, `seo_gate`, `seo_explain`, `seo_observations`, `seo_query`, `seo_retrieve`, `seo_similar`, `seo_chunks`.

## License

MIT. See [LICENSE](LICENSE).
