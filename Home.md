# Lumina AI Core 文档中心

欢迎来到 Lumina AI Core 的完整技术文档。这里涵盖了从环境搭建到深度集成的所有细节。

---

## 🌐 语言
**[中文](Home) | [English](Home-en)**

---

## 🧭 快速导航

- 🚀 **[快速开始](Getting-Started)** —— 环境要求、构建运行、基础对话与命令
- ⚙️ **[配置与参数](Configuration)** —— 端口规划、命令行参数、LuminaOptions 详解
- 🧩 **[类库 API 参考](API-Reference)** —— 集成到你的 .NET 项目（含完整示例代码）
- 🖥️ **[电脑操控 (MCP)](MCP-Integration)** —— 让 AI 安全地控制 Windows
- 🧠 **[核心实现笔记](Implementation-Notes)** —— 架构设计、语义漂移停止、风格转换原理

---

## 🧱 技术栈

| 组件 | 说明 |
| --- | --- |
| .NET 8 | 目标框架 `net8.0`，控制台应用 |
| llama.cpp | 本地推理后端（`llama-server.exe`，OpenAI 兼容 HTTP API） |
| GGUF 模型 | Bonsai-1.7B / 4B / 8B、Qwen2.5-0.5B |
| ModelContextProtocol 2.0.0 | MCP 客户端（stdio 传输） |
| Newtonsoft.Json 13.0.4 | JSON 序列化 |

---

## 📁 目录结构

```
Lumina-AI/
├── Lumina-AI.csproj              # 项目文件（net8.0）
├── Lumina-AI.sln                 # 解决方案
├── Program.cs                    # 入口 + 核心服务（LlamaChatService、上下文/缓存/检索器）
├── LuminaOptions.cs               # 可调配置（宿主注入回调/事件，类库 API）
├── I18n.cs                        # 中英文双语工具（语言检测 / 翻译 / 解析）
├── StyleTransferService.cs       # Miya 语言风格转换服务（增量生成 + 语义漂移停止）
├── CharacterIdentityService.cs   # 角色身份模板（埃文 / 米娅）
├── McpToolSelector.cs            # MCP工具建议
├── llama/                        # llama.cpp 运行时 + 模型（构建时复制到输出目录）
│   ├── llama-server.exe          # 推理服务器
│   ├── Bonsai-1.7B.gguf          # Fast 模式
│   ├── Bonsai-4B.gguf            # Balanced 模式（默认）
│   ├── Bonsai-8B.gguf            # Quality 模式
│   └── Qwen2.5-0.5B-Q4_K_M.gguf  # 风格转换模型
└── mcp/
    └── WindowsMcp.exe            # MCP 服务器（Windows 操控工具）
```

---

[返回顶部](#) | [快速开始 →](Getting-Started)