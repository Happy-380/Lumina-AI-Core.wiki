# 🖥️ MCP Integration (Computer Control)

When the MCP tools load successfully, each conversation turn will ask if you allow the AI to control your computer:

1. Type `y` to allow control for this turn, `n` for a regular chat only.
2. If the AI thinks a tool is needed, it will initiate a tool call, which requires another confirmation before execution.
3. **Dangerous operations** (such as `file_write`, `process`, `registry_set`, `power_action`, etc., in the blacklist) will trigger an additional confirmation prompt.

> The tool list is defined in the `_dangerousTools` collection in `Program.cs`; you can add or remove entries as needed.

---

## ⚠️ Security Warning

- `WindowsMcp.exe` is a third-party MCP server. Allowing AI to control your computer carries security risks. **Please use it only in a trusted environment.**
- If `ConfirmCallback` is not injected, all computer control operations are **rejected by default** (safe default). The host can implement its own confirmation UI (popups, key presses, etc.).

---

[← API Reference](API-Reference-en) | [Implementation Notes →](Implementation-Notes-en)