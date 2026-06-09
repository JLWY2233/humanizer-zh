# humanizer-zh

中文论文、摘要、课程作业、报告和技术文档的降 AIGC 与人性化改写 Codex skill。

## 用途

这个 skill 用于在保留原文事实、术语、结构、编号和结论的前提下，降低中文学术/技术文本的机器写作痕迹。

工作流分为两轮：

- 第一轮：调整词汇和句法，让文本更接近自然的专家解释风格。
- 第二轮：清理残留的 AI 写作模式，包括空泛拔高、营销化表达、三段式堆叠、过度工整和聊天助手痕迹。

## 文件结构

- `SKILL.md`：skill 入口和核心流程。
- `references/rewrite-rules.md`：详细改写规则。
- `agents/openai.yaml`：agent 配置。

## 安装

将本仓库内容放入 Codex skills 目录，例如：

```text
$CODEX_HOME/skills/humanizer-zh
```

然后在 Codex 中通过 `humanizer-zh` 使用。