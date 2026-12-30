# wang-retry

English | [简体中文](README-CN.md) | [Generated bilingual API](docs/API.html)

Deterministic constant or capped exponential delay with caller-supplied jitter. Invalid/exhausted calls return -1. Unlimited attempts permit on-demand O(log attempt) computation, not unbounded schedules; ScheduleBounded caps at 65536. No sleeping/network/retry execution.

## Canonical Wang main

Module alias Retry, source entry src/Retry.wang, manifest 0.2.0 development source. Historical v0.1.0 tags remain immutable; use a canonical Wang compiler. This main update does not create a new release tag.

```toml
[dependencies]
Retry = { git = "https://github.com/neko233-com/wang-retry", branch = "main" }
```

```wang
import Retry;
```

Resolve an exact commit and retain its lock; do not silently update existing consumer locks.

```sh
wang check .
wang test tests/Retry.test.wang --strict -j 1
wang test tests/Retry.test.wang --strict --wbc -j 1
wang test tests/Retry.test.wang --strict --native -j 1
wang run tools/GenerateApi.wang
```

Mac arm64, CWANG=0, exact strict Wang compiler SHA256 19f2689062bb47d7bda30414ebe1b4c352696c47faf16c166d863b6e27d1cc55: 7/7 each on source VM, complete WBC (no fallback), and stock native AOT.
