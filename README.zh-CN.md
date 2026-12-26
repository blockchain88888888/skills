[English](./README.md) | **简体中文**

<p>
  <a href="https://www.aihero.dev/s/skills-newsletter">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://res.cloudinary.com/total-typescript/image/upload/v1777382277/skills-repo-dark_2x.png">
      <source media="(prefers-color-scheme: light)" srcset="https://res.cloudinary.com/total-typescript/image/upload/v1777382277/skill-repo-light_2x.png">
      <img alt="Skills" src="https://res.cloudinary.com/total-typescript/image/upload/v1777382277/skill-repo-light_2x.png" width="369">
    </picture>
  </a>
</p>

# 面向真正工程师的 Skills

[![skills.sh](https://skills.sh/b/mattpocock/skills)](https://skills.sh/mattpocock/skills)

这是我每天用来做真正工程开发的智能体技能（agent skills）——不是凭感觉编程（vibe coding）。

开发真正的应用很难。GSD、BMAD 和 Spec-Kit 等方法试图通过接管整个流程来提供帮助。但在这个过程中，它们也夺走了你的控制权，让流程中的 bug 难以解决。

这些技能设计得小巧、易于调整，并且可以组合使用。它们适用于任何模型，源自我数十年的工程经验。尽管拿它们去折腾、改造，让它们成为你自己的东西。祝使用愉快。

如果你想跟进这些技能的更新，以及我今后创建的新技能，可以加入我的新闻通讯，和另外约 60,000 名开发者一起订阅：

[订阅新闻通讯](https://www.aihero.dev/s/skills-newsletter)

## 安装（30 秒完成设置）

插件会自动更新。[skills.sh](https://skills.sh/mattpocock/skills) 则会把可编辑的文件复制到你的项目中，由你手动更新。每个智能体只选一种方式，因为两种都装会让每个技能出现两次。

### 1. 获取这些技能

<details>
<summary><strong>Claude Code</strong></summary>

```bash
claude plugin install mattpocock-skills@claude-plugins-official
```

默认自动更新。

</details>

<details>
<summary><strong>Codex</strong></summary>

```bash
codex plugin marketplace add mattpocock/skills
codex plugin add mattpocock-skills@mattpocock
```

启动时自动更新。

</details>

<details>
<summary><strong>GitHub Copilot</strong>（CLI 和 VS Code）</summary>

```bash
copilot plugin marketplace add mattpocock/skills
copilot plugin install mattpocock-skills@mattpocock
```

然后，一次性地将其添加到 `~/.copilot/settings.json`：

```json
{
  "extraKnownMarketplaces": {
    "mattpocock": { "source": { "source": "github", "repo": "mattpocock/skills" }, "autoUpdate": true }
  }
}
```

在 VS Code 中，运行 **Chat: Install Plugin From Source**（聊天：从源安装插件），并输入 `https://github.com/mattpocock/skills`。它会每天更新。

</details>

<details>
<summary><strong>Gemini CLI</strong>（手动更新）</summary>

```bash
gemini skills install https://github.com/mattpocock/skills.git --path skills/engineering
gemini skills install https://github.com/mattpocock/skills.git --path skills/productivity
```

重新运行这两条命令即可更新。

</details>

<details>
<summary><strong>其他任何智能体，或可编辑文件</strong>（手动更新）</summary>

```bash
npx skills@latest add mattpocock/skills -a <agent>  # cursor, opencode, devin, windsurf, amp, pi; omit -a to choose
```

当安装程序询问要选择哪些技能时，请包含 `setup-matt-pocock-skills`。要更新，请运行 `npx skills@latest update`；要获取新技能，请重新运行 `add`。

要按某个提交时的确切版本安装单个技能，请固定安装程序版本并使用完整的 SHA：

```bash
npx skills@1.10.1 add https://github.com/mattpocock/skills/tree/<full-sha>/skills/engineering/domain-modeling --copy
```

`skills-lock.json` 会记录它来自哪个提交。

</details>

### 2. 运行 `/setup-matt-pocock-skills`

在你的智能体中，每个仓库运行一次。它会：

- 询问你想使用哪个问题追踪工具（GitHub、GitLab、本地文件，或你描述的任何其他工具）
- 询问你在分诊工单时使用哪些标签（`/triage` 会使用这些标签）
- 询问你想把我们创建的文档保存在哪里

### 3. 好了——你已经准备就绪。

## 为什么要做这些技能

我创建这些技能，是为了修复我在使用 Claude Code、Codex 和其他编程智能体时看到的常见失效模式。

### #1：智能体没有做我想要的事

> “没有人确切知道自己想要什么”
>
> David Thomas 与 Andrew Hunt，[《程序员修炼之道》（The Pragmatic Programmer）](https://www.amazon.co.uk/Pragmatic-Programmer-Anniversary-Journey-Mastery/dp/B0833F1T3V)

**问题所在**。软件开发中最常见的失效模式是目标不一致。你以为开发者知道你想要什么。然后你看到他们做出来的东西——才意识到他们根本没有理解你。

在 AI 时代也是一样。你和智能体之间存在沟通鸿沟。解决办法是**盘问式访谈（grilling session）**——让智能体就你要构建的东西向你提出详细的问题。

**解决办法**是使用：

- [`/grill-me`](./skills/productivity/grill-me/SKILL.md) —— 用于非代码场景
- [`/grill-with-docs`](./skills/engineering/grill-with-docs/SKILL.md) —— 与 [`/grill-me`](./skills/productivity/grill-me/SKILL.md) 相同，但增加了更多好东西（见下文）

这是我最受欢迎的技能。它们能帮助你与智能体对齐，然后再开始动手，并深入思考你正在做的改动。每次你想做改动时，都应该使用它们。

### #2：智能体太啰嗦了

> 借助统一语言（ubiquitous language），开发者之间的对话以及代码的表达都源自同一个领域模型。
>
> Eric Evans，[《领域驱动设计》（Domain-Driven-Design）](https://www.amazon.co.uk/Domain-Driven-Design-Tackling-Complexity-Software/dp/0321125215)

**问题所在**。在项目开始时，开发者和他们所服务的人（领域专家）通常说着不同的语言。

我和我的智能体之间也有同样的张力。智能体通常被丢进一个项目里，然后被要求自己摸索行话。于是，在本可以用 1 个词的地方，他们用了 20 个词。

**解决办法**是使用一种共享语言。这是一份帮助智能体解读项目行话的文档。

<details>
<summary>
示例
</summary>

这里有一个[术语表](https://github.com/mattpocock/course-video-manager/blob/076a5a7a182db0fe1e62971dd7a68bcadf010f1c/CONTEXT.md)示例（在那个固定提交中它仍叫 `CONTEXT.md`，那是在这些技能更改这一约定时之前），来自我的 `course-video-manager` 仓库。哪一个更容易读懂？

- **之前**：“当一节课的某一部分被做成‘真实存在’时就会出现问题（即被赋予文件系统中的一个位置）”
- **之后**：“物化级联（materialization cascade）存在问题”

这种简洁会在一次又一次的会话中带来回报。

</details>

这已经内置在 [`/grill-with-docs`](./skills/engineering/grill-with-docs/SKILL.md) 中。它是一场盘问式访谈，但能帮助你与 AI 建立共享语言，并将难以解释的决策记录在 ADR 中。

很难说清这有多强大。这可能是这个仓库里最酷的技巧。试一试，你就会明白。

> [!TIP]
> 共享语言还有许多其他好处，不只是减少啰嗦：
>
> - **变量、函数和文件的命名保持一致**，都使用共享语言
> - 因此，**智能体更容易在代码库中导航**
> - 智能体**在思考上花费的 token 也更少**，因为它可以使用更简洁的语言

### #3：代码跑不通

> “始终迈出小而审慎的步伐。反馈的速度就是你的速度上限。永远不要承担太大的任务。”
>
> David Thomas 与 Andrew Hunt，[《程序员修炼之道》（The Pragmatic Programmer）](https://www.amazon.co.uk/Pragmatic-Programmer-Anniversary-Journey-Mastery/dp/B0833F1T3V)

**问题所在**。假设你和智能体已经对齐了要构建什么。如果智能体仍然产出一堆垃圾，会发生什么？

这时你需要查看你的反馈回路。如果没有关于代码实际运行情况的反馈，智能体就会盲目飞行。

**解决办法**是你需要通常的那一整套反馈回路：静态类型、浏览器访问和自动化测试。

对于自动化测试来说，红-绿-重构循环至关重要。智能体先写一个会失败的测试，然后修复它。这有助于给智能体持续的反馈，从而产生好得多的代码。

我构建了一个可以插入任何项目的 **[`/tdd`](./skills/engineering/tdd/SKILL.md) 技能**。它鼓励红-绿-重构，并为智能体提供大量关于好测试与坏测试的指导。

对于调试，我还构建了 **[`/diagnosing-bugs`](./skills/engineering/diagnosing-bugs/SKILL.md)**，它将最佳调试实践封装成一个有纪律的循环，逐阶段把关。

### #4：我们造出了一团乱泥

> “**每一天**都要投资于系统的设计。”
>
> Kent Beck，[《解析极限编程》（Extreme Programming Explained）](https://www.amazon.co.uk/Extreme-Programming-Explained-Embrace-Change/dp/0321278658)

> “最好的模块是深模块。它们通过一个简单的接口提供大量功能。”
>
> John Ousterhout，[《软件设计的哲学》（A Philosophy Of Software Design）](https://www.amazon.co.uk/Philosophy-Software-Design-2nd/dp/173210221X)

**问题所在**。大多数用智能体构建的应用都很复杂，而且难以修改。因为智能体可以极大地加速编码，它们也加速了软件熵的增长。代码库以前所未有的速度变得越来越复杂。

**解决办法**是对代码设计采取一种全新的态度：关心代码的设计。

这已经内置在这些技能的每一层中：

- [`/to-spec`](./skills/engineering/to-spec/SKILL.md) 会就你所触及的模块向你提问，然后再创建规格说明

最关键的是，[`/improve-codebase-architecture`](./skills/engineering/improve-codebase-architecture/SKILL.md) 会调查代码库，寻找可以深化的机会，并把候选方案呈现在你面前。我建议每隔几天就在你的代码库上运行一次。它是一次调查，而不是一次救援：对于真正老旧的代码库，它会找到真正的候选方案，但不会替你把乱麻解开。

### 总结

软件工程基础比以往任何时候都更重要。这些技能是我竭尽所能的尝试，旨在将这些基础浓缩成可重复的实践，帮助你交付职业生涯中最好的应用。祝使用愉快。

## 参考

这些技能按一个维度划分：谁可以调用它们。**用户调用型（User-invoked）**技能只有在你输入它们时才能触达（例如 `/grill-me`）；它们的职责是编排。**模型调用型（Model-invoked）**技能可以由你调用，*或*在任务适合时由智能体自动触达；它们承载着可复用的纪律。用户调用型技能可以调用模型调用型技能，但永远不能调用另一个用户调用型技能。

### 工程

我每天用于代码工作的技能。

**用户调用型**

- **[ask-matt](./skills/engineering/ask-matt/SKILL.md)**：询问哪种技能或流程适合你的情况。它是本仓库中用户调用型技能的路由器。
- **[grill-with-docs](./skills/engineering/grill-with-docs/SKILL.md)**：盘问式访谈，同时构建你项目的领域模型，磨砺术语，并同步更新 `GLOSSARY.md` 和 ADR。
- **[triage](./skills/engineering/triage/SKILL.md)**：通过分诊角色的状态机流转问题（issues）。
- **[improve-codebase-architecture](./skills/engineering/improve-codebase-architecture/SKILL.md)**：扫描代码库以寻找深化机会，将它们呈现为一份可视化的 HTML 报告，然后逐一盘问你选中的方案。
- **[setup-matt-pocock-skills](./skills/engineering/setup-matt-pocock-skills/SKILL.md)**：为工程技能配置这个仓库（问题追踪工具、分诊标签、领域文档布局）。在使用其他工程技能之前，每个仓库运行一次。
- **[to-spec](./skills/engineering/to-spec/SKILL.md)**：将当前对话转化为一份规格说明，并发布到问题追踪工具。不做访谈，只是综合你们已经讨论过的内容。
- **[to-tickets](./skills/engineering/to-tickets/SKILL.md)**：将任何计划、规格说明或对话拆解成一组曳光弹式工单，每张工单都声明其阻塞边，写成本地文件中的文本，或问题追踪工具上的原生阻塞链接。
- **[implement](./skills/engineering/implement/SKILL.md)**：构建规格说明或一组工单所描述的工作，驱动 `/tdd` 在预先约定的接缝处进行，并在提交前以 `/code-review` 收尾。
- **[implement-spec](./skills/engineering/implement-spec/SKILL.md)**：在一个集成分支上实现整份规格说明。它将工单作为任务图运行，启动实现者子智能体处理已就绪的前沿任务以实现最大并发，然后以 `/code-review` 收尾。
- **[wayfinder](./skills/engineering/wayfinder/SKILL.md)**：将一大块工作（超过单个智能体会话所能容纳的量）规划成一张共享的决策工单地图，放在问题追踪工具上，并逐一解决它们，直到通往目标的道路清晰为止。
- **[retro](./skills/engineering/retro/SKILL.md)**：在一次会话之后，建议改进编码智能体的环境（导航、自动化检查、编码标准、引导文件、工具），最重要的排在前面。

**模型调用型**

- **[prototype](./skills/engineering/prototype/SKILL.md)**：构建一个用完即弃的原型来回答一个设计问题，可以是单个可分享的 HTML 文件（用于状态/逻辑问题），也可以是几个可以切换的、风格迥异的 UI 变体（用于界面问题）。
- **[diagnosing-bugs](./skills/engineering/diagnosing-bugs/SKILL.md)**：用于难缠 bug 和性能回归的有纪律诊断循环：构建一个能对该 bug 变红的反馈回路 → 最小化复现 → 提出假设 → 加入检测手段 → 修复 → 回归测试。
- **[research](./skills/engineering/research/SKILL.md)**：对照高可信度的一手来源调查一个问题，并将研究结果以带引用的 Markdown 文件形式记录在仓库中，由后台智能体运行。
- **[tdd](./skills/engineering/tdd/SKILL.md)**：采用红-绿-重构循环的测试驱动开发。一次构建一个纵向切片的功能或修复 bug。
- **[domain-modeling](./skills/engineering/domain-modeling/SKILL.md)**：积极构建和磨砺项目的领域模型：用术语表来质疑术语，压力测试边界情况，并同步更新 `GLOSSARY.md` 和 ADR。
- **[codebase-design](./skills/engineering/codebase-design/SKILL.md)**：用于设计深模块的共享纪律和词汇：大量行为藏在一个小接口之后，置于一个干净的接缝处，可通过该接口进行测试。
- **[code-review](./skills/engineering/code-review/SKILL.md)**：对自某个固定点以来的差异进行双轴审查：**标准**（它是否遵循仓库的编码标准，以及 Fowler 代码异味基线？）和 **规格**（它是否忠实实现了源头问题/规格？），由并行的子智能体运行，以免彼此污染。
- **[pr](./skills/engineering/pr/SKILL.md)**：拉取请求（pull request）正文应采取的形式：以能让改动清晰可懂的最小视觉呈现作为摘要、改动前后的证据证明它有效，以及一次合并危险性判定（单向门还是双向门，外加爆炸半径）。
- **[wizard](./skills/engineering/wizard/SKILL.md)**：生成一个交互式的 bash 向导，引导人完成只有他们才能执行的步骤：配置基础设施、设置凭证或 CI 密钥、走完一个不熟悉的第三方仪表盘，或运行一次性的迁移或切换。

### 生产力

通用工作流工具，不针对特定代码。

**用户调用型**

- **[grill-me](./skills/productivity/grill-me/SKILL.md)**：就一个计划或设计接受无情的访谈，直到设计的每个分支都得到解决。
- **[handoff](./skills/productivity/handoff/SKILL.md)**：将当前对话压缩成一份交接文档，以便另一个智能体可以继续这项工作。
- **[teach](./skills/productivity/teach/SKILL.md)**：在多次会话中教授用户一项新技能或新概念，使用当前目录作为有状态的教学工作区。
- **[to-questionnaire](./skills/productivity/to-questionnaire/SKILL.md)**：将一个只有某个人才能回答的决策转化为一份 Markdown 问卷，供对方异步填写，或一起开会时填写。它会盘问发送者（问卷是发给谁的、你需要从他们那里得到什么），而不是盘问主题本身。
- **[wait-what](./skills/productivity/wait-what/SKILL.md)**：在一条消息没传达到位的那一刻立即触发。智能体会使用你所缺少的背景、以及你 `GLOSSARY.md` 中的词汇，以通俗易懂的语言重新推介它。

**模型调用型**

- **[grilling](./skills/productivity/grilling/SKILL.md)**：就一个计划、决策或想法无情地访谈用户，直到设计的每个分支都得到解决。这是 `grill-me`、`grill-with-docs`、`triage`、`wayfinder` 和 `improve-codebase-architecture` 背后可复用的访谈原语。
- **[writing-for-agents](./skills/productivity/writing-for-agents/SKILL.md)**：为智能体撰写文档：技能、AGENTS.md/CLAUDE.md，以及任何智能体通过指针触达的文档。
