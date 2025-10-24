# MaiCore 仓库架构说明

## 1. 项目定位与总体结构

MaiCore（MaiBot）是一套围绕大语言模型构建的实时交互智能体框架。它面向 QQ 等即时通讯场景，通过统一的消息桥接层、异步任务调度、插件系统以及多层记忆/情绪建模，让“麦麦”具备持续在线、具身人格的对话能力。

核心目标：

- **统一的消息接入层**：通过 `maim_message` 桥接不同协议端，将外部消息转换为仓库内部的统一数据结构。
- **多阶段对话引擎**：在心流（HeartFlow）推理、知识检索、个性化表达等模块之间流转，实现拟人的对话体验。
- **长期记忆与情绪系统**：使用图结构的记忆系统、情绪回归任务和关系管理器，保持历史上下文与个体连续性。
- **插件化扩展能力**：Manifest 驱动的插件系统可扩展命令、事件、Action 组件，形成第二层生态。

### 核心数据流

```mermaid
graph TD
    A[外部适配器<br/>NapCat / HTTP API / S4U] -->|maim_message| B(MessageServer)
    B --> C[chat.message_receive.ChatBot]
    C --> D[HeartFlow 管线]
    D --> E[Planner / Action / Replyer]
    E --> F[消息发送]
    D --> G[记忆系统 Hippocampus]
    D --> H[知识库 & 工具调用]
    D --> I[心情与愿望管理]
    E -->|调用| J[插件组件]
    subgraph 后台任务
        K[Telemetry 心跳]
        L[统计与在线时长]
        M[表达学习器]
    end
    K -.-> D
    L -.-> D
    M -.-> E
```

## 2. 启动流程与基础设施

### 2.1 入口脚本 `bot.py`

- 负责加载 `.env`、初始化日志系统、校验协议确认，以及优雅停机流程。
- 创建 `MainSystem`，并在退出时调用 `async_task_manager` 停止所有后台 task。

### 2.2 `MainSystem`（`src/main.py`）

- 在 `initialize()` 中按顺序启动各类核心组件：
  - 初始化异步统计任务（在线时长、统计输出、遥测心跳）。
  - 加载插件系统 (`plugin_manager.load_all_plugins()`)。
  - 初始化表情、意愿、情绪、聊天管理器。
  - 可选地启动海马体记忆系统。
  - 注册 `chat_bot.message_process` 到全局消息 API。
  - 初始化个体人格。
- `schedule_tasks()` 在事件循环中持续调度：消息 API、HTTP 接口、记忆构建/遗忘/整合、表情巡检以及表达学习等后台任务。

### 2.3 基础设施组件

- `src/common/logger.py`：统一的日志格式化、日志器注册与优雅关闭。
- `src/common/server.py`：封装 FastAPI + Uvicorn 服务，提供 REST API 容器与 CORS 配置。
- `src/common/message/api.py`：与 `maim_message` 框架对接的 `MessageServer` 单例，支持 Token 鉴权与 WSS 配置。
- `src/common/remote.py`：处理遥测心跳、版本检查等外部服务调用。
- `src/manager/async_task_manager.py`：全局异步任务调度器，提供任务注册、取消、状态调试等能力。

## 3. 配置系统

- `src/config/config.py` 是配置入口。
  - 程序启动时读取 `template/bot_config_template.toml`，自动对比旧配置并迁移用户自定义项。
  - `global_config`（`Config` 数据类）在全局作为运行时配置来源。
- 配置项覆盖机器人信息、人格、聊天策略、模型选型、记忆/情绪开关、遥测、调试等。
- `config/` 目录存储用户实际的 `bot_config.toml`；`template/` 提供模板和对比文件。

## 4. 聊天引擎

### 4.1 消息接入层（`src/chat/message_receive`）

- `chat_bot.message_process` 是统一入口：
  - 将不同来源的原始消息包装成 `MessageRecv`，并交给 `ChatStream` 维护上下文。
  - 执行敏感词匹配/正则过滤。
  - 通过 `component_registry` 解析命令组件，若命令拦截则直接响应。
  - 调用插件事件分发 (`events_manager.handle_mai_events`)。
  - 构造 prompt 模板上下文后，将消息交由心流处理器。
- 特殊的 `S4U` 消息会被 `S4UMessageProcessor` 处理，用于 MaiS4U 桥接场景。

### 4.2 心流与上下文管理（`src/chat/heart_flow`）

- `HeartFCMessageReceiver` 衡量消息兴趣度，驱动：
  - 记忆激活（调用海马体 `hippocampus_manager.get_activate_from_text`）。
  - 情绪系统增量更新。
  - 关系管理（首次接触用户等）。
  - 消息存储与子心流 (`SubHeartflow`) 状态维护。
- `chat/chat_loop/heartFC_chat.py` 描述心流对话主循环，结合 Planner 与回复生成器执行多轮推理。

### 4.3 回复生成与策略（`src/chat/planner_actions`, `src/chat/replyer`）

- Planner 负责根据上下文挑选行动（行动可能是回复、调用工具、执行插件 Action 等）。
- `replyer_manager` 与 `default_generator` 对接 LLM（通过 `LLMRequest`）生成回复文本。
- `chat/utils/prompt_builder.py`、`chat/utils/chat_message_builder.py` 提供 prompt 构造、历史消息裁剪、@ 用户替换等工具。

### 4.4 表达与意愿管理

- `chat/express`：表达学习器分析历史对话风格，定时调用 `learn_and_store_expression`。
- `chat/emoji_system`：表情包管理与周期性注册检查。
- `chat/willing`：计算机器人在特定群组/时间段的回复意愿，影响是否出声。

## 5. 记忆与知识体系

- **即时记忆**（`chat/memory_system/instant_memory.py`）与 **海马体**（`Hippocampus.py`）：
  - 使用图结构存储主题与记忆片段，支持关键词检索、记忆构建、遗忘、整合任务。
  - 与 MongoDB (`memory_db`) & SQLite (`common/database/database.py`) 协同存储。
  - 定期由 `MainSystem` 调度的后台任务更新记忆图。
- **知识系统**（`chat/knowledge`）：
  - `embedding_store.py`、`kg_manager.py`、`qa_manager.py` 提供向量检索、知识图谱管理、问答组合。
  - `lpmmconfig.py` 等配置 LPMM（Love, Personality, Memory, Mood）相关的知识模块。

## 6. 个体人格与情绪建模

- `individuality/individuality.py`：组合人格设定、立绘信息、prompt 片段等，初始化时载入。
- `mood/mood_manager.py`：
  - 每个 `ChatMood` 绑定一个 chat_id，依据兴趣度与上下文调用 LLM 更新情绪。
  - `MoodRegressionTask` 周期性执行情绪回归，使情绪逐渐淡化。
- `person_info/relationship_manager`：追踪用户与机器人关系，首次遇见用户时自动建档。

## 7. 插件与扩展系统

- `src/plugin_system` 核心组成：
  - `core/plugin_manager.py`：扫描 `src/plugins/built_in` 与根目录 `plugins/`，动态加载 `plugin.py` 并校验 Manifest。
  - `core/component_registry.py`：保存命令、Action、事件处理器等组件信息。
  - `base` 模块定义 `BasePlugin`、`BaseCommand`、组件枚举。
  - `apis/` 暴露给插件使用的接口，如消息发送、知识查询、LLM 调用等。
- 插件 Manifest 中声明依赖、权限、配置文件；加载后可通过命令触发或被心流自动调用。

## 8. 异步任务与后台服务

- `async_task_manager` 统一调度后台任务：
  - `StatisticOutputTask`, `OnlineTimeRecordTask`（`chat/utils/statistic.py`）。
  - `TelemetryHeartBeatTask`（`common/remote.py`）。
  - 海马体记忆构建/遗忘/整合，表达学习等循环任务。
- 后台任务通过 `asyncio.create_task` 与 `add_task` 注册，支持热替换与超时控制。

## 9. LLM 接入与工具框架

- `llm_models/utils_model.py`：封装 LLM 请求（API 名称、温度、推理参数、思维链等），供心流、情绪、记忆、表达学习调用。
- `tools/tool_executor.py` 与 `tool_use.py`：为对话计划器提供工具调用能力，可扩展新的工具以协助 LLM 完成复杂任务。
- `mais4u`：集成 MaiS4U 思维框架与 OpenAI 客户端，用于支持 focus 模式、S4U 聊天等高级功能。

## 10. 数据持久化与统计

- `common/database/database.py`：
  - `memory_db` 通过 MongoDB 存储长时记忆、图数据等。
  - `db`（Peewee + SQLite）用于消息记录、统计数据（`common/database/database_model.py`）。
- `chat/message_receive/storage.py`：将消息保存到数据库，提供查询能力。
- `chat/utils/statistic.py`：统计发言次数、对话质量，并通过后台任务输出日志。

## 11. 目录结构速览

| 目录 / 文件 | 说明 |
| --- | --- |
| `bot.py` | 运行入口，负责环境初始化与优雅停机 |
| `src/main.py` | 系统 orchestrator，启动各核心组件与任务 |
| `src/chat/` | 对话引擎：消息接入、心流、计划器、回复、记忆、表达 |
| `src/config/` | 配置定义、模板更新、`global_config` 初始化 |
| `src/common/` | 日志、消息 API、服务器、数据库、遥测等基础设施 |
| `src/plugin_system/` | 插件框架及可供插件调用的 API |
| `src/manager/` | 异步任务管理器与相关工具 |
| `src/mood/`, `src/individuality/` | 情绪、人设与关系管理 |
| `src/llm_models/` | LLM 请求封装与模型适配层 |
| `src/tools/` | 对话中可用的工具与执行器 |
| `plugins/` | 用户或第三方插件目录 |
| `docs/` | 项目附加文档（本文件位于此处） |

## 12. 开发者扩展指引

1. **新增插件**：在 `plugins/<your_plugin>/plugin.py` 编写插件类，提供 Manifest 与组件注册。
2. **强化对话策略**：在 `chat/planner_actions`、`chat/chat_loop` 中扩展 Planner 或 HeartFlow 的行为节点。
3. **接入新模型/工具**：通过 `llm_models` 封装新模型，或在 `tools/tool_can_use` 内实现工具并注册。
4. **扩展记忆/知识能力**：在 `chat/memory_system` 或 `chat/knowledge` 内实现新的检索策略和图谱结构。
5. **自定义配置**：更新 `config/bot_config.toml` 并在 `template` 目录维护默认值，以保证升级时配置可迁移。

> 建议在调试新功能时，充分利用统一日志系统与 `async_task_manager.debug_task_status()`，观察后台任务及心流状态；同时可借助 `docs/plugins` 下的 API 文档了解如何从插件侧调用核心能力。
