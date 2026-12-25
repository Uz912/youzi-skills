# 端到端工作流说明

本仓库的 6 个 Skills 既可以单独调用，也可以按产品从定义到交付的顺序串联使用。

## 环节分工

| 阶段 | 负责方 | 对应 Skill | 主要产出 |
|---|---|---|---|
| 1. 产品想法与问题定义 | 人工 | —（可选 `build-agent-prompts` 搭脑暴搭档） | 明确目标用户、场景与核心取舍 |
| 2. 产品需求文档 | AI + 人工确认 | `write-youzi-prd` | 页面四列表 / 繁重信息分支表与文案表、待确认项 |
| 3. 推荐策略形式化 | AI + 算法/产品确认 | `formalize-recommendation-strategy` | 口径定义、数据摸底、数学公式、特征清单、伪代码、A/B 方案 |
| 4. 策略交叉审查 | AI + 产品拍板 | `review-recommendation-strategy` | 人话解读、双文档定位质疑清单、分级拍板清单 |
| 5. AI 辅助开发与界面文案 | 人工 + 编码 Agent / IDE | `ux-writer`（界面文案写/审） | 可运行的页面代码、文案策略卡与精简后的界面微文案 |
| 6. 前端质量验收 | AI + 人工复核 | `review-frontend-production` | 快速体检报告，或逐页逐组件台账、重构计划与验收清单 |

## 为什么把“形式化”和“评审”拆成两个 Skill

在实际协作中，让同一个角色既写公式又自己审公式，很容易默认把工程实现方便当成业务合理。拆成两个独立 Skill 后：
- `formalize-recommendation-strategy` 站在算法实现视角，强迫暴露模糊口径和未定参数；
- `review-recommendation-strategy` 站在产品和用户视角，专门抓隐藏默认值、边界偏差和排序公平性问题。
