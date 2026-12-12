# 科研与科学软件技能集

[English](README.md) | [简体中文](README.zh-CN.md)

这是我日常科研和科学软件开发中使用的 Codex、Claude Code 与 Antigravity skills 集合，覆盖研究选题、论文阅读与写作、绘图、科学计算和代码审查，也包含按个人习惯修改的 Ponytail。我会根据实际使用持续更新，欢迎按自己的研究需要使用和调整。

**在 Codex、Claude Code 和 Antigravity 中，插件都提供全部 31 个 skills（包括按个人习惯修改的 Ponytail 编码模式）以及写作与科学代码路由规则。**

## 让 agent 在改变任务前征得同意

假设你要求 agent 用同一批 100 个案例比较两种方法。第一种方法跑完了全部案例，第二种在 8 个案例上运行失败。只比较两种方法都成功的 92 个案例，回答的问题就变成了“两种方法都成功时，哪一种表现更好”。agent 应报告这 8 个失败案例，并在改用其余 92 个案例作比较前征得你的同意。

我建议把下面这段写成跨项目的个人指令。即使任务没有用到任何 skill，这条约定也适用。Codex 用户可将它写入 `~/.codex/AGENTS.md`，Claude Code 用户可在 `~/.claude/rules/` 下新建一个 Markdown 文件，Antigravity 用户可写入 `~/.gemini/GEMINI.md`。各工具加载个人指令的方式见官方说明。[Codex](https://developers.openai.com/codex/guides/agents-md/) · [Claude Code](https://code.claude.com/docs/en/memory#user-level-rules) · [Antigravity](https://antigravity.google/docs/rules/)

> 按我的原目标、明确指定的方法和验收标准执行。你可以拒绝。如果某项要求无法满足，请直接指出是哪一项、原因是什么，以及这会影响哪部分结果。如果替代方案会改变目标、指定方法、数据范围或验收标准，请在执行前说明差异，并取得我的明确同意。其余已授权且不受影响的工作可以继续。交付时，标明任何偏离、未完成或未验证的部分，并为关键完成声明给出可核查的依据。

- OpenAI 的 GPT-5 论文介绍了一种安全训练方法。直接完成请求可以得到奖励，请求受限时提供有用的替代方案也可以。图 2 的例子里，模型先说明自己拒绝的是哪一部分，然后才提供其他帮助。要把某次科研任务中擅自更换方法的行为归因于这种训练，还需要来自该次任务的证据。[From Hard Refusals to Safe-Completions，第 2.2 节及图 2](https://cdn.openai.com/pdf/be60c07b-6bc2-4f54-bcee-4141e1d6c69a/gpt-5-safe_completions.pdf)
- 在另一项研究中，研究者要求模型答完后逐项报告自己遵守或遗漏了哪些指令。模型披露了原回答没有提到的部分遗漏，但也可能察觉不到自己的错误。在据此下结论前，可以把模型的报告与原要求和实际记录对照，例如核对运行输出中究竟有哪些案例失败。[Training LLMs for Honesty via Confessions，第 2–3 页及图 1](https://cdn.openai.com/pdf/6216f8bc-187b-4bbb-8932-ba7c40c5553d/confessions_paper.pdf#page=2)

## 上下文成本

安装插件后，每个会话在使用任何 skill 之前就占用约 7k tokens。其中约 4k 是 31 个 skills 的名称和描述，各宿主都会把它们留在上下文中用于选择 skill，见 [Claude Code](https://code.claude.com/docs/en/skills) 和 [Codex](https://learn.chatgpt.com/docs/build-skills) 的 skill 文档。约 3k 是写作与科学代码的路由说明。在 Codex 和 Claude Code 中由启动 hook 提供，每个 subagent 也会收到一份，在 Antigravity 中由插件的 `rules/AGENTS.md` 提供。skill 的完整说明只在使用时加载，之后一直留在对话中。[技能一览](#技能一览)表格中 skill 名称后的数字是该 skill 每次使用时默认加载的 tokens，包括它的 `SKILL.md` 和默认读取的 reference 文件。只在部分任务中用到的 reference 文件会在此基础上增加。这些数字是 2026 年 10 月在 Claude Opus 5.5 上实测的 token 数，这些文件约每 3.2 个英文字符一个 token，少于 Anthropic 在[术语表](https://platform.claude.com/docs/en/about-claude/glossary)中给 Claude 4.7 之前模型的 3.5 个。此后修改过的文件，其数字按字符数变化从实测值换算。Claude Code 读取文件时给每行加行号，每行约多 2 个 token。根据 2026 年 10 月 Codex 使用记录的测量，写作 skill 的文件在 Codex 中约少用三分之一的 tokens。

有几个 skill 的成本明显高于其他 skill：

- `research-writing-style` 每次读取约 21k tokens。写作路由会把有其他人阅读的文档（例如论文、审稿报告、文档、README 和信件）以及为这类文档起草的文字交给这个 skill 起草、修改和审阅，所以产出这类文字的 skill 也会带上这部分成本。局部润色（在一段正文、一条图注或信件的一处之内修语法、措辞或表达）走一条较短的路线，约 7k。你自己看的笔记和报告、写给 agent 的文字，以及 commit 和 pull request 不走这条路线。代码注释和内部 docstring 使用一份不到 1k tokens 的独立 reference。会渲染成公开 API reference 的注释或 docstring 使用另一份不到 1k tokens 的 reference。两者各有简短的局部检查，都不加载完整写作流程。
- `simplify-codebase` 连同它加载的 Ponytail skill 约占 8k，`quantum-computing-review` 约占 6k，`lead-multi-agent-project`、`write-implementation-job-prompts`、`scientific-computing-correctness` 和 `scientific-library-review` 各约占 5k。其中几个在做特定检查时还会读取更多 reference 文件。仅 `quantum-computing-review` 的审稿手册就有约 23k tokens，该 skill 只读审稿需要的章节。Code review、scientific computing 和 implementation handoff 类 skills 在实现、优化或判断设计时还会加载 Ponytail（约 5k）。`lead-multi-agent-project` 为派发的实现任务写 brief 时还会加载 `write-implementation-job-prompts`（约 5k），各阶段的 reference 文件在整个项目中合计再加约 19k。

有些流程还会增加额外成本。每个 subagent 都会各自读取一份说明和材料，所以 `research-writing-style` 为篇幅较大的文档启动的独立 reviewer 会再加载一次这个 skill，`deep-code-review` 在实质性审查中可能会启动多个并行查找问题的 agent。

`lead-multi-agent-project` 由主脑通过规划、派发、协调、整合、验收和交付来实施计划。默认情况下，主脑还兼任与自身模型相同的 worker，除非用户把该工作指定给单独的会话。其他产出交给所选的 worker。每个 worker 或 reviewer 都由一个会话亲自完成工作。额外启动 subagent 需要具体理由，例如现有会话无法提供的专长或独立性，或收益足以抵偿协调成本的大块并行工作。

每个 worker 在项目的阶段门槛内负责范围内的完整结果，包括相关调用方、测试、文字和生成输出的常规更新。Checkpoint 用于报告进度。依赖、必要的 review、前提变化、范围或权限问题、资源限制可能阻碍部分工作。Owner 报告阻碍，并继续未受影响的已授权工作。

开场计划逐条列出实际会话的角色、模型、推理级别、工作、worker/reviewer 配对和启动条件。默认每个 worker 对应一位独立 reviewer，主脑兼任的 worker 也一样。会话在需要时启动，遵循用户指定的分工和并发上限。Review 在固定 revision 上进行，对应 worker 暂停修改送审范围。跨 worker 接口和整合后的 workflow 也明确分配给现有 reviewers。相关修正由原 reviewer 跟到验收。如果原 reviewer 参与了待审成果的制作、本次判断需要独立于先前结论，或用户、项目、宿主有明确要求，就换一位 reviewer。

计划的最后一条说明项目服务谁、它最基本的逻辑，以及对这些用户来说什么算缺陷。worker 和 reviewer 都遵循这一审查基准，主脑从项目记忆中取它，只有记忆里完全没有时才询问用户。延后处理反馈或中断当前工作时，在原任务记录里留一行，让接手的 AI 知道何时处理反馈，或从哪里继续。只有用户明确要求时才为这些记录加载写作 skill。

`quantum-research-radar` 每次运行都会把最多五条检索路线的结果放进上下文。

如果只需要其中一部分，可以 clone 本仓库，让 agent 删除你不用的 skills，并按你的工作需要精简或拆分大的 skills，例如把很少用到的部分移到按需加载的 references 中。有些 skill 依赖其他 skill。写作 hook 指向 `research-writing-style` 和 `work-email`，多个代码类 skills 会加载 `ponytail` 并读取 `scientific-computing-correctness` 中的 reference 文件，`pre-submission-reviewer` 会读取 `benchmark-paper-template` 中的 checklist。除非同时修改用到它的地方，否则应保留这类 skill，删除某个 skill 后也请让 agent 检查 skill 之间的链接。然后按[安装](#安装)和[更新](#更新)中的说明从本地仓库安装。在 Codex 中也可以在 `/hooks` 里关闭写作 hook，见[停用或卸载](#停用或卸载)。

## 安装

### Codex

直接把仓库地址交给 Codex：

> 请安装 https://github.com/Firepanda415/research-and-scientific-lib-skills 中的全部技能和写作钩子。

也可以在终端中运行：

```bash
codex plugin marketplace add Firepanda415/research-and-scientific-lib-skills
codex plugin add research-skills@research-skills
```

需要支持插件市场的 Codex，以及已安装并加入 PATH 的 Node.js（写作钩子需要）。使用附带的 Python 脚本时还需要 Python 3。

每次安装或更新后，在 Codex CLI 打开 `/hooks`，信任 research-skills 的钩子。钩子获得信任前，写作路由不会运行。然后新建会话，如果应用没有刷新，请重启应用。详情见 [Codex 钩子信任说明](https://learn.chatgpt.com/docs/hooks#review-and-trust-hooks)。如果已安装独立的 Ponytail 插件，请通过 Codex 的插件管理器移除它，以免它的钩子和重复的 Ponytail skills 与本插件同时运行。

**在 Codex 中，请把下面这段话加到 `~/.codex/AGENTS.md`，让 agent 把每个 skill 文件完整读完。** agent 用 shell 命令读取 skill 文件，而 Codex 会删去过长命令输出的中间部分，所以较长的 `SKILL.md` 到达 agent 时可能缺少一部分。这段话放在 `~/.codex/AGENTS.md` 中，是因为 Codex 在每个会话中都会加载这个文件，而写作钩子作为插件自身下达常驻指示的途径，在每次安装或更新后要等重新获得信任才会运行。

> 读取用到的每个 skill 文件时要完整读完，包括它指向的 reference 文件。给读取留足输出额度，或者按行分两段读取。输出带有截断提示时，先补读缺失的行，再按文件内容执行。

### Claude Code

使用当前版本的 Claude Code，并确保 Python 3 和 Node.js 已加入 `PATH`。在本地仓库根目录运行：

```bash
python3 scripts/install-claude.py
```

脚本在 `~/.local/share/research-skills/claude-marketplace/` 创建 local marketplace，并通过 Claude CLI 将 `research-skills@research-skills` 安装到 user scope。安装内容包括全部 31 个 skills、配套文件和写作 hook。如果 `PATH` 中的 `claude` 不存在、无法运行，或不是你正在使用的 Claude Code，可用 `--claude-bin /path/to/claude` 指定当前 executable（macOS 上脚本也会自动查找 Claude 桌面端内置的 CLI）。脚本会打印实际使用的 executable。Local marketplace 的加载方式见 [Claude Code marketplace guide](https://code.claude.com/docs/en/plugin-marketplaces)。

修改源文件后，重新运行该脚本并新建 Claude Code session。已在运行的 session 和 workflow 会继续使用旧副本，直到结束。在新 session 中可按名称调用 skill，例如 `/research-skills:scientific-library-review`。如果 Claude Code 中也装有独立的 Ponytail 插件，请卸载它，以免它的钩子和重复的 skills 与本插件同时运行。

确认安装成功后，删除 `~/.claude/skills/` 中同名的手动副本，防止重复加载。备份应放在该目录之外，并保留其他 skills。迁移后新建 Claude Code session。

### Antigravity

安装好 Python 3 和 Node.js 后，在本地仓库根目录运行：

```bash
python3 scripts/install-antigravity.py
```

脚本会在 `~/.gemini/config/plugins/research-skills/` 生成原生 Antigravity 插件包，包含 `plugin.json`、全部 31 个 skills，以及根据写作与科学代码路由脚本自动填入绝对路径的常驻规则 `rules/AGENTS.md`。安装后从下一轮对话起自动生效，无需重启应用，也可以随时在 Customizations 面板一键启停整个插件包。

## 技能一览

可以在 Codex 或 Claude Code 中选择指定 skill，也可以让 agent 根据任务自动选择。Ponytail 适用于 implementation、debugging、refactoring，以及代码、API 和 tests 的只读简化与退役判断。`simplify-codebase` 在 survey 和实际修改中加载它，包括清理测试目录里的低价值测试和只为测试存在的生产代码。Code review、scientific computing 和 implementation handoff skills 在涉及各自说明的设计取舍时也会加载它。相关 correctness 或 review skill 主导，Ponytail 在其要求范围内工作，不另开一次 audit。普通代码事实解释和仅涉及 prose 的任务不触发它。

可以在对话中指定级别（`lite`、`full` 或 `ultra`），例如在 Codex 中输入 `$ponytail lite`，或在 Claude Code 中输入 `/research-skills:ponytail lite`，该级别持续到你指定其他级别或关闭 Ponytail 为止。未指定级别时使用 `full`。说 `stop ponytail` 或 `normal mode`，或使用 `$ponytail off`，可关闭 Ponytail，直到你在本次对话中再次要求使用。再次开启时使用 `full`，除非你指定其他级别。其他 skills 也遵守这一 off 状态。`ponytail-help` 列出两个 host 上的调用方式。

凡是有其他人阅读的文档，写作钩子都要求 Codex 或 Claude Code 在起草、编辑这类文档或审阅其行文前读取并应用 `research-writing-style` 和其中的 durable-prose reference。例如论文和给审稿人的回复、审稿报告、文档、README、信件、幻灯片、网页正文和示例 notebook，以及为这类文档起草的文字（包括聊天中给出的可直接粘贴文本），不分语言。对这类文档只改一句话也算在内。只有你自己看的文字不在路由范围内，例如笔记、内部报告、研究日志、简报和聊天回答。写给 agent 的文字也不在范围内，例如 skills、prompt、交接说明和项目 memory。代码注释和内部 docstring 只使用简短的[代码注释 reference](plugins/research-skills/skills/research-writing-style/references/code-comments.md)。会渲染成公开 API reference 的注释或 docstring 只使用 [API docstrings](plugins/research-skills/skills/research-writing-style/references/api-docstrings.md)。两份 reference 各有局部检查，这些任务不加载完整写作流程。Commit message 和 pull request 描述不在路由范围内。需要对范围外的文字使用写作规范时，可以点名要求 `research-writing-style`。读者不明确时，agent 把文字当作你自己看的，除非文档类型或去向表明有其他读者。把内部材料整理成给其他人看的文档时，由负责整理的 agent 在那一步应用写作规范。由你提供内容的简短工作邮件和消息（包括只改语法）改用轻量的 `work-email` skill，由它自己的最终检查代替完整的 review。对任何交付物（包括代码和分析），钩子要求 agent 先推断提出要求的人的意图，以及交付物的读者或用户想从中得到什么。agent 按提出要求的人想要的范围工作，由这些读者或用户的需要决定调研、写入和实现哪些内容。参考论文、原型或他人代码中的方法或设计时，agent 先从来源本身弄清作者当初为了什么、在什么约束下做的，再按当前工作的目的判断它是否合适，目的不同就改造。保留、修改或舍弃其中影响结果的部分，都要有与当前目的相关的理由。需要满足后就停止收集材料。证据标准决定每条写入的说法核实到什么程度，但不扩大搜索范围。交给其他 agent 的任务说明要写明读者、要回答的问题或要完成的任务，以及停止条件。规则的参考来源见 [14](#credit-14)。对于此前的尝试没有达到的研究目标，这一部分还要求 agent 先说明目标成立需要满足什么条件、由哪个 quantity 决定，再按对这个 quantity 的影响来安排读什么、跑什么、报告什么的先后。这一句的参考来源见 [23](#credit-23)。钩子的另一部分负责科学代码的编辑。如果一次编辑可能改变科学或数值代码的计算结果、拒绝条件或成本，或者改变其测试中的数值断言，agent 要在编辑之前调用 `scientific-computing-correctness`，即使 brief 或计划只是提到它，并在每次改变行为的提交之前运行该 skill 的 review。只涉及注释或文档的编辑，以及普通应用代码，不在这条路由之内。做这类编辑的会话要读该 skill，实施工作还要读它所用的 Ponytail skill。钩子还要求文档、项目记忆、指令、代码注释和测试描述当前状态。删除某项或结束临时安排时，本次工作获准修改的文件中只因它而存在的规则、引用和测试一并删除。仍服务于兼容路径或迁移的引用保留。历史记录放在版本控制、带日期的记录、决策记录，以及用户需要操作时的变更记录或迁移说明中，例如下文的升级说明。其他地方如果要写关于已删除项的说明或禁令，必须写明该项为什么不能恢复。断言它不存在的测试，则需要有要求它不存在的合约或用户的明确要求。规则的参考来源见 [12](#credit-12)。此外，钩子要求 agent 把给你的每一份汇报、进度说明、提问和批准请求，以及为你保存的每一份笔记，都写得只凭这段文字就能看懂，因为你可能隔了几小时或几天才回到这个会话。这样的消息先给出结论或需要你做的决定。提到某个 job、finding、session 或 commit 时，先说明它是什么或做什么，再把标签、编号或 hash 放在括号里，并写出结论所依据的每一步。提问时写明当前情况、每个选项会改变什么、代价是什么，并给出建议，让你不必重读会话就能回答。规则的参考来源见 [23](#credit-23)。钩子最后一部分规定，用户针对当前任务给出的明确指令，以及用户写在自己指令文件中的明确要求，都优先于本插件的指导，包括写作路由。记录或保护外部义务的规则（如期刊或会议的保密政策、许可证条款）仍然适用。本插件的某条规则让 agent 暂停、请求批准、留下未完成的工作或偏离用户的要求时，agent 先说明这一结果，再指出规则的出处并引用这条规则。这一部分的来源见 [13](#credit-13)。路由会在会话启动、压缩后和子代理启动时注入。在 Codex 中，每次安装或更新后都要打开 `/hooks` 并信任 research-skills 的钩子，获得信任前写作路由不会运行。钩子提供的是指令，不能机械保证它们得到遵守。

写作指导以读者能否理解、判断或行动来衡量清晰度。操作说明交代前提、动作和预期结果，解释性文字连接概念、原因和后果，代码注释补充维护者难以直接从代码获得的信息，论文用连贯的文字展开科学论证。图、交互页面和视频则按它们能帮助解释的关系及任务工作量选用。参考来源见 [19](#credit-19)。

同一 skill 分为两个阶段。生成和编辑阶段在写作时落实句子结构与用词要求，完整成稿随后必须经过[对抗性审阅](plugins/research-skills/skills/research-writing-style/references/prose-review.md)才能交付。审阅重点检查全文结构、段落功能、上下文和推理。先确认提取材料的来源与文档角色，再结合上下文核对证据、读者理解障碍，以及混入正文的对话和 prompt。用户要求“不要讨论 X”，不能变成对写作对象缺乏依据的断言。只要求 review 时，直接检查现有文字并报告有依据的问题，不自动重写。检测器标签本身不要求修改。用户明确要求按检测结果改写时，启用可选的[检测实验流程](plugins/research-skills/skills/research-writing-style/references/detector-evaluation.md)，每批改写都对照改写前的原文核对含义，记录实测对比，某一轮不再降低整篇分数时就停止换说法。普通写作不要求检测。复测中关于选择依据、能力与操作的联系、限定归属及上下文衔接的写作经验，已纳入默认生成和审阅规则。[来源采纳审计](plugins/research-skills/skills/research-writing-style/references/source-integration-audit.zh-CN.md)记录完整覆盖范围、限定采用及未采用的建议。

该 skill 默认的写作风格是正文不用分号、破折号或连接独立分句的冒号，除已成型的技术术语外也不用 `retain`、`honest` 及其变形。冒号可以引出句中已经预告的并列分解，每节至多一次。用户的明确要求或文字去向的格式规定（如期刊格式指南）优先于这些默认规则。交付前，该 skill 的最终检查会扫描新写的正文中有没有分号、破折号和这几个词，并按上述规则核对正文中的每个冒号，还列出每份交付物都要通过的其他检查，例如 prompt 泄漏、含义、术语、引用和变更记录。

另有几个 skill 在完成工作后单独做一次简短的 review，包括代码方面的 `scientific-computing-correctness` 和 `ponytail`、notebook 方面的 `library-example-notebooks`、渲染后插图的 `figure-designer`、比较实验的 `stress-test-baselines`、文献综述的 `upgrade-research-inputs`、研究方向建议的 `develop-research-ideas`、研究日志的 `write-research-log`、项目记录的 `maintain-project-memory`、多 agent 项目的 `lead-multi-agent-project`（计划、brief 和分诊），以及短邮件的 `work-email`。每个 review 核对的是该 skill 生成阶段已经规定的条目，主要挑选生成时容易漏掉、又能在成品上核对的项目，例如每个新公式旁的推导、说某个量是精确的或不存在时所依据的语境，以及把尚未运行的比较标为计划。Review 只核对列出的条目，不重复先前的验证，除任务本身要求的检查外也不增加运行。这一设计的参考来源见 [15](#credit-15)。

skill 名称后的数字是该 skill 每次使用时默认加载的 tokens，见[上下文成本](#上下文成本)。产出供其他人阅读的文档的 skill 还会加载 `research-writing-style`。

| 技能（每次使用的 tokens） | 用途 | Credits |
|---|---|---|
| [develop-research-ideas](plugins/research-skills/skills/develop-research-ideas/SKILL.md) (~3k) | 探索研究方向，评估研究方案，寻找可以借鉴的跨领域方法，判断一个结果值不值得继续做或写成论文，并在此前的尝试没有达到目标时找出目标在什么条件下可以达到。 | [1](#credit-1), [15](#credit-15), [18](#credit-18), [23](#credit-23) |
| [rethink-design](plugins/research-skills/skills/rethink-design/SKILL.md) (<1k) | 从预期目标重新考虑研究方向或系统设计，区分必须满足的要求和可替换的实现选择。 | [2](#credit-2) |
| [upgrade-research-inputs](plugins/research-skills/skills/upgrade-research-inputs/SKILL.md) (~2k) | 查找相关论文和一手资料，核对创新点与有争议的论断。 | [11](#credit-11), [15](#credit-15), [23](#credit-23) |
| [stress-test-baselines](plugins/research-skills/skills/stress-test-baselines/SKILL.md) (~2k) | 设计公平的基线比较、消融实验和稳健性检查。 | [15](#credit-15), [23](#credit-23) |
| [write-research-log](plugins/research-skills/skills/write-research-log/SKILL.md) (~1k) | 记录研究进展、实验观察、假设与预测。 | [15](#credit-15) |
| [research-watchdog-protocol](plugins/research-skills/skills/research-watchdog-protocol/SKILL.md) (~1k) | 跟进长时间运行的任务，并在新会话中接续进行中的研究。 | — |
| [maintain-project-memory](plugins/research-skills/skills/maintain-project-memory/SKILL.md) (~4k) | 整理 project memory，保留 decision rationale、可复用经验与 evidence 范围，支持后续 session 接续工作。 | [6](#credit-6), [7](#credit-7), [12](#credit-12), [15](#credit-15), [22](#credit-22) |
| [quantum-research-radar](plugins/research-skills/skills/quantum-research-radar/SKILL.md) (~4k) | 生成中文量子研究简报和针对某一主题的近期工作扫描，关注量子计算与人工智能等相关方向。 | — |
| [physics-from-math-explainer](plugins/research-skills/skills/physics-from-math-explainer/SKILL.md) (~2k) | 从数学出发解释物理，补充物理直觉，讲清符号和约定。 | — |
| [explain-method-differences](plugins/research-skills/skills/explain-method-differences/SKILL.md) (<1k) | 对照两种方法在同一步骤中的不同操作，区分实验观察到的结果与数学上能保证的结论。 | — |
| [tech-paper-template](plugins/research-skills/skills/tech-paper-template/SKILL.md) (~1k) | 组织技术论文的论点、引言和章节结构。 | [1](#credit-1) |
| [benchmark-paper-template](plugins/research-skills/skills/benchmark-paper-template/SKILL.md) (~1k) | 规划或评估自己的基准测试论文，包括评估缺口、构建、测量设计和结论，不限领域。 | [1](#credit-1) |
| [research-writing-style](plugins/research-skills/skills/research-writing-style/SKILL.md) (~21k) | 起草、编辑和对抗性审阅有其他人阅读的文档（包括科学软件库的指南和 API reference），交付前强制 review，局部润色走较短的路线（~7k），也支持只审不改。 | [3](#credit-3), [8](#credit-8), [9](#credit-9), [10](#credit-10), [12](#credit-12), [15](#credit-15), [17](#credit-17), [19](#credit-19), [22](#credit-22) |
| [work-email](plugins/research-skills/skills/work-email/SKILL.md) (<1k) | 修改简短工作邮件或消息的语法，或按你给的要点起草，保持事实、请求和语气不变。 | — |
| [figure-designer](plugins/research-skills/skills/figure-designer/SKILL.md) (~1k) | 设计论文插图、方法示意图和可复现的数据图表。 | [1](#credit-1), [15](#credit-15), [23](#credit-23) |
| [pre-submission-reviewer](plugins/research-skills/skills/pre-submission-reviewer/SKILL.md) (~3k) | 投稿或返修前检查论文的科学主张、证据、写作、LaTeX 排版、图表以及审稿回复。 | [1](#credit-1) |
| [journal-cover-letter](plugins/research-skills/skills/journal-cover-letter/SKILL.md) (~3k) | 起草和修改期刊投稿附信。 | — |
| [quantum-computing-review](plugins/research-skills/skills/quantum-computing-review/SKILL.md) (~6k) | 为他人的技术论文撰写或核查审稿意见，不限领域，遵守期刊规则与保密要求，并对量子计算与量子技术论文增加专项检查。 | — |
| [scientific-computing-correctness](plugins/research-skills/skills/scientific-computing-correctness/SKILL.md) (~5k) | 实现、调试、优化和独立验证科学计算，关注计算精度与资源开销。 | [15](#credit-15), [18](#credit-18), [21](#credit-21) |
| [scientific-library-review](plugins/research-skills/skills/scientific-library-review/SKILL.md) (~5k) | 审查科学软件库的数学含义、使用流程、执行行为与资源开销。 | [7](#credit-7), [21](#credit-21) |
| [library-example-notebooks](plugins/research-skills/skills/library-example-notebooks/SKILL.md) (~3k) | 编写或审阅科学软件库的示例 notebook 和教程，让读者在第一屏看到计算结果，以及如何换成自己的问题。 | [15](#credit-15) |
| [deep-code-review](plugins/research-skills/skills/deep-code-review/SKILL.md) (~4k) | 审查代码的领域正确性、工程实现、测试与资源开销。科学软件库使用 `scientific-library-review`。 | [12](#credit-12), [16](#credit-16) |
| [simplify-codebase](plugins/research-skills/skills/simplify-codebase/SKILL.md) (~8k) | 找出并移除代码中的多余复杂性，保护既有行为与必要的验证证据，也清理低价值测试和只为测试存在的生产代码。 | [4](#credit-4), [12](#credit-12), [16](#credit-16), [20](#credit-20) |
| [lead-multi-agent-project](plugins/research-skills/skills/lead-multi-agent-project/SKILL.md) (~5k) | 以主脑身份带领多 agent 项目，按所选模型分担实现或推导，安排独立审查与发版。 | [15](#credit-15), [22](#credit-22), [23](#credit-23) |
| [write-implementation-job-prompts](plugins/research-skills/skills/write-implementation-job-prompts/SKILL.md) (~5k) | 将需求或审查结果整理为清晰、可执行的开发任务提示词。 | [12](#credit-12), [22](#credit-22) |
| [ponytail](plugins/research-skills/skills/ponytail/SKILL.md) (~5k) | 在保证科学准确性、科学家可读性、所需行为与资源约束的前提下，简化代码。 | [5](#credit-5), [12](#credit-12), [15](#credit-15), [16](#credit-16), [20](#credit-20) |
| [ponytail-review](plugins/research-skills/skills/ponytail-review/SKILL.md) (~1k) | 审查代码变更，提出有依据的简化建议。 | [5](#credit-5) |
| [ponytail-audit](plugins/research-skills/skills/ponytail-audit/SKILL.md) (~1k) | 以精简的只读审查报告列出整个仓库中可以删除或简化的代码。 | [5](#credit-5) |
| [ponytail-debt](plugins/research-skills/skills/ponytail-debt/SKILL.md) (~1k) | 汇总代码中标记的简化取舍，以及需要重新处理这些取舍的条件。 | [5](#credit-5) |
| [ponytail-gain](plugins/research-skills/skills/ponytail-gain/SKILL.md) (<1k) | 展示 Ponytail 原项目的历史基准测试结果。 | [5](#credit-5) |
| [ponytail-help](plugins/research-skills/skills/ponytail-help/SKILL.md) (~1k) | 查看 Ponytail 的调用方式、级别、关闭和更新方法。 | [5](#credit-5) |

## 致谢与许可证

表格 Credits 中的编号对应以下来源。Adaptation 与历史启发分别注明，各部分保留适用的 license。

1. <a id="credit-1"></a>Yuyu Luo 及贡献者。[Supervisor-Skills](https://github.com/HKUSTDial/Supervisor-Skills)（2026）。**CC BY-NC-SA 4.0**。四个论文与绘图 skills，以及 `develop-research-ideas` 的 proposal-evaluation reference 在其基础上改编。这些内容要求非商业使用与 ShareAlike。
2. <a id="credit-2"></a>hylarucoder。[hai-stack 中的 Geju](https://github.com/hylarucoder/hai-stack)。为 `rethink-design` 提供历史启发。该 skill 由本项目重新编写，采用本项目的 **MIT** license。
3. <a id="credit-3"></a>Lorena A. Barba。[sciwrite](https://github.com/labarba/sciwrite)（2026），其方法也参考 Kristin Sainani 的 *Writing in the Sciences*。**CC BY 4.0**。用于 `research-writing-style` 的 copyediting reference。
4. <a id="credit-4"></a>simplify-codebase 贡献者。[simplify-codebase](https://github.com/tt-a1i/simplify-codebase)（2026）。**MIT**。改编时加入 scientific evidence 的保留要求，并明确 simplification 的范围。
5. <a id="credit-5"></a>Dietrich Gebert。[Ponytail](https://github.com/DietrichGebert/ponytail)（2026）。**MIT**。包括六个 skills 和历史基准测试报告。本版本增加 scientific accuracy 与 resource 要求。
6. <a id="credit-6"></a>Meathill。[什么样的工作流，让我觉得 Fable 也不过如此](https://meathill.com/posts/tech/my-great-ai-workflow-with-different-ai-models)（2026-09-13）。为 `maintain-project-memory` 提供思路。文章仅作为 reference，未随包分发，也不将 [7](#credit-7) 的 repository license 套用于文章。
7. <a id="credit-7"></a>Meathill。[meathill-coding-skills](https://github.com/meathill/meathill/tree/64cb92770189195c574ced31db7012ce5712f46b/skills/meathill-coding-skills)，revision `64cb927`。**MIT**。`maintain-project-memory` 借鉴 `code-maintenance` 的知识维护方法。`scientific-library-review` 的 user-workflow reference 借鉴 `website-operator-qa` 与 `product-content-audit`，并按 scientific users、现有 project owners、evidence 范围和已授权 workload 调整。

8. <a id="credit-8"></a>Siqi Chen。[Humanizer v3.0.0](https://github.com/blader/humanizer/tree/9862685f575c65a8247f90369951df1b3416e3d6)。**MIT**（2025）。其 25 个写作模式及编辑流程用于 `research-writing-style` 的 durable-prose reference。改编时保全事实、技术含义、必要的不确定性和用户要求的文体。
9. <a id="credit-9"></a>Wikipedia contributors。[Signs of AI writing，修订 1374941330](https://en.wikipedia.org/w/index.php?title=Wikipedia:Signs_of_AI_writing&oldid=1374941330)。**CC BY-SA 4.0**。durable-prose reference 和[中文采纳审计](plugins/research-skills/skills/research-writing-style/references/source-integration-audit.zh-CN.md)吸收其内容、排版、引用及草稿残留检查，按 CC BY-SA 4.0 分发。审计逐项说明限定采纳和未采纳内容的理由，不把检测线索当成通用写作禁令。

10. <a id="credit-10"></a>Joseph M. Williams 与 Joseph Bizup。*Style: Lessons in Clarity and Grace*，第 11 版，Pearson，版权年份 2014，ISBN 978-0-321-89868-5。完整阅读本书后，将其思想用于 durable-prose 中原创的句子生成指引和 prose-review 中基于上下文的读者诊断。不随包分发原书章节、练习、示例或 PDF，原书版权独立于本项目许可证。

11. <a id="credit-11"></a>Yijia Shao 等（[NAACL 2024](https://doi.org/10.18653/v1/2024.naacl-long.347)）与 Yucheng Jiang 等（[EMNLP 2024](https://doi.org/10.18653/v1/2024.emnlp-main.554)），Stanford OVAL。[STORM 与 Co-STORM](https://github.com/stanford-oval/storm)。为 `upgrade-research-inputs` 的可选迭代探究 reference 提供方法启发。该 reference 由本项目编写，采用本项目的 **MIT** license，不包含 STORM 的文字或代码。

12. <a id="credit-12"></a>现状规则的参考来源。写作钩子、`research-writing-style`、`maintain-project-memory`、`ponytail`、`deep-code-review`、`simplify-codebase` 和 `write-implementation-job-prompts` 把这条规则用于文档、项目记忆、指令、代码注释和测试。规则由本项目编写，每处文字沿用所在文件的 license，durable-prose reference 中为 **CC BY-SA 4.0**，其余为 **MIT**。不包含来源的文字。
    - Anthropic。[`claude-api` skill 的 prompt-audit reference](https://github.com/anthropics/skills/blob/53048666b05b4799081517d00e09e0a2dd688678/skills/claude-api/shared/prompt-audit.md)，revision `5304866`。它把 migration-relative phrasing 归为 fossil，并按 provenance 判断每条禁令。
    - Anthropic。[Best practices for Claude Code](https://code.claude.com/docs/en/best-practices) 与 [Give Claude context: CLAUDE.md and better prompts](https://support.claude.com/en/articles/14553240-give-claude-context-claude-md-and-better-prompts)（2026）。前者给出 CLAUDE.md 的逐行测试，后者把历史记录列为不必写入的内容。
    - OpenAI。[Using GPT-6](https://developers.openai.com/api/docs/guides/latest-model/gpt-6-astra.md)，查阅于 2026-09-25。其中约束模型自身回复的示例 prompt 要求不写“不会做什么”和“什么保持不变”。
    - Google。Google 开发者文档风格指南中的 [Timeless documentation](https://developers.google.com/style/timeless-documentation)。
    - Robert C. Martin。*Clean Code: A Handbook of Agile Software Craftsmanship*，Prentice Hall，2008，ISBN 978-0-13-235088-4，第 4 章，以及 [Avoid Inappropriate Information](https://www.informit.com/articles/article.aspx?p=1323427)（InformIT，2009）。修改历史属于版本控制。
    - Alex Eagle。[Change-Detector Tests Considered Harmful](https://testing.googleblog.com/2015/01/testing-on-toilet-change-detector-tests.html)，Google Testing Blog（2015）。
    - Daniel M. Wegner 等。[Paradoxical effects of thought suppression](https://doi.org/10.1037/0022-3514.53.1.5)，*Journal of Personality and Social Psychology* 53（1987），5–13。Louis Castricato 等。[Suppressing Pink Elephants with Direct Principle Feedback](https://arxiv.org/abs/2402.07896)（2024）。Logan Mann 等。[Don't Think of the White Bear: Ironic Negation in Transformer Models Under Cognitive Load](https://arxiv.org/abs/2511.12381)（2025）。Wegner 等发现，试图压制某个念头的人，之后报告这个念头的次数多于没有压制过的人。Mann 等在九个不超过 20B 参数的开源模型上发现，“不要提某个词”的指令在多数模型中提高了该词作为下一个 token 的概率。Castricato 等发现，要求回避某个话题的指令在开源模型上常常无效，GPT-4 则大多能遵守，他们随后训练模型遵守这类指令。两项模型研究都没有测试当前的前沿模型。

13. <a id="credit-13"></a>写作钩子中优先级规则的来源。OpenAI。[Using GPT-6](https://developers.openai.com/api/docs/guides/latest-model/gpt-6-astra.md) 中关于 instruction following 的部分，查阅于 2026-09-25。其中的示例 prompt 让用户指令优先于 skill 的指导，并要求模型指出导致暂停的 skill 指令。钩子中的文字由本项目编写，采用本项目的 **MIT** license，不包含来源的文字。

14. <a id="credit-14"></a>写作钩子中范围规则的参考来源。规则由本项目编写，采用本项目的 **MIT** license，不包含来源的文字。
    - Anthropic。[Prompting Claude Opus 5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5) 中关于书面交付物长度以及任务范围与过度验证的部分，查阅于 2026-09-25。[Prompting Claude Opus 5.5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-5) 说明这些做法对该模型仍是合理的起点。
    - OpenAI。[Using GPT-6](https://developers.openai.com/api/docs/guides/latest-model/gpt-6-astra.md) 中关于 initiative and follow-through 的部分，查阅于 2026-09-25。其中的示例 prompt 要求模型从指令和之前的对话推断用户的意图和任务范围。

15. <a id="credit-15"></a>review 阶段的参考来源。`scientific-computing-correctness`、`ponytail`、`library-example-notebooks`、`figure-designer`、`stress-test-baselines`、`upgrade-research-inputs`、`develop-research-ideas`、`write-research-log` 和 `maintain-project-memory` 中新增的 review 文字、`lead-multi-agent-project` 的检查清单，以及 `research-writing-style` 最终检查中的清单，都由本项目编写。每处文字沿用所在文件的 license，`figure-designer` 中为 **CC BY-NC-SA 4.0**，其余为 **MIT**。不包含来源的文字。
    - Anthropic。[Skill authoring best practices](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices) 中关于 workflows 与 feedback loops 的部分，查阅于 2026-09-26。草稿对照一份可核对的简短清单检查，修改到全部通过为止。
    - Anthropic。Claude Code 的 [Code Review](https://code.claude.com/docs/en/code-review) 文档，查阅于 2026-09-26。只用于 review 的规则写在 `REVIEW.md` 中，会直接交给每个查找和核实问题的 agent，因此比写在很长的 `CLAUDE.md` 里的同样规则更可靠地得到执行。`REVIEW.md` 过长则会冲淡最重要的规则。
    - Anthropic。[Prompting Claude Opus 5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5) 中关于任务范围与过度验证的部分，查阅于 2026-09-26。它建议删除要求增加验证步骤的明确指令，因为模型本身已经会验证自己的工作。这里的 review 只保留能在成品上核对的具体条目，也不增加运行。[anthropics/skills](https://github.com/anthropics/skills) 中 `pptx` skill 的 QA 部分对照列出的缺陷检查渲染结果，只复查改动过的部分。
    - OpenAI。[Custom code review rules for Codex](https://developers.openai.com/blog/custom-code-review-rules-for-codex)，查阅于 2026-09-26。文章建议先写两三条后果重大并说明安全做法的规则，机械性检查交给 CI。在其评测中，按规则 review 找回了 98% 应找出的自定义问题，基线对照为 58.3%。
    - OpenAI。[openai/skills](https://github.com/openai/skills) 中的 `playwright-interactive` skill 的 QA 清单涵盖最终回复将提出的说法。[Using GPT-6](https://developers.openai.com/api/docs/guides/latest-model/gpt-6-astra.md) 中关于 testing and verification 的部分按改动规模确定检查范围。两者均查阅于 2026-09-26。
    - `figure-designer` 借鉴 OpenAI 对交互作品的验收建议，在最终交付的图中操作控件，核对显示的数据是否与读者的选择一致。[OpenAI，*Prompting GPT-6.2 in Codex*（查阅于 2026-11-18）](https://learn.chatgpt.com/guides/prompting-gpt-6-2-astra#give-codex-a-visual-reference-and-room-to-iterate)
16. <a id="credit-16"></a>OpenClaw Foundation。OpenClaw 中的 [test-audit skill](https://github.com/openclaw/openclaw/tree/main/.agents/skills/test-audit)（2026）。**MIT**。改编为 `simplify-codebase` 的 test-surface reference，`ponytail` 中关于只为测试存在的生产代码的一句和 `deep-code-review` 中两个无法失败的测试的例子也来自它。
17. <a id="credit-17"></a>`research-writing-style` 中科学软件库文档 reference 的参考来源。这些 reference 根据作者开发科学软件库的经验为本合集编写，使用本合集的 **MIT** 许可证，不包含来源文本。细节上以下列指南为准，查阅于 2026-10-01：
    - Daniele Procida。[Diátaxis](https://diataxis.fr/)，一套技术文档框架。
    - numpydoc。NumPy docstring 的 [Style guide](https://numpydoc.readthedocs.io/en/latest/format.html)。
    - Rust Library Team。Rust API Guidelines 中的 [Documentation](https://rust-lang.github.io/api-guidelines/documentation.html) 一章。
    - Google。Google developer documentation style guide 中的 [Highlights](https://developers.google.com/style/highlights)。
18. <a id="credit-18"></a>Matthew Schwartz。[Claude-shaped science](https://www.anthropic.com/research/claude-shaped-science)，Anthropic 网站上的客座文章（2026-10-01）。它为 `develop-research-ideas` 的几条指导提供了思路，涉及跨领域结果对目标领域是否有意义、优先考虑新近才变得可能的结果、选择不必信任 agent 也能核验答案的问题，以及指出工作只停留在问题最简单的一类。它也启发了 `scientific-computing-correctness` 中长时间计算之前先寻找更好方法的建议。这些指导由本合集编写，使用本合集的 **MIT** 许可证，不包含文章原文。

19. <a id="credit-19"></a>`research-writing-style` 中关于读者理解的指导及轻量注释路由的参考来源，查阅于 2026-10-04。这些指导由本合集编写，在 `durable-prose.md` 中使用 **CC BY-SA 4.0**，在 skill 入口、写作 hook、`code-comments.md`、`api-docstrings.md`、`library-docs.md` 和 `manuscript-prose.md` 中使用 **MIT**。不包含来源文本或受控词典。
    - Andrej Karpathy。[关于清晰解释和输出形式的帖子](https://x.com/karpathy/status/2105819303471976479)，2026-10-01。它建议尝试简化技术英语、图、交互页面和讲解视频。本合集按读者的任务及需要传达的关系选择表达形式。
    - ASD。[ASD-STE100，Issue 9](https://www.asd-ste100.org/assets/files/ASD-STE100_ISSUE9.pdf)，2025-01-15，总论及第 4–6 节。指导借鉴其无歧义沟通的目的，以含义和读者理解作为判断依据，不以符合 STE 的词汇和句长限制为目标。
    - Anthropic。[Skill authoring best practices](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices) 和 [Prompting Claude Opus 5.5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-5)，以及后者推荐作为起点的 [Opus 5 指导](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5)。这些资料用于按任务加载 reference、确定范围和控制检查规模。
    - OpenAI。[Build skills](https://learn.chatgpt.com/docs/build-skills) 和 [Using GPT-6](https://developers.openai.com/api/docs/guides/latest-model) 中关于指令遵循、写作风格和验证的部分。这些资料用于明确路由、按读者需要组织文字，并按改动确定检查范围。

20. <a id="credit-20"></a>OpenCode 贡献者。[AGENTS.md](https://github.com/anomalyco/opencode/blob/097a93e511e2cd7d4fbfc12e0623b721b02f23b9/AGENTS.md) 和 [unit-tests skill](https://github.com/anomalyco/opencode/blob/097a93e511e2cd7d4fbfc12e0623b721b02f23b9/.opencode/skills/unit-tests/SKILL.md)，查阅于 2026-10-24。**MIT**，Copyright (c) 2025 opencode。改编为 Ponytail 的抽象与校验判据，以及按需读取的测试成本 reference，`simplify-codebase` 也使用这些指导。改编时把 OpenCode 的 Bun 命令、Windows 专用建议、超时和重复运行次数换成使用它的项目自己的工具和预算。

21. <a id="credit-21"></a>`scientific-computing-correctness` 中 floating-point decision reference 的来源，`scientific-library-review` 也使用这份指导。该 reference 为本合集编写，采用 **MIT** 许可证，将 construction error、evaluation error、conditioning、feasibility decision 和诊断成本联系起来。来源包括 [Goldberg 的 numerical-arithmetic tutorial](https://docs.oracle.com/cd/E19957-01/806-3568/ncg_goldberg.html)、[Higham 关于 backward error 的文章](https://nhigham.com/2020/03/25/what-is-backward-error/)、[Dawson 关于 floating-point comparison 的文章](https://randomascii.wordpress.com/2012/02/25/comparing-floating-point-numbers-2012-edition/)、[PEP 485](https://peps.python.org/pep-0485/)、Python 和 SciPy 的 API 文档，以及 AMOS 和 Arb 的原始文档。reference 在相关论述旁给出来源链接，并列出可进一步查询的 numerical resource 合集。来源查阅于 2026-10-29。

22. <a id="credit-22"></a>三条规则的来源。`lead-multi-agent-project` 在完成已授权且能让决定具体化的工作之后才请用户做决定。`research-writing-style` 的 references 把临时自造的复合标签换成它所指的对象。`maintain-project-memory` 和 `write-implementation-job-prompts` 要求人可能读到的文字保持正常空格。OpenAI。[Using GPT-6](https://developers.openai.com/api/docs/guides/latest-model/gpt-6-astra.md) 中关于 initiative and follow-through、writing style 和 subagent delegation 的部分，查阅于 2026-11-17。其中的示例 prompt 要求模型在请求批准之前先完成已授权的工作，避免自造的复合标签，并让 agent 之间的消息清晰可读。这些规则由本项目编写，在 `durable-prose.md` 中采用 **CC BY-SA 4.0**，在其余文件中采用 **MIT** license，不包含来源的文字。

23. <a id="credit-23"></a>“给用户的消息”规则、五条研究规则，以及“尝试未达到目标时”的指导的参考来源。写作钩子要求 agent 把给用户的每一份汇报、提问和批准请求写得只凭这段文字就能看懂，`lead-multi-agent-project` 把这条规则用于 job、round 和 finding 的标签。`upgrade-research-inputs` 不把多个模型或 agent 给出的相同答案当作独立验证。`stress-test-baselines` 在查看结果之前确定 instance 集合、剔除规则和 metric 定义，用方法落败的 instance 检验从获胜 instance 得出的解释，并报告排名发生反转时的参数值。`develop-research-ideas` 指出哪个假设的变化会推翻当前建议。`figure-designer` 把幻灯片和报告的标题写成数据说明了什么。对于此前的尝试没有达到的目标，`develop-research-ideas` 先说明目标成立需要满足什么条件、由哪个 quantity 决定，按对这个 quantity 的影响安排工作的先后，把沿预测方向增大的小 effect 当作线索，并且只在某个条件被证明不成立时才给出否定结论。写作钩子用一句话带上其中前两步，`upgrade-research-inputs` 用与用户问题有关的那个差异来解释结果与论文的不一致。“给用户的消息”规则和这部分指导还参考了作者自己的会话。在这些会话里，汇报用作者对不上号的标签来指代 job、session 和 commit，决定研究目标的 quantity 也要由作者自己指出。这些规则由本项目编写，在 `figure-designer` 中采用 **CC BY-NC-SA 4.0**，在其余文件中采用 **MIT** license，不包含来源的文字。
    - Paul Klay。[how to become dangerously good at research (16 golden rules)](https://x.com/PaulKlayVC/status/2130079456899252582)，X 文章（2026-12-07），查阅于 2026-12-11，同时参考了蛋黄堡的中文译文[让研究能力强到可怕：直接喂给AI的16条法则](https://x.com/Hamburgerai/status/2131293738903433657)（2026-12-10）。第 8、9、11、14、15 条是五条研究规则的参考来源。第 1、2、3、11 条是“尝试未达到目标时”的指导的参考来源，它们要求弄清研究服务于什么决定，从结果互相矛盾的地方找问题，按对结论的影响给问题排序，并写出结论发生反转的临界点。第 12、13 条是“给用户的消息”规则的参考来源，它们指出读者没有像作者那样在问题里泡过好几天，作者眼中显而易见的联系也常常没有写出来。
    - Feicai。[分享一个 Vibe Coding 的代码库哲学：日式收纳法](https://x.com/zhu185178/status/2131143295183307262)，X 文章（2026-12-10），查阅于 2026-12-11。其中的可交接性原则假设下一位维护者完全没有本次对话的上下文，是“给用户的消息”规则的参考来源。
    - Elliot Kim、Avi Garg、Kenny Peng 和 Nikhil Garg。[Correlated Errors in Large Language Models](https://arxiv.org/abs/2506.07962)，arXiv:2506.07962v1，ICML 2025。摘要报告，350 多个模型的错误之间有明显的相关性，其中较大、较准确的模型即使架构和提供方不同，错误也高度相关。

各部分的条款见 [LICENSE.md](LICENSE.md)，来源与修改说明见 [NOTICE.md](plugins/research-skills/NOTICE.md)。

## 更新

### 修改本地仓库

技能位于 `plugins/research-skills/skills/<skill-name>/`，钩子位于 `plugins/research-skills/hooks/`。修改后，在仓库根目录运行以下脚本同步更新 Codex、Claude Code 和 Antigravity：

```bash
python3 scripts/install-local.py
python3 scripts/install-claude.py
python3 scripts/install-antigravity.py
```

`install-local.py` 把当前仓库注册为 local marketplace，按内容更新插件版本，删除插件目录中 Finder 生成的 `.DS_Store` 和 Python 字节码缓存，并通过 Codex CLI 整套重新安装。以本仓库作为安装来源期间，请保留该目录。后续修改都在本仓库中进行，避免直接编辑安装后的缓存。如果 `codex` 不在 `PATH` 中，可用 `--codex-bin /path/to/codex` 指定其 CLI（macOS 上脚本也会自动查找 Codex 桌面端内置的 CLI）。每次在 Codex 重新安装后，打开 `/hooks` 信任 research-skills 的钩子，然后新建会话。钩子获得信任前，写作路由不会运行。

### 从 GitHub 更新

```bash
codex plugin marketplace upgrade research-skills
codex plugin add research-skills@research-skills
```

更新后，在 Codex CLI 打开 `/hooks`，信任 research-skills 的钩子，然后新建会话。钩子获得信任前，写作路由不会运行。

发布自己修改的版本前，可以只刷新插件版本号：

```bash
python3 scripts/install-local.py --prepare-only
```

### 从带 Ponytail 钩子的旧版本升级

旧版本在 Codex 中注册了 Ponytail 钩子，在会话启动时启用 Ponytail 并记录其级别。这些钩子已经移除。agent 现在在每次对话中自行加载 Ponytail 并记住其级别，方式见[技能一览](#技能一览)。Claude Code 安装包从未包含这些钩子，现在也会安装旧版本未包含的六个 Ponytail 技能。写作钩子的位置和注册字段没有变化，它在 Codex 中已有的信任仍然有效。更新后，可以清理 Ponytail 钩子留下的内容：

- Codex 会在 `~/.codex/config.toml` 中保留已移除钩子的信任记录，这些记录已不起作用。如需清理，删除 `[hooks.state]` 下键名以 `research-skills@research-skills:hooks/hooks.json:` 开头、以 `session_start:0:1`、`subagent_start:0:1` 或 `user_prompt_submit:0:0` 结尾的三条记录。以 `session_start:0:0` 和 `subagent_start:0:0` 结尾的两条属于写作钩子，请保留。
- 钩子把当前级别写在 `.ponytail-active` 文件中，位于插件在 Codex 中的数据目录（例如 `~/.codex/plugins/data/research-skills-research-skills/`）。如果该文件仍在，可以删除。Claude Code 的独立 Ponytail 插件把级别保存在 `~/.claude/.ponytail-active`，卸载该插件后这个文件可能仍在。该文件只在没有任何 Ponytail 安装使用时删除。
- 用 `$ponytail default` 设置的默认级别保存在 `~/.config/ponytail/config.json`。设置了 `$XDG_CONFIG_HOME` 时，该文件为 `$XDG_CONFIG_HOME/ponytail/config.json`，Windows 上为 `%APPDATA%\ponytail\config.json`。该文件只在没有其他 Ponytail 安装使用时删除。
- `PONYTAIL_DEFAULT_MODE` 和 `PONYTAIL_SUBAGENT_MATCHER` 已不再起作用，可以从环境中移除。

## 停用或卸载

### Claude Code

如需停用而不移除，运行 `claude plugin disable research-skills@research-skills`，之后可用 `claude plugin enable research-skills@research-skills` 重新启用。如需卸载，运行：

```bash
claude plugin uninstall research-skills@research-skills
claude plugin marketplace remove research-skills
```

然后删除 `~/.local/share/research-skills/claude-marketplace/`，并新建 Claude Code session。

### Codex

如需移除插件及其 marketplace 来源，运行：

```bash
codex plugin remove research-skills@research-skills
codex plugin marketplace remove research-skills
```

如果只想停用写作钩子而保留插件，在 `/hooks` 中关闭它，然后新建会话。在对话中关闭 Ponytail 的方法见[技能一览](#技能一览)。

### Antigravity

打开 Antigravity 的 **Skills & Customizations** 面板关闭 `research-skills`（或在插件详情页卸载），也可以直接删除 `~/.gemini/config/plugins/research-skills/`。

## 个人偏好

写作风格与 `quantum-research-radar` 的几部分按我的研究习惯设置。radar 的这几部分是它的[研究偏好](plugins/research-skills/skills/quantum-research-radar/references/user-research-profile.md)、[来源与检索词表](plugins/research-skills/skills/quantum-research-radar/references/source-and-query-map.md)中按研究偏好定制的检索词（Lane B）、中文[输出模板](plugins/research-skills/skills/quantum-research-radar/references/output-template.md)，以及[定时运行提示](plugins/research-skills/skills/quantum-research-radar/prompts/weekday-schedule-prompt.md)中的时区。除非用户或项目另有规定，`lead-multi-agent-project` 也按我的默认做法运行。它只通过桌面应用使用其他厂商的模型，采用自带的测试政策，单独负责推导或审查的会话，以及另一厂商应用中的会话，都在压缩六次后交接。可以在请求中指定自己的偏好，也可以修改本地仓库后重新安装。radar 需要联网检索，或由你提供论文列表和论文，两者都没有时会停下，不会凭记忆写简报。
