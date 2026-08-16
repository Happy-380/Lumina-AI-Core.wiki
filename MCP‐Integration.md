# 🖥️ 电脑操控（MCP）

当 MCP 工具加载成功后，每轮对话会询问是否允许 AI 操控电脑：

1. 输入 `y` 允许本次操控，`n` 仅普通对话。
2. AI 认为需要工具时会发起工具调用，再次确认后执行。
3. 涉及**危险操作**（如 `file_write`、`process`、`registry_set`、`power_action` 等黑名单工具）会额外弹一次确认。

> 工具名单见 `Program.cs` 中 `_dangerousTools` 集合，可按需增删。

---

## ⚠️ 安全提示

- `WindowsMcp.exe` 为第三方 MCP 服务器，允许 AI 操控电脑存在安全风险，请**仅在可信环境中使用**。
- 未注入 `ConfirmCallback` 时，AI 操控电脑的操作会被**默认拒绝**（安全默认），宿主可自行实现弹窗/按键等确认 UI。

---

[← 类库 API](API-Reference) | [核心实现笔记 →](Implementation-Notes)
