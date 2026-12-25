# Contributing

感谢你对 **Youzi Skills 🍊** 的关注。

## 反馈与建议

如果你在使用某个 Skill 时发现：
- 规则表述有歧义或相互冲突
- 某个常见场景下触发不准确或遗漏关键边界
- 文档中的相对链接、脚本或示例存在问题

欢迎直接提 Issue，并尽量附上：
1. 涉及的 Skill 名称
2. 你的使用场景或脱敏后的输入示例
3. 期望行为与实际输出的差异

## 提交 Pull Request

1. 保持每个 Skill 的独立性，不引入特定公司的内部规范、私有路径或真实业务数据。
2. 遵循现有目录规范：每个 Skill 位于 `skills/<skill-name>/`，根目录必须包含合法 YAML Frontmatter 的 `SKILL.md`。
3. 如修改 `review-frontend-production` 的脚本或台账协议，请先运行自带回归测试：
   ```bash
   cd skills/review-frontend-production
   python3 -B -m unittest discover -s tests -v
   ```
4. 请勿提交 `.DS_Store`、`__pycache__`、日志、密钥或个人配置。
