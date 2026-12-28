# wang-retry

[English](README.md) | 简体中文 | [自动生成双语 API](docs/API.html)

确定性固定延迟及有上限指数退避策略，抖动采样由调用方提供；不睡眠、不启动计时器、不产生随机数、不执行网络请求或任务。

`IsValid` 校验非负尝试次数及延迟、`InitialMs <= MaxMs`、有限倍率至少 1、抖动比例 [0,1]。`DelayMs` 尝试编号从 1 开始，非法或耗尽返回 -1；有限抖动样本限制到 [0,1]，非有限值拒绝。`MaxAttempts=0` 表示无限按需计算，而非无限生成计划。指数计算复杂度为尝试编号的对数，整数转换前限制上限，固定延迟且无抖动时保留精确 Int64；分数倍率和抖动有 float64 舍入。`ScheduleBounded` 生成调用方指定前缀，硬上限 65,536 项。`Schedule` 对非法、无限或超上限完整计划返回空列表，请改用按需计算或有界前缀。

```sh
wang test tests/Retry.test.wang --strict -j 1
wang test tests/Retry.test.wang --strict --native -j 1
wang run tools/GenerateApi.wang
```

Wang 1.0.9 macOS arm64 实测 VM 7/7、Native 7/7，覆盖最大 Int64 尝试编号和延迟。七个 API 从源码双语注释及函数签名自动生成 HTML。
