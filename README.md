# Weavatrix SEO MCP

[![crates.io](https://img.shields.io/crates/v/weavatrix-seo-mcp.svg)](https://crates.io/crates/weavatrix-seo-mcp)
[![npm](https://img.shields.io/npm/v/weavatrix-seo.svg)](https://www.npmjs.com/package/weavatrix-seo)
[![MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![MSRV](https://img.shields.io/badge/MSRV-1.88-blue.svg)](Cargo.toml)

Bounded **MCP** host for [Weavatrix SEO](https://github.com/Weavatrix/weavatrix-seo). Transport is [mcport](https://github.com/Weavatrix/mcport). The engine stays read-only. This repo is the installable agent surface; crawl, graph, and rules live in `weavatrix-seo`.

```bash
cargo install weavatrix-seo-mcp --locked
npm install -g weavatrix-seo
weavatrix-seo-mcp --allow-root PATH
```

From this checkout or git:

```bash
cargo install --path . --locked
cargo install --git https://github.com/Weavatrix/weavatrix-seo-mcp --locked
```

`weavatrix-seo mcp` in the CLI is the same host. The npm package launches this binary as `weavatrix-seo-mcp`.

Paths a tool accepts are confined to `--allow-root` (cwd when omitted). Missing evidence is `unmeasured`, never green.

`0.6.1` is Precision & Surface Contracts. Strong conclusions name a method, authority, scope, and evidence.

## Tools

`seo_inventory`, `seo_audit`, `seo_opportunities`, `seo_plan`, `seo_compare`, `seo_links`, `seo_vectors`, `seo_diff`, `seo_gate`, `seo_explain`, `seo_observations`, `seo_query`, `seo_retrieve`, `seo_similar`, `seo_chunks`.

## License

MIT. See [LICENSE](LICENSE).
