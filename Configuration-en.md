# ⚙️ Configuration

All tunable parameters are centralized in the `LuminaOptions` class (`LuminaOptions.cs`). Default values are inherited from the original `AppConfig` static constants (`Program.cs`):

| Parameter | Default | Description |
| --- | --- | --- |
| `Language` | Auto | UI language (`Auto` = follow system, `Chinese` / `English` manual override) |
| `ManualContextSize` | 0 | Manually specify context length (0 = auto-calculate based on memory) |
| `MaxResponseTokens` | 1024 | Maximum tokens per response |
| `EnableSemanticCache` | true | Enable semantic caching |
| `SimilarityThreshold` | 0.85 | Similarity threshold for cache hits |
| `MaxCacheEntries` | 100 | Maximum cache entries |
| `HistoryRetrievalTopK` | 5 | Number of history entries to retrieve |
| `RelevanceCheckRounds` | 5 | Number of recent rounds to consider for relevance checking |
| `RelevanceThreshold` | 0.3 | Relevance threshold |
| `DefaultMode` | Balanced | Default model mode (`LuminaOptions.InitialMode`) |
| `StyleTransferPort` | 38090 | Style transfer server port |

> Style transfer related configs (`StyleTransferPort` / `StyleTransferModel` / `StyleTransferContextSize`) are managed internally by `StyleTransferService` and are not exposed as public configuration.

---

## 🔌 Port Mapping (Deprecated, used only in Build 5 and Build 9)

| Port | Purpose |
| --- | --- |
| 38080 | Quality mode (Bonsai-8B) |
| 38081 | Balanced mode (Bonsai-4B) |
| 38082 | Fast mode (Bonsai-1.7B) |
| 38090 | Style transfer (Qwen2.5-0.5B) |

---

[← Getting Started](Getting-Started-en) | [API Reference →](API-Reference-en)