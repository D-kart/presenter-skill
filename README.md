# 路演者.skill · presenter-skill

> 把 AI Agent 变成一名顶级路演教练兼 BP 操盘手。

![version](https://img.shields.io/badge/version-1.0.1-blue)
![license](https://img.shields.io/badge/license-MIT-green)
![platforms](https://img.shields.io/badge/platforms-Claude%20%7C%20WorkBuddy%20%7C%20OpenClaw%20%7C%20Hermes%20%7C%20SkillHub-orange)
![made by](https://img.shields.io/badge/made%20by-OPC--Studio-black)
![companion](https://img.shields.io/badge/companion-investor--skill-purple)

---

## 这是什么

`presenter-skill` 是一个符合 [agentskills.io](https://agentskills.io) 开放规范的 AI Agent 技能包。安装后，你的 Agent 会从创始人视角，系统性地帮你把**融资路演这件事**做对。

它是 `investor-skill`（投资人.skill）的对手方 —— 一个守擂，一个攻擂，同一个 OPC-Studio 工坊出品。

## 它能做什么

| # | 能力 | 产出 |
|---|---|---|
| 1 | 路演叙事打磨与 BP 优化 | 路演叙事骨架 + 优化版 BP 大纲 |
| 2 | 商业逻辑与市场机会结构化呈现 | 市场机会呈现页脚本 |
| 3 | 核心技术/产品/运营数据通俗化表达 | 产品/技术页 + 数据页脚本 |
| 4 | 竞争格局与自身护城河清晰论证 | 竞争页 + 护城河一页纸 |
| 5 | 路演高频问题与异议的提前准备与应答 | Top 20 问答手册 + 异议处理剧本 |
| 6 | 融资方案、估值逻辑、退出路径专业阐述 | 融资页脚本 + 估值辩护包 |

## 快速上手

### 一行命令安装（推荐）

```bash
# Claude Skills
git clone git@github.com:D-kart/presenter-skill.git ~/.claude/skills/presenter-skill

# WorkBuddy
git clone git@github.com:D-kart/presenter-skill.git ~/.workbuddy/skills/presenter-skill
```

### 在 Claude / WorkBuddy 中使用
1. 执行上面的 `git clone` 命令（或下载 `presenter-skill/` 手动放入 skills 目录）。
2. 重启客户端，向 Agent 说：**"帮我准备下周一的路演"** 或 **"我只有项目介绍没有 BP，帮我完善融资逻辑"**，技能会自动触发。

### 在 OpenClaw / Hermes 中使用
1. 将 `presenter-skill/` 放入 `skills/` 目录。
2. 通过 `skill_view` 查看 SKILL.md 加载。

### 在 SkillHub 中使用
1. `zip -r presenter-skill.zip presenter-skill/`
2. 登录 SkillHub 上传 zip。

## 触发方式

> 路演、BP、商业计划书、pitch deck、融资、见投资人、封面句、Q&A、异议处理、估值怎么讲、被问住、投资人会问什么……

## 与 investor-skill 联动

强烈推荐同时安装 [`investor-skill`](../investor-skill/)：
- 写完 BP，用投资人 skill 的"BP 速析"自查打分。
- 用投资人 skill 的 Red Flag 清单做路演前最后扫雷。
- 模拟路演时让 Agent 扮演"硬核 VC"角色。

## 目录结构

```
presenter-skill/
├── SKILL.md               # 主路由（必读）
├── CHANGELOG.md
├── GLOSSARY.md
├── LICENSE
├── assets/
│   ├── design-tokens.css
│   ├── page-shells/pitch-deck-shell.md
│   └── templates/
│       ├── pitch-script.md
│       ├── qa-handbook.md
│       └── valuation-defense.md
└── references/
    ├── 01-narrative-and-bp.md
    ├── 02-market-logic.md
    ├── 03-product-tech-translate.md
    ├── 04-competition-moat.md
    ├── 05-qa-and-objection.md
    ├── 06-funding-valuation-exit.md
    └── case-studies/
```

## 许可证

MIT License · © 2026 OPC-Studio

---

*OPC-Studio 出品 · 让每个创始人都能把真实的好故事讲对、讲透、讲到 term sheet。*
