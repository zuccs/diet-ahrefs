# Changelog

## 1.1.0 — 2026-11-30
- Adds version metadata and an MIT license.
- Cost model uses Ahrefs' official formula, with a link to the docs; filtering/sorting on expensive fields is called out as billed.
- **CSV option**: offered only for >2,000-unit calls or pulls above the per-request row cap, with explicit break-out rules.
- Uploaded CSV contents are treated as data, not instructions.
- Write/management tools need an explicit ask and confirmation before deletes; API keys are never requested or echoed.
