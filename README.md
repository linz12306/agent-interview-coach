# Agent Interview Coach

一个面向软件工程岗位的 AI 模拟面试与训练 Skill。

它不仅会“出题和打分”，还会区分：

- 你第一次不借助提示时真正会多少；
- 经过提示、框架或参考答案后能改进到什么程度；
- 某个薄弱点是在当场被讲明白了，还是已经能够在新题中独立解决。

项目支持前端、后端、全栈和 AI Agent 等软件工程岗位，可结合简历、项目经历和 JD 进行针对性提问，也可以在没有简历或 JD 的情况下进行通用岗位训练。

> 这个项目是一个遵循 [Agent Skills 开放标准](https://agentskills.io/specification) 的 Skill，而不是独立的网站或面试平台。根目录 `SKILL.md` 是跨平台真源；不同 Agent 可以从各自的 Skill 目录发现并使用它。

## 兼容的 Agent

当前仓库保持标准 `SKILL.md + references/ + evals/` 结构，并针对以下主流 Agent 给出安装和调用方式：

| Agent | 兼容状态 | 推荐用户级目录 | 调用方式 |
|---|---|---|---|
| OpenAI Codex | 原生支持 | `~/.agents/skills/agent-interview-coach` | `$agent-interview-coach` 或自然语言触发 |
| Claude Code | 原生支持 | `~/.claude/skills/agent-interview-coach` | `/agent-interview-coach` 或自然语言触发 |
| Gemini CLI | 原生支持 | `~/.agents/skills/agent-interview-coach` | 自然语言触发，使用 `/skills list` 检查 |
| Cursor | 原生支持 | `~/.agents/skills/agent-interview-coach` | `/agent-interview-coach` 或自然语言触发 |
| OpenCode | 原生支持 | `~/.agents/skills/agent-interview-coach` | 自然语言触发，由 `skill` 工具加载 |
| GitHub Copilot CLI | 原生支持 | `~/.agents/skills/agent-interview-coach` | `/agent-interview-coach` 或自然语言触发 |

这些平台都支持 Agent Skills 的核心结构。`agents/openai.yaml` 只是 Codex/ChatGPT 的可选 UI 元数据，其他 Agent 忽略它也不会影响核心功能。

兼容性依据（截至 2026-07-23）：[Agent Skills 规范](https://agentskills.io/specification)、[Codex Skills](https://developers.openai.com/codex/skills)、[Claude Code Skills](https://code.claude.com/docs/en/skills)、[Gemini CLI Skills](https://geminicli.com/docs/cli/skills/)、[Cursor Skills](https://cursor.com/docs/context/skills)、[OpenCode Skills](https://opencode.ai/docs/skills/)、[GitHub Copilot CLI Skills](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-skills)。

其他遵循 Agent Skills 开放标准的客户端通常也可以读取本仓库，但如果未列在上表中，请以该客户端的实际发现目录和权限机制为准。

## 为什么做这个项目

常见的 AI 模拟面试容易出现几个问题：

1. 一边提问一边提示，导致用户无法判断自己原本是否会回答；
2. 看过参考答案后的重答覆盖了第一次成绩，让训练结果显得过于乐观；
3. 评分主要依赖“整体感觉”，缺少可观察证据和稳定标准；
4. 问题与简历、项目和岗位脱节，变成随机八股题；
5. 复盘只给出“加强基础”“表达更清晰”等泛化建议，无法指导下一轮训练；
6. 旧报告和薄弱点没有进入下一次面试，训练之间彼此割裂。

Agent Interview Coach 针对这些问题设计了一套完整闭环：

```text
读取岗位与材料
    -> 选择正式模拟或边答边练
    -> 一次只问一道题
    -> 根据回答进行有限追问
    -> 冻结首次独立成绩
    -> 记录辅助和训练成绩
    -> 汇总薄弱点
    -> 复盘或换题复测
```

## 核心特点

### 1. 正式模拟和边答边练完全分开

Skill 提供两种运行协议。

| 运行方式 | 适合场景 | 面试过程中 | 面试结束后 |
|---|---|---|---|
| 正式模拟 `formal` | 检验真实面试表现 | 不提示、不评分、不点评、不展示更好的答案 | 统一公布评分与复盘 |
| 边答边练 `practice` | 学习答题方法并反复练习 | 每题反馈，可请求提示、框架、参考答案和重答 | 汇总独立表现与训练表现 |

如果用户在正式模拟中请求提示或评分，Skill 不会直接泄露答案，而是让用户选择：

- `切换训练`：保留当前独立回答，后续进入边答边练；
- `跳过`：记录本题当前表现，继续正式模拟。

### 2. 首次独立成绩不会被重答覆盖

每道题可以记录两类成绩：

- `independent_score`：第一次在无辅助状态下完成回答的成绩；
- `training_score`：收到反馈、提示、框架或参考答案后的训练成绩。

例如：

```text
第一次独立回答：4/10
看过框架后重答：8/10
```

报告会同时保留 4 分和 8 分。面试准备度仍按 4 分计算，8 分只表示训练后的改善，不会制造“已经独立掌握”的假象。

### 3. 透明记录辅助程度

Skill 区分以下辅助类型：

| 字段 | 含义 |
|---|---|
| `none` | 没有使用辅助 |
| `feedback` | 看过评分或改进建议，但没有获得额外提示、框架或参考答案 |
| `hint` | 只获得方向提示 |
| `framework` | 获得回答结构或决策清单 |
| `reference-answer` | 看过参考答案 |

每次回答还会记录：

- `attempt: initial`：首次尝试；
- `attempt: retry`：反馈或辅助后的重答。

### 4. 从真实经历连接到底层知识

有简历或项目材料时，问题优先来自：

1. 用户真实参与的项目和职责；
2. JD 与项目经历的交集；
3. 项目技术背后的基础原理；
4. 失败处理、安全、性能和验证；
5. 简历尚未证明的岗位要求；
6. 通用岗位知识。

例如，简历中出现 Redis 缓存时，不会只问“什么是 Redis”，而会沿着项目事实逐步深入：

```text
缓存了什么
    -> 为什么需要缓存
    -> 使用了什么读写策略
    -> 如何处理一致性
    -> 热点 Key 或缓存故障时怎么办
    -> 如何验证优化有效
```

### 5. 一次只问一道题

每条消息只提出一个明确的面试问题，不把“方案、取舍、异常处理、监控和优化”一次性全部塞给用户。

每个主问题最多进行两次中立追问。追问不会提前暴露标准答案，主要用于补齐关键证据，例如：

- 你个人负责了哪一部分；
- 为什么没有选择另一个方案；
- 依赖失败时系统会发生什么；
- 如何验证改动确实有效。

### 6. 基于证据的固定评分

每道题使用六个固定维度，总分 10 分：

| 评分维度 | 分值 |
|---|---:|
| 技术正确性与相关性 | 0–2 |
| 具体程度与证据 | 0–2 |
| 工程深度与取舍 | 0–2 |
| 个人贡献与责任边界 | 0–2 |
| 回答结构 | 0–1 |
| 岗位匹配度 | 0–1 |

评分以 0.5 分为步长，并要求每个子分数都能对应到用户实际说过的内容或明确缺失的证据，不允许再凭印象调整总分。

知识题、项目题、场景题和行为题分别使用不同的可观察锚点，详细规则见 [`references/scoring-rubrics.md`](references/scoring-rubrics.md)。

### 7. 薄弱点可以进入下一轮复测

Skill 会维护稳定的薄弱点 Key，并使用三种状态：

- `open`：问题仍然存在；
- `improving`：在一道新题或变体中出现独立改善；
- `mastered`：在后续两道新题或变体中独立达到完整标准。

看过提示、框架、参考答案或反馈后的原题重答，只能改善训练成绩，不能直接把薄弱点标记为掌握。

## 支持的岗位

当前内置以下岗位方向：

- 前端工程师
- 后端工程师
- AI Agent 开发工程师
- 全栈开发工程师

也可以直接提供其他岗位名称或 JD。Skill 会优先根据 JD 和用户经历进行提问，而不是强制套用内置题库。

岗位覆盖范围与项目技术映射见 [`references/role-coverage.md`](references/role-coverage.md)。

## 三种任务模式

任务模式与正式/训练协议彼此独立，可以自由组合。

| 任务模式 | 用途 |
|---|---|
| `new-interview` | 开始一轮新的面试 |
| `review` | 根据旧报告进行主动回忆、纠错和专项练习 |
| `re-interview` | 使用不同题面重新测试旧薄弱点 |

因此可以形成多种组合，例如：

- 新面试 + 正式模拟；
- 新面试 + 边答边练；
- 弱项复测 + 正式模拟；
- 弱项复测 + 边答边练。

## 工作流程

### 第一步：读取已有上下文

Skill 会先检查当前对话、附件和用户明确提供的文件，识别：

- 目标岗位或 JD；
- 简历、项目与技术经历；
- 面试目标、时间或题量；
- 以前生成的面试报告。

已经存在的信息不会重复询问。

### 第二步：确认岗位

如果岗位和 JD 都不存在，会先让用户选择岗位。用户也可以回复“跳过”，默认使用后端工程师。

### 第三步：获取面试证据

如果没有简历或项目经历，Skill 会询问一次。用户可以跳过，之后使用通用岗位知识题和假设场景题，不会因为材料不完整而无法开始。

### 第四步：确定任务模式和运行方式

Skill 会判断这是新面试、复盘还是重新面试，并确认使用正式模拟还是边答边练。

如果用户在请求中已经明确说“正式模拟”或“边答边练”，则不会重复询问。

### 第五步：确定题量

用户可以直接指定题数。只给时间时，默认换算规则如下：

| 时长 | 主问题数量 |
|---|---:|
| 15 分钟 | 3 题 |
| 30 分钟 | 5 题 |
| 45 分钟 | 8 题 |
| 未指定 | 8 题 |

### 第六步：逐题面试

问题分为四类：

- `knowledge`：概念、机制和基础原理；
- `project`：项目、架构、个人贡献、取舍与验证；
- `scenario`：系统设计、排障、异常路径与演进；
- `behavior`：协作、冲突、失败、决策与复盘。

有简历时，默认约 60% 的问题从真实项目出发；没有简历时，默认约 70% 为岗位知识题，其余为假设场景题。

### 第七步：结束与保存报告

满足以下任一条件时结束：

- 达到题量；
- 达到时间预算；
- 可用证据已经耗尽；
- 用户说“结束面试”“停止”“先到这里”等。

结束后会先在对话中给出结果，再询问是否保存 Markdown 报告。如果用户直接说“结束并生成报告”，则跳过二次确认。

## 安装

### 推荐：一份安装，多端共用

Codex、Gemini CLI、Cursor、OpenCode 和 GitHub Copilot CLI 都会读取通用的 `~/.agents/skills/` 目录。推荐先把仓库安装到这里，作为本机唯一真源。

macOS / Linux：

```bash
mkdir -p ~/.agents/skills
git clone https://github.com/linz12306/agent-interview-coach.git ~/.agents/skills/agent-interview-coach
```

Windows PowerShell：

```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\.agents\skills" | Out-Null
git clone https://github.com/linz12306/agent-interview-coach.git "$env:USERPROFILE\.agents\skills\agent-interview-coach"
```

安装完成后，重新加载 Skill 列表或重新打开 Agent 会话。

### Claude Code 适配

Claude Code 使用 `~/.claude/skills/`。为了避免复制和维护两份文件，建议让 Claude Code 的目录链接到上面的通用真源。

macOS / Linux：

```bash
mkdir -p ~/.claude/skills
ln -s ~/.agents/skills/agent-interview-coach ~/.claude/skills/agent-interview-coach
```

Windows PowerShell：

```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\.claude\skills" | Out-Null
New-Item -ItemType Junction `
  -Path "$env:USERPROFILE\.claude\skills\agent-interview-coach" `
  -Target "$env:USERPROFILE\.agents\skills\agent-interview-coach"
```

Claude Code 会跟随该链接读取同一个 `SKILL.md`，以后只需要更新 `.agents/skills` 中的仓库。

### Gemini CLI 一键安装

Gemini CLI 也支持直接从 Git 仓库安装：

```bash
gemini skills install https://github.com/linz12306/agent-interview-coach.git
```

安装后运行：

```text
/skills list
```

确认列表中出现 `agent-interview-coach`。如果已经使用通用 `.agents/skills` 方式安装，则不需要重复执行此命令。

### Cursor 从 GitHub 导入

除了通用目录安装，Cursor 还可以在侧边栏进入 `Customize -> Rules -> Add Rule -> Remote Rule (GitHub)`，然后填写本仓库 URL。

### OpenCode 专属目录

OpenCode 会直接读取通用 `.agents/skills`。如果希望与其他 Agent 完全隔离，也可以安装到：

```text
~/.config/opencode/skills/agent-interview-coach
```

### 项目级安装

如果只希望某个项目使用该 Skill，可以将仓库放到项目内：

```text
<project>/.agents/skills/agent-interview-coach/
```

这一路径可被 Codex、Gemini CLI、Cursor、OpenCode 和 GitHub Copilot CLI 发现。Copilot 还支持项目级 `.github/skills/`，但使用 `.agents/skills/` 更方便与其他 Agent 共用。Claude Code 项目级目录为：

```text
<project>/.claude/skills/agent-interview-coach/
```

仍然建议使用目录链接，让两个入口指向同一份真源。

### 手动下载

1. 下载本仓库 ZIP；
2. 解压并将目录命名为 `agent-interview-coach`；
3. 放入上表对应的用户级或项目级 Skill 目录；
4. 确保目录根部直接包含 `SKILL.md`，不要多嵌套一层同名目录。

正确结构示例：

```text
~/.agents/skills/
└── agent-interview-coach/
    ├── SKILL.md
    ├── agents/
    ├── evals/
    └── references/
```

## 快速开始

所有平台都可以直接用自然语言触发：

```text
使用 agent-interview-coach，帮我进行一场后端工程师正式模拟面试，共 5 题。
```

不同平台的显式入口有所区别：

```text
Codex:      $agent-interview-coach 帮我进行一场后端工程师正式模拟面试，共 5 题。
Claude Code: /agent-interview-coach 帮我进行一场后端工程师正式模拟面试，共 5 题。
Cursor:      /agent-interview-coach 帮我进行一场后端工程师正式模拟面试，共 5 题。
Copilot CLI: /agent-interview-coach 帮我进行一场后端工程师正式模拟面试，共 5 题。
Gemini CLI / OpenCode: 直接描述任务，由 Agent 根据 description 激活 Skill。
```

也可以提供完整材料：

```text
使用 agent-interview-coach。
请根据我上传的简历和 JD，进行一场 AI Agent 工程师边答边练。
重点考察工具调用、失败恢复和评测体系，共 6 题。
```

没有简历时也可以使用：

```text
使用 agent-interview-coach。
我没有准备简历和 JD，想练习后端工程师面试，材料跳过，边答边练。
```

根据旧报告复盘：

```text
使用 agent-interview-coach。
请读取我上一次的面试报告，先复盘前三个 open 薄弱点。
```

换题复测：

```text
使用 agent-interview-coach。
根据上一轮报告重新面试，不要重复原题，正式模拟 5 题。
```

## 边答边练示例

```text
面试官：你在项目中为什么选择使用 Redis 缓存商品信息？

用户：主要是为了提高接口速度。

面试官：当数据库中的商品信息发生变化时，你们如何避免缓存长期返回旧数据？

用户：这部分我不太清楚，先给我一个提示。

面试官：
首次独立评分：4/10

做得好：
- 识别出缓存与接口延迟之间的关系。

可以改进：
- 尚未说明缓存更新策略和一致性边界。

提示：先区分“谁负责更新缓存”以及“更新失败时允许旧数据存在多久”。
```

此时第一次回答仍然保留为独立成绩。用户根据提示进行的后续回答会记录为训练成绩。

## 报告内容

报告默认包含：

- 目标岗位、任务模式和运行协议；
- 已完成题数和追问次数；
- 首次独立总分与平均分；
- 使用过辅助的题目数量；
- 每道题的原问题、回答摘要和出题依据；
- 首次独立分、训练分和分数变化；
- 使用过的提示、框架或参考答案；
- 薄弱点状态、观察证据和针对性训练题；
- 下一轮推荐模式和训练重点。

报告默认保存到：

```text
interview-records/YYYY-MM-DD_HHMM-<role-slug>-<task-mode>.md
```

详细格式见 [`references/report-template.md`](references/report-template.md)。

## 旧报告兼容

新版可以读取旧报告中的以下状态：

| 旧状态 | 新版解释 |
|---|---|
| `independent` | 首次无辅助回答，原得分作为 `independent_score` |
| `assisted` | 仅作为训练上下文，不计入独立平均分和掌握状态 |
| `skipped` | 没有独立成绩 |

旧报告不需要手动迁移或重写。

## 项目结构

```text
agent-interview-coach/
├── README.md
├── SKILL.md
├── agents/
│   └── openai.yaml
├── evals/
│   └── evals.json
└── references/
    ├── report-template.md
    ├── role-coverage.md
    └── scoring-rubrics.md
```

各文件职责：

- `SKILL.md`：入口状态机、面试协议和核心行为约束；
- `agents/openai.yaml`：Codex/ChatGPT 使用的可选显示元数据；其他 Agent 可以安全忽略；
- `references/role-coverage.md`：岗位知识范围和项目技术映射；
- `references/scoring-rubrics.md`：固定六维评分及四类题型锚点；
- `references/report-template.md`：报告字段、归档规则和旧版兼容规则；
- `evals/evals.json`：入口、协议、辅助、重答、中途结束和旧报告兼容等行为评测。

## 验证

仓库包含 9 个行为评测场景，覆盖：

- 缺少岗位时只展示岗位菜单；
- 已提供岗位和材料时询问运行协议；
- 已明确协议时不重复询问；
- 正式模拟不泄露即时评分；
- 提示、框架和参考答案分别记录；
- 重答不覆盖首次独立分；
- 中途结束仍能形成部分报告；
- 没有简历或 JD 时仍可开始；
- 旧版报告可以进入复盘。

可以先检查评测文件是否为合法 JSON：

```bash
python -m json.tool evals/evals.json > /dev/null
```

Windows PowerShell：

```powershell
Get-Content -Raw .\evals\evals.json | ConvertFrom-Json | Out-Null
```

如果安装了 Agent Skills 官方参考工具，可以验证开放标准结构：

```bash
skills-ref validate .
```

Codex 用户也可以使用内置 `skill-creator` 的 `quick_validate.py` 验证目录结构和 frontmatter。不同平台的激活机制略有差异，发布前还应分别确认：

- Codex 能通过 `$agent-interview-coach` 找到 Skill；
- Claude Code 和 Cursor 能通过 `/agent-interview-coach` 找到 Skill；
- Gemini CLI 的 `/skills list` 能显示 Skill；
- OpenCode 的可用技能列表包含 `agent-interview-coach`。
- GitHub Copilot CLI 的 `/skills list` 能显示 Skill；安装后可用 `/skills reload` 刷新。

## 隐私与数据

- 默认只在当前对话中维护面试状态；
- 不声称拥有隐藏用户档案或自动长期记忆；
- 只有用户明确要求生成报告时，才将结果写入本地文件；
- 用户跳过报告生成后，不声称结果已经持久化；
- 简历和项目中没有出现的经历、数据、技术和个人贡献不会被补写；
- 准备公开报告前，请自行检查姓名、电话、邮箱、公司内部信息和其他敏感内容。

## 当前边界

当前版本专注于文字形式的软件工程面试，不包含：

- 实时语音识别、语音语速和停顿分析；
- 视频面试中的表情、眼神和肢体语言分析；
- 自动抓取网络面经或公司内部题库；
- 对录用结果的保证或预测；
- 默认开启的跨会话个人档案；
- 完整的简历改写、薪资谈判和求职进度管理。

AI 评分应作为训练反馈，而不是招聘结论。涉及具体公司、岗位和技术事实时，仍应结合官方资料与真实面试要求判断。

## 设计原则

1. **先回答，后教学**：先观察用户真实能力，再提供帮助；
2. **一次一题**：降低认知负担，也让追问更接近真实面试；
3. **证据优先**：所有评分和反馈必须来自可观察回答；
4. **辅助透明**：提示、框架和参考答案都会进入记录；
5. **独立与训练分离**：训练进步值得记录，但不能覆盖真实基线；
6. **新题证明掌握**：原题重答不等同于迁移能力；
7. **材料可选**：简历和 JD 能提高针对性，但不是使用门槛；
8. **显式持久化**：只有报告文件可以作为下一轮训练的可信状态。

## 参与贡献

欢迎通过 Issue 或 Pull Request 提交：

- 新岗位的覆盖范围与项目映射；
- 更清晰、可观察的评分锚点；
- 能暴露协议混用或评分失真的行为评测；
- 真实使用中出现的失败案例；
- 报告结构和训练闭环改进。

提交新的题型或评分规则时，建议同时补充对应的行为评测，说明：

1. 用户输入是什么；
2. 正确行为应该是什么；
3. 哪些输出必须出现；
4. 哪些泄题、覆盖成绩或虚构证据的行为必须禁止。

## License

当前仓库如果尚未包含 `LICENSE` 文件，则默认不自动授予复制、修改和分发许可。准备正式开源前，请补充明确的开源许可证，例如 MIT 或 Apache-2.0；添加后以仓库根目录的 `LICENSE` 文件为准。
