# learn-pi 项目设计

learn-pi 面向想弄懂 Agent 如何工作的 Python 学员。教程以 Pi 的极简思路为参考，从一次真实模型请求出发，逐步实现可观察的终端 Agent **micro-pi**。到 V1.0 为止共有 15 个可独立运行的教程快照。可安装 CLI 在独立分支构建和发布，教程维护在 main 分支。

运行方式见 [项目首页](../README.md)，逐章改造见 [学习指南](../learning-versions/README.md)，通过的验证见 [项目进度](进度.md)。

## 学习目标

学员完成后应能解释并在源码里找到以下机制：

- 模型从请求里的消息获得上下文。外层循环接收新任务，内层循环处理当前任务，直到模型给出最终回答。
- 模型生成结构化 Tool Call。运行时校验权限、执行工具，将 Tool Result 交回模型。工具的 Schema 与执行函数由 Registry 集中管理。
- Session 保存完整消息，Context 决定当前发送哪些消息，Checkpoint 决定任务重启后从哪个阶段继续。
- Skill 提供按需读取的操作指南，Extension 注册新能力，Event 将运行逻辑与终端显示分开。
- Parent 可以顺序委托职责明确的只读 Child。Child 的结果作为普通工具结果返回，执行轨迹分别保存。

## 教程怎么设计

每章先引入一个具体问题，再解释本版如何解决。V0.1 从一条终端输入开始，后续章节从上一版的能力边界引出新机制。用流程图理解方案，用手写步骤和运行验收对照代码。模型请求、工具参数、执行结果与状态变化应能在终端或本地记录中观察。CLI 项目和 CI 负责构建与发布。

| 版本 | 新增能力 | 可观察的变化 |
| --- | --- | --- |
| V0.1–V0.2 | 单次请求、多轮对话 | 观察一条回答，再观察同一进程如何复用历史 |
| V0.3–V0.5 | Tool Calling、Agent Loop、Registry | 区分请求和执行，再用循环处理多个步骤 |
| V0.6–V0.8 | 文件工具、Session、Context Compaction | 操作工作区，重启后恢复消息，并按需压缩模型输入 |
| V0.9–V0.11 | Skill、Extension、Event | 按需加载说明、注册新工具、独立展示事件 |
| V0.12–V0.14 | Sandbox、SubAgent、Durable Run | 权限检查、顺序委托、恢复待执行工具 |
| V1.0 | 模块化 Core | 单独解释模型请求、上下文和 Runtime 的职责 |

## V1.0 的模块职责

| 模块 | 负责的工作 |
| --- | --- |
| `main.py` | 配置、工具组装、加载 Skill 和 Extension、确定是否恢复、接收终端输入 |
| `runtime.py` | 内层 Agent Loop、消息追加、任务启动和状态更新 |
| `provider.py` | 发起模型请求，解析模型消息 |
| `session.py` / `context.py` | 分别保存完整消息和组装当前模型输入 |
| `tool_registry.py` / `sandbox.py` | 查找工具、生成 Schema、检查工具名是否在白名单 |
| `durable.py` | 读取或覆盖写入 Checkpoint JSON |
| `renderer.py` | 展示工具、压缩和任务完成事件 |
| `subagent.py` | 使用独立消息与只读工具执行委托任务 |

正常路径由 `main.py` 创建运行依赖并接收用户输入，再调用 `Runtime.start_run()`。恢复路径先加载 Session 和 Checkpoint。`WAITING_TOOL` 直接执行已保存的 Tool Call，`RUNNING` 继续调用模型。工具结果写入 Session 和 Context，再发起下一次模型调用。没有新调用时，Runtime 保存 `SUCCEEDED` 并通过事件返回最终回答。

### 运行状态与边界

- Context 压缩以消息数触发。默认超过 8 条且有超过两轮用户消息时，用摘要代替较早消息。最近两轮原样保留，完整 Session 继续追加。
- 教程的 Sandbox 是工具白名单。V0.6 可运行命令，V0.12 起默认拦截 `bash`。文件工具另行检查工作区路径。两者都未提供操作系统级隔离。
- Child 每次用新的消息上下文，协作按顺序执行。Child 历史用于检查执行轨迹。
- Checkpoint 仅覆盖 Parent。任务可能在副作用发生后、结果持久化前中断，恢复时工具可能重复执行。该版本没有逐工具进度、自动重试或流式模型输出。

## 独立 CLI

CLI 基于 V1.0 构建，将 `micro_pi.cli:main` 暴露为 `micro-pi` 命令。发布物为 GitHub Release 上的 wheel，使用 Python 3.12 安装。首次启动通过向导保存用户配置，各工作目录独立记录会话和任务状态。源码安装、包构建和配置方式见 [CLI 文档](https://github.com/tutu-zzz/learn-pi/tree/codex/v1.1-cli/v1.1-cli)。
