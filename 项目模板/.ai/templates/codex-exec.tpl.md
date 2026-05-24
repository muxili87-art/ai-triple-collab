# Codex CLI 调用模板

## 关键任务（方案审议、高风险审查、架构决策、集成检查）

```bash
codex exec -m gpt-5.5 -c model_reasoning_effort='"high"' "读 .ai/codex-review.md 的审议请求部分。把你的审议结论写入 .ai/codex-review.md 的 Codex 结论部分。只写结论，不要复述请求。"
```

## 普通任务（小修改、配置、格式检查、简单执行）

```bash
codex exec -m gpt-5.4 -c model_reasoning_effort='"medium"' "读 .ai/deepseek-task-XX.md 的任务规格。审查 DeepSeek 写的代码是否符合规格。结果写入 .ai/review-result.md。小问题直接修复。"
```

## 使用注意

- 必须在项目目录内运行（需要 git init）。
- prompt 中明确指定要读哪个文件、结论写到哪个文件。
- 单次 prompt 控制在 500 字以内。
