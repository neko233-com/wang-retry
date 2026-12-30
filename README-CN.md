# wang-retry

[English](README.md) | 简体中文 | [自动生成双语 API](docs/API.html)

确定性固定或有上限指数退避，抖动由调用者提供。非法或耗尽返回 -1，无限次数仅用于按需计算，计划上限 65536。不主动执行重试或网络。

当前 main 模块别名 Retry，入口 src/Retry.wang，清单 0.2.0 开发版本；历史 v0.1.0 标签保留，不视为当前语言验收或新标签发布。依赖使用确定提交并保留锁文件。

```sh
wang check .
wang test tests/Retry.test.wang --strict -j 1
wang test tests/Retry.test.wang --strict --wbc -j 1
wang test tests/Retry.test.wang --strict --native -j 1
wang run tools/GenerateApi.wang
```

Mac arm64、CWANG=0：VM/WBC/原生 AOT 每种 7/7 通过，无 unsupported。精确编译器 SHA 见英文文档，不代表其他平台验收。
