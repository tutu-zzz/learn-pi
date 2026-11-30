![learn-pi：Learn Agent by Building One](docs/assets/learn-pi-cover.png)

# learn-pi

亲手写一个 Agent，真正学会 Agent。从一次模型请求开始，逐步写出终端 Agent **micro-pi**，让它能调用工具、记住对话、委托子任务并在中断后继续工作。

| 你想做什么 | 从这里开始 |
| --- | --- |
| 亲手实现 Agent | [V0.1–V1.0 学习指南](learning-versions/README.md) |
| 直接使用 `micro-pi` 命令 | [CLI 安装与使用](v1.1-cli/README.md) |
| 理解设计取舍与功能边界 | [项目设计（PRD）](docs/learn-pi_-_micro-pi_PRD.md) |
| 查看各版本的验收结果 | [项目进度](docs/进度.md) |

## 运行教程

教程使用 Python 3.12。模型服务需要兼容 OpenAI Chat Completions，从 V0.3 开始还要支持工具调用。从仓库根目录运行以下命令。首次创建环境时才需要执行 `conda create`。

~~~powershell
conda create -n learn-pi python=3.12 pip
conda activate learn-pi
python -m pip install -r requirements.txt
if (-not (Test-Path .env)) { Copy-Item .env.example .env }
~~~

macOS、Linux 可使用相同的 Conda 命令安装依赖。首次配置时，用 `cp .env.example .env` 创建配置文件，有现成配置时直接编辑。

在根目录的 `.env` 中填写模型服务提供的值。`MICRO_PI_BASE_URL` 使用 API 根地址，代码会拼接 `/chat/completions`。

~~~dotenv
MICRO_PI_BASE_URL=https://your-provider.example/v1
MICRO_PI_MODEL=your-model-name
MICRO_PI_API_KEY=your-api-key
~~~

`.env` 已被 Git 忽略，请把 API Key 留在本地。如果 DeepSeek 经代理出现 SSL EOF，且确认该服务可以直连，可在本机配置 `NO_PROXY=api.deepseek.com` 后重试。

~~~powershell
# 第一次学习
python learning-versions/01_v0.1_first_llm_call/main.py

# 查看完整的教程版 Agent
python learning-versions/15_v1.0_micro_pi_core/main.py
~~~

V0.1 回答一次后退出。多轮版本输入 `/exit` 退出。每章的图、源码和验收方法见 [学习指南](learning-versions/README.md)。

## 学习路线

1. **V0.1–V0.5** · 从单次请求到 Agent Loop。模型返回工具调用，Python 执行，结果写回消息并触发下一次模型调用。
2. **V0.6–V0.10** · 加入文件工具、会话持久化、上下文压缩、Skill 和 Extension。
3. **V0.11–V0.14** · 用事件解耦展示，加入工具白名单、只读 SubAgent 和任务恢复。
4. **V1.0** · 将已实现的机制整理为可独立阅读的核心模块，保留双层循环。

每章先引入一个具体问题，再说明解决方法。读完流程图，可展开手写步骤，运行程序检验结果。15 章均已验收，最后一章是 V1.0。可安装的 CLI 作为独立构建项目维护。

## 项目结构

~~~text
learn-pi/
├── learning-versions/              # 15 个可独立运行的教程快照
│   ├── README.md                    # 问题、方案、流程图与验收
│   ├── assets/                      # 15 张章节流程图
│   ├── 01_v0.1_first_llm_call/       # 起点
│   ├── …
│   └── 15_v1.0_micro_pi_core/        # 教程的最终版本
├── v1.1-cli/                        # 可安装的 micro-pi CLI
│   ├── README.md                    # 安装与使用说明
│   ├── pyproject.toml               # 打包配置与命令入口
│   ├── src/micro_pi/                # CLI 源码与内置资源
│   └── tests/                       # 安装与运行验收
├── docs/                            # 项目设计、验收记录和封面
├── .github/workflows/micro-pi-cli.yml # 构建与验收 wheel
├── .env.example                     # 教程模型配置模板
└── requirements.txt                 # 教程依赖
~~~

教程从 V0.7 起将会话保存在 `sessions/`，V0.14 起将断点保存在 `runs/`。安装版 CLI 在启动目录的 `.micro-pi/` 中单独保存会话与断点。[CLI 配置与运行数据](v1.1-cli/README.md#配置与运行数据)

欢迎通过 Issue 或 Pull Request 提交可复现的教程问题、缺失的前置步骤或更清晰的例子。项目使用 [MIT License](LICENSE)。
