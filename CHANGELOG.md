# Changelog

本 skill 遵循 [Semantic Versioning](https://semver.org/lang/zh-CN/) 与 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.0.0/) 规范。

---

## [1.0.1] - 2026-05-06

基于天蕊半导体（III-N 非极性衬底 Pre-A）实战案例迭代。

### Added
- **Step 0 · 稀疏素材识别**：当输入仅为"项目介绍"而非完整 BP 时，先产出"路演诊断页"（5 大缺口 + P0/P1/P2 补齐清单）。这是本轮最大收获：**creator 真实场景是稀疏素材，不是完整 BP**。
- **六维叙事模板**：`pitch-package` 输出默认按六维度主线组织：① 路演叙事打磨 · ② 商业 & 市场机会 · ③ 产品 & 运营数据 · ④ 竞争 & 护城河 · ⑤ Q&A 异议 · ⑥ 融资 · 估值 · 退出 —— 与 SKILL.md 六项能力一一对应，章节不再重复交叉。
- **一句话定位模板**：`For [客户] / 我们的 [产品] / 是目前 [差异点] 的 [品类]` 三段式固定结构。
- **估值三路交叉**：Path A 可比 · Path B 里程碑折现 · Path C IPO 折现，交集收敛成锚点。

### Changed
- **视觉令牌改版**：`assets/design-tokens.css` 从"深夜蓝 + 金色"改为"**日光纸本 + 书卷金**"浅色方案，阅读更友好，可直接打印；深色变体以 `[data-theme="dark"]` 保留。
- **Q&A 手册**：重排为六大类（市场 / 竞争 / 技术 / 数据 / 团队 / 估值退出），去除重复交叉。
- **讲稿浓缩视图**：讲稿从"整段撰写"改为"时间轴节奏卡"，每拍含"钩子句 + 证据点"，排练友好。
- **SKILL.md**：`## 4. 资产目录` 更新设计令牌说明；`## 7. 触发示例` 新增"我只有项目介绍没有 BP"示例。

### Validated
- 天蕊半导体 Pre-A 实战案例：从 9 页项目介绍出发，完整产出 1180 px 单页 HTML 路演三件套（24 KB 压缩前），覆盖诊断 + BP 大纲 + 讲稿浓缩 + Q&A Top 20 + SLO 异议 + 融资退出六章。

---

## [1.0.0] - 2026-05-05

### Added
- 首个公开版本。
- META 层：`SKILL.md`、`CHANGELOG.md`、`GLOSSARY.md`、`README.md`、`LICENSE`。
- ASSETS 层：`design-tokens.css`（演示向深色可读性方案）、`page-shells/pitch-deck-shell.md`（12 Slides 骨架）、三份核心模板（路演讲稿 / Q&A 手册 / 估值辩护）。
- REFERENCES 层：六项技能 SOP（叙事与 BP / 市场逻辑 / 产品技术翻译 / 竞争护城河 / Q&A 与异议 / 融资估值退出）+ case-studies 模板。
- 与 `investor-skill` 建立 companion 关系：BP 可用投资人视角自检。

### Design Principles
- 诚实大于漂亮：主动披露 + 正面处理，拒绝粉饰。
- 双视角审查：所有产出同时过路演者与投资人两道关。
- 叙事结构化：每页 BP 都回答投资人心里那个没说出口的问题。

---

## [Unreleased]

### Planned
- 增加不同阶段（种子 / Pre-A / B 轮 / Growth）的讲法差异化分册。
- 3-5 个脱敏 case-study（成功 / 失败 / 翻盘）。
- 更多产业垂直化模板（硬科技 / 消费 / SaaS / 生物医药）。
