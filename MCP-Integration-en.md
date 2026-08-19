# 🖥️ Computer Control (MCP)

Once the MCP tools are loaded successfully, each conversation round will ask whether you allow the AI to control your computer:

1. Enter `y` to allow this control session, or `n` for normal conversation only.
2. When the AI determines that a tool is needed, it will initiate a tool call, which will be executed after a second confirmation.
3. For **dangerous operations** (such as blacklisted tools like `file_write`, `process`, `registry_set`, `power_action`, etc.), an additional confirmation pop‑up will be shown.

> The tool list can be found in the `_dangerousTools` collection in `Program.cs`; you can add or remove items as needed.

---

## Intelligent Tool Selection (MCP Optimisation, enabled by default)

WindowsMCP provides around 60 tools. If the full schema of every tool is sent to the model each time, it consumes about **9300 tokens**, which is slow and wastes context.
The service has a built‑in **intelligent tool pre‑selection** mechanism that is completely transparent to the host (no extra API calls required):

**Workflow**

1. **Pre‑selection**: Based on the user input + recent conversation, it uses lexical/keyword matching (millisecond‑level, no additional LLM calls) to infer the N most likely needed tools
   (default 4), and sends only the full parameter schemas of those N tools to the model.
2. **On‑demand loading**: If the model needs a tool outside the pre‑selected set, it can call two local meta‑tools:
   - `list_tools` – returns an overview of all tools (only names + one‑line purpose, no parameters, about 1000 tokens, loaded only when needed);
   - `get_tool_usage("tool_name")` – returns the full parameter description (JSON Schema) for that tool.
3. **Infinite‑loop protection**: Error results are not fed back into the conversation; repeated calls with identical parameters are automatically blocked; after 3 consecutive rounds without a valid result, the process is forcibly concluded.
4. **Final summary**: At the end, only the **successfully executed operation results** are passed to the model, which generates a one‑sentence natural‑language summary (e.g., "Notepad has been launched").
   The history stores only that summary, without any error details.

**Related configuration**
```csharp
options.SelectedToolsPerRequest = 4;   // Pre‑selection count; 0 = disable intelligent selection
options.MaxToolCallIterations = 10;    // Upper limit for tool‑call iterations
```

> Measured results: tokens per request reduced from ~8250 to ~574 (a saving of about 94%); even when smaller models like Bonsai‑4B occasionally go astray,
> the protection mechanism stops them within 3–4 rounds, and the final output is still "executed N operations + one‑sentence summary".

---

## ⚠️ Security Notice

- `WindowsMcp.exe` is a third‑party MCP server. Allowing the AI to control your computer carries security risks. **Only use it in trusted environments**.
- When `ConfirmCallback` is not injected, operations that control the computer will be **denied by default** (secure by default). The host can implement its own confirmation UI (pop‑ups, keystrokes, etc.) as needed.

---

[← Library API](API-Reference) | [Core Implementation Notes →](Implementation-Notes)