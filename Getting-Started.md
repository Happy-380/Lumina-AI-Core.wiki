# 🚀 快速开始

## ⚙️ 环境要求

- **Windows**（依赖 Win32 API 内存查询与控制台 ANSI 颜色）
- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- 建议内存：
  - Fast（1.7B）：≥ 2 GB
  - Balanced（4B）：≥ 4 GB
  - Quality（8B）：≥ 8 GB
（程序会按可用内存自动计算上下文长度）

---

## 🏗️ 构建与运行

### 准备资源文件

克隆此仓库后，请下载 `Release` 中的 `models.zip.001`，`models.zip.002`, `Lumina-Engine.zip` 和 `mcp.zip`。

1. 双击打开 `models.zip.001`，解压出其中的 `models` 文件夹并放置在项目的根目录。
2. 双击打开 `mcp.zip`，解压出其中的 `mcp` 文件夹，也放置在项目根目录。
3. 双击打开 `Lumina-Engine.zip`，解压出其中的 `Lumina-Engine` 文件夹，也放置在项目根目录。

最终文件夹结构应与 [Home](Home) 页展示的目录结构一致。

### 双模式构建

项目支持两种应用模式，通过 `-p:BuildAsLibrary` 切换：

```bash
# 模式 1：控制台应用（默认）
dotnet build -c Release              # 生成 Lumina-AI.exe

# 模式 2：类库（供其他项目引用）
dotnet build -c Release -p:BuildAsLibrary=true   # 生成 Lumina-AI.dll
```

类库模式下会自动通过 `LIBRARY_MODE` 条件编译排除控制台入口 `Program.Main`，只暴露 `LlamaChatService` / `LuminaOptions` 等公共 API。

### 运行控制台应用

```bash
# 运行（默认 Balanced 模式）
dotnet run --project Lumina-AI.csproj

# 或直接运行输出目录中的可执行文件
cd bin/Release/net8.0
Lumina-AI.exe
```

首次启动会自动拉起 `llama-server`（根据可用内存初始化上下文），启动完成后即可对话。

---

## 💬 使用说明

### 对话

启动后输入内容直接对话。每轮对话前会询问回答角色：

```
选择回答角色：1) Ewin  2) Miya-Bonsai  [回车默认 Miya-Bonsai]
```

- **Ewin**：模型直接输出，不做风格转换。
- **Miya-Bonsai**：模型回答后再经 Qwen2.5-0.5B 转换为米娅风格（口语化、可爱、略带撒娇）。

### 内置命令

| 命令 | 说明 |
| --- | --- |
| `/mode fast\|balanced\|quality` | 切换模型模式（会重启对应端口的 llama-server） |
| `/lang zh\|en\|auto` | 切换界面语言（运行中即时生效，`auto` 跟随系统） |
| `/clear` | 清除对话历史（含检索索引） |
| `/stats` | 查看语义缓存统计 |
| `exit` | 退出程序（自动清理 llama-server / MCP 进程） |

### 界面语言

界面默认按**系统当前语言**自动选择（中文系统 → 中文，其他 → 英文），三种控制方式：

1. **系统默认**（`Auto`）：什么都不做，跟随系统语言。
2. **命令行参数**：启动时 `--lang zh` / `--lang en` / `--lang auto`。
3. **运行中切换**：输入 `/lang zh` / `/lang en` / `/lang auto`，或中文命令 `语言 中文` 等，立即生效。

所有界面提示、服务状态消息、确认弹窗文案均会随语言切换；对话内容本身（AI 回复）不受影响。

---

### 命令行参数

```bash
# 指定初始模型模式
Lumina-AI.exe --mode fast        # fast | balanced | quality

# 指定界面语言（默认 Auto = 跟随系统语言）
Lumina-AI.exe --lang zh          # zh | en | auto
Lumina-AI.exe --lang en --mode fast   # 可组合使用

# 导入历史对话（JSON 数组格式：[{"role":"user","content":"..."}, ...]）
Lumina-AI.exe --history history.json
```

---

[← 返回首页](Home) | [配置与参数 →](Configuration)