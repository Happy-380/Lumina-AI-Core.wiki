# 🧩 API Reference

The project is ready to be packaged as a class library: all console interactions are abstracted as **callbacks/events**, allowing host programs to inject their own UI implementations freely.

---

## 1. Configurable Options `LuminaOptions`

```csharp
var options = new LuminaOptions
{
    InitialMode = ModelMode.Balanced,      // Initial model mode
    ManualContextSize = 16384,             // Manual context length (null = auto-calculate based on memory)
    Language = AppLanguage.Auto,           // UI language: Auto (follow system) / Chinese / English
    MaxResponseTokens = 1024,              // Max tokens per response
    EnableSemanticCache = true,            // Semantic cache
    SimilarityThreshold = 0.85,            // Cache hit threshold
    MaxCacheEntries = 100,
    HistoryRetrievalTopK = 5,              // History retrieval top K
    RelevanceCheckRounds = 5,              // Relevance check rounds
    SelectedToolsPerRequest = 4,           // Number of intelligently pre‑selected tools sent per request (0 = disable, fallback to all tools)
    RelevanceThreshold = 0.3,
    MaxToolCallIterations = 10,            // Tool call loop upper limit
    LlamaFolderName = "llama",             // llama.cpp directory
    McpFolderName = "mcp",                 // MCP directory
    McpExeName = "WindowsMcp.exe",
    SystemPrompt = "...",                  // Custom system prompt for normal chat
    ControlSystemPrompt = "...",           // Custom system prompt for control mode

    // Callbacks (UI-agnostic):
    ConfirmCallback = async prompt => true,     // User confirmation (defaults to reject if not set, safe)
    LogCallback = (level, msg) => Console.WriteLine(msg) // Logging
};
```

You can also override model files and port mappings via options.ModelFiles / options.ModelPorts (null uses defaults).

---

## 2. Service Lifecycle (Async Initialization)

```csharp
await using var service = new LlamaChatService(options); // Constructor does memory init only, no process start
await service.InitializeAsync();                          // Starts llama-server + MCP
// ... use ...
await service.DisposeAsync();                             // Cleans up processes and resources
```

---

## 3. Importing External Context

```csharp
// Import entire history (JSON array)
service.ImportHistory(jArray);
service.ImportHistoryFromFile("history.json");

// Import one by one (also writes to retrieval index)
service.AddContextMessage("user", "content");
service.AddContextMessage("assistant", "content");

// Custom system prompts
service.SetSystemPrompt("normal chat prompt", "control mode prompt");

// Export current context
JArray history = service.CurrentHistory;
```

---

## 4. Sending Messages and Receiving Responses

```csharp
// Method 1: Return value (recommended)
string answer = await service.SendMessageAsync("Hello");          // Uses SelectedRole to decide style transfer
string answer = await service.SendMessageAsync("Hello", LlamaChatService.ChatRole.MiyaBonsai); // Explicit role

// Method 2: Event subscription (triggered on each turn completion: user input, response)
service.AnswerReceived += (input, answer) => Console.WriteLine($"{input} → {answer}");

// Character template direct reply (greetings/identity/intro/preferences, does NOT call AI; records context and triggers AnswerReceived on hit)
string? template = service.GetTemplateReply("Hello", LlamaChatService.ChatRole.MiyaBonsai);

// Others
await service.SwitchModeAsync(ModelMode.Quality); // Hot-switch model
service.ClearHistory();                            // Clear history
service.GetCacheStats();                           // Cache statistics
```

If ConfirmCallback is not injected, AI's computer control operations are rejected by default (safe default). Hosts can implement their own confirmation UI (popups/keys, etc.).

---

## 5. Complete Usage Example (Console Host)

### 5.1 Referencing the Library

Add a reference in your host project's csproj (WinForms / WPF / ASP.NET Core / Console):

```xml
<ItemGroup>
  <!-- Method 1: Project reference (recommended, syncs with source updates) -->
  <ProjectReference Include="..\Lumina-AI\Lumina-AI.csproj" />

  <!-- Method 2: DLL reference (build with -p:BuildAsLibrary=true first) -->
  <!-- <Reference Include="Lumina-AI">
       <HintPath>..\Lumina-AI\bin\Release\net8.0\Lumina-AI.dll</HintPath>
     </Reference> -->
</ItemGroup>
```

Deployment Note: The service looks for llama/ and mcp/ directories from AppDomain.CurrentDomain.BaseDirectory (the host program's output directory).
Referencing the library does NOT automatically copy content files. You need to copy the llama/ (with GGUF models) and mcp/ (WindowsMcp.exe) folders to the host output directory, e.g.:

```xml
<ItemGroup>
  <Content Include="..\Lumina-AI\llama\**\*.*"
           Link="llama\%(RecursiveDir)%(Filename)%(Extension)"
           CopyToOutputDirectory="PreserveNewest" />
  <Content Include="..\Lumina-AI\mcp\WindowsMcp.exe"
           Link="mcp\WindowsMcp.exe"
           CopyToOutputDirectory="PreserveNewest" />
</ItemGroup>
```

### 5.2 Complete Sample Code

```csharp
using LlamaChat;              // LuminaOptions / LlamaChatService / ModelMode / LogLevel
using Newtonsoft.Json.Linq;   // Import / Export history

// ============================================================
// 1. Configuration: Inject host's own confirmation UI & logging (console example)
// ============================================================
var options = new LuminaOptions
{
    InitialMode = ModelMode.Balanced,   // Initial model: Bonsai-4B
    ManualContextSize = 16384,          // Manual context length; auto-calculates if not set
    Language = AppLanguage.English,     // UI language (Auto = follow system language)
    MaxResponseTokens = 1024,
    EnableSemanticCache = true,
    RelevanceCheckRounds = 5,
    SelectedToolsPerRequest = 4,        // Number of intelligently pre‑selected tools (default 4, 0 = fallback to all)

    // Confirmation callback: triggered for AI computer control / dangerous operations.
    // In WinForms/WPF, replace with MessageBox etc.; return true to allow.
    ConfirmCallback = prompt =>
    {
        Console.WriteLine();
        Console.Write($"{prompt} (y/n): ");
        var key = Console.ReadKey();
        Console.WriteLine();
        return Task.FromResult(key.KeyChar is 'y' or 'Y');
    },

    // Log callback: all internal service status messages go here
    LogCallback = (level, msg) => Console.WriteLine($"[{level}] {msg}"),
};

// ============================================================
// 2. Create Service and Initialize (constructor does memory init only)
// ============================================================
await using var service = new LlamaChatService(options);
await service.InitializeAsync();      // Starts llama-server + MCP

// ============================================================
// 3. Receive Responses (event method, triggered each turn)
// ============================================================
service.AnswerReceived += (input, answer) =>
    Console.WriteLine($"\nAssistant: {answer}\n");

// ============================================================
// 4. Import External Context
// ============================================================
// 4a. Import one by one (also writes to BM25 retrieval index)
service.AddContextMessage("user", "My name is Xiao Ming, I like photography.");
service.AddContextMessage("assistant", "Nice to meet you, Xiao Ming!");

// 4b. Bulk import (JSON array, same format as export)
service.ImportHistory(JArray.Parse("""
    [
      { "role": "user", "content": "Where were we?" },
      { "role": "assistant", "content": "We were discussing photography composition techniques." }
    ]
    """));

// 4c. Custom system prompts (normal chat / control mode)
service.SetSystemPrompt("You are a friendly photography consultant.", "You are an AI assistant that can control Windows.");

// ============================================================
// 5. Send Messages and Get Responses
// ============================================================
// 5a. Explicit role: MiyaBonsai triggers style transfer (lazy-loads Qwen2.5-0.5B)
string answer = await service.SendMessageAsync("Hello there", LlamaChatService.ChatRole.MiyaBonsai);
Console.WriteLine($"Answer: {answer}");

// 5b. Character template direct reply (greetings/identity/intro/preferences, no AI call)
string? template = service.GetTemplateReply("Who are you", LlamaChatService.ChatRole.Ewin);
if (template != null)
    Console.WriteLine($"Template: {template}");

// 5c. Hot-switch model (restarts the corresponding llama-server)
await service.SwitchModeAsync(ModelMode.Quality);

// 5d. Interactive loop: uses SelectedRole (default MiyaBonsai) to decide style transfer
while (true)
{
    Console.Write("User: ");
    string? input = Console.ReadLine();
    if (string.IsNullOrEmpty(input)) continue;
    if (input == "exit") break;

    string reply = await service.SendMessageAsync(input);   // Return-value method
    Console.WriteLine($"Assistant: {reply}");
}

// ============================================================
// 6. Exit (automatically cleans up llama-server / MCP processes)
// ============================================================
await service.DisposeAsync();
```

---

> **Intelligent Tool Selection**: By default, only 4 pre‑selected tools (with full parameters) are sent to the model per request, saving about 94% of tool‑related tokens
(8250 → 574 tokens/request). The model can use list_tools / get_tool_usage to view an overview of all tools or the usage of a single tool on demand.
Set SelectedToolsPerRequest to 0 to disable intelligent selection and fall back to sending all tools.

---

[← Configuration](Configuration-en)| [MCP Integration →](MCP-Integration-en)
