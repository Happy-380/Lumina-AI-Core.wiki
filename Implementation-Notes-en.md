# 🧠 Implementation Notes

## LlamaChatService (Program.cs)

- Manages the `llama-server` process lifecycle (startup, health checks, stale process cleanup, hot mode switching).
- Assembles requests: system prompts (normal chat / control mode), retrieved relevant history, sliding window, current input.
- Tool call loop: up to 10 iterations, handling `tool_calls` → executing MCP tools → feeding results back.
- Context is saved as `user` / `assistant` messages (roles are not written to context, only determine whether to apply style transfer).

---

## StyleTransferService

- Ported from a Python prototype, using `/completion` + `cache_prompt` for incremental generation.
- **Semantic Drift Stopping Criterion**: Compares the similarity between the generation window and the original text's token set. Stops when similarity drops (current < peak × 0.70) or diversity is too low, preventing the model from "parroting" the original text.
- Preheats stopword / punctuation token IDs on startup for drift detection.
- Markdown line-by-line conversion: code blocks, tables, images, and footnote definitions are skipped entirely; titles/lists/quotes have their prefixes extracted and only the body is converted; links convert only the description text; Chinese and English use `Z` placeholders / named placeholders respectively to protect inline formatting.

---

## CharacterIdentityService

- Rule engine identifies four intent types: greetings, identity inquiries, self-introductions, and personal preferences (with extensive false-positive exclusion logic).
- Ewin and Miya each maintain multiple templates (greetings vary by time of day: morning/noon/afternoon/evening/late night), randomly combined to ensure responses are never repetitive.
- Template replies are also written to context but are not stored in the semantic cache.

---

## ⚠️ Important Notes

- Model files are large (Bonsai-8B is about 1.1 GB). The repo uses csproj's `CopyToOutputDirectory="PreserveNewest"` to automatically copy them to the output directory.
- The program actively cleans up all `llama-server` processes on exit; MCP client disposal may hang, with a built-in 5-second timeout protection.
- The style transfer server is lazily loaded and only starts when Miya role is selected for the first time.
- **The project does NOT automatically save history; closing the program will delete the current context!**

---

[← MCP Integration](MCP-Integration-en) | [Home →](Home-en)