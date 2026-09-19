# ⚙️ 配置与参数

所有可调参数集中在 `LuminaOptions` 类（`LuminaOptions.cs`）中，其默认值取自原 `AppConfig` 静态常量（`Program.cs`）：

| 参数 | 默认值 | 说明 |
| --- | --- | --- |
| `Language` | Auto | 界面语言（`Auto` = 跟随系统，`Chinese` / `English` 手动指定） |
| `ManualContextSize` | 0 | 手动指定上下文长度（0 = 按内存自动计算） |
| `MaxResponseTokens` | 1024 | 单次回答最大 token 数 |
| `EnableSemanticCache` | true | 是否启用语义缓存 |
| `SimilarityThreshold` | 0.85 | 缓存命中相似度阈值 |
| `MaxCacheEntries` | 100 | 缓存条目上限 |
| `HistoryRetrievalTopK` | 5 | 历史检索召回条数 |
| `RelevanceCheckRounds` | 5 | 相关性判断参考最近 N 轮 |
| `RelevanceThreshold` | 0.3 | 相关性阈值 |
| `DefaultMode` | Balanced | 默认模型模式（`LuminaOptions.InitialMode`） |
| `StyleTransferPort` | 38090 | 风格转换服务器端口 |

> 风格转换相关配置（`StyleTransferPort` / `StyleTransferModel` / `StyleTransferContextSize`）由 `StyleTransferService` 内部管理，不对外开放配置。

---

## 🔌 端口规划 (已废弃，仅 Build 5 和 Build 9 使用)

| 端口 | 用途 |
| --- | --- |
| 38080 | Quality 模式（Bonsai-8B） |
| 38081 | Balanced 模式（Bonsai-4B） |
| 38082 | Fast 模式（Bonsai-1.7B） |
| 38090 | 风格转换（Qwen2.5-0.5B） |

---

[← 快速开始](Getting-Started) | [类库 API →](API-Reference)