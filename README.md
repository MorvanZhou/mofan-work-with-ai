# mofan-work-with-ai

[English](README_EN.md)

**把《超越提示词工程，真正和 AI 长期协作的工作模式》变成你随时可唤起的 AI 协作搭档。**

配套教程全集：[莫烦x · 超越提示词工程](https://mofanx.com/tutorials/work-with-ai)

这不是一份“复述教程”的科普文档，而是一个**零依赖、纯文档、渐进式披露**的实战 Skill：当你在真实工作或学习里卡壳时，直接唤起 `/mofan-work-with-ai`，AI 会根据你的现场问题自动切入对应招式，**直接替你把事做完**。

## 安装

### 本地桌面 / IDE / CLI（推荐）

一行命令安装进你的个人全局工具箱（支持 Cursor、Claude Code、Codex、WorkBuddy、OpenCode 等支持 Skill 的 AI 应用）：

```bash
npx skills add morvanzhou/mofan-work-with-ai
```

### 网页版 AI

无法安装本地 Skill 时，直接复制 `skills/mofan-work-with-ai/SKILL.md` 及你当下需要的 `references/` 对应文件，粘贴到对话或项目知识库中即可使用。

## 在真实工作与学习中怎么用

通常你已经在和 AI 聊着某个具体任务了（已有对话上下文）。卡壳时不用重写长句子，直接唤起 `/mofan-work-with-ai` 加几个字，AI 会直接接住当前上下文动手帮你做：

### 1. 脑子还糊涂，不知道怎么开口（或资料太杂怕喂偏）

*场景：刚抛完一个模糊念头，或手里一堆文件不知道发哪几个*

- **你可以这样说**：
  - `"/mofan-work-with-ai 先采访我"`
  - `"/mofan-work-with-ai 该喂哪些文件"`
- **AI 会现场替你做**：直接接住你刚才的念头，按住不写长方案，先大白话复述目标，再抛 3 道带 A/B/C 选项的选择题帮你 30 秒对齐边界；资料过多时主动帮你收窄到只需 `@` 哪 1–2 个具体文件或片段。

### 2. AI 刚甩来一大段看不懂的方案，心里发虚怕白忙

*场景：上一轮 AI 刚给出一份长方案，怕方向跑偏或一把梭返工*

- **你可以这样说**：
  - `"/mofan-work-with-ai 查前提"`
  - `"/mofan-work-with-ai 验收反推"`
  - `"/mofan-work-with-ai 独立盲审"`
  - `"/mofan-work-with-ai 先切个小样"`
- **AI 会现场替你做**：直接针对上一轮方案按点切招——扒出“你明说的 vs AI 猜的前提”对照纠偏；拿你的亲眼验收底线揪出卡死步骤并改掉；在独立无上下文环境（或自动打包隐去来源的新窗复制块）里真·盲审挖坑；或先切出 2–5 分钟最小验证版小样让你亲眼挑方向。

### 3. 长期项目聊久了总忘规矩，或 `AGENTS.md` 越堆越乱

*场景：正在推进跨周项目、刚踩完一个坑，或发现规则文档越来越长*

- **你可以这样说**：
  - `"/mofan-work-with-ai 建 AGENTS.md"`
  - `"/mofan-work-with-ai 把这个坑补进 AGENTS.md"`
  - `"/mofan-work-with-ai 给 AGENTS.md 瘦身"`
- **AI 会现场替你做**：硬控 30–60 行只写项目特定红线（不塞常识）；记新坑时直接提取刚发生的教训并强制附带半句原因；瘦身拆分后还会给你一句“开空白新窗抽测复述”的闭环验证指令。

### 4. 重复活跑顺了想封装成 Skill，或迁移成跨项目复利工具箱

*场景：刚才这轮活刚跑顺、现有 Skill 扛不住了，或刚在新项目踩到通用坑*

- **你可以这样说**：
  - `"/mofan-work-with-ai 抽成项目 Skill"`
  - `"/mofan-work-with-ai 升级这个 Skill 目录"`
  - `"/mofan-work-with-ai 迁成全局 Skill"`
  - `"/mofan-work-with-ai 把这个坑回补全局 Skill"`
- **AI 会现场替你做**：直接回溯这轮真实跑通的步骤和纠正过的雷点提炼精简 `SKILL.md`（不凭空编造、不污染 `AGENTS.md`）；跨项目迁移时逐行剥离旧项目路径和专有模板，并顺手帮你在新项目 `AGENTS.md` 留一行指路防漏触发。

### 连这几个字都懒得选？

直接只发 `/mofan-work-with-ai`（或在对话里顺口说一句“用 mofan 帮我看看”）。AI 会先根据上一轮上下文猜你当下最需要哪招，或弹出 4 选 1 短菜单，回个数字就能直接进状态。

## 技能目录结构（渐进式披露）

本 Skill 严格遵循教程第四章实测验证的“轻入口 + 按需加载”原则，平时不挤占上下文书桌：

```text
skills/mofan-work-with-ai/
├── SKILL.md                             # 总控路由入口（<= 100 行）+ 全局避坑红线
└── references/
    ├── 01-align-and-context.md          # 第一章：反采访对齐 + 精准喂料
    ├── 02-control-and-verify.md         # 第二章：查前提 / 验收反推 / 独立盲审 / 最小验证版 Demo
    ├── 03-project-rules.md              # 第三章：新建 AGENTS.md + 活白板维护与瘦身
    └── 04-skill-compounding.md          # 第四章：沉淀项目 Skill + 目录拓展 + 跨项目全局迁移
```

## License

[MIT](LICENSE)
