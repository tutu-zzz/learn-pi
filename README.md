![learn-pi：Learn Agent by Building One](docs/assets/learn-pi-cover.png)

# learn-pi

**Learn Agent by building a micro Pi.**

亲手写一个 Agent，真正学会 Agent。从一次模型请求开始，逐步写出终端 Agent **micro-pi**，让它能调用工具、记住对话、委托子任务，并在中断后继续工作。

| 你想做什么 | 从这里开始 |
| --- | --- |
| 亲手实现 Agent | [V0.1–V1.0 学习指南](learning-versions/README.md) |
| 直接运行 `micro-pi` 命令 | [下载 CLI](https://github.com/tutu-zzz/learn-pi/releases/tag/v1.1.1) · [安装说明与源码](https://github.com/tutu-zzz/learn-pi/tree/codex/v1.1-cli/v1.1-cli) |
| 理解设计取舍 | [项目设计（PRD）](docs/learn-pi_-_micro-pi_PRD.md) |
| 查看各版本的验证结果 | [验收记录](docs/进度.md) |

## 总体学习框架

从一条最小请求出发，每章解决一个具体的问题。通过实际运行观察消息、工具调用、工具结果和状态，再对照源码理解这些机制如何组合。

| 阶段 | 版本 | 学完能解释什么 |
| --- | --- | --- |
| 从模型请求到 Agent Loop | V0.1–V0.5 | 模型怎样看到上下文，Python 怎样执行工具，为什么 Agent 需要一轮轮继续调用模型。 |
| 从调用工具到维护上下文 | V0.6–V0.10 | Agent 怎样操作工作区、保存对话、压缩发给模型的消息，以及按需接入 Skill 和 Extension。 |
| 从单次任务到可恢复的运行 | V0.11–V0.14 | 事件怎样交给界面，工具怎样限制权限，子任务怎样委托，进程重启后怎样继续。 |
| 整理可复用的核心 | V1.0 | 终端、模型请求、上下文、工具、持久化各由谁负责，模块如何一起完成一次任务。 |

推荐按 **问题引入 → 解决方法 → 流程图 → 运行与验收** 阅读。需要亲手实现时，展开对应的手写步骤。学完一章后，试着用自己的话说清本章解决了什么、由哪个模块负责，以及怎样验证它确实生效。

## 章节一览

**V0.1–V1.0 共 15 章，均已验收。** 点击版本可查看独立源码快照，每章的流程图、手写步骤和验收方法集中在 [学习指南](learning-versions/README.md)。

| 版本 | 章节 | 本章解决的问题 |
| --- | --- | --- |
| [V0.1](learning-versions/01_v0.1_first_llm_call/) | First LLM Call | 怎样把终端的一句输入发给模型并显示回答？ |
| [V0.2](learning-versions/02_v0.2_conversation/) | Conversation | 怎样把上一轮对话带进下一次请求？ |
| [V0.3](learning-versions/03_v0.3_tool_calling/) | Tool Calling | 怎样让模型请求读取本地文件，并根据真实内容回答？ |
| [V0.4](learning-versions/04_v0.4_agent_loop/) | Agent Loop | 模型收到工具结果后还需要继续操作，程序怎样接力？ |
| [V0.5](learning-versions/05_v0.5_tool_registry/) | Tool Registry | 怎样用一份注册表维护工具说明和执行函数？ |
| [V0.6](learning-versions/06_v0.6_mini_coding_agent/) | Mini Coding Agent | 怎样把读取扩展成写入、编辑和运行命令？ |
| [V0.7](learning-versions/07_v0.7_session/) | Session | 程序退出后，怎样接续原来的对话？ |
| [V0.8](learning-versions/08_v0.8_context_compaction/) | Context Compaction | 对话太长时，怎样压缩模型输入并保留完整历史？ |
| [V0.9](learning-versions/09_v0.9_skill/) | Skill | 怎样只在任务需要时加载操作指南？ |
| [V0.10](learning-versions/10_v0.10_extension/) | Extension | 怎样把新工具放到独立文件，由程序自动注册？ |
| [V0.11](learning-versions/11_v0.11_event_and_streaming/) | Event | 怎样把工具执行和终端展示分开？ |
| [V0.12](learning-versions/12_v0.12_sandbox/) | Sandbox | 怎样在工具真正执行前做权限检查？ |
| [V0.13](learning-versions/13_v0.13_subagent/) | SubAgent | 怎样独立委托流程分析和版本比较，再汇总结果？ |
| [V0.14](learning-versions/14_v0.14_durable_run/) | Durable Run | 工具执行前进程崩溃，重启时怎样恢复原调用？ |
| [V1.0](learning-versions/15_v1.0_micro_pi_core/) | micro-pi Core | 怎样把前面的能力整理为可单独理解和验证的模块？ |

## 运行教程

教程使用 Python 3.12。模型服务需要兼容 OpenAI Chat Completions，从 V0.3 开始还要支持工具调用。拿到仓库后，从根目录运行。首次创建环境时才需要执行 `conda create`。

~~~powershell
conda create -n learn-pi python=3.12 pip
conda activate learn-pi
python -m pip install -r requirements.txt
if (-not (Test-Path .env)) { Copy-Item .env.example .env }
~~~

macOS 和 Linux 可以用相同的 Conda 命令。首次配置时用 `test -f .env || cp .env.example .env` 创建配置文件。

在根目录的 `.env` 中填写模型服务提供的值。`MICRO_PI_BASE_URL` 使用 API 根地址，代码会拼接 `/chat/completions`。

~~~dotenv
MICRO_PI_BASE_URL=https://your-provider.example/v1
MICRO_PI_MODEL=your-model-name
MICRO_PI_API_KEY=your-api-key
~~~

`.env` 已被 Git 忽略。若 DeepSeek 经代理出现 SSL EOF，且确认服务可以直连，可在本机配置 `NO_PROXY=api.deepseek.com` 后重试。

~~~powershell
# 从第一次模型调用学起
python learning-versions/01_v0.1_first_llm_call/main.py

# 体验完整的教程版 Agent
python learning-versions/15_v1.0_micro_pi_core/main.py
~~~

V0.1 回答一次后退出。多轮版本输入 `/exit` 退出。体验 V1.0 时，可以输入「请使用 word_count 统计 one two three four 的词数」，观察工具调用、`Word count: 4` 与最终回答。

## V1.0 项目架构

**外层循环**负责接收用户输入或恢复任务，**内层 Agent Loop** 负责把当前任务做完。模型返回 Tool Call 后，Runtime 先查找工具并检查权限，再让 Python 执行。工具结果被写入消息，供下一轮模型请求使用。收到没有 Tool Call 的回复时，本轮结束并回到终端。

![V1.0 架构图，展示外层 CLI、内层 Agent Loop、模型调用与任务恢复](learning-versions/assets/v1.0-micro-pi-core.png)

| 模块 | 在一次任务中负责什么 |
| --- | --- |
| `main.py` | 配置与对象组装、注册工具、加载 Skill 和 Extension、终端输入与任务恢复入口。 |
| `runtime.py` | 启动任务，运行内层循环，追加消息和更新任务状态。 |
| `provider.py` | 统一 Parent、上下文摘要和 Child 的模型请求。 |
| `session.py` / `context.py` | Session 以 JSONL 保留完整消息。Context 组装本次模型请求的上下文，必要时压缩较早消息。 |
| `tool_registry.py` / `sandbox.py` | 从 Registry 生成模型可见的 Schema，按工具名查找执行函数，并在执行前检查白名单。 |
| `subagent.py` | 用独立消息和只读工具执行委托，将结果交回 Parent。 |
| `durable.py` | 读取与保存 Checkpoint。`WAITING_TOOL` 恢复已保存的工具调用，`RUNNING` 继续模型请求。 |
| `renderer.py` | 接收运行事件并显示调用、结果、压缩提示和最终回答。 |

V1.0 的 Sandbox 是工具名白名单，默认拦截 `bash`。任务恢复覆盖 Parent，适合观察状态流转。工具在执行后、保存结果前若发生中断，重启可能重复执行原调用。模型输出为完整响应。

### 仓库目录

~~~text
learn-pi/
├── learning-versions/               # 可独立运行的章节快照
│   ├── README.md                     # 详细教程与运行验收
│   ├── assets/                       # 15 张章节流程图
│   ├── 01_v0.1_first_llm_call/
│   ├── …
│   └── 15_v1.0_micro_pi_core/
│       ├── main.py
│       ├── runtime.py
│       ├── provider.py
│       ├── session.py
│       ├── context.py
│       ├── tool_registry.py
│       ├── sandbox.py
│       ├── subagent.py
│       ├── durable.py
│       ├── renderer.py
│       ├── extensions/word_count.py
│       └── skills/code-review/SKILL.md
├── docs/
│   ├── assets/learn-pi-cover.png
│   ├── learn-pi_-_micro-pi_PRD.md
│   └── 进度.md
├── .env.example
├── requirements.txt
└── README.md
~~~

教程从 V0.7 起将会话保存在 `sessions/`，从 V0.14 起将断点保存在 `runs/`。安装版 CLI 在独立分支构建，在启动目录的 `.micro-pi/` 中保存自己的会话与断点。

欢迎通过 Issue 或 Pull Request 反馈复现步骤、难理解的概念或更清晰的例子。项目使用 [MIT License](LICENSE)。
