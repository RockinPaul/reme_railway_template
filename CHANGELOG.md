# Changelog

## 2026-12-02

- `reme-ai[core]` 0.4.2.2 → 0.4.2.3; `reme-studio` stays at 0.1.1 (still the latest). The lock gains
  one package, `mss` (a new `reme-ai` dependency); every other pin is unchanged, 143 packages in all.
- Upstream changes that reach this deployment: search keeps unchanged BM25 documents on upsert
  instead of rebuilding them, `traverse` returns a readable summary with the full graph under
  `metadata.graph`, malformed daily indexes are kept and refresh failures reported, and auto-memory
  persists transcript corrections that reuse an ID. The rest is benchmarks, desktop integrations
  and CI.

### Upgrading an existing deployment

Nothing to change. The variables, the Caddy credential and the `/data/workspace` layout are the
same, and the Markdown workspace on the volume is read as it is.

## 2026-11-16

- `reme-ai[core]` 0.4.2.1 → 0.4.2.2, lock refreshed (142 packages); Caddy 2.11.4 → 2.11.9.
