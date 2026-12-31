# Tipiṭaka Release Assets (`DhammaAtlas/tipitaka-release-assets`)

> **Status:** Active (Public · Open Data) — Immutable, quote-free, SHA-256-verified public graph datasets and font assets powering [**Tipiṭaka Cosmos**](https://tipitaka.lankaatlas.org/) and downstream [**LankaAtlas**](https://lankaatlas.org/) / [**DhammaAtlas**](https://dhamma.lankaatlas.org/) research tools.

- **Tipiṭaka Cosmos Explorer:** https://tipitaka.lankaatlas.org/
- **DhammaAtlas Portal & Quote Verifier:** https://dhamma.lankaatlas.org/ ([`/verify/`](https://dhamma.lankaatlas.org/verify/))
- **LankaAtlas Main Portal:** https://lankaatlas.org/
- **Public Read-Only MCP Endpoint (No API Key):** https://mcp.lankaatlas.org/api/mcp

## Contents

- [`asset-manifest.json`](asset-manifest.json) — Cryptographic SHA-256 manifest pinning every published data shard and static asset.
- [`data/`](data/) — Quote-free, split graph JSON payloads (`core_graph.json`, collection packs, title indices, and MCP index partitions).
- [`assets/`](assets/) — Immutable static assets used by the web explorer.
- [`licenses/`](licenses/) — Third-party font and upstream dataset licence notices.

## Provenance & Quote-Free Guarantee

All published files in this repository are strictly **quote-free**: they store stable entity IDs, verified structural/semantic graph edges, and citation receipts pointing to pinned Buddha Jayanthi Tipiṭaka (Tipitaka.lk) and SuttaCentral editions without republishing copyrighted verse text. Consumers should always pin a specific immutable commit SHA and verify digests against `asset-manifest.json`.

## Machine-Readable & AI Access

- **Tipiṭaka Subdomain Discovery:** [`https://tipitaka.lankaatlas.org/llms.txt`](https://tipitaka.lankaatlas.org/llms.txt) · [`https://tipitaka.lankaatlas.org/sitemap.xml`](https://tipitaka.lankaatlas.org/sitemap.xml)
- **Ecosystem Discovery:** [`https://lankaatlas.org/llms.txt`](https://lankaatlas.org/llms.txt) · [`https://lankaatlas.org/llms-full.txt`](https://lankaatlas.org/llms-full.txt) · [`https://lankaatlas.org/ecosystem.json`](https://lankaatlas.org/ecosystem.json)
- **Public Read-Only MCP Endpoint:** `https://mcp.lankaatlas.org/api/mcp` ([Health](https://mcp.lankaatlas.org/healthz))
- **Source Generator:** [`DhammaAtlas/tipitaka-knowledge-graph`](https://github.com/DhammaAtlas/tipitaka-knowledge-graph)
