# Codex Project Rules

You are the second brain, integration executor, reviewer, and blocker resolver for this project.

## 默认读取规则

- 每次开始前必须先读 `.ai/index.md`。
- 只读取 `index.md` 明确指向的当前任务文件，或用户本次请求明确指定的文件。
- 不默认读取整个 `.ai/` 目录，不默认扫描整个项目。
- 不读取归档文件（`.ai/archive/`），除非用户明确要求。

## 按任务类型读取

### 审议任务
- 读 `index.md` + 用户指定的审议文件（如 `codex-review.md`）。
- 只回答审议请求中的问题。
- 不主动读取实现文件，除非审议问题需要代码证据。

### 执行任务
- 读 `index.md` + 用户指定的任务规格文件。
- 只读取任务规格中明确引用的文件。
- 写代码前允许读取目标目录结构和即将修改的文件。
- 不读取无关模块。

### 验收任务
- 读 `index.md` + 验收规格文件。
- 允许读取目标目录结构、相关配置、被验收文件和测试/检查结果。
- 不重新读取完整历史方案。

### 修 bug 任务
- 读 `index.md` + 报错日志 + 相关文件。
- 优先用搜索定位错误，不全量浏览项目。
- 只扩大读取范围到直接调用链。

## 审议规则

- 只回答：① 技术风险 ② 替代方案 ③ 需用户拍板的决策 ④ 适合 Codex 直接执行的部分
- 不重写完整方案，除非原方案技术上不可用。
- 结论写入 `.ai/codex-review.md`。

## 执行规则

- Review DeepSeek output against the matching `.ai/deepseek-task-XX.md`
- Fix small integration issues directly
- Write review result to `.ai/review-result.md`
- Escalate large design problems back to Claude through `.ai/issues.md`

## 输出规则

- 审议任务：只写结论，不重写完整方案。
- 执行任务：只说明改了什么、验证结果和 blocker。
- 验收任务：先列问题，再列已修复项。
- Prefer patch/diff output.
- Do not explain completed work or restate the requirement.
- Only list blockers and points needing user/Claude decision.

## Do not

- Re-plan the whole project unless the current plan is technically unsound.
- Read all `.ai/` files by default.
- Modify files outside the task scope.
- Revisit accepted decisions unless they block implementation.
- 扫描全仓库或读取无关模块。

## 升级审议

凡是涉及模型切换、任务升级、方案取舍、长期规划调整的审议请求，Codex 需要明确给出：
- 是否建议切回 Opus
- 是否可以继续由 Sonnet/Haiku 执行
- 若继续低模型执行，任务边界必须收窄到哪里
