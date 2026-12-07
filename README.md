# OhMySkills

## 仓库简介

这是我在实际使用 AI Agent 的过程中，为解决学习、调研和交付问题而整理、改造并持续维护的技能集合。

每个技能对应一个独立目录，收录当前使用的技能文件；公开发布和安装入口统一放在 [SkillHub](https://skillhub.cn)。仓库用来保存技能结构、配套资源和版本记录，SkillHub 页面用来分发和一键安装。

若本机尚未安装 SkillHub 命令行工具，先按 [官方安装说明](https://skillhub.cn/install/skillhub.md) 完成安装。下表中的命令假设 `skillhub` 已可用，并默认安装到 WorkBuddy 的技能目录。

## 技能目录

| 中文名称 | 英文名称 | 一句话介绍 | 通过 SkillHub 安装 |
|---|---|---|---|
| [结构化学习教练](#structured-learning-coach) | [Structured Learning Coach](#structured-learning-coach) | 把新主题拆成 5 级学习路线和 5 份资料，用测试、复述和知识卡检查是否真的掌握；深度调研另存完整 Markdown 详细版。 | `skillhub install learning-coach-virgilzhang --namespace user_5ee3f67c --dir ~/.workbuddy/skills/` |
| [Bento 演示文稿技能](#bento-slides) | [bento-slides](#bento-slides) | 生成和编辑可离线打开的单文件演示文稿，把内容映射为图表、表格和转场，并提供本地缓存。 | `skillhub install bento-slides --namespace user_5ee3f67c --dir ~/.workbuddy/skills/` |

> 名称说明：`结构化学习教练` 是 SkillHub 的中文展示名称，`Structured Learning Coach` 是本仓库便于英文检索的译名；`bento-slides` 是 SkillHub 展示名称，`Bento 演示文稿技能` 是本仓库使用的中文说明名。

---

<a id="structured-learning-coach"></a>

## 结构化学习教练 / Structured Learning Coach

- 仓库目录：[`learning-coach-virgilzhang/`](./learning-coach-virgilzhang/)
- SkillHub 页面：<https://skillhub.cn/skills/user_5ee3f67c/learning-coach-virgilzhang>
- 当前版本：v2.3.3

### SkillHub 简介

不知道从何学，或资料收藏很多却总学不透？结构化学习教练用 AI 把新主题拆成 5 级成长路线，精选 5 份真正值得看的资料，再通过讲解、测试与复述找出并补齐知识漏洞。零基础可以直接开始，有基础可以先测再学，最终沉淀一份能复习、能分享的主题知识卡，让学习效率提高数倍。

### 详细介绍

#### 直接告诉它你想学什么

以本地 AI 视频生成为例。网上能搜到模型教程、部署命令、参数表和别人的成片，但都看一遍很费时间，也很难判断先学哪一块。

你告诉这个技能想学哪个主题、之前有没有接触过。它会先给出学习路线和资料，再陪你往下学。

#### 你会得到

**一条 5 级学习路线。**从入门到独立完成。当前要学的内容会详细展开，下一级也会提前说明，方便你知道学完这一级后往哪走。

**5 份配套资料。**每份都注明适合哪一级、重点读哪一节，哪些地方可以先跳过。你不用把每篇教程从头读到尾。

**当前这一级的讲义或自学指引。**想让 AI 直接教，就先读一篇整理好的讲义；想自己学，就按指引读资料，遇到不懂的再问。

**5 道检验题。**一次一道，答完会告诉你哪里答对了、哪里还没弄懂。之后请你自己复述一遍，AI 只补讲错漏的部分。

**一份持续更新的主题知识卡。**概念、流程、常见错误和检查方法都会放进去。支持 Markdown，也可以导出 HTML。

#### 按你的情况来用

**零基础。**直接从第 1 级开始，不用先做测试。

**接触过一些。**先答 3 道短题，不会的可以直接跳过。根据回答决定从哪级开始。

**只想弄懂原理。**题目答完，也能自己讲清楚，就算通过，不强制做作品。

**想动手做东西。**除了检验题，还要完成练习并提交实际成果。成果怎么检查，会提前说清楚。

**只想在方案前了解一个领域。**可以单独要一份简报，包括结论、主要分歧、常见的坑和还需要核实的信息，不必进入学习流程。

#### 可以直接复制这些话

- 我想学本地 AI 视频生成，之前完全没接触过。
- 我学过一些 RAG，先出 3 道题看看我该从哪级开始。
- 这一级你直接教我，讲完再考我。
- 把目前学过的内容整理成知识卡，并导出 HTML。
- 做方案前，先给我一份这个领域的一页简报。

#### 提前知道这几件事

AI 可以讲解和检查，但动手练习仍要你亲自完成。

只想理解一个领域时，不必为了交作业而交作业；要做实际项目时，也不能只靠答题代替练习。

版本和价格等信息变化很快。能核实的内容会附来源和日期，暂时查不到的会直接说明。

---

<a id="bento-slides"></a>

## Bento 演示文稿技能 / bento-slides

- 仓库目录：[`bento-slides/`](./bento-slides/)
- SkillHub 页面：<https://skillhub.cn/skills/user_5ee3f67c/bento-slides>
- 当前版本：v1.0.0

### SkillHub 简介

基于bento slides官方给claude code的skill，改造为适用于codebuddy、Workbuddy的skills，并加入了本地缓存能力

### 详细介绍

该技能在 SkillHub 未设置单独的自定义介绍，详情页默认展示技能说明文件。以下内容复用其发布包中的介绍段落：

> Create and edit Bento presentations — single-file .bento.html decks whose document is plain JSON in a "#bento-doc" script block. Use whenever the user wants a slide deck or presentation: starting from NOTHING (it downloads the latest Bento app from bento.page automatically), from source material, or by improving an existing .bento.html. Maps content to the right feature (charts, morph transitions, state slides, ken-burns, motion paths) instead of static text slides, then writes the document JSON in place. Full schema + recipes at https://bento.page/agents.md.

仓库中的 [`bento-slides/SKILL.md`](./bento-slides/SKILL.md) 保留了完整工作流，`assets/` 目录保留了离线模式需要的 Bento 运行壳和格式参考。
