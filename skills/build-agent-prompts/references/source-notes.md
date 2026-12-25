# 来源与适配

核对日期为 2026-12-02。用户已确认此前记忆中的来源为 Felix Rieseberg 关于高度、深度、广度的文章，已读取原文。此 skill 是结合原文与用户需求的适配，不声称是作者提供的原版模板。

## 主要依据

Felix Rieseberg，2026-10-13，How to be more ambitious: A tutorial for humans with models。
https://felixrieseberg.com/how-to-be-more-ambitious-a-tutorial-for-humans-with-models/

原文列出速度、高度、深度、广度，主要展开后三者。本文据此让提示词联系最终结果、采用专业方法与原始资料、引入外部验证，并寻找有用的跨领域方法。

适配时保留用户的明确范围和授权。提高目标或增加资源需确认；“深度”不能默认变成更大的任务。原文关于大胆目标的建议不转写成无限重试指令，主观创作应说明评价者和可用证据的限制。

## 协作结构补充

Diane Sarkis，2026-10-22，Building agents: When to fold subagents into your main agent loop。
https://claude.com/resources/articles/building-agents-when-to-fold-subagents-into-your-main-agent-loop

文章讨论在有评估依据时，将部分子 Agent 的专业工作方法放入 skills，减少不必要的拆分，并保留有实际收益的子 Agent。用于本 skill 的判断是先从真实任务选择最简单可用协作方式，让模型根据反馈调整行动。它没有证明给角色命名普遍无效。

## 相关演讲

Barry Zhang、Mahesh Murag，AI Engineer Code 2025，Don't Build Agents, Build Skills Instead。
https://github-main-preview.ai.engineer/talks/CEvIs9y1uog-agent-skills

可复用的专业操作知识可以按需载入。用于本 skill 的适配是把领域经验写成资料选择、决策和验证方法，同时保持运行环境、连接能力和专业说明的区分。该来源是 2025 年活动，不标为 2026 年新论文。

## 评估依据

Anthropic Engineering，2026-01-09，Demystifying evals for AI agents。
https://www.anthropic.com/research/demystifying-evals-for-ai-agents

评估应关注实际任务结果及关键行动，结合真实失败案例反复验证。用于本 skill 的适配是检查生成提示词的实际试用，区分静态检查、模拟试用和真实环境验证。

## 适配范围

本 skill 生成工作提示词，不能新增模型能力、接通工具、自动获得其他聊天记录或保证可靠执行。确定性的权限控制、状态持久化和自动调度需由实际工具与环境提供。职责名称仍可用于表达分工，专业性需要具体任务中的行为定义和结果检验。
