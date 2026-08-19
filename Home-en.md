# 🌟 Lumina AI Core Documentation

Welcome to the complete technical documentation for Lumina AI Core. This covers everything from environment setup to deep integration.

---

## 🌐 Language
**[English](Home-en) | [中文](Home)**

---

## 🧭 Quick Navigation

- 🚀 **[Getting Started](Getting-Started-en)** — Requirements, build, run, and basic commands
- ⚙️ **[Configuration](Configuration-en)** — Port mapping, CLI args, and LuminaOptions in detail
- 🧩 **[API Reference](API-Reference-en)** — Integrate into your .NET projects (with full sample)
- 🖥️ **[MCP Integration](MCP-Integration-en)** — Let AI safely control your Windows PC
- 🧠 **[Implementation Notes](Implementation-Notes-en)** — Architecture, semantic drift stopping, style transfer internals

---

## 🧱 Tech Stack

| Component | Description |
| --- | --- |
| .NET 8 | Target framework `net8.0`, console application |
| llama.cpp | Local inference backend (`llama-server.exe`, OpenAI-compatible HTTP API) |
| GGUF Models | Bonsai-1.7B / 4B / 8B, Qwen2.5-0.5B |
| ModelContextProtocol 2.0.0 | MCP client (stdio transport) |
| Newtonsoft.Json 13.0.4 | JSON serialization |

---

## 📁 Directory Structure

```

Lumina-AI/
├── Lumina-AI.csproj              # Project file (net8.0)
├── Lumina-AI.sln                 # Solution file
├── Program.cs                    # Entry point + core services (LlamaChatService, context/cache/retriever)
├── LuminaOptions.cs               # Configurable options (host injection callbacks/events, library API)
├── I18n.cs                        # Bilingual utilities (language detection / translation / parsing)
├── StyleTransferService.cs       # Miya style transfer (incremental generation + semantic drift stopping)
├── CharacterIdentityService.cs   # Character identity templates (Ewin / Miya)
├── McpToolSelector.cs            # MCP tools
├── llama/                        # llama.cpp runtime + models (copied to output dir on build)
│   ├── llama-server.exe          # Inference server
│   ├── Bonsai-1.7B.gguf          # Fast mode
│   ├── Bonsai-4B.gguf            # Balanced mode (default)
│   ├── Bonsai-8B.gguf            # Quality mode
│   └── Qwen2.5-0.5B-Q4_K_M.gguf  # Style transfer model
└── mcp/
└── WindowsMcp.exe            # MCP server (Windows control tools)

```

---

[Back to top](#) | [Getting Started →](Getting-Started-en)