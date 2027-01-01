# dsh-ask-open-questions

[![](https://img.shields.io/badge/powered_by-dsh-4D6BFE?style=flat-square&logo=deepseek&logoColor=white)](https://github.com/deepseek-ai/deepseek-harness)
[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-red?style=flat-square)](./LICENSE)
![DSH >=0.4.0-rc.2 <0.5](https://img.shields.io/badge/dsh-%3E%3D0.4.0--rc.2%20%3C0.5-4D6BFE?style=flat-square)

一个 [DeepSeek Harness（DSH）](https://github.com/deepseek-ai/deepseek-harness)组合包，把自带的
`ask_user_question` 工具升级为**统一提问卡**。两大招牌升级：批次级**背景材料块**把上下文直接
渲染在卡片上——Markdown 渲染、标题由模型自拟，不用翻回模型回复拼凑"到底在问什么"，也不会与
卡片 UI 抢地方；**一等公民开放题**带原生 `placeholder` 悬浮提示，是显式的题型而不是挂在选择题
上的自由文本附属。在此之上：选择题与开放题一次调用自由混排、每题 `required` 标记、以及一条
不对应任何问题的补充说明。对官方工具是遮蔽替换而非修改——不动任何 DSH 安装文件。

English documentation: [README.md](./README.md)。

## 官方工具 vs. 本插件

| 能力 | 官方 `ask_user_question` | dsh-ask-open-questions |
| --- | --- | --- |
| 卡片形态 | 逐题翻页，一次只看一题 | 单卡全览，所有问题同屏；选择/开放题自由混排 |
| 开放题输入 | 自由文本框，占位文案固定（"输入你的答案"） | 开放题可携带 agent 自拟的 `placeholder` 悬浮提示 |
| required 语义 | 固定 UI：每题必须作答或显式跳过 | 每题 `required` 标记——留空即阻塞 agent |
| 补充说明 | — | 批次级备注，不对应任何问题，以顶层 `supplement` 字符串送达 |
| 批次背景块 | —（服务层有题级 `detail` 字段，但工具侧无法设置） | `context` 以 Markdown 渲染在卡片标题下方、第一个问题上方，可用 `context_title` 自定义标题 |
| 批次超时 | 可选 timed 模式（默认 120 秒、可逐调用覆盖；超时返回 `pending`，问题保持可答） | 始终前台等待至提交；中止回合即取消等待 |
| 官方特殊卡 | —（原生） | timed 倒计时卡、plan-review 审批卡与 Computer Use 卡片（首次使用提示、应用访问审批、系统输入审批）原样交由各自的渲染器处理 |

## 功能

- **背景材料直接呈现**：模型可传入可选的 `context` 字符串（背景信息/材料）；卡片在标题下方、
  第一个问题上方**以 Markdown 渲染**该区块——标题、列表、表格、带复制按钮的代码块——用的是
  聊天区同一套渲染器，跟随主题、文案随语言切换。可选的 `context_title` 为区块命名（如
  "待确认的改动"、"背景"），不传则用通用标签。用户在做选择的当下就看到全貌，无需翻阅对话
  拼凑上下文；区块是卡片自身的一部分，不会与卡片 UI 冲突。它不对应任何问题，也无需回答。
- **显式开放题**：开放题是一等题型，答案框内带原生、agent 自拟的 `placeholder` 悬浮提示——
  而不是附着在选择题上的自由文本附属品。
- **一张统一卡片**：同一批次内可任意混排选择题（单选/多选、可标推荐）与开放题。
- **每题元数据**：`header`（分区标题）与 `required`（留空即阻塞）对两种题型均适用。
- **补充说明**：卡片有"添加补充说明"入口；用户所写以顶层 `supplement` 字符串送达模型，
  不对应任何问题。
- **结构化结果**：每题一项、按提问顺序返回：

  ```json
  {
    "answers": [
      { "id": "deploy_env", "selected": ["Staging (Recommended)"], "answer": "", "skipped": false },
      { "id": "rollout_note", "selected": [], "answer": "please avoid Friday evening", "custom": "please avoid Friday evening", "skipped": false }
    ],
    "supplement": "the staging cluster is shared with the docs team"
  }
  ```
- **双语界面**：卡片文案跟随浏览器语言（English / 简体中文）。
- **兼容官方卡片**：客户端半区让位给专用呈现——timed 倒计时卡、plan-review 审批卡以及
  Computer Use 卡片（首次使用提示、应用访问审批、系统输入审批）保留官方本地化界面与固定选项。

## 工作原理

组合包分两半：

- **Host 半区（`index.js`）**：在每个存活 agent 自己的 context 上注册同名 `ask_user_question`
  工具（并通过 `agent/created` 覆盖未来 agent）。scoped 注册在展示、查找、执行三个通道上遮蔽
  官方全局工具，因此模型看到的只有一个工具——统一版。官方工具仍保留在底层，作为替换未能安装
  的 agent 的兜底。不修改任何 DSH 安装文件。
- **Client 半区（`client.js`）**：web 客户端插件，仅用主题 token 渲染统一卡片，把补充说明以
  保留 id `__supplement__` 追加进答案批次，并支持从消息记录重新打开已收起的卡片。Host 工具将
  该条目提升为顶层 `supplement` 字段。

工具定义通过 `guidance` 向模型说明补充说明约定；DSH 0.3.0 工具注册表只在当前 agent 作用域确实解析到
这个替换定义时才渲染该段。

## 安装

把仓库 clone 到任意位置，然后将该目录作为组合包安装进 DSH profile：

- 使用 `plugin_manager` 工具：`action: "install_bundle"`，`target` 为 clone 出来的绝对路径，
  包安装与组合包选择会自动完成。
- 或在 DSH Web 插件页指向该目录安装。

修改 `index.js` / `client.js` 后，重启 DSH 即生效（profile 以 link 方式引用目录，不做拷贝）。

> 更新组合包后，请**新开对话**让刷新后的工具定义送达模型；进行中的对话沿用其创建时的工具契约。

## 兼容性

- **支持的 DSH 范围：`>=0.4.0-rc.2 <0.5`**（通过 `engines.dsh` 声明，预发布版本参与匹配）。
  已针对当前运行的 `0.4.0-rc.2` 完成适配与检查。范围接受后续 `0.4.x` 发布与预发布；`0.3.x` 及
  更早版本与 `0.5+` 会被拒绝——本组合包依赖的 0.4.0 工具定义与客户端契约不保证在那些版本可用。
  超出范围时 DSH 会阻止激活，并提供显式版本豁免流程（`dsh plugin allow-version` 或插件管理器），
  风险自担。
- 面向 DSH 0.4.0 工具注册表构建：经 `agent.ctx.tools.register` 做 scoped-layer 遮蔽；声明
  `host: 'independent'`，使提问工具在任意执行宿主选择下都可用；把补充说明提示作为 `guidance`
  挂在工具定义上，只在替换定义生效时渲染。客户端通过动态包的
  `@deepseek-ai/dsh-client-ui-primitives/client` 入口使用共享 `MarkdownText` 组件渲染 Markdown。
- 卡片仍是 `conversation.composer` 接管：0.4.0 把宽度变量重置限制在消息列，composer 区域仍继承
  `--dsh-chat-content-width` 与 `--dsh-composer-side-clearance`，因此卡片尺寸不受影响，并继续通过
  `--dsw-*` 令牌跟随当前主题。
- 客户端半区声明了对 `@deepseek-ai/dsh-client-ui-user-questions` 与
  `@deepseek-ai/dsh-client-ui-conversation` 的注入依赖；Computer Use 审批、首次使用提示以及
  timed / auto-reject 卡片仍交给各自的专用渲染器。
- **运行时启停不持久**：装载器把补丁插入的 bundle 行（含本插件）归补丁所有，在插件页运行时
  启用/停用不再跨重启保留——下次启动以 profile 配置为准。

## 许可证

以 [MIT + NO CLAUDE License（MITNC-1.0）](./LICENSE) 源码可见发布，SPDX 标识符
`LicenseRef-MITNC-1.0`。它不是 OSI 认可的开源许可证。
