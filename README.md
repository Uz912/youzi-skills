# Youzi Skills 🍊

一个产品经理在真实工作中持续打磨的 AI Skills 集合，涵盖产品需求表达、推荐策略形式化、策略交叉评审、前端质量验收与 AI Agent 工作流构建。

[English Version (README.en.md)](README.en.md)

---

## 为什么做这个项目

日常用 AI 做产品设计、写 PRD、和算法对齐推荐逻辑、再自己 Vibe Coding 落地前端时，单次写很长的提示词很难复用，而且换个对话就容易丢掉自己的判断标准。

我把这些反复验证过的工作习惯、交付格式、审查口径和验收清单拆成了独立的 Skill：

- 不是泛泛的“扮演资深产品经理”，而是把**什么情况该问什么、文档怎么组织、规则怎么落地、哪里不能瞎猜**写成可执行约束。
- 所有 Skill 都来自真实项目迭代，公开版本已移除个人项目背景、内部文档链接与真实业务数据。

## Skills 一览

| Skill | 解决的核心阶段 | 一句话说明 |
|---|---|---|
| [`build-agent-prompts`](skills/build-agent-prompts/SKILL.md) | AI Agent 构建 | 把抽象的角色描述转成场景化的判断依据、行动方式、交接与验收标准 |
| [`write-youzi-prd`](skills/write-youzi-prd/SKILL.md) | 产品需求文档 | 按页面与模块规则表写中文 PRD，自动区分常规四列表与繁重信息拆表模式 |
| [`formalize-recommendation-strategy`](skills/formalize-recommendation-strategy/SKILL.md) | 推荐策略形式化 | 把自然语言版推荐策略转成口径、数据摸底、数学公式、特征、伪代码与 A/B 实验方案 |
| [`review-recommendation-strategy`](skills/review-recommendation-strategy/SKILL.md) | 策略交叉评审 | 站在产品和用户视角逐节对照原策略与算法形式化文档，输出人话解读、质疑与拍板清单 |
| [`ux-writer`](skills/ux-writer/SKILL.md) | 界面文案与体验 | 四阶段界面文案设计助手（定策略→逐屏排信息→写→审），消除 AI 生成界面中的旁白废话与模板腔 |
| [`review-frontend-production`](skills/review-frontend-production/SKILL.md) | 前端质量验收 | 针对 Vibe Coding / 原型前端执行快速体检或逐页逐组件完整审查，附台账脚本与验收条件 |

## 每个 Skill 解决什么问题

### 1. `build-agent-prompts` — 构建 Agent 工作提示词
直接让 AI “当一个资深某某”往往只会得到空泛套话。这个 Skill 先围绕具体任务和交付用途，借用高度（Altitude）、深度（Depth）、广度（Range）三个视角把抽象能力翻译成可检查的动作、输入依赖、交接方式和完成标准，最后输出可直接复制到新对话使用的提示词块。

### 2. `write-youzi-prd` — 页面与模块规则表 PRD
写需求时最常见的问题是“展示和交互混在一起”或“复杂分支硬塞进一个表格格子”。这个 Skill 把 PRD 组织成**常规格式**（`原型图及 UI 注｜模块｜展示逻辑｜交互逻辑`）与**繁重信息表达格式**（流程说明 + 通用页面四列表 + 分支对应表 + 逐路径文案表），支持同一份文档里按模块混用，让设计能画、开发能做、测试能验收。

### 3. `formalize-recommendation-strategy` — 推荐策略形式化
产品写完自然语言策略后，研发常卡在口径模糊、缺失值怎么算、边界包不包含两端。这个 Skill 按六节输出研发可执行方案：**对齐口径 → 数据摸底 → 形式化公式 → 特征清单 → SQL/Python 伪代码与独立配置 → 离线回放与 A/B 实验**，把未决口径统一归入“待产品确认清单”，不替产品悄悄定默认值。

### 4. `review-recommendation-strategy` — 推荐策略双文档评审
拿到算法形式化方案后，产品很难一眼看出某个公式或默认值上线后会改变谁的曝光。这个 Skill 逐节对照“原策略”与“形式化文档”，输出三部分：**人话解读**（带假设用户样例）、**双文档定位的质疑清单**，以及按影响排序的**拍板清单**（影响排序结果 / 影响用户体验 / 仅写法问题）。

### 5. `ux-writer` — 界面文案设计助手
AI 写界面时常把“给用户看的话”写成“给提需求者的汇报”：按钮写成句子、空态像 PPT、报错只写“出错了”。这个 Skill 按四阶段工作：**定策略（定位、用户三问、语气表、词表）→ 逐屏排信息（常驻 / 按需 / 交给控件 / 不展示）→ 写 → 审**，支持直接审查代码、截图或文案清单，只改文案和文案所在控件，不乱动布局与配色。

### 6. `review-frontend-production` — 前端工程审查助手
AI 生成的前端经常“第一眼能看，一用全是边界坑”。这个 Skill 支持两种深度：
- **快速体检（quick）**：聚焦核心用户旅程，快速找出高优问题与修复顺序。
- **完整审查（full）**：逐页、逐状态、逐组件建立覆盖台账、重构任务和验收条件，并附带纯 Python 标准库的发现脚本与台账校验脚本（`scripts/discover_frontend.py`、`scripts/audit_ledger.py`）。

## 适合哪些人使用

- 需要独立写清需求、又经常和算法/研发对齐复杂规则的产品经理
- 用 AI 做独立产品与 Vibe Coding、希望上线前做一轮严肃工程自检的开发者
- 想把个人工作方法沉淀为可复用 AI Skill 的实践者

## 推荐工作流 🍊

下面是一条从想法到上线前验收的完整链路，明确区分哪些步骤已有 Skill 支持，哪些仍由人工或其他开发工具完成：

```text
产品想法（人工）
  ↓
产品需求文档（Skill: write-youzi-prd）
  ↓
推荐策略形式化（Skill: formalize-recommendation-strategy）
  ↓
策略交叉审查（Skill: review-recommendation-strategy）
  ↓
AI 辅助开发（人工 + 编码 Agent / IDE；界面文案配合 Skill: ux-writer）
  ↓
前端质量验收（Skill: review-frontend-production）
```

> 在上述任意环节中，如果需要先搭一个顺手的专用工作搭档或重构复杂提示词，可以随时调用 `build-agent-prompts`。

更多端到端衔接说明见 [docs/workflow.md](docs/workflow.md)，完整虚构演练示例见 [examples/workflow-demo.md](examples/workflow-demo.md)。

## 快速安装

克隆本仓库后，将需要的 Skill 目录复制到本地 AI Agent 工具的 skills 目录即可：

```bash
git clone https://github.com/Uz912/youzi-skills.git
cd youzi-skills

# 安装全部 6 个 Skills 到 Codex 本地目录
cp -R skills/* ~/.codex/skills/

# 或者只安装单个 Skill，例如 write-youzi-prd
cp -R skills/write-youzi-prd ~/.codex/skills/
```

如果使用其他支持本地 `SKILL.md` 目录规范的 Agent 工具，将目标路径替换为该工具对应的 skills 目录即可（安装前请先确认该工具的本地加载路径）。

### 本地自检（可选）

`review-frontend-production` 自带纯 Python 3 标准库测试（无需 `pip install`）：

```bash
cd skills/review-frontend-production
python3 -B -m unittest discover -s tests -v
python3 -B scripts/audit_ledger.py check examples/source-only/audit.json --require-plan
```

## 真实可用的调用示例

- **写 PRD**：
  > 使用 `$write-youzi-prd`，把下面这份「社区帖子举报与申诉」讨论纪要整理成中文 PRD。常规页面用四列表，举报原因多级分支拆出独立分支表和逐路径文案表，未定口径列到待确认项。

- **推荐策略形式化**：
  > 使用 `$formalize-recommendation-strategy`，把这份自然语言版「首页内容流冷启动与去重策略」转成研发可执行的形式化方案，参数未定处保留待确认编号，不要擅自填默认权重。

- **推荐策略交叉评审**：
  > 使用 `$review-recommendation-strategy`，对照原策略文档和这份算法形式化文档逐节核对，重点看新用户冷启动和缺失值处理有没有偏离原意，给我人话解读、质疑清单和拍板清单。

- **界面文案审查**：
  > 使用 `$ux-writer`，帮我审查当前前端项目里所有用户看得见的界面文案，先出文案策略卡、逐屏减法结果和按严重程度排序的修改表，不要直接改代码。

- **前端质量体检**：
  > 使用 `$review-frontend-production`，快速体检当前目录的前端项目，重点看表单提交、空态/报错态和移动端 375px 适配，先输出问题与修复顺序，不要直接改源码。

- **构建 Agent 提示词**：
  > 使用 `$build-agent-prompts`，帮我写一个用于「发版前自测清单核对」的 Agent 工作提示词，要求能独立复制到新对话里直接用。

## 工具兼容性

- **已实际验证**：Codex 本地目录加载（`~/.codex/skills/<skill-name>/SKILL.md`）；`review-frontend-production` 的辅助脚本在 macOS + Python 3 环境下已通过单元测试与样例台账校验。
- **规范兼容（未逐平台实测）**：每个 Skill 均为标准目录结构（根目录包含带 YAML Frontmatter 的 `SKILL.md`，以及可选的 `references/`、`scripts/`、`assets/`）。理论上兼容支持开放 `SKILL.md` 规范的 Agent 客户端，但不对未实际测试的平台做兼容性承诺。

## 更新计划

- 持续根据真实项目反馈微调现有 6 个 Skills 的边界条件与示例。
- 补充更多虚构业务场景的输入/输出对照示例。

## 贡献方式

欢迎通过 Issue 指出规则歧义、边界漏洞或提出使用反馈。提交前请先阅读 [CONTRIBUTING.md](CONTRIBUTING.md)。

## License

本项目采用 [MIT License](LICENSE) 开源。

## 作者

**柚子（Youzi）** 🍊 — 产品经理，日常用 AI 做产品设计、策略协作与独立开发。  
GitHub: [@Uz912](https://github.com/Uz912)
