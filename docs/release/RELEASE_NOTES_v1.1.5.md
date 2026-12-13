# v1.1.5 —— 2026-12-14

**同批消息去重**、**`qq_mark_read` 默认从工具表收起**、**提示词按实际跑偏收紧**。

这次也把 v1.1.4 没入库的改动（预设自带 MCP、工具名对账、说话更像群里打字）一起提交了，从 v1.1.3 直接升上来的会一次拿全。

## 升级注意（从 v1.1.4）

- 桥接重启一次（默认值和提示词都改了）；`config.json` 里唯一要看的是新键。
- 新键 `defaults.markReadTool` 默认 `false`：`qq_mark_read` 不再出现在工具表，收尾标读改走 `qq_set_wake_config` 的 `throughSeq`。想恢复旧行为设成 `true`。
- 从 v1.1.3 升上来的，v1.1.4 那套 `node scripts/setup-dsh.mjs` + `node scripts/build-agent-preset-patches.mjs` 仍然要做，做完重启 DSH。
- `plugins/qq-agent-presets/presets/*.patch.yml` 从本版起不再入库（里面是生成时的本机 Node 绝对路径），装的时候由 `setup-dsh.mjs` / `build-agent-preset-patches.mjs` 现场生成。

## 同批消息去重

同一批发送里，模型偶尔会把一样的话拆成两条发，或者重试时把整批又发一遍，群里就出现两行一模一样的。现在 `sendMessagesV2` 先过 `dedupeOutgoing`：

- 去掉空白和标点（正则 `/[\s，。！？、,.!?…~～·]/g`）之后再比较；
- 同批里重复的文本只留第一条，后面的丢，日志写一行 `发送去重：丢弃同批重复内容 (<key>)`；
- 整批都被丢空了，直接跳过不发。

只做同批去重，跨批重复不拦——那该由她自己发现后撤回。

## `qq_mark_read` 默认从工具表收起

原来的 `defaults.markRead` 一个开关管两件事：标读回执的行为、和工具表里要不要注册 `qq_mark_read`。这次拆成两个：

- `markRead`：继续管收尾时已读回执打到哪条（内部行为）；
- `markReadTool`：只决定 `qq_mark_read` 这名字出不出现在工具表里，默认关。

收尾统一走 `qq_set_wake_config(throughSeq=…)`。少一个能调错的工具，工具表也短一截；协议层 `/mark_read` 接口还在，只是模型默认看不见它。

## 提示词收紧（12-09 ~ 12-12）

- **【别装经历】**：不许把没发生过的经历写成第一人称。她太容易顺着气氛编一句「我上次也……」，这比 AI 味更伤。
- **【压缩纪律】**：压缩不是每轮收尾的仪式，只在上下文确实吃紧时做；没有可折的就不折。
- **等待类提示收紧**：`qq_wait_for_messages` 该等才等，别把等待当轮询用；被权限拦掉的等待不占额度。
- **【收尾】**：正常回复完不调工具，安静结束；想改唤醒条件再调 `qq_set_wake_config`，别为了「显得有在管」而调。

## 顺带（v1.1.4 未入库的部分）

预设自带 MCP（每轮少背约 5K token）、工具名对账（删掉 19 个悬空 `ops_*`）、说话更像群里打字（句末不写句号、允许半句与没信息量的回应）。细节见 [RELEASE_NOTES_v1.1.4.md](RELEASE_NOTES_v1.1.4.md)。

## 兼容 DSH 0.3.0

DSH 0.3.0 起，未登录请求返回 401 的 HTML 登录页「Connect to this Host」，不再是纯文本 `dsh web authentication required`。v1.1.5 的端口自动识别两种都认；不修的话桥接会误判 DSH 端口、面板一直显示 DSH 不可用。

## 测试

`node --check src/bridge.js`；`test-agent-preset-patches`、`test-setup-dsh-idempotent`、`test-audit-setup`、`test-audit-regressions` 通过。

`test-preset-local-tools` 在 DSH 0.3.0 上有一条断言不过：守卫名单里的 `session_search` / `apply_patch` / `web_search` 等名字，`scripts/dsh-tool-names.mjs` 的扫描器在 0.3.0 的打包结构里找不到（工具本身是真实存在的），所以报「可能拼错」。这是扫描器要跟着 0.3.0 改，跟本次桥接改动无关；先记下，别当成限制失效。

