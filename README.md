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

不用背任何复杂提示词公式，遇到下面哪种真实场面，直接唤起 `/mofan-work-with-ai` 说人话就行：

### 1. 脑子还糊涂，不知道怎么跟 AI 开口（或资料太杂怕喂偏）

- **你可以这样说**：
  - `"/mofan-work-with-ai 我想把最近做的调研改成 5 分钟汇报，想法还很模糊，先采访我"`
  - `"/mofan-work-with-ai 我手里有十几个文件，不知道该喂哪些给你"`
- **AI 会现场替你做**：按住不直接写长方案，先用大白话复述目标，再只抛 3 道带 A/B/C 选项的选择题帮你 30 秒对齐边界；资料过多时主动帮你收窄到只需 `@` 哪 1–2 个具体文件或片段。

### 2. AI 甩来一大段看不懂的方案，心里发虚怕白忙

- **你可以这样说**：
  - `"/mofan-work-with-ai 刚才这套方案太长看不懂，先别解释细节，帮我查查你猜了哪些前提"`
  - `"/mofan-work-with-ai 中间步骤我不管，帮我拿我的验收底线反推体检下这个方案"`
  - `"/mofan-work-with-ai 这领域我完全外行，帮我做一次独立盲审挑刺"`
  - `"/mofan-work-with-ai 方向差不多了，先别一把梭全写完，切个最小验证版 Demo 让我先看效果"`
- **AI 会现场替你做**：按你的卡点动态切招，扒出“你明说的 vs AI 猜的前提”对照纠偏；拿你的亲眼验收底线揪出卡死步骤并改掉；在独立无上下文环境（或自动打包隐去来源的新窗复制块）里真·盲审挖坑；或先切出 2–5 分钟最小验证版小样让你亲眼挑方向。

### 3. 长期项目聊久了总忘规矩，或 `AGENTS.md` 越堆越乱

- **你可以这样说**：
  - `"/mofan-work-with-ai 帮我给当前项目建一份精简的 AGENTS.md"`
  - `"/mofan-work-with-ai 刚才这个坑带原因补进 AGENTS.md"`
  - `"/mofan-work-with-ai 我的 AGENTS.md 太长了，帮我瘦身并把长细则拆去子目录"`
- **AI 会现场替你做**：硬控 30–60 行只写项目特定红线（不塞常识），新增规矩强制附带半句原因，瘦身拆分后还会给你一句“开空白新窗抽测复述”的闭环验证指令。

### 4. 重复活跑顺了想封装成 Skill，或迁移成跨项目复利工具箱

- **你可以这样说**：
  - `"/mofan-work-with-ai 刚才这件事跑顺了，结合这轮做法和我纠正你的坑，帮我沉淀成当前项目的 Skill"`
  - `"/mofan-work-with-ai 这个纯文字 Skill 扛不住了，帮我看看要不要拓展 references / scripts / assets"`
  - `"/mofan-work-with-ai 把项目里的 xxx Skill 提纯迁移成跨项目可复用的全局 Skill"`
  - `"/mofan-work-with-ai 刚才在新项目踩了个通用坑，帮我回补进全局 Skill"`
- **AI 会现场替你做**：只从真实跑通的步骤和踩过的雷点提炼精简 `SKILL.md`（不凭空编造、不污染 `AGENTS.md`）；跨项目迁移时逐行剥离旧项目路径和专有模板，并顺手帮你在新项目 `AGENTS.md` 留一行指路防漏触发。

### 实在不知道选哪招？

直接只打 `/mofan-work-with-ai` 发送即可。AI 会先结合上一轮上下文猜一步，或弹出 4 选 1 症状菜单，回个数字就能直接进状态。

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
