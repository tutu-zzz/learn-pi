# micro-pi CLI

可独立安装的终端 Agent，基于 learn-pi V1.0 核心。这里说明如何使用成品。逐步实现见 [教程](../learning-versions/README.md#v10--micro-pi-core已验收)。

## 安装与首次运行

在 Python 3.12 环境中，下载 wheel，从下载目录安装。[GitHub Release v1.1.1](https://github.com/tutu-zzz/learn-pi/releases/tag/v1.1.1)

~~~powershell
python -m pip install ./learn_pi-1.1.1-py3-none-any.whl
micro-pi --version
~~~

进入要操作的目录，运行 `micro-pi`。首次运行会询问 API 根地址、模型名称和密钥。模型服务须兼容 OpenAI Chat Completions 并支持工具调用。向导隐藏密钥输入，验证连接成功后保存配置并进入对话。

~~~text
> 请使用 word_count 统计 one two three four 的词数。
调用工具 Tool Call: word_count, 参数: {'text': 'one two three four'}
工具执行结果 Tool Result:
Word count: 4
Answer: 这段英文有 4 个词。
~~~

输入 `/exit` 退出。`micro-pi --help` 查看选项，`python -m micro_pi` 可作为等效入口。

## 配置与运行数据

| 位置 | 内容 |
| --- | --- |
| 用户目录 `~/.micro-pi/config.json` | 可跨工作区复用的模型配置。包含 API Key，请作为凭据文件保管。 |
| 当前工作目录的 `.micro-pi/` | Parent 与 Child 的 JSONL 记录和 `run.json`。切换目录会使用独立记录。 |

用 `micro-pi init` 重新验证并保存配置。也可以同时设置 `MICRO_PI_BASE_URL`、`MICRO_PI_MODEL` 和 `MICRO_PI_API_KEY`，完整的环境变量配置优先。CLI 不自动读取工作区的 `.env`。API 根地址使用 HTTPS，本机服务可以使用 HTTP。

文件工具以启动目录为工作区。内置 Skill 通过 `read` 读取 `@skill/code-review`。文件工具会拦截工作区外的路径以及 `.env` 和内部配置、状态路径。工具白名单默认拦截 `bash`。启动时会自动恢复未完成的 Checkpoint，请从你信任的目录运行。

## 从源码安装或构建

从仓库根目录安装：

~~~powershell
python -m pip install ./v1.1-cli
~~~

维护者从仓库根目录构建 wheel，产物位于 `v1.1-cli/dist/`：

~~~powershell
python -m pip install build
python -m build --wheel ./v1.1-cli
~~~

Windows 与 Linux 的 CI 都从仓库外安装 wheel 并运行验收测试。下载包的哈希可用 `Get-FileHash`（PowerShell）或 `sha256sum` 核对，预期值见 Release 附件 `SHA256SUMS.txt`。
