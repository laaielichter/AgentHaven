> 简体中文入门指南，依据 [英文 README](../../README.md) 翻译，原文版本为 `12cec6a`（2026 年 12 月 30 日，UTC）。

# AgentHaven

**在自己的电脑上，用一块看板启动不同的 AI 编程助手、分派任务、检查结果。**

你让 Claude Code 写代码，让 Codex 补测试。怎么避免它们同时改到同一个文件？

在 AgentHaven 里，建任务时可以列出要改的文件。一个助手领走任务后，其他助手暂时就领不到涉及同一文件的任务。你还能看到谁在做什么、哪一步还得等、已经花了多少钱，以及接手的人需要知道什么。

这些能自己执行任务的 AI 助手也叫“智能体”。你可以让 Gemini CLI、OpenCode、Copilot、Cursor、Windsurf、本地模型和自己的脚本一起参与项目，还能在看板上跟踪训练任务。

## 快速入门

### 打开看板

只想先看看效果？照着下面三步就能建好第一张任务卡，无需安装 AgentHaven 桌面应用，也不用先连接 AI 助手。

**第一步，安装 Node.js。** 已经装好 Node.js 20 或更高版本，可以直接跳到第二步。如果还没装，请到 [Node.js 官网](https://nodejs.org/zh-cn/download) 下载适合你系统的长期支持版（LTS）并安装。

**第二步，启动看板。** 在 Windows 的开始菜单中搜索并打开“命令提示符”。在 macOS 或 Linux 上打开“终端”。复制下面这行命令，粘贴到刚打开的窗口里，按回车。

```sh
npx -y agenthaven@latest serve
```

首次运行时，这条命令会自动从网上下载 AgentHaven 并启动看板。看到 `AgentHaven dashboard` 后，请保持这个窗口打开。打开浏览器，在地址栏输入 <http://127.0.0.1:4777>，按回车。

**第三步，设定目标，再建一张任务卡。**

接下来，我会以“发布中文指南”为例，演示怎么创建第一张任务卡。

页面上的按钮是英文的。下面的三处中文示例可以直接复制到对应的输入框里，也可以换成你自己的内容。示例后面括号里的说明不用输入。

1. **展开设置。** 在页面右侧找到 **TEAM**（团队）。如果窗口比较窄，向下滚动到看板下方。点击 **Goal and definition of done**（目标和完成条件），会出现两个输入框。
2. **输入目标。** 点一下第一个框（提示文字为 `What this board is for`），输入 `发布中文指南`（这是你想做成的事）。
3. **输入完成条件。** 点一下第二个框（提示文字以 `Done when` 开头），输入 `新用户只看中文就能打开看板`（这是你判断目标是否达成的标准）。
4. **保存目标。** 点击 **Save goal**（保存目标）。刚才输入的目标会出现在页面顶部。
5. **输入第一项任务。** 回到看板上方，点一下显示 `New task…` 的输入框，输入 `核对安装步骤`（这是你为达成目标要做的第一件事）。
6. **添加任务。** 点击输入框旁的 **Add**（添加）。在 **TO DO**（待办）列看到“核对安装步骤”这张卡片，就成功了。

编辑任务时，如果按下 `Esc`、点击 **Cancel** 或 ✕，看板会先询问是否放弃未保存的修改，包括还没发出的评论和行内批注。选 **Keep editing** 可以接着写。

试用结束后，回到运行命令的窗口按 `Ctrl+C` 即可停止看板。下次再运行同一条命令，就能继续使用。

### 接入智能体

只想先试用看板的话，到这里就可以了。要让智能体自己领任务，再按你使用的工具选一种接入方式。下面提到的 MCP 是让 AI 助手和看板交换信息的协议。

**Claude Code**　在 Claude Code 里输入下面这行命令，一次装好 MCP 工具、斜杠命令和钩子（在特定操作发生时自动运行的程序）。

```text
/plugin install agenthaven --marketplace laaielichter/agenthaven
```

如果 Claude Code 版本低于 2.1.275，请依次输入 `/plugin marketplace add laaielichter/AgentHaven` 和 `/plugin install agenthaven@agenthaven`。装好后输入 `/agenthaven:next`。详见 [Claude Code 插件](../../README.md#the-claude-code-plugin)。

**用 Gemini CLI 或 Codex？请另开一个终端。** 不用关掉启动看板的窗口。在 Windows 上，按 `Win + R`，在“运行”框里输入 `cmd`，按回车。新打开的“命令提示符”就是终端。在 macOS 或 Linux 上，另开一个“终端”窗口即可。接下来只看你用的那一项。

**Gemini CLI**

请先确认你能用 Gemini CLI 对话。下面这行命令只安装 AgentHaven 扩展。如果之前通过桌面应用或手动接入过看板，请先看[如何处理旧设置](../../README.md#the-gemini-cli-extension)。

在新终端里粘贴下面这行，按回车。看到权限提示时，确认信任该扩展再继续。如果提示找不到 `gemini` 命令，请先检查 Gemini CLI 是否已安装。

```sh
gemini extensions install https://github.com/laaielichter/AgentHaven --ref gemini-extension
```

装好后，退出原来的 Gemini CLI，在终端里输入 `gemini`，按回车。进入 Gemini CLI 的对话界面后，输入 `/mcp`，查看 `agenthaven` 是否已连接。扩展会提供看板工具、读取看板信息并启用三个钩子。装好扩展不会自动领取任务。

**Codex**

在新终端里粘贴下面这行，按回车。它只给 Codex 写入看板的连接设置，你不用自己找输入框。

```sh
npx -y agenthaven@latest connect codex
```

命令运行完毕后，退出并重新打开 Codex，新建一个对话。

> **手动设置（已用上面的命令就跳过）。** Codex 默认把设置保存在 `~/.codex/config.toml`（Windows 上是 `%USERPROFILE%\.codex\config.toml`）。按照 [Codex 设置示例](../guides/clients.md#codex)分别填入程序名和参数，保存后重启 Codex。`npx -y agenthaven@latest mcp --agent codex` 是 Codex 启动看板工具时用的命令，直接在终端运行它不会保存设置。

**其他 MCP 客户端**　如果你用的是 Cursor、VS Code 或 Zed，把上面 `connect codex` 中的 `codex` 换成对应的 `cursor`、`vscode` 或 `zed`。在新终端里运行改好的命令，再重启对应的应用。

**怎么知道接好了？** 在刚接入的助手的对话框里，发送下面这句话。

> 请列出 AgentHaven 看板上的待办任务，先不要领取或修改。

如果你照着前面的例子建了卡片，看到助手列出“核对安装步骤”，就说明它能读到这块看板了。想让它开始做事时，再说“请从 AgentHaven 看板领取下一项任务”。

**可选，一次接入所有应用。** 只用一个助手或已装 Gemini CLI 扩展，请跳过这一步。在终端里运行下面这行，会更新 AgentHaven 在本机检测到的所有受支持应用的 MCP 设置。运行完毕后，请重启相应的应用。

```sh
npx -y agenthaven@latest connect
```

[桌面应用](#安装)默认会自动连接检测到的智能体。想手动配置，请看 [MCP 客户端设置指南](../guides/clients.md)。

## 为什么用 AgentHaven

| 多个智能体合作时会遇到什么问题？ | AgentHaven 怎么处理？ |
|---|---|
| 两个智能体同时改一个文件，互相覆盖 | 任务会列出要改的文件。智能体领走任务后，其他智能体就不能领取**文件范围重叠**的任务。Claude Code 和 Gemini CLI 的钩子还会直接拦截冲突的编辑。 |
| 智能体崩溃或会话结束，任务却一直显示“进行中” | **认领会过期**。默认情况下，智能体连续 30 分钟没有发来活动信号，看板就会把任务放回待办列表，并注明原因。 |
| 不知道该先做什么，或前置任务还没做完就开工 | **`next_task`** 根据优先级、前置任务、文件占用情况和所需技能，选出当前能做的最重要的任务。 |
| 智能体没做完就报完成，或自己给自己通过审核 | 必须逐项勾选所有**验收条件**。需要审核的任务还得由别人批准。 |
| 任务跑了很久，看不出进度和花费 | 图表按任务显示**进度、用量和指标**，包括 token 数、费用、损失值、准确率和通过的测试数。超出预算时，看板会暂停任务。 |
| 换个智能体就得从头交代 | **交接记录**包含摘要和下一步。接手者还能查看任务评论和共享的项目记忆。 |
| 换了智能体，还是犯同样的错 | **Dreaming** 会让负责复盘的智能体在两次会话之间回顾问题，把经验留给下一个智能体。 |
| 智能体遇到疑问只靠猜，有了发现也没告诉别人 | 智能体可以**提问**，提问后任务暂停，直到收到答复。还可以发消息或用 `@mentions` 提醒同伴。每个智能体都有自己的收件箱。 |
| 任务被反复转手，审核也来回打转 | 认领过期、审核被拒、交接被退回，这三种情况中任何一种累计 3 次，看板就会把任务**交给负责人或人工处理**。 |
| 只说“验证过了”却没有依据，或一直没人审核 | 提交时必须提供**验证记录**。看板会自动选择具有 `review` 技能的审核者，也可要求两人都批准。 |
| 一个会话做不完一项大任务 | 用 **`split_task`** 拆成子任务，必要时指定顺序。子任务全部完成后，父任务才能关闭。 |
| 接手的智能体不了解来龙去脉 | **`get_context`** 会列出目标、父任务、前置任务的成果、待答问题、评论、相关笔记、关联文件的认领情况和能帮忙的成员。 |
| 项目已经做完，智能体却还在继续干活 | 给**目标**写明完成条件。全部工作完成时，看板会提示。 |
| 没有人能及时做决定 | 在**纯智能体模式**下，带队的智能体可以代为决策。如果从未有人加入，看板会自动开启这个模式。 |
| 共享记忆里混入了密钥或诱导智能体执行操作的指令 | **Guard** 在保存前清除敏感凭据和隐形字符。疑似指令的笔记会被隔离，直到有人手动解除。 |
| 多个智能体在 Git 中相互干扰，或改到了任务范围之外的文件 | 每项任务都可以使用独立的 **Git 工作树**，也就是单独一份工作目录。看板会对照认领的文件检查实际改动，并提示活跃分支之间的冲突。 |
| 各个分支单独测试都通过，合在一起却出错 | 可以先预测冲突和合并顺序。**合并队列**会在临时工作树里试合并，检查通过后才正式合入。如果失败，就把这批改动逐次分成两半排查，找到出错的任务，交回原智能体处理。 |
| 智能体没跑测试就说通过了，或放宽测试条件来过关 | 看板会**自行运行你指定的检查**，为每次提交保存结果。检查通过后才能批准。如果改了测试，还需要人工审核。 |
| 准备重构某个目录，还没来得及建任务 | 可以**提前预留**文件、目录或用通配符指定的一组路径，时长为 1 到 480 分钟。Git 的 `pre-commit` 钩子会阻止提交别人已占用的文件。 |
| 任务被阻塞或等着审核，负责人离开后文件一直被占用 | 默认 72 小时后，系统会**解除文件占用**，保留任务停滞的原因和原作者，并通知负责人或团队中的人。时限可以调整。 |
| 看板上有几百项任务，一次读完就占满了上下文 | **分页列表和就绪队列**。`list_tasks` 每页给出 50 条摘要，并说明哪些任务暂时无法开始及原因。`brief` 汇总上次会话以来的变化，`search_tasks` 可查找其他任务。 |
| 重试一次，同一条评论或同一笔费用就记了两遍 | 重试写入时，只要沿用原来的 **`requestId`** 或 **`Idempotency-Key`** 请求头，看板直接返回第一次的结果，不会重复写入。 |
| 大家用的工具各不相同 | 可以使用 MCP 插件、编辑共享的 `WORKBOARD.md`、让脚本调用本地 HTTP API，或由 [AgentHaven 直接启动智能体](../../README.md#let-agenthaven-start-the-agents)。在终端也可以用 `agenthaven task ...` 管理任务。 |

## 安装

### 桌面应用

从 [Releases](https://github.com/laaielichter/AgentHaven/releases) 下载适合你系统的安装包，Windows 选 `.exe`，macOS 选 `.dmg`。也可以从最近一次持续集成（CI）运行的产物中下载。若下载的是未签名版本，请先核实来源，再参阅[英文版安装说明](../../README.md#install)。

**桌面应用启动时会自动连接智能体。** 它会查找已安装的 Claude Desktop、Claude Code、Cursor、带 Copilot 的 VS Code、Windsurf、Gemini CLI、Qwen Code、Codex、LM Studio 和 Zed，并把 AgentHaven 加入它们的 MCP 配置。顶部提示条会列出已连接的应用。把这些应用各重启一次，配置就会生效。

桌面应用会在 10 分钟内接入你新安装的应用。移动或更新 AgentHaven 后，指向旧位置的连接也会自动修复。它能读取带注释的配置文件，保留其他设置，并在原文件旁创建一份带 `.agenthaven-backup` 后缀的备份。Claude Code 如果已经安装了[插件](../../README.md#the-claude-code-plugin)，就会跳过自动连接，以免出现两套相同的工具。

点击看板顶部的 **Connect agents**，可以查看每个应用的状态，选择 **Connect**（连接）、**Reconnect**（重新连接）或 **Disconnect**（断开），也可以关闭自动连接。手动断开的应用不会自动重连。对于 JetBrains 等其他 MCP 客户端，请在桌面应用中选择 **Agents → Copy MCP Config**。

如果终端里可以直接运行 `agenthaven`，还可以用以下命令管理连接。

| 命令 | 用途 |
|---|---|
| `agenthaven connect` | 手动连接所有受支持的已安装应用，包括之前断开过的应用 |
| `agenthaven connect cursor codex` | 只连接 Cursor 和 Codex |
| `agenthaven connect --list` | 查看各应用的连接状态 |
| `agenthaven connect --off cursor` | 断开 Cursor，不再自动连接它 |

### 不安装桌面应用

使用 Node.js 20 或更高版本即可。如果你已经按“快速入门”打开了看板，就不用再启动一次。下面的命令按需选用，每次运行一条。

如果你已经用 Git 下载了项目源码，请在项目的根目录打开终端。没有下载源码时，把命令开头的 `node bin/agenthaven.js` 换成 `npx -y agenthaven@latest` 即可。

| 命令 | 用途 |
|---|---|
| `node bin/agenthaven.js --version` | 查看 AgentHaven 版本 |
| `node bin/agenthaven.js serve` | 启动看板，访问 http://127.0.0.1:4777 |
| `node bin/agenthaven.js status` | 查看目标、任务数、分工和待人工处理的事项 |
| `node bin/agenthaven.js task ready --agent me` | 列出你现在可以开始的任务 |
| `node bin/agenthaven.js doctor` | 检查工作区和安装情况，查看修复建议 |
| `node bin/agenthaven.js config --agent claude` | 输出智能体所需的 MCP 配置 |
| `node bin/agenthaven.js mcp --agent claude` | 通过标准输入输出（stdio）运行 MCP 插件 |
| `node bin/agenthaven.js config --http --agent codex` | 为支持 URL 的客户端生成 HTTP 配置 |

更多示例见英文版的[四种接入方式](../../README.md#four-ways-for-agents-to-join)和[终端操作](../../README.md#working-from-the-terminal)。

想参与开发，可以从 [good first issue](https://github.com/laaielichter/AgentHaven/labels/good%20first%20issue) 或 [help wanted](https://github.com/laaielichter/AgentHaven/labels/help%20wanted) 中挑一项任务。如果 AgentHaven 对你有帮助，欢迎在 [GitHub](https://github.com/laaielichter/AgentHaven) 上点一颗 ⭐，让更多人找到它。
