# v1.1.4 —— 2026-12-03

**预设自带 MCP（每轮少背约 5K token）**、**工具名对账修好**、**说话更像群里打字**。

## 升级注意（从 v1.1.3）

- 跑一次 `node scripts/setup-dsh.mjs`：它会把旧版本写进 profile 的 Host 层 MCP 条目（`mcp-snowluma` / `mcp-snowluma-host` / `mcp-web-search-safe`）删干净，改由聊天预设自带。**删完要重启 DSH** 才生效。
- 改过 `dsh/agent-presets/` 的话，先 `node scripts/build-agent-preset-patches.mjs` 再重启。
- 桥接侧要重启一次才会用上新提示词；`config.json` 不用动。

## 每轮少背约 5K token：MCP 从 Host 层挪进预设

以前三个 MCP server（snowluma / snowluma-host / web-search-safe）由 `setup-dsh.mjs` 写进 profile 的 Host 层，结果所有预设都得背着它们的工具定义，桌面 standard 也一样，每轮约 5K token。

`dsh-mcp-client` 的 README 明确支持放进 Agent 作用域，所以改成「谁用谁带」：`build-agent-preset-patches.mjs` 里新增 `MCP_SERVERS` / `PRESET_MCP`，只有 `qq-chat` 和 `qq-chat-v2` 自带 snowluma + web-search-safe，其它预设一个不带。`qq_wait_for_messages` 最长等 10 分钟，`toolCallTimeoutMs` 仍是 725000，没退步。

`setup-dsh.mjs` 里 `mcpEntries()` 改成空实现，只保留 `MANAGED_MCP_IDS`——作用是下次运行时**清掉**旧版本写进 `cordis.patch.yml` 的三条，避免和预设里的同名 server 重复。

## 工具名对账

- 删掉 `dsh-ops` 的 19 个 `ops_*` 悬空名。该插件因口碑早被卸载，名字永远不会注册，留着只会让 restrict 每次抛错被吞、限制静默失效。
- `scan-dsh-tool-names.mjs` 的 `OPTIONAL_BUNDLE_TOOL_NAMES` 改成从守卫模块导入，不再抄第二份——11-26 就是抄了旧副本才误报 19 个「假名」。
- `memory_digest` 列入无害白名单：它只把最近对话读给模型生成「记忆变更候选」，不落盘；`memory_append` / `memory_rewrite` 仍在拒绝名单里。
- 抽出 `scanPackageDir()`，DSH 自带包和 profile bundle 走同一条扫描路径，动态前缀只算一遍。

## 说话更像群里打字

- `style-sampler.js`：提示里加两条——句末不写句号，句中逗号能省就省（空格断或直接连写），问号感叹号一条最多一个；允许「啊？」「等下」「行」「？」这类没信息量的回应，也允许只说半句。采样结果再过一道确定性兜底：去掉结尾句号，去掉后不足 2 字就丢弃。
- `bridge.js`：唤醒提示新增【说话】段（短句为主、不是每句都要说到点子上、可以连发两条短的、别每条都像能截图转发的金句）；接续判断提示补一句「回的时候像平时打字」；收尾提示明确「刚回复完不要切潜水，接续期里你就是醒着的」。
- `roles/Alice.md`（示例人格）：新增「接话别用否定开头」，并把「被怼优先顶回去」改成「被真怼了才顶回去，别把每条话都当成挑战接」。

## 测试

`test-agent-preset-patches`、`test-preset-local-tools`、`test-setup-dsh-idempotent`、`test-audit-setup`、`test-audit-regressions` 全部通过。
