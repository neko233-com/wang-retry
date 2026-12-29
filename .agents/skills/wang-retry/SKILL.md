---
name: wang-retry
description: "Plan caller-bounded deterministic linear/exponential retry delays with jitter."
---

<!-- wang-library-agent-skill:v1 -->
# wang-retry

Use the exact package API, not a guessed standard-library equivalent.

- Package: `wang-retry`, manifest version `0.1.0`, entry `src/lib.wang`.
- Source revision: `f6b172143b6b68025df6ab823f88ab5d449bf387` (reviewed source, not a release tag).
- Catalog source evidence: `v0.1.0` (historical proof may differ from the source revision).
- Declared dependency aliases: none. Preserve a checked lock and the configured shared cache.
- Read `wang.toml`, `src/lib.wang`, and `README.md` before implementing a consumer; exact signatures and limitations live there. Relative imports are case-sensitive.
- For a new consumer, the named-ref descriptor is `retry = { git = "https://github.com/neko233-com/wang-retry", branch = "main" }` under `[dependencies]`. Verify the resolved commit against the source you reviewed and retain its exact lock. Import with `import retry;`. Do not silently update an existing lock.

## Choose the API

`Exponential`, `Linear`, `WithJitter`, `DelayMs`, `ScheduleBounded`

- Validate policy then calculate a 1-based attempt delay with explicit jitter sample. Materialize only a bounded prefix via ScheduleBounded.

## Boundaries

- No sleep/network/retry execution; never apply automatically to uncertain non-idempotent operations.

## Local validation

- Start with `wang check .`; run only the affected existing test group(s): `tests/Retry.test.wang`.
- Example from repo root: `wang test tests/Retry.test.wang --strict -j 1` and `wang test tests/Retry.test.wang --strict --native -j 1`. These are commands, not new verification receipts. Use only the changed test group during development; use explicit synthetic/local service fixtures and remove only owned scratch processes/files.
- If the checked compiler or dependency rejects older syntax, migrate intentionally with tests; never disable ownership to hide a diagnostic. Do not claim TLS, live service, platform or production acceptance beyond actual evidence.
