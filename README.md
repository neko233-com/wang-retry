# wang-retry

English | [简体中文](README-CN.md) | [Generated bilingual API](docs/API.html)

Deterministic constant-delay or capped exponential retry planning with caller-injected symmetric jitter. No sleep, timer, randomness, network or task execution.

`IsValid` checks nonnegative attempts/durations, `InitialMs <= MaxMs`, finite multiplier ≥1 and jitter in [0,1]. `DelayMs` requires a positive 1-based attempt; invalid/exhausted calls return -1. A finite jitter sample is clamped to [0,1], nonfinite values rejected. `MaxAttempts=0` allows unlimited on-demand calculation, not unlimited materialization. Exponential delay calculation is logarithmic in the attempt index, caps before integer conversion, and preserves exact Int64 for no-growth/no-jitter cases; fractional multipliers/jitter have float64 rounding. `ScheduleBounded` materializes a caller-bounded prefix with at most 65,536 entries; `Schedule` returns empty for invalid, unlimited or over-limit complete schedules. Use `DelayMs` or a bounded prefix instead.

```sh
wang test tests/Retry.test.wang --strict -j 1
wang test tests/Retry.test.wang --strict --native -j 1
wang run tools/GenerateApi.wang
```

Wang 1.0.9 macOS arm64: 7/7 VM and 7/7 native tests, including maximum Int64 attempt and delay. Seven public APIs automatically generated from bilingual source annotations and signatures.
