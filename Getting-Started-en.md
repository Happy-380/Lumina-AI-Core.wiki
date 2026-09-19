# 🚀 Getting Started

## ⚙️ Requirements

- **Windows** (relies on Win32 API memory queries and console ANSI colors)
- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- Recommended RAM:
  - Fast (1.7B): ≥ 2 GB
  - Balanced (4B): ≥ 4 GB
  - Quality (8B): ≥ 8 GB 
the program will automatically calculate context length based on available memory.

---

## 🏗️ Build & Run

### Prepare Resource Files

After cloning this repository, download `models.zip.001`, `models.zip.002`, `Lumina-Engine.zip` and `mcp.zip` from the `Release` page.

1. Double-click `models.zip.001` to extract the `models` folder and place it in the project root.
2. Double-click `mcp.zip` to extract the `mcp` folder and place it in the project root.
3. Double-click `Lumina-Engine.zip` to extract the `Lumina-Engine` folder and place it in the project root.

The final folder structure should match the one shown on the [Home](Home-en) page.

### Dual-Mode Build

The project supports two modes, toggled via `-p:BuildAsLibrary`:

```bash
# Mode 1: Console App (default)
dotnet build -c Release              # Produces Lumina-AI.exe

# Mode 2: Class Library (for referencing in other projects)
dotnet build -c Release -p:BuildAsLibrary=true   # Produces Lumina-AI.dll
```

In library mode, LIBRARY_MODE conditional compilation removes Program.Main, exposing only LlamaChatService / LuminaOptions and other public APIs.

Run the Console App

```bash
# Run (default Balanced mode)
dotnet run --project Lumina-AI.csproj

# Or run the executable directly from the output directory
cd bin/Release/net8.0
Lumina-AI.exe
```

On first startup, it will automatically launch llama-server (initializing context based on available memory). You can start chatting once it's ready.

---

## 💬 Usage

### Chat

After startup, type your input to chat directly. Before each conversation turn, you'll be asked to choose a response role:

```
Select response role: 1) Ewin  2) Miya-Bonsai  [Enter defaults to Miya-Bonsai]
```

· Ewin: Direct model output, no style transfer.
· Miya-Bonsai: Model response is passed through Qwen2.5-0.5B to convert to Miya style (colloquial, cute, slightly playful).

### Built-in Commands

Command Description
/mode fast|balanced|quality Switch model mode (restarts the corresponding llama-server)
/lang zh|en|auto Switch UI language (takes effect immediately; auto follows system language)
/clear Clear conversation history (including retrieval index)
/stats View semantic cache statistics
exit Exit the program (automatically cleans up llama-server / MCP processes)

## UI Language

The UI defaults to your system's current language (Chinese → Chinese, others → English). Three control methods:

1. System Default (Auto): Do nothing, follow system language.
2. Command-line argument: Use --lang zh / --lang en / --lang auto on startup.
3. Runtime switch: Type /lang zh / /lang en / /lang auto, or the Chinese command 语言 中文, etc. Takes effect immediately.

All UI prompts, service status messages, and confirmation dialogs will switch with the language; the AI's response content itself is unaffected.

---

## Command-line Arguments

```bash
# Specify initial model mode
Lumina-AI.exe --mode fast        # fast | balanced | quality

# Specify UI language (default Auto = follow system language)
Lumina-AI.exe --lang zh          # zh | en | auto
Lumina-AI.exe --lang en --mode fast   # Can be combined

# Import conversation history (JSON array format: [{"role":"user","content":"..."}, ...])
Lumina-AI.exe --history history.json
```

---

[← Home](Home-en) | [Configuration →](Configuration-en)