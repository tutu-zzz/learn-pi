# micro-pi 版本学习指南

全书 15 章，从 V0.1 到 V1.0。每章先引入一个具体问题，再给出解决方法和流程图。手写步骤可以展开，运行与验收提供可观察的结果。命令从仓库根目录运行，多轮版本用 `/exit` 退出。

[环境准备](../README.md#运行教程) · [V1.0 核心](#v10--micro-pi-core已验收) · [验收记录](../docs/进度.md)

| 阶段 | 学习重点 |
| --- | --- |
| V0.1–V0.5 | 模型请求、对话历史、工具调用、Agent Loop、Registry |
| V0.6–V0.10 | 工作区文件、Session、Context 压缩、Skill、Extension |
| V0.11–V0.14 | 事件、工具权限、SubAgent、Checkpoint 恢复 |
| V1.0 | 整理核心模块，分开终端循环与 Agent Loop |

## 逐章实现

<details>
<summary><strong>V0.1 — First LLM Call</strong> · 第一次模型调用</summary>

**问题引入**

在终端输入一句话后，Python 要怎样把它发给模型，并从响应中取出回答？

**解决方法**

从 `.env` 读取配置，把系统提示与用户输入组成 `messages`，向 `/chat/completions` 发送一次请求。解析响应、显示回答，程序随即退出。

![V0.1 — First LLM Call：第一次模型调用流程](assets/v0.1-first-llm-call.png)

**运行与验收**

~~~powershell
python learning-versions/01_v0.1_first_llm_call/main.py
~~~

输入 `请用一句话介绍 Agent。`。确认终端显示一条 `Answer:`，随后程序退出。

[源码快照](01_v0.1_first_llm_call/main.py)

<details>
<summary>展开动手改造</summary>

**步骤 1：新增依赖与模型配置**

在空白 `main.py` 顶部新增：

~~~python
import os

import requests
from dotenv import load_dotenv


load_dotenv()

base_url = os.getenv("MICRO_PI_BASE_URL")
model = os.getenv("MICRO_PI_MODEL")
api_key = os.getenv("MICRO_PI_API_KEY")

if not base_url or not model or not api_key:
    raise RuntimeError("模型配置不完整")
~~~

这一步只负责从本地环境读取配置，不要在代码里写真实 API Key。

**步骤 2：新增请求地址和请求头**

放在配置检查之后：

~~~python
url = f"{base_url.rstrip('/')}/chat/completions"

headers = {
    "Authorization": f"Bearer {api_key}",
    "Content-Type": "application/json",
}
~~~

**步骤 3：读取输入并构造 Messages**

~~~python
user_message = input("> ")

request_data = {
    "model": model,
    "messages": [
        {"role": "system", "content": "You are a helpful assistant."},
        {"role": "user", "content": user_message},
    ],
}
~~~

**步骤 4：发送请求并提取回答**

~~~python
response = requests.post(
    url,
    headers=headers,
    json=request_data,
    timeout=20,
)
response.raise_for_status()

data = response.json()
answer = data["choices"][0]["message"]["content"]
print(f"Answer: {answer}")
~~~

</details>

</details>

<details>
<summary><strong>V0.2 — Conversation</strong> · 多轮对话</summary>

**问题引入**

先告诉 V0.1「我叫小明」，下一次再问「我叫什么？」时，模型看不到前一句。怎样让两次输入成为一段对话？

**解决方法**

在循环外创建消息列表。每轮追加用户输入，发送完整历史，再把模型答复加入列表，供下一轮使用。

![V0.2 — Conversation：多轮对话流程](assets/v0.2-conversation.png)

**运行与验收**

~~~powershell
python learning-versions/02_v0.2_conversation/main.py
~~~

依次输入 `我叫小明，请记住。` 和 `我叫什么？`。同一进程应能回答。退出重开后，内存历史从头开始。

[源码快照](02_v0.2_conversation/main.py)

<details>
<summary>展开动手改造</summary>

**步骤 1：在读取用户输入之前新增消息历史**

原来没有长期存在的消息列表。现在在请求循环之前新增：

~~~python
messages = [
    {
        "role": "system",
        "content": "You are a helpful assistant.",
    }
]
~~~

必须放在循环外，否则每轮都会重新创建，历史仍然会丢失。

**步骤 2：将单次输入替换为外层对话循环**

原来的代码：

~~~python
user_message = input("> ")

request_data = {
    "model": model,
    "messages": [
        {"role": "system", "content": "You are a helpful assistant."},
        {"role": "user", "content": user_message},
    ],
}
~~~

替换为：

~~~python
while True:
    user_message = input("> ")

    if user_message == "/exit":
        break

    messages.append(
        {
            "role": "user",
            "content": user_message,
        }
    )

    request_data = {
        "model": model,
        "messages": messages,
    }
~~~

**步骤 3：把模型回答也保存到历史**

原来的代码只打印回答：

~~~python
answer = data["choices"][0]["message"]["content"]
print(f"Answer: {answer}")
~~~

将请求和响应代码缩进到 `while` 中，并在打印前新增：

~~~python
answer = data["choices"][0]["message"]["content"]

messages.append(
    {
        "role": "assistant",
        "content": answer,
    }
)

print(f"Answer: {answer}")
~~~

</details>

</details>

<details>
<summary><strong>V0.3 — Tool Calling</strong> · 工具调用</summary>

**问题引入**

V0.2 能接收文字，但模型看不到本地 `README.md` 的内容。怎样让它根据实际文件回答？

**解决方法**

把 `read_file` 的工具说明随请求发给模型。若模型返回工具调用，Python 执行第一个调用，把文件内容及对应的调用 ID 写入消息，再请求模型作答。

![V0.3 — Tool Calling：工具调用流程](assets/v0.3-tool-calling.png)

**运行与验收**

~~~powershell
python learning-versions/03_v0.3_tool_calling/main.py
~~~

输入 `请读取 README.md 并告诉我项目名称。`。依次看到 Tool Call、文件内容和最终回答。

[源码快照](03_v0.3_tool_calling/main.py)

<details>
<summary>展开动手改造</summary>

**步骤 1：新增解析工具参数和读取文件所需的依赖**

在导入区新增：

~~~python
import json
from pathlib import Path
~~~

**步骤 2：在 `messages` 之后新增 Tool Schema**

~~~python
tools = [
    {
        "type": "function",
        "function": {
            "name": "read_file",
            "description": "读取项目中的 README.md 文件",
            "parameters": {
                "type": "object",
                "properties": {
                    "path": {
                        "type": "string",
                        "enum": ["README.md"],
                        "description": "文件路径",
                    }
                },
                "required": ["path"],
            },
        },
    }
]
~~~

Tool Schema 只是给模型看的说明，还没有执行文件读取。

**步骤 3：新增真正执行工具的函数**

放在 Tool Schema 之后：

~~~python
def read_file(path):
    if path != "README.md":
        return "Error: V0.3只允许读取 README.md"
    return Path(path).read_text(encoding="utf-8")
~~~

**步骤 4：把直接请求封装为 `call_model()`**

原来的循环中直接调用 `requests.post()`。将模型请求提取为：

~~~python
def call_model(messages):
    request_data = {
        "model": model,
        "messages": messages,
        "tools": tools,
        "tool_choice": "auto",
    }

    response = requests.post(
        url,
        headers=headers,
        json=request_data,
        timeout=20,
    )
    response.raise_for_status()

    data = response.json()
    return data["choices"][0]["message"]
~~~

**步骤 5：将普通回答流程替换为 Tool Calling 流程**

在保存 user 消息之后，替换原来的请求与输出代码：

~~~python
assistant_message = call_model(messages)
messages.append(assistant_message)

tool_calls = assistant_message.get("tool_calls")

if not tool_calls:
    print(f"Answer: {assistant_message['content']}")
    continue

tool_call = tool_calls[0]
tool_name = tool_call["function"]["name"]
tool_arguments = json.loads(tool_call["function"]["arguments"])

if tool_name != "read_file":
    raise RuntimeError(f"未知工具: {tool_name}")

tool_result = read_file(tool_arguments["path"])

messages.append(
    {
        "role": "tool",
        "tool_call_id": tool_call["id"],
        "content": tool_result,
    }
)

final_message = call_model(messages)
messages.append(final_message)
print(f"最终回答 Final Message: {final_message['content']}")
~~~

</details>

</details>

<details>
<summary><strong>V0.4 — Agent Loop</strong> · 让多步任务继续执行</summary>

**问题引入**

V0.3 执行一次工具后就请求最终回答。如果模型拿到结果后还想调用工具，程序怎样继续？

**解决方法**

外层循环接收新任务，内层循环按顺序执行本轮工具调用，把结果交回模型。收到没有 Tool Call 的回复后，结束内层循环，回到终端等待新任务。

![V0.4：外层接收任务，内层循环处理工具调用](assets/v0.4-agent-loop.png)

**运行与验收**

~~~powershell
python learning-versions/04_v0.4_agent_loop/main.py
~~~

输入 `请读取 README.md 并总结项目目的。`。观察工具结果回到模型，最终回答后回到输入提示。

[源码快照](04_v0.4_agent_loop/main.py)

<details>
<summary>展开动手改造</summary>

**步骤 1：保留外层对话循环**

V0.2 的 `while True` 继续负责读取不同用户任务，不需要删除。把它理解为：

~~~python
while True:
    user_message = input("> ")
    # 处理 /exit
    # 追加 user 消息
    # 这里即将进入本轮任务的 Agent Loop
~~~

**步骤 2：删除固定的“第一次调用 / 第二次调用”代码**

V0.3 中从下面这行开始的固定流程：

~~~python
assistant_message = call_model(messages)
~~~

一直到：

~~~python
final_message = call_model(messages)
print(f"最终回答 Final Message: {final_message['content']}")
~~~

整体替换为内层循环。

**步骤 3：新增 Agent Loop**

放在追加 user 消息之后：

~~~python
while True:
    assistant_message = call_model(messages)
    messages.append(assistant_message)

    tool_calls = assistant_message.get("tool_calls")

    if not tool_calls:
        print(f"Answer: {assistant_message['content']}")
        break

    for tool_call in tool_calls:
        tool_name = tool_call["function"]["name"]
        tool_arguments = json.loads(
            tool_call["function"]["arguments"]
        )

        if tool_name != "read_file":
            raise RuntimeError(f"未知工具: {tool_name}")

        tool_result = read_file(tool_arguments["path"])

        messages.append(
            {
                "role": "tool",
                "tool_call_id": tool_call["id"],
                "content": tool_result,
            }
        )
~~~

注意两个 `while True` 的职责不同：

- 外层循环：等待下一条用户输入。
- 内层循环：持续完成当前任务。

</details>

</details>

<details>
<summary><strong>V0.5 — Tool Registry</strong> · 工具注册表</summary>

**问题引入**

V0.4 把工具说明和执行分支分别写在代码里。新增一个工具时，怎样避免两处名称和参数对不上？

**解决方法**

用 `tool_registry` 把工具说明、参数和执行函数放在一起。启动时从它生成模型可见的 Schema，运行时再用工具名查找执行函数。本章仍然只有一个读取工具。

![V0.5 — Tool Registry：工具注册表流程](assets/v0.5-tool-registry.png)

**运行与验收**

~~~powershell
python learning-versions/05_v0.5_tool_registry/main.py
~~~

再次让模型读取 README。行为与上一版一致，对照 `tool_registry`、Schema 生成和查找代码。

[源码快照](05_v0.5_tool_registry/main.py)

<details>
<summary>展开动手改造</summary>

**步骤 1：用 Registry 集中注册 `read_file`**

原来的 `tools` 直接写死了完整 Tool Schema。先保留 `read_file()`，在它之后新增：

~~~python
tool_registry = {
    "read_file": {
        "description": "读取项目中的 README.md 文件",
        "parameters": {
            "type": "object",
            "properties": {
                "path": {
                    "type": "string",
                    "enum": ["README.md"],
                    "description": "文件路径",
                }
            },
            "required": ["path"],
        },
        "execute": read_file,
    }
}
~~~

**步骤 2：替换手写 Tool Schema**

原来的代码：

~~~python
tools = [
    {
        "type": "function",
        "function": {
            "name": "read_file",
            "description": "读取项目中的 README.md 文件",
            "parameters": {
                # ...
            },
        },
    }
]
~~~

替换为从 Registry 生成：

~~~python
tools = [
    {
        "type": "function",
        "function": {
            "name": tool_name,
            "description": tool["description"],
            "parameters": tool["parameters"],
        },
    }
    for tool_name, tool in tool_registry.items()
]
~~~

**步骤 3：替换硬编码工具分发**

原来的代码：

~~~python
if tool_name != "read_file":
    raise RuntimeError(f"未知工具: {tool_name}")

tool_result = read_file(tool_arguments["path"])
~~~

替换为：

~~~python
tool = tool_registry.get(tool_name)
if not tool:
    raise RuntimeError(f"未知工具: {tool_name}")

tool_result = tool["execute"](**tool_arguments)
~~~

`**tool_arguments` 把模型生成的字典拆成关键字参数，因此 Registry 中的函数可以有不同参数。

</details>

</details>

<details>
<summary><strong>V0.6 — Mini Coding Agent</strong> · 文件与命令工具</summary>

**问题引入**

V0.5 只能读取 README。如果想让 Agent 创建一个文件、修改内容，再把结果读回来，需要增加什么？

**解决方法**

在同一个 Registry 注册 `read`、`write`、`edit` 和 `bash`。文件工具检查工作区路径，`bash` 在工作目录启动 shell。工具返回的结果或错误都会交回模型。

![V0.6 — Mini Coding Agent：文件与命令工具流程](assets/v0.6-mini-coding-agent.png)

**运行与验收**

~~~powershell
python learning-versions/06_v0.6_mini_coding_agent/main.py
~~~

让 Agent 创建 `sessions/agent-test.txt`，内容为 `hello`，再将 `hello` 改成 `hi` 并读回。确认工具结果和实际文件内容一致。

[源码快照](06_v0.6_mini_coding_agent/main.py)

<details>
<summary>展开动手改造</summary>

**步骤 1：新增 `subprocess`**

在导入区新增：

~~~python
import subprocess
~~~

**步骤 2：新增 Workspace 和路径检查**

放在工具函数之前：

~~~python
workspace = Path.cwd().resolve()


def resolve_path(path):
    target = (workspace / path).resolve()
    if target != workspace and workspace not in target.parents:
        raise ValueError("路径超出当前项目范围")
    return target
~~~

**步骤 3：替换 `read_file()`，并新增三个工具函数**

原来的 `read_file()` 只允许 `README.md`。替换为：

~~~python
def read_file(path):
    return resolve_path(path).read_text(encoding="utf-8")
~~~

紧接着新增：

~~~python
def write_file(path, content):
    target = resolve_path(path)
    target.parent.mkdir(parents=True, exist_ok=True)
    target.write_text(content, encoding="utf-8")
    return f"已写入文件：{path}"


def edit_file(path, old_text, new_text):
    target = resolve_path(path)
    content = target.read_text(encoding="utf-8")

    if not old_text or old_text not in content:
        return "Error: 未找到需要替换的内容"

    content = content.replace(old_text, new_text, 1)
    target.write_text(content, encoding="utf-8")
    return f"已编辑文件：{path}"


def run_bash(command):
    result = subprocess.run(
        command,
        shell=True,
        cwd=workspace,
        capture_output=True,
        text=True,
        timeout=30,
    )
    return (
        f"Exit code 退出码: {result.returncode}\n"
        f"stdout 标准输出：{result.stdout}\n"
        f"stderr 标准错误：{result.stderr}\n"
    )
~~~

**步骤 4：将单工具 Registry 替换为四个 Coding Tools**

四个注册项的对应关系：

| 工具名 | 必填参数 | `execute` |
| --- | --- | --- |
| `read` | `path` | `read_file` |
| `write` | `path, content` | `write_file` |
| `edit` | `path, old_text, new_text` | `edit_file` |
| `bash` | `command` | `run_bash` |

每个注册项继续使用 V0.5 的统一结构：

~~~python
tool_registry = {
    "read": {
        "description": "读取当前项目中的文本文件",
        "parameters": {
            "type": "object",
            "properties": {
                "path": {
                    "type": "string",
                    "description": "相当于当前项目的文件路径",
                }
            },
            "required": ["path"],
        },
        "execute": read_file,
    },
    # 按相同结构继续注册 write、edit、bash
}
~~~

完整参数定义请在手写后与本版快照核对。

**步骤 5：为工具执行增加异常回传**

原来的代码：

~~~python
tool_result = tool["execute"](**tool_arguments)
~~~

替换为：

~~~python
try:
    tool_result = tool["execute"](**tool_arguments)
except Exception as e:
    tool_result = f"Error: {e}"
~~~

这样模型能读到错误并调整下一步，而不是直接终止进程。

</details>

</details>

<details>
<summary><strong>V0.7 — Session</strong> · 会话持久化</summary>

**问题引入**

V0.6 退出后，进程内的消息列表就消失了。怎样在第二天重启程序时继续同一段对话？

**解决方法**

把用户、模型和工具消息逐条追加到 JSONL Session。启动时读回历史，再构建供模型请求使用的消息列表。

![V0.7 — Session：会话持久化流程](assets/v0.7-session.png)

**运行与验收**

~~~powershell
python learning-versions/07_v0.7_session/main.py
~~~

让模型记住名字，输入 `/exit`，重启同一版本后再询问名字。观察启动时读取了历史消息。

[源码快照](07_v0.7_session/main.py)

<details>
<summary>展开动手改造</summary>

**步骤 1：新增 Session 路径和 System Message**

放在 `headers` 之后：

~~~python
session_path = Path("sessions/session-002.jsonl")

system_messages = {
    "role": "system",
    "content": (
        "You are a concise coding assistant. "
        "Answer ordinary conversation directly. "
        "Use tools only when the user explicitly asks you to operate on files or run commands. "
        "Session persistence is handled automatically by the runtime."
    ),
}
~~~

**步骤 2：新增加载和保存函数**

~~~python
def load_session():
    history = [system_messages]

    if not session_path.exists():
        return history

    with session_path.open("r", encoding="utf-8") as f:
        for line in f:
            if line.strip():
                history.append(json.loads(line.strip()))
    return history


def add_message(message):
    messages.append(message)

    session_path.parent.mkdir(parents=True, exist_ok=True)

    with session_path.open("a", encoding="utf-8") as f:
        f.write(json.dumps(message, ensure_ascii=False) + "\n")
~~~

**步骤 3：替换内存消息初始化**

原来的代码：

~~~python
messages = [
    {
        "role": "system",
        "content": "You are a helpful assistant.",
    }
]
~~~

替换为：

~~~python
messages = load_session()

print(f"Session: {session_path}")
print(f"History: {len(messages) - 1} messages")
~~~

**步骤 4：替换三类消息写入**

用户消息原来使用：

~~~python
messages.append(
    {"role": "user", "content": user_message}
)
~~~

替换为：

~~~python
add_message(
    {"role": "user", "content": user_message}
)
~~~

模型消息：

~~~python
assistant_message = call_model(messages)
add_message(assistant_message)
~~~

Tool Result：

~~~python
add_message(
    {
        "role": "tool",
        "tool_call_id": tool_call["id"],
        "content": tool_result,
    }
)
~~~

</details>

</details>

<details>
<summary><strong>V0.8 — Context Compaction</strong> · 上下文压缩</summary>

**问题引入**

V0.7 每次把完整会话发给模型。对话越来越长时，怎样减少请求中的消息，同时保留原始记录？

**解决方法**

将完整 Session 与当前 Context 分开。Context 超过 8 条消息且有超过两轮用户输入时，把较早的消息交给模型生成摘要，保留系统提示和最近两轮原文。Session 继续追加原始消息。

![V0.8 — Context Compaction：上下文压缩流程](assets/v0.8-context-compaction.png)

**运行与验收**

~~~powershell
python learning-versions/08_v0.8_context_compaction/main.py
~~~

依次提供名字、颜色、学习语言和目标，再让模型复述。观察 `Context compacted`，确认 JSONL 仍保留原始消息。

[源码快照](08_v0.8_context_compaction/main.py)

<details>
<summary>展开动手改造</summary>

**步骤 1：修改 `add_message()`，同时更新两份消息**

原来的代码：

~~~python
def add_message(message):
    messages.append(message)
    # 写入 Session 文件
~~~

替换为：

~~~python
def add_message(message):
    messages.append(message)
    context_messages.append(message)

    session_path.parent.mkdir(parents=True, exist_ok=True)

    with session_path.open("a", encoding="utf-8") as f:
        f.write(json.dumps(message, ensure_ascii=False) + "\n")
~~~

**步骤 2：在加载 Session 后新增 Context 与教学阈值**

~~~python
messages = load_session()
context_messages = messages.copy()

MAX_CONTEXT_MESSAGES = 8
RECENT_TURNS = 2
~~~

**步骤 3：新增旧消息总结函数**

~~~python
def summarize_messages(old_messages):
    request_data = {
        "model": model,
        "messages": [
            {
                "role": "system",
                "content": (
                    "Summarize the earlier conversation concisely. "
                    "Preserve user facts, decisions, file changes, "
                    "tool results, and unfinished tasks."
                ),
            },
            {
                "role": "user",
                "content": json.dumps(
                    old_messages,
                    ensure_ascii=False,
                ),
            },
        ],
    }

    response = requests.post(
        url,
        headers=headers,
        json=request_data,
        timeout=20,
    )
    response.raise_for_status()

    data = response.json()
    return data["choices"][0]["message"]["content"]
~~~

摘要请求不发送 `tools`，因为这里的任务只是压缩文本。

**步骤 4：新增 `compact_context()`**

~~~python
def compact_context():
    global context_messages

    if len(context_messages) <= MAX_CONTEXT_MESSAGES:
        return

    user_indexes = [
        index
        for index, message in enumerate(context_messages)
        if message["role"] == "user"
    ]

    if len(user_indexes) <= RECENT_TURNS:
        return

    split_index = user_indexes[-RECENT_TURNS]
    old_messages = context_messages[1:split_index]
    recent_messages = context_messages[split_index:]
    summary = summarize_messages(old_messages)

    context_messages = [
        system_messages,
        {
            "role": "system",
            "content": f"Summary of earlier conversation:\n{summary}",
        },
        *recent_messages,
    ]
~~~

**步骤 5：让主模型只接收 Context**

把函数参数名和请求体中的消息来源从 `messages` 改为 `context`：

~~~python
def call_model(context):
    request_data = {
        "model": model,
        "messages": context,
        "tools": tools,
        "tool_choice": "auto",
    }
    # 发送请求并解析 assistant_message
    assistant_message.pop("reasoning", None)
    return assistant_message
~~~

**步骤 6：在 Agent Loop 每次调用模型前检查压缩**

原来的代码：

~~~python
assistant_message = call_model(messages)
~~~

替换为：

~~~python
compact_context()
assistant_message = call_model(context_messages)
~~~

</details>

</details>

<details>
<summary><strong>V0.9 — Skill</strong> · 按需读取 Skill</summary>

**问题引入**

如果审查代码时总要手动重输同一套要求，怎样让 Agent 复用这套要求，并在普通聊天时避免加载全文？

**解决方法**

启动时把 Skill 的名称与描述放入系统提示。遇到适用任务时，模型通过已有的 `read` 加载正文，说明作为工具结果进入 Context。

![V0.9 — Skill：按需读取 Skill流程](assets/v0.9-skill.png)

**运行与验收**

~~~powershell
python learning-versions/09_v0.9_skill/main.py
~~~

先发送普通问候，再要求使用 `code-review` 审查 `learning-versions/09_v0.9_skill/main.py`。确认第二个任务读取指南和目标文件。

[源码快照](09_v0.9_skill/main.py) · [SKILL.md](09_v0.9_skill/skills/code-review/SKILL.md)

<details>
<summary>展开动手改造</summary>

#### 第一步：新增 Skill 文件

**修改位置**：在 V0.9 目录下新建 `skills/code-review/SKILL.md`。

**新增代码：**

~~~markdown
---
name: code-review
description: Review code, explain its execution flow with a simple text flowchart, and report concise findings.
---

# Code Review

1. Read the requested file.
2. Trace the main path from entry to result. Include decisions or loops that affect the outcome.
3. Check correctness and error handling along that path.

Return a short text flowchart using arrows and a brief list of findings. Point to the relevant code for each finding. If there are no issues, say so.
~~~

Front Matter 用于启动时发现 Skill，正文只在真正需要时读取。

#### 第二步：声明 Skill 路径

**修改位置**：`session_path` 与 `workspace` 等路径配置附近。

**新增代码：**

~~~python
skill_path = (
    Path(__file__).resolve().parent
    / "skills"
    / "code-review"
    / "SKILL.md"
)
~~~

#### 第三步：只解析 Skill 元数据

**修改位置**：`load_session()` 之后。

**新增代码：**

~~~python
def load_skill_metadata(path):
    metadata = {}

    for line in path.read_text(encoding="utf-8").splitlines()[1:]:
        if line == "---":
            break

        key, value = line.split(":", 1)
        metadata[key.strip()] = value.strip()

    return metadata
~~~

这里没有把完整正文直接放进 Context，只提取第一段 `---` 之间的键值。

#### 第四步：把 Skill 目录写入 System Message

**修改位置**：原来的 `system_messages` 定义。

**原来的代码：**

~~~python
system_messages = {
    "role": "system",
    "content": (
        "You are a concise coding assistant. "
        "Answer ordinary conversation directly. "
        "Use tools only when the user explicitly asks you to operate on files or run commands. "
        "Session persistence is handled automatically by the runtime."
    ),
}
~~~

**替换为：**

~~~python
skill = load_skill_metadata(skill_path)

system_messages = {
    "role": "system",
    "content": (
        "You are a concise coding assistant. "
        "Answer ordinary conversation directly. "
        "Use tools only when the user explicitly asks you to operate on files or run commands. "
        "Session persistence is handled automatically by the runtime.\n\n"
        "Available skills:\n"
        f"- {skill['name']}: {skill['description']}\n"
        f"  Before using this skill, read {skill_path.as_posix()} with the read tool."
    ),
}
~~~

Agent Loop 不需要新增专用的 `run_skill()`。模型匹配到 Skill 后，会发出普通的 `read` Tool Call；读取结果作为 Tool Result 回到 Context，随后继续原有循环。

</details>

</details>

<details>
<summary><strong>V0.10 — Extension</strong> · 扩展注册</summary>

**问题引入**

想给 Agent 增加一个词数统计工具。如果每次都要修改主程序里的工具定义，能否把新能力放到独立文件里？

**解决方法**

启动时加载 Extension，并调用其 `setup()` 注册工具。内置工具和扩展共享同一个 Registry，注册结束后统一生成模型可见的 Schema。

![V0.10 — Extension：扩展注册流程](assets/v0.10-extension.png)

**运行与验收**

~~~powershell
python learning-versions/10_v0.10_extension/main.py
~~~

输入 `请使用 word_count 统计 Agents learn by doing。`。观察扩展加载提示、工具调用及 `Word count: 4`。

[源码快照](10_v0.10_extension/main.py) · [word_count.py](10_v0.10_extension/extensions/word_count.py)

<details>
<summary>展开动手改造</summary>

#### 第一步：引入动态导入模块并声明扩展目录

**修改位置**：文件顶部 import 区域和路径配置区域。

**新增代码：**

~~~python
import importlib.util

extension_dir = (
    Path(__file__).resolve().parent
    / "extensions"
)
~~~

#### 第二步：编写第一个 Extension

**修改位置**：新建 `extensions/word_count.py`。

**新增代码：**

~~~python
def word_count(text):
    return f"Word count: {len(text.split())}"


def setup(pi):
    pi.register_tool(
        name="word_count",
        description="Count the number of words in the given text.",
        parameters={
            "type": "object",
            "properties": {
                "text": {
                    "type": "string",
                    "description": "The text to count words in."
                }
            },
            "required": ["text"]
        },
        execute=word_count,
    )
~~~

Extension 不需要导入 `main.py`，也不直接接触 Session 或 Agent Loop。

#### 第三步：给 Extension 一个最小注册 API

**修改位置**：`tool_registry` 定义之后、生成 `tools` 之前。

**新增代码：**

~~~python
class ExtensionAPI:
    def register_tool(self, name, description, parameters, execute):
        tool_registry[name] = {
            "description": description,
            "parameters": parameters,
            "execute": execute,
        }
~~~

#### 第四步：扫描并加载扩展

**修改位置**：`ExtensionAPI` 之后。

**新增代码：**

~~~python
def load_extensions():
    pi = ExtensionAPI()

    for path in sorted(extension_dir.glob("*.py")):
        spec = importlib.util.spec_from_file_location(
            f"extension_{path.stem}",
            path,
        )
        module = importlib.util.module_from_spec(spec)
        spec.loader.exec_module(module)

        module.setup(pi)
        print(f"Extension loaded: {path.stem}")
~~~

#### 第五步：先加载 Extension，再生成 Tool Schema

**修改位置**：原来的 `tools = [...]` 之前。

**原来的代码：**

~~~python
tools = [
    {
        "type": "function",
        "function": {
            "name": tool_name,
            "description": tool["description"],
            "parameters": tool["parameters"],
        },
    }
    for tool_name, tool in tool_registry.items()
]
~~~

**替换为：**

~~~python
load_extensions()

tools = [
    {
        "type": "function",
        "function": {
            "name": tool_name,
            "description": tool["description"],
            "parameters": tool["parameters"],
        },
    }
    for tool_name, tool in tool_registry.items()
]
~~~

顺序很重要：如果先生成 `tools`，后注册的 `word_count` 不会出现在发给模型的 Tool Schema 中。

</details>

</details>

<details>
<summary><strong>V0.11 — Event</strong> · 运行事件</summary>

**问题引入**

V0.10 在执行工具的位置直接打印信息。如果想换一种终端显示方式，怎样减少对执行流程的改动？

**解决方法**

让运行时发出 `tool_start`、`tool_end` 和 `agent_end`，由 Renderer 决定如何显示。图中 Yes 分支执行工具并回到模型，No 分支显示最终回答。本章仍使用完整模型响应。

![V0.11 — Event：运行事件流程](assets/v0.11-event-and-streaming.png)

**运行与验收**

~~~powershell
python learning-versions/11_v0.11_event_and_streaming/main.py
~~~

请求读取 README。对照工具开始、工具结果和最终回答，确认 Session 仍记录原始消息。

[源码快照](11_v0.11_event_and_streaming/main.py) · [renderer.py](11_v0.11_event_and_streaming/renderer.py)

<details>
<summary>展开动手改造</summary>

#### 第一步：新增终端 Renderer

**修改位置**：在 V0.11 目录新建 `renderer.py`。

**新增代码：**

~~~python
def render_event(event):
    event_type = event["type"]

    if event_type == "model_start":
        print("Answer: ", end="", flush=True)

    elif event_type == "model_delta":
        print(event["delta"], end="", flush=True)

    elif event_type == "model_end":
        print()

    elif event_type == "tool_start":
        print(
            f"调用工具 Tool Call: {event['name']}, "
            f"参数: {event['arguments']}"
        )
    elif event_type == "tool_end":
        print(
            "工具执行结果 Tool Result:\n"
            f"{event['result']}"
        )
    elif event_type == "agent_end":
        print(f"Answer: {event['answer']}")
~~~

#### 第二步：注册 Observer 并提供统一事件入口

**修改位置**：`main.py` import 区域以及配置初始化之后。

**新增代码：**

~~~python
from renderer import render_event

event_handlers = [render_event]


def emit(event_type, **data):
    event = {
        "type": event_type,
        **data,
    }

    for handler in event_handlers:
        handler(event)
~~~

`emit()` 只描述事件，不包含终端格式；每个 Handler 自己决定如何消费。

#### 第三步：最终回答改为发送 agent_end

**修改位置**：Agent Loop 中 `if not tool_calls:` 分支。

**原来的代码：**

~~~python
if not tool_calls:
    print(f"Answer: {assistant_message['content']}")
    break
~~~

**替换为：**

~~~python
if not tool_calls:
    emit(
        "agent_end",
        answer=assistant_message["content"],
    )
    break
~~~

#### 第四步：工具执行前发送 tool_start

**修改位置**：Registry 找到 `tool` 之后、真正执行之前。

**原来的代码：**

~~~python
print(
    f"调用工具 Tool Call: {tool_name}, "
    f"参数: {tool_arguments}"
)
~~~

**替换为：**

~~~python
emit(
    "tool_start",
    name=tool_name,
    arguments=tool_arguments,
)
~~~

#### 第五步：工具执行后发送 tool_end

**修改位置**：得到 `tool_result` 之后、调用 `add_message()` 之前。

**原来的代码：**

~~~python
print(f"工具执行结果 Tool Result:\n{tool_result}")
~~~

**替换为：**

~~~python
emit(
    "tool_end",
    result=tool_result,
)
~~~

注意：Event 只负责观察和展示。`add_message()` 仍必须执行，Tool Result 才会进入完整 Session 与当前 Context，并回到下一轮模型调用。

</details>

</details>

<details>
<summary><strong>V0.12 — Sandbox</strong> · 工具权限</summary>

**问题引入**

模型能请求 Registry 里列出的 `bash`。程序怎样允许文件读取和词数统计，同时阻止命令真正执行？

**解决方法**

Registry 找到工具后，Sandbox 在执行前检查工具白名单。`read`、`write`、`edit`、`word_count` 获准执行，被拒的 `bash` 会以错误 Tool Result 返回给模型。

![V0.12 — Sandbox：工具权限流程](assets/v0.12-sandbox.png)

**运行与验收**

~~~powershell
python learning-versions/12_v0.12_sandbox/main.py
~~~

先使用 `word_count`，再请求 `bash` 执行 `echo sandbox-test`。当模型实际发起调用时，确认得到 `Error: Sandbox blocked tool: bash`。

[源码快照](12_v0.12_sandbox/main.py) · [sandbox.py](12_v0.12_sandbox/sandbox.py) · [renderer.py](12_v0.12_sandbox/renderer.py) · [private_config.txt](12_v0.12_sandbox/test/protected/private_config.txt) · [private_config.backup.txt](12_v0.12_sandbox/test/backup/private_config.backup.txt)

<details>
<summary>展开动手改造</summary>

#### 第一步：实现 Sandbox

**修改位置**：在 V0.12 目录新建 `sandbox.py`。

**新增代码：**

~~~python
class Sandbox:
    def __init__(self, allowed_tools):
        self.allowed_tools = allowed_tools

    def check(self, tool_name):
        if tool_name not in self.allowed_tools:
            raise PermissionError(
                f"Sandbox blocked tool: {tool_name}"
            )
~~~

#### 第二步：导入 Sandbox

**修改位置**：`main.py` import 区域，紧邻 Renderer import。

**新增代码：**

~~~python
from renderer import render_event
from sandbox import Sandbox
~~~

#### 第三步：创建工具白名单

**修改位置**：`load_extensions()` 之后、生成 `tools` Schema 之前。

**新增代码：**

~~~python
sandbox = Sandbox(
    allowed_tools={"read", "write", "edit", "word_count"}
)
~~~

`bash` 仍保留在 Registry 和 Tool Schema 中，方便观察“模型请求了工具，但 Runtime 拒绝执行”的完整路径。

#### 第四步：在真实执行前检查权限

**修改位置**：Agent Loop 内已经取得 `tool`、已经发送 `tool_start`，准备执行 `tool["execute"]` 的位置。

**原来的代码：**

~~~python
try:
    tool_result = tool["execute"](**tool_arguments)
except Exception as e:
    tool_result = f"Error: {e}"
~~~

**替换为：**

~~~python
try:
    sandbox.check(tool_name)
    tool_result = tool["execute"](**tool_arguments)
except Exception as e:
    tool_result = f"Error: {e}"
~~~

检查必须位于 Registry 查询之后、`execute` 之前。拒绝信息沿用 Tool Result 回传路径，因此 Event、Session、Context 和 Agent Loop 都不需要新分支代码。

</details>

</details>

<details>
<summary><strong>V0.13 — SubAgent</strong> · 委托只读子任务</summary>

**问题引入**

一项任务同时要求画执行流程和比较两个版本。如果两个子任务共用 Parent 的消息历史，怎样让各自的分析过程清楚可查？

**解决方法**

把 Explorer 和 Comparator 注册为委托工具。Parent 按顺序发起委托，每个 Child 用自己的消息和 Session，只能调用 `read`。Child 的结论作为工具结果返回给 Parent。

![V0.13 — SubAgent：委托只读子任务流程](assets/v0.13-subagent.png)

**运行与验收**

~~~powershell
python learning-versions/13_v0.13_subagent/main.py
~~~

先请求 Explorer 分析 V0.1 的执行流程，再让 Comparator 比较 V0.1 与 V0.2。分别查看 Child Session，确认工具为 `read`，最终由 Parent 汇总。

[源码快照](13_v0.13_subagent/main.py) · [subagent.py](13_v0.13_subagent/subagent.py) · [sandbox.py](13_v0.13_subagent/sandbox.py) · [renderer.py](13_v0.13_subagent/renderer.py) · [word_count.py](13_v0.13_subagent/extensions/word_count.py) · [SKILL.md](13_v0.13_subagent/skills/code-review/SKILL.md)

<details>
<summary>展开动手改造</summary>

**步骤 1：引入 SubAgent Runtime，并拆分三份 Session**

**修改位置**：`main.py` 的 import 区域和原 `session_path` 定义。

**新增代码：**

~~~python
from subagent import run_subagent
~~~

**原来的代码：**

~~~python
session_path = Path("sessions/session-008.jsonl")
~~~

**替换为：**

~~~python
session_path = Path("sessions/session-011-parent.jsonl")
explorer_session_path = Path("sessions/session-011-explorer.jsonl")
comparator_session_path = Path("sessions/session-011-comparator.jsonl")
~~~

Parent 继续由原来的 `load_session()` 和 `add_message()` 管理；两个 Child 的消息由 `subagent.py` 写入各自文件。

**步骤 2：告诉 Parent 何时委托，并定义两个 Child 的职责**

**修改位置**：原来的 `system_messages`，以及它后方的提示词配置。

**原来的代码：**

~~~python
system_messages = {
    "role": "system",
    "content": (
        "You are a concise coding assistant. "
        "Answer ordinary conversation directly. "
        "Use tools only when the user explicitly asks you to operate on files or run commands. "
        "Session persistence is handled automatically by the runtime.\n\n"
        "Available skills: \n"
        f"- {skill['name']}: {skill['description']}\n"
        f"  Before using this skill, read {skill_path.as_posix()} with the read tool."
    ),
}
~~~

**替换为：**

~~~python
system_messages = {
    "role": "system",
    "content": (
        "You are a concise coding assistant. "
        "Answer ordinary conversation directly. "
        "Use tools only when the user explicitly asks you to operate on files or run commands. "
        "Use delegate_explorer to create execution flowcharts. "
        "Use delegate_comparator to create comparison tables. "
        "Use the appropriate subagents and combine their results. "
        "Session persistence is handled automatically by the runtime.\n\n"
        "Available skills: \n"
        f"- {skill['name']}: {skill['description']}\n"
        f"  Before using this skill, read {skill_path.as_posix()} with the read tool."
    ),
}

EXPLORER_PROMPT = (
    "You are a flowchart subagent. "
    "Read relevant files and return a concise text flowchart using arrows."
)

COMPARATOR_PROMPT = (
    "You are a comparison subagent. "
    "Compare relevant files and return a concise Markdown table."
)
~~~

Parent 的提示词只说明委托策略；Child 的提示词只保留自己的专业职责。

**步骤 3：新增独立的 Child Agent Loop**

**修改位置**：新建 `subagent.py`。

**新增代码：**

~~~python
import json


def add_message(messages, session_path, message):
    messages.append(message)

    session_path.parent.mkdir(parents=True, exist_ok=True)

    with open(session_path, "a", encoding="utf-8") as f:
        f.write(json.dumps(message, ensure_ascii=False) + "\n")


def run_subagent(
    task,
    system_message,
    call_model,
    read_file,
    tools,
    session_path,
):
    messages = [
        {
            "role": "system",
            "content": system_message,
        },
    ]

    add_message(
        messages,
        session_path,
        {
            "role": "user",
            "content": task,
        },
    )

    while True:
        assistant_message = call_model(messages, tools)
        add_message(messages, session_path, assistant_message)

        tool_calls = assistant_message.get("tool_calls")

        if not tool_calls:
            return assistant_message["content"]

        for tool_call in tool_calls:
            tool_name = tool_call["function"]["name"]
            tool_arguments = json.loads(
                tool_call["function"]["arguments"]
            )

            if tool_name != "read":
                tool_result = (
                    f"Error: Subagent cannot use tool: {tool_name} "
                )
            else:
                try:
                    tool_result = read_file(**tool_arguments)
                except Exception as e:
                    tool_result = f"Error: {e}"

            add_message(
                messages,
                session_path,
                {
                    "role": "tool",
                    "tool_call_id": tool_call["id"],
                    "content": tool_result,
                },
            )
~~~

这里的 `messages` 是每次委托新建的 Child Context；`session_path` 则让 Explorer 和 Comparator 的执行记录分别落盘。

**步骤 4：让 Parent 和 Child 可以使用不同 Tool Schema**

**修改位置**：`call_model()` 的函数签名和请求体。

**原来的代码：**

~~~python
def call_model(context):
    request_data = {
        "model": model,
        "messages": context,
        "tools": tools,
        "tool_choice": "auto",
    }
~~~

**替换为：**

~~~python
def call_model(context, available_tools=None):
    if available_tools is None:
        available_tools = tools

    request_data = {
        "model": model,
        "messages": context,
        "tools": available_tools,
        "tool_choice": "auto",
    }
~~~

Parent 不传第二个参数，因此看到完整工具集；Child 显式传入筛选后的只读工具列表。

**步骤 5：构造两个委托入口**

**修改位置**：Coding Tool 函数之后、`tool_registry` 之前。

**新增代码：**

~~~python
def delegate_task(task, system_message, child_session_path):
    subagent_tools = [
        tool
        for tool in tools
        if tool["function"]["name"] == "read"
    ]

    return run_subagent(
        task,
        system_message,
        call_model,
        read_file,
        subagent_tools,
        child_session_path,
    )


def delegate_explorer(task):
    return delegate_task(
        task,
        EXPLORER_PROMPT,
        explorer_session_path,
    )


def delegate_comparator(task):
    return delegate_task(
        task,
        COMPARATOR_PROMPT,
        comparator_session_path,
    )
~~~

`delegate_task()` 复用同一个 Child Runtime，但通过职责提示词和 Session 路径隔离两个角色。

**步骤 6：把委托能力注册为普通工具**

**修改位置**：`tool_registry` 字典中，紧跟现有 Coding Tools。

**新增代码：**

~~~python
"delegate_explorer": {
    "description": "Create a text flowchart that explains a file's execution flow.",
    "parameters": {
        "type": "object",
        "properties": {
            "task": {
                "type": "string",
                "description": "The exploration task.",
            }
        },
        "required": ["task"],
    },
    "execute": delegate_explorer,
},

"delegate_comparator": {
    "description": "Compare files or versions and return a concise Markdown table.",
    "parameters": {
        "type": "object",
        "properties": {
            "task": {
                "type": "string",
                "description": "The comparison task for the SubAgent.",
            }
        },
        "required": ["task"],
    },
    "execute": delegate_comparator,
},
~~~

注册后，Parent 可以像选择 `read` 或 `word_count` 一样，由模型自主选择委托工具。

**步骤 7：允许 Parent 启动两个 Child**

**修改位置**：原来的 Sandbox 白名单。

**原来的代码：**

~~~python
sandbox = Sandbox(
    allowed_tools={"read", "write", "edit", "word_count"}
)
~~~

**替换为：**

~~~python
sandbox = Sandbox(
    allowed_tools={
        "read",
        "write",
        "edit",
        "word_count",
        "delegate_explorer",
        "delegate_comparator",
    }
)
~~~

Sandbox 只允许 Parent 启动已登记的委托。Child 内部仍在 `run_subagent()` 中强制只接受 `read`。

</details>

</details>

<details>
<summary><strong>V0.14 — Durable Run</strong> · 进程中断后继续任务</summary>

**问题引入**

模型已请求 `word_count`，但进程在工具执行前中断。重启时读回聊天记录，程序怎样知道应该继续执行这个调用，还是重新请求模型？

**解决方法**

在 Session 之外保存 Checkpoint，记录任务状态与待执行 Tool Call。重启时读取同一组文件，按状态继续执行原调用或请求模型。

![V0.14：暂停于 WAITING_TOOL，重启后执行原 Tool Call 并保存 SUCCEEDED](assets/v0.14-durable-run.png)

| Checkpoint | 重启后的下一步 |
| --- | --- |
| `RUNNING` | 跳过用户输入，继续调用模型 |
| `WAITING_TOOL` | 跳过用户输入和重复模型请求，先执行保存的调用 |
| `SUCCEEDED` | 回到终端等待新任务 |

**运行与验收**

~~~powershell
python learning-versions/14_v0.14_durable_run/main.py
~~~

1. 用尚未生成 `crash_once.flag` 的教学实例启动，输入 `请使用 word_count 统计 durable run needs recovery。`。待工具调用存档后，V0.14 会在真正执行前模拟一次崩溃。
2. 检查 `runs/run-012.json` 为 `WAITING_TOOL`，`sessions/session-012-parent.jsonl` 有 Assistant Tool Call，尚未追加对应的 Tool Result。
3. 原样重启。观察 `Run resumed: WAITING_TOOL` 和 `Word count: 4`，随后看到最终回答。
4. 核对 Tool Result 与原 Tool Call 的 ID 相同，Checkpoint 变为 `SUCCEEDED`，`tool_calls` 为空。要重复实验，使用独立的一组 Session、Checkpoint 与崩溃标记路径。

本版只恢复 Parent。工具可能在副作用已发生但尚未存档时中断，重启后重复执行。

[main.py](14_v0.14_durable_run/main.py) · [Checkpoint 实现](14_v0.14_durable_run/durable.py)

<details>
<summary>展开动手改造</summary>

**步骤 1：增加 Checkpoint 存档与读档**

**新建文件**：`14_v0.14_durable_run/durable.py`

~~~python
import json


def save_checkpoint(path, status, tool_calls=None):
    checkpoint = {
        "status": status,
        "tool_calls": tool_calls or [],
    }

    path.parent.mkdir(parents=True, exist_ok=True)
    path.write_text(
        json.dumps(checkpoint, ensure_ascii=False, indent=4),
        encoding="utf-8",
    )


def load_checkpoint(path):
    if not path.exists():
        return None

    return json.loads(path.read_text(encoding="utf-8"))
~~~

Session 需要保留每条消息，所以使用 JSONL 追加写入；Checkpoint 只需要当前状态，所以每次覆盖同一个 JSON 文件。

**步骤 2：配置 Checkpoint 与一次性崩溃标记**

~~~python
from durable import load_checkpoint, save_checkpoint


checkpoint_path = Path("runs/run-012.json")

crash_flag_path = (
    Path(__file__).resolve().parent
    / "test"
    / "crash_once.flag"
)
~~~

`crash_once.flag` 只负责保证教学实验仅崩溃一次，不属于 Durable Run 的正式状态。

**步骤 3：启动时识别未完成 Run**

~~~python
checkpoint = load_checkpoint(checkpoint_path)

resume_run = bool(
    checkpoint
    and checkpoint.get("status") in (
        "RUNNING",
        "WAITING_TOOL",
    )
)

pending_tool_calls = (
    checkpoint["tool_calls"]
    if resume_run and checkpoint["status"] == "WAITING_TOOL"
    else None
)
~~~

`RUNNING` 表示下一步重新调用模型；`WAITING_TOOL` 表示下一步直接执行 Checkpoint 中保存的 Tool Call；`SUCCEEDED` 不需要恢复。

**步骤 4：保留双层循环并增加 Resume 分支**

外层循环继续负责“接收新任务或恢复旧任务”：

~~~python
while True:
    if resume_run:
        print(f"Run resumed: {checkpoint['status']}")
        tool_calls = pending_tool_calls
        resume_run = False
    else:
        user_message = input("> ")

        if user_message == "/exit":
            break

        add_message(
            {
                "role": "user",
                "content": user_message,
            }
        )

        save_checkpoint(checkpoint_path, "RUNNING")
        tool_calls = None
~~~

内层循环继续负责模型与工具交互：

~~~python
    while True:
        if tool_calls is None:
            compact_context()

            assistant_message = call_model(context_messages)
            add_message(assistant_message)

            tool_calls = assistant_message.get("tool_calls")

            if not tool_calls:
                save_checkpoint(checkpoint_path, "SUCCEEDED")
                emit("agent_end", answer=assistant_message["content"])
                break

            save_checkpoint(
                checkpoint_path,
                "WAITING_TOOL",
                tool_calls,
            )

        # 原有 for tool_call in tool_calls 执行逻辑保持不变

        save_checkpoint(checkpoint_path, "RUNNING")
        tool_calls = None
~~~

这里两个判断的职责不同：

~~~text
if tool_calls is None
  → 当前没有现成 Tool Call，需要调用模型

if not tool_calls
  → 模型调用完成后没有请求工具，本次 Run 已完成
~~~

工具执行完成后设置 `tool_calls = None`，表示下一轮应该重新调用模型；如果不清空，内层循环会重复执行原来的 Tool Call。

**步骤 5：在执行工具前模拟一次崩溃**

将标记检查放在工具执行的 `try` 之前。这样第一次故障会中止进程，Checkpoint 保持 `WAITING_TOOL`；重新启动后，标记存在，程序会继续执行工具。

~~~python
if not crash_flag_path.exists():
    crash_flag_path.parent.mkdir(parents=True, exist_ok=True)
    crash_flag_path.write_text("crash once", encoding="utf-8")
    raise RuntimeError("Simulated crash before Tool Result")
~~~

</details>

</details>

## V1.0 — micro-pi Core（已验收）

**问题引入**

到 V0.14，模型请求、对话记录、工具调用和任务恢复都已接通。主要流程仍集中在 `main.py`。怎样让学员单独读懂或验证其中一个机制？

**解决方法**

拆出 Provider、Session、Context、Tool Registry 与 Runtime 等模块。外层 `main.py` 负责装配对象、接收输入或恢复任务，内层 `Runtime` 检查待执行的 Tool Call。有现成调用时先查 Registry 和 Sandbox，否则先检查 Context，再通过 Provider 调用模型。最终回答通过事件交回 CLI。

![V1.0：外层 CLI 组装依赖，内层 Runtime 分支处理模型调用与工具恢复](assets/v1.0-micro-pi-core.png)

Session 保存完整历史，Checkpoint 保存执行位置，Renderer 显示事件。Skill 提供按需读取的说明，Extension 注册工具，SubAgent 执行顺序委托。图底部的标签可以对照 [核心模块职责](../docs/learn-pi_-_micro-pi_PRD.md#v10-的模块职责)。

**运行与验收**

~~~powershell
python learning-versions/15_v1.0_micro_pi_core/main.py
~~~

| 要验证的能力 | 怎么验证 |
| --- | --- |
| 普通对话和工作区工具 | 先问候，再读取 README。用 `write` 在 `sessions/` 下建测试文本，用 `edit` 修改并读回。 |
| Extension 与白名单 | 让 `word_count` 统计 `one two three four`，应返回 `Word count: 4`。模型实际调用 `bash` 时，应收到 Sandbox 拒绝。 |
| Skill 和 SubAgent | 审查 `tool_registry.py` 时确认读取指南。分别请求 Explorer 画流程和 Comparator 做对比，查看各自 Child Session。 |
| Context 与 Session | 记住一个测试词，继续对话直到有压缩提示。询问测试词，退出并重启后再问，同时核对原始消息仍在 JSONL 中。 |

### V1.0 中断恢复实验

V1.0 的 Parent 使用 `sessions/session-013-parent.jsonl`，Checkpoint 使用 `runs/run-013.json`。恢复前后保持同一组路径。V0.14 的一次性崩溃标记只用于 V0.14 实验。

1. 在 `runtime.py` 的 `for tool_call in tool_calls:` 处设断点，使用项目根目录启动调试。请模型使用 `word_count` 统计 `one two three four five`。
2. 停在工具执行前时检查 `WAITING_TOOL`，停止调试并移除断点。重新启动后应看到恢复提示，接着得到原 Tool Call ID 对应的 `Word count: 5`。
3. 最终 Checkpoint 应为 `SUCCEEDED`，`tool_calls` 为空。另可在模型请求前中断已保存为 `RUNNING` 的新任务，重启后应继续请求模型。
4. 两种恢复均只覆盖 Parent。在带副作用的操作上，中断恢复可能重复执行工具。

### 从 V0.14 到 V1.0 的整理顺序

1. 用 `Provider.call()` 统一 Parent、摘要和 Child 的模型调用。
2. 用 `Session.load()` 与 `Session.append()` 管理完整历史。
3. 用 `Context` 保存当前消息，并将摘要、近期轮次保留和压缩逻辑移入其中。
4. 用 `ToolRegistry` 集中注册、查找工具和生成 Schema；Extension 通过同一个 Registry 注册。
5. 提取内层 Agent Loop，通过事件把输出交给 Renderer。
6. 用 `Runtime` 保存运行依赖，统一保存消息、启动任务和读取 Checkpoint；`main.py` 保留终端输入与对象组装。

**动手整理时的关键连接**

```python
# [V1.0 新增] Context、Session 和 Provider 分别承担不同职责
session = Session(session_path)
history = session.load()
context = Context(system_messages, history)
provider = Provider(base_url, model, api_key)

# [V1.0 新增] 创建 Runtime，保存模型、工具、消息和运行配置
runtime = Runtime(
    context,
    provider,
    tools,
    tool_registry,
    sandbox,
    emit,
    session,
    checkpoint_path,
    MAX_CONTEXT_MESSAGES,
    RECENT_TURNS,
)
```

这是职责连接示意。实际代码先定义文件工具和委托工具，再创建 Registry、加载 Extension、生成 `tools`，最后创建 Runtime；不要把示意片段直接放到依赖尚未定义的位置。

Runtime 的外部调用分别是：

| 调用 | 作用 |
|---|---|
| `runtime.load_pending_run()` | 返回 `RUNNING` / `WAITING_TOOL` 的 Checkpoint，否则返回 `None` |
| `runtime.start_run(user_message)` | 同步保存用户消息、写入 `RUNNING`，再开始 Agent Loop |
| `runtime.run_agent_loop(tool_calls)` | 继续已有任务；`None` 表示调用模型，列表表示先执行保存的工具 |
| `runtime.add_message(message)` | 将模型消息或工具结果同时追加到 Session 与 Context |

注意：`self.session = session` 保存的是对象；`self.add_message()` 是方法，不要用 Session 对象覆盖这个方法。`context.messages` 在整个流程中统一作为当前消息入口，不再保留一个可能在压缩后失效的旧列表别名。

压缩沿用 V0.8 的规则。旧消息由 Provider 总结，Session 不写入摘要。Runtime 通过 `context_compacted`、`tool_start`、`tool_end`、`agent_end` 报告进度。当前模型调用不使用 Streaming。

[入口](15_v1.0_micro_pi_core/main.py) · [Runtime](15_v1.0_micro_pi_core/runtime.py) · [Context](15_v1.0_micro_pi_core/context.py) · [Tool Registry](15_v1.0_micro_pi_core/tool_registry.py) · [验收记录](../docs/进度.md)
