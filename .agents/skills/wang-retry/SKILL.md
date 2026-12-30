---
name: wang-retry
description: "Deterministic constant or capped exponential delay with caller-supplied jitter."
---

# wang-retry

- Main development manifest 0.2.0, entry src/Retry.wang, alias Retry. Verify exact current commit and retain the lock; historical tags remain immutable.
- Read wang.toml, src/Retry.wang, README and AGENTS before use.
- Consumer dependency: Retry = { git = "https://github.com/neko233-com/wang-retry", branch = "main" }; import Retry;. No dependencies; no legacy aliases.

## API and boundaries

Deterministic constant or capped exponential delay with caller-supplied jitter. Invalid/exhausted calls return -1. Unlimited attempts permit on-demand O(log attempt) computation, not unbounded schedules; ScheduleBounded caps at 65536. No sleeping/network/retry execution.

## Targeted local verification

```sh
wang check .
wang test tests/Retry.test.wang --strict -j 1
wang test tests/Retry.test.wang --strict --wbc -j 1
wang test tests/Retry.test.wang --strict --native -j 1
wang run tools/GenerateApi.wang
```

Mac arm64, CWANG=0, exact strict Wang compiler SHA256 19f2689062bb47d7bda30414ebe1b4c352696c47faf16c166d863b6e27d1cc55: 7/7 each on source VM, complete WBC (no fallback), and stock native AOT. Use bounded synthetic fixtures, reuse valid caches, remove owned scratch, avoid unrelated processes/network or GitHub Actions. No cross-platform/production claim beyond actual receipts.
