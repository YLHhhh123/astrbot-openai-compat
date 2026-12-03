# AstrBot Fork — Change List & Disclaimer

> [!WARNING]
> **Archived / 已归档。** This fork is frozen; active development moved to
> **personal agent development** in a separate project that does not modify the
> host source tree. The 9 modules below stay readable as reference — their problem
> definitions carried over, their implementations did not.
> See the README section [「转向个人 Agent 开发」](README.md#转向个人-agent-开发).

**[中文说明见下方](#中文说明)**

---

## English Summary

This repository is an **unofficial fork** of
[AstrBotDevs/AstrBot](https://github.com/AstrBotDevs/AstrBot).

| | |
|---|---|
| **Upstream** | https://github.com/AstrBotDevs/AstrBot |
| **Baseline** | v4.28.2 (commit `3c7adaf`) |
| **License** | GNU AGPL-3.0 — unchanged, original copyright notices retained |
| **Verification** | 421 tests passing + running in production on a real bot |

> ⚠️ **Do NOT report issues of this fork to the upstream repository.**
> This fork is not affiliated with or endorsed by the AstrBot team.

### What was changed

1. **Native OpenAI-compatible API** on the Dashboard service (default port `6185`)
2. **Plugin categorization** (functional / interactive) with per-entry availability policies
3. **Tiered admins** — three admin levels plus platform group roles
4. **Context pipeline** — explicit stage ordering for context-injection plugins
5. **Adapter editor** — AI proposes adapter changes, admins approve one by one
6. **Model groups** — name a set of providers once, use the name everywhere
7. **User persona** — infer "who the user is" from chat history
8. **Chat commands** — WebUI management actions inside the chat window
9. **Plugin beta gate** — gradual rollout via redeem keys, allowlist and admin bypass

See [Detailed changes](#详细改动) below, or the full [README.md](README.md).

---

## 中文说明

### 这是什么

本仓库是 [AstrBotDevs/AstrBot](https://github.com/AstrBotDevs/AstrBot) 的**非官方分支**，
在 **v4.28.2** 基础上做了 9 个方向的改造。

- **上游仓库**：https://github.com/AstrBotDevs/AstrBot
- **基线版本**：v4.28.2（commit `3c7adaf`）
- **开源协议**：GNU AGPL-3.0（**保持不变**，见 [LICENSE](LICENSE)，原作者版权声明完整保留）
- **官方文档**：https://astrbot.app
- **状态**：**已冻结**，开发转向个人 Agent 开发（见 [README.md](README.md#转向个人-agent-开发)）

### ⚠️ 免责声明

1. **本分支非官方**，与 AstrBot 团队无关，未经过上游审核。
2. **本分支已停止维护**，不再跟进上游、不再修复问题。本文档仅为存档。
3. 已在生产服务器上长期运行（421 项自动化测试通过），但**部分模块仍有未接线或已知缺陷**，
   详见 [README.md](README.md) 各章节的「已知限制」。
4. **请勿将本分支的问题反馈到上游仓库。** 本仓库也不再受理 issue。
5. 使用本分支造成的一切后果由使用者自行承担。

---

## Branches / 分支

`v4.28.2` 是本仓库的唯一分支，包含全部 9 个模块，现已冻结。
`main` 只承载文档与归档说明。

---

## Changelog after first release

### `b03231a4` — fix: `persona_id` is now effective on the pipeline path

**Problem.** With `persona_id` configured in `openai_compat.json`, requests still
answered with a generic assistant persona. Root cause chain:

1. Requests without `tools` go through the **AstrBot pipeline**, not this fork's
   direct-provider path, so `resolve_persona_prompt()` is never reached.
2. The pipeline resolves personas via `PersonaManager.resolve_selected_persona()`,
   which only reads **session rules** (`sp` / `session_service_config`) and the
   **config profile** (`agent_runner.config.persona.persona_id`) — it never reads
   `openai_compat.json`.
3. With neither set, `persona_id` degrades to `"default"`, which matches no entry
   in `personas_v3`, so an empty default persona is used.

An earlier attempt to write the persona into session rules failed silently: it
imported `sp` from `astrbot.core.utils` (wrong path) and awaited the synchronous,
deprecated `sp.put`. That code has been removed.

**Fix.** Pass the configured persona through the webchat hop and override the
pipeline's resolution:

| File | Change |
|---|---|
| `astr_main_agent.py` | Honour event extra `_forced_persona_id`, override the resolved persona |
| `webchat_adapter.py` | Carry `_forced_persona_id` from the webchat payload into event extras |
| `open_api_service.py` | Forward `post_data` keys starting with `_` to the webchat queue |
| `openai_compat_service.py` | Send `persona_id` in `post_data` |

**Verified** on a clean instance (all third-party plugins disabled, only the two
internal plugins loaded, 2 personas, 9 models):

```
你是谁？ → （突然跳出，拍着胸脯，眼神闪亮）嗷！我是往生堂第七十七代堂主胡桃！...
```

The same prompt answered `我是你的系统思考伙伴…` before the fix.

Also in this commit: the **API Services** dashboard page (auth rules, base URL,
key CRUD, endpoint list) and navigation strings for four languages.

---

## 详细改动

### 一、内核原生 OpenAI 兼容 API

在 Dashboard 服务（FastAPI，默认 `0.0.0.0:6185`）上新增 `/v1/*` 协议端点，
使 AstrBot **原生对外提供 OpenAI 兼容接口**，而不仅是管理型 HTTP API。

#### 端点

| 端点 | 说明 |
|---|---|
| `GET /v1/models`、`GET /v1/models/{id}` | 模型（provider 实例 + 别名）列表 |
| `POST /v1/chat/completions` | 对话补全，支持 SSE 流式与 function calling |
| `POST /v1/completions` | Legacy 文本补全 |
| `POST /v1/embeddings` | 文本向量 |
| `POST /v1/rerank` | 重排（Jina / Cohere 风格） |
| `POST /v1/audio/transcriptions`、`/v1/audio/translations` | 语音识别 |
| `POST /v1/audio/speech` | 语音合成 |
| `GET /v1/health` | 免鉴权存活探测 |
| `POST /v1/images/*`、`/v1/moderations`、`/v1/responses`、`/v1/files` 等 | **占位**，返回 501（内核无对应后端） |

#### 鉴权

独立的 **OpenAI 专用 Key**（`sk-astrbot-…`），与管理面 Dashboard API Key 体系隔离。
明文仅在建 Key 时返回一次，落盘为 SHA-256 摘要与前缀掩码。

> 为什么不能复用现有鉴权：内核 `auth.py:66-70` 中 `Authorization: Bearer` 被解释为
> Dashboard **JWT**，API Key 走的是 `ApiKey` 头；而 OpenAI 客户端固定使用
> `Authorization: Bearer sk-...`，语义冲突，因此必须独立实现。

#### 对话路径（按请求自动选择）

| 条件 | 路径 | 行为 |
|---|---|---|
| `messages` 含 `tool` 结果（续轮） | 直连 provider | 完整历史由客户端提供，避免与管道记忆重复 |
| 不含 `tools` | AstrBot 完整管道 | 人格 / 插件工具 / 记忆全部生效 |
| 含 `tools` 且 `pipe_tools=false`（默认） | 直连 provider | 保留客户端 function calling，**并注入 AstrBot 人格** |
| 含 `tools` 且 `pipe_tools=true` | AstrBot 完整管道 | 插件工具与客户端工具**并存**，客户端工具被拦截后回传客户端执行 |

**所有路径都会注入 AstrBot 人格。**

`pipe_tools=true` 的分流规则（S3 策略）：

- 一轮内**只有**客户端工具 → 中断本轮，把 `tool_calls` 回传客户端执行；
- 一轮内**混合**服务端与客户端工具 → 服务端工具照常执行并继续 loop，客户端工具写入
  占位结果引导模型「下一轮单独调用」，使后续轮次自然收敛为纯外部轮。

#### 配置

配置位于 AstrBot 数据目录的 `openai_compat.json`：

| 键 | 默认 | 说明 |
|---|---|---|
| `enabled` | `true` | 总开关 |
| `default_username` | `"openai"` | 管道内会话身份 |
| `default_model` | `""` | 默认 provider id |
| `request_timeout` | `180` | 单次对话超时（秒） |
| `model_aliases` | `{}` | 模型别名映射 |
| `inject_persona` | `true` | 直连路径是否注入人格 |
| `persona_id` | `""` | 强制指定人格 id |
| `pipe_tools` | `false` | 带 `tools` 时是否走完整管道 |

---

### 二、插件分类（功能性 / 互动性）与入口策略

插件按能力性质分类，**默认「功能性」**（`DEFAULT_CATEGORY = functional`）；
不同入口按类别决定插件可用性。

| 入口 | 功能性插件 | 互动性插件 |
|---|---|---|
| `default`（未列出的适配器兜底） | ✅ | ✅ |
| `aiocqhttp`（QQ） | ✅ | ✅ |
| `weixin_oc`（个人微信 / openclaw） | ✅ | ❌ |
| `openai_compat`（HTTP 接口） | ✅ | ❌（可按 Key 放开） |

- **功能性**：通过 LLM 工具提供能力，不依赖平台社交能力 → 所有入口可用
- **互动性**：依赖平台社交能力（收发消息、@、点赞、群管理、主动发言）→ 受限入口不可用

类别来源优先级：**内核覆盖表 > 插件 `metadata.yaml` 的 `category` >
插件 `metadata.yaml` 的 `tags` 自动推断 > 默认功能性**。

`tags` 推断用两张词表（互动 33 词 / 功能 47 词）做子串匹配；
**两类同时命中时取 `interactive`**。面板会显示来源
（`override` / `metadata` / `tag` / `default`）。

入口身份解析：优先事件自报的 `_entry`，其次机器人实例 id，再退回适配器类型名。
单个机器人渠道的个性化策略写在平台配置项的 `allowed_plugin_categories`，**优先级最高**。

生效方式为**运行时拦截**（消息 handler 过滤 + LLM 工具裁剪），**不改变插件的加载**：

- 消息侧：`waking_check` 阶段经 `SessionPluginManager` 过滤 handler
- 工具侧：LLM 请求前按入口裁剪 `func_tool`

策略可在 Dashboard 修改，也支持新增自定义入口。
持久化在 SQLite `data_v4.db` 的 `preferences` 表
（`plugin_category_overrides` / `entry_category_policy`），**不是 JSON 文件**。

#### 管理 API

| 方法 | 路径 | 用途 |
|---|---|---|
| `GET` | `/api/v1/plugin-categories/plugins` | 列出插件及类别（含来源） |
| `GET` | `/api/v1/plugin-categories/meta` | 类别定义 + 默认入口策略 |
| `PATCH` | `/api/v1/plugin-categories/plugins/{name}` | 设置类别 |
| `DELETE` | `/api/v1/plugin-categories/plugins/{name}` | 清除覆盖 |
| `GET`/`PUT` | `/api/v1/plugin-categories/entry-policy` | 读写入口策略 |
| `GET`/`POST`/`PATCH`/`DELETE` | `/api/v1/openai-compat/keys` | OpenAI Key 管理 |

> ⚠️ 前端**没有** entry-policy 编辑入口，自定义入口目前只能走 API。

---

### 三、Dashboard 前端

插件页（已安装标签）顶部新增「插件分类与入口策略」面板，可配置各入口允许的类别、
逐个设置插件类别。

> 更完整的 8 模块说明见 [README.md](README.md)。

---

## 改动文件一览

| 文件 | 类型 |
|---|---|
| `astrbot/dashboard/services/openai_compat_service.py` | 新增 |
| `astrbot/dashboard/api/openai_compat.py` | 新增 |
| `astrbot/dashboard/services/plugin_category_service.py` | 新增 |
| `astrbot/dashboard/api/plugin_categories.py` | 新增 |
| `astrbot/core/star/plugin_category_manager.py` | 新增 |
| `astrbot/core/agent/external_tools.py` | 新增 |
| `dashboard/src/components/extension/PluginCategoryPanel.vue` | 新增 |
| `astrbot/dashboard/api/app.py` | 修改 |
| `astrbot/core/star/star.py`、`star_manager.py`、`session_plugin_manager.py` | 修改 |
| `astrbot/core/astr_main_agent.py` | 修改 |
| `astrbot/core/agent/runners/tool_loop_agent_runner.py` | 修改 |
| `astrbot/core/platform/sources/webchat/webchat_adapter.py` | 修改 |
| `dashboard/src/views/extension/InstalledPluginsTab.vue` | 修改 |

完整 diff 见与上游 `a412146` 的对比。

---

## 验证情况

| 层级 | 手段 | 结果 |
|---|---|---|
| 语法 | `py_compile` | ✅ |
| 静态符号 | AST 校验内核内部引用（278 项） | ✅ |
| OpenAI 兼容层 | mock 内核 + FastAPI TestClient（72 项） | ✅ |
| 插件分类机制 | mock 内核（35 项） | ✅ |
| 外部工具模块 | mock 单测（22 项） | ✅ |
| 前端 | vite build + vue-tsc 类型检查 | ✅ |

**未验证**：真实机器人端到端运行（需部署后确认多轮往返行为、流式处理、与真实 provider 的兼容性）。

---

## 协议

本项目遵循上游相同的 **GNU Affero General Public License v3.0**（见 [LICENSE](LICENSE)），
保留原项目全部版权声明与署名。任何对本分支的再分发同样须遵循 AGPL-3.0。

---

## 致谢

感谢 [AstrBot](https://github.com/AstrBotDevs/AstrBot) 及其贡献者提供了这个优秀的项目。
