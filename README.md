# 新项目省 Token 配置包

这是一个给新项目使用的 AI 协作模板。核心目标是：让 Claude、Codex、DeepSeek 每次只读取必要文件，减少重复上下文和无效 token 消耗。

## 适合谁

- 已经在使用 Claude Code / Codex / DeepSeek 做项目的人
- 能跟着教程复制命令、打开终端、进入项目目录的人
- 希望把需求、审议、执行、审查记录沉淀到项目文件里的人

## 不适合谁

- 完全不使用命令行的人
- 还没有 Claude Code / Codex / DeepSeek 账号或工具环境的人
- 希望模板自动完成所有项目管理、代码审查和部署的人

## 安装前提

使用前请确认你至少具备：

- macOS / Windows / Linux 任一系统
- 已安装 Git
- 已能打开终端或命令行工具
- 已能在项目中使用 Claude Code
- 如需 Codex 审议：已安装并登录 Codex CLI 或可使用 Codex 桌面端
- 如需 DeepSeek 执行：已准备好 DeepSeek 对话或本地执行环境

> 本配置包不包含任何 API Key、账号密码、cookie 或私有凭据。请不要把密钥写进 `.ai/`、`CLAUDE.md`、`AGENTS.md` 或任何准备分享给别人的文件。

## 前提：全局配置

本配置包假设你已完成全局配置（只需做一次，所有项目共享）：

- `~/.claude/CLAUDE.md`：三方协作规则（角色分工、流程、模型路由、省 token 守则）——**本仓库 `全局模板/CLAUDE.md` 提供完整可用版本，复制过去按需改即可**
- `~/.claude/settings.json`：常用操作免确认的权限规则

如果还没配置，请先把全局文件就位，再使用本模板。

## 5 分钟快速开始

### 1. 复制模板到你的新项目

```bash
cd 新项目省Token配置包
cp -R ./项目模板/. ~/Documents/my-new-project/
```

### 2. 填写项目信息

打开新项目的 `CLAUDE.md`，填写项目名、技术栈、部署方式。如有项目专属规则也写在里面。

### 3. 初始化 Git

```bash
cd /你的/新项目路径
git init
git add .
git commit -m "初始化项目结构"
```

### 4. 打开 Claude Code

在新项目目录启动 Claude Code，然后提出第一个测试需求：

```text
读 .ai/index.md，帮我把当前任务写入 .ai/task.md：做一个 hello 页面。
```

### 5. 检查是否安装成功

安装成功的标志：

- Claude 能先读取 `.ai/index.md`
- Claude 能按任务更新 `.ai/task.md`
- Codex 审议时能读取 `.ai/codex-review.md` 并把结论写回同一文件
- DeepSeek 执行后能把说明写入 `.ai/deepseek-output.md`

第一次使用建议先读：`项目模板/.ai/操作手册.md`。

## 包含文件

```text
全局模板/
└── CLAUDE.md                  ← 全局协作规则完整模板（放到 ~/.claude/）

项目模板/
├── CLAUDE.md                  ← 项目专属规则（通用规则已在全局 ~/.claude/CLAUDE.md）
├── AGENTS.md                  ← Codex 指令
├── .gitignore                 ← 排除无关文件和敏感文件
└── .ai/
    ├── index.md               ← 三方入口索引（省 token 核心）
    ├── task.md                ← 当前任务
    ├── decisions.md           ← 决策记录
    ├── progress.md            ← 开发进度
    ├── issues.md              ← 问题记录
    ├── codex-review.md        ← Codex 审议通道
    ├── review-result.md       ← 审查结果
    ├── knowledge-delta.md      ← Codex-only 知识沉淀缓冲区
    ├── deepseek-output.md     ← DeepSeek 执行说明
    ├── context.md             ← 项目术语表（三方共享，减少沟通歧义）
    ├── 操作手册.md            ← 速查手册
    ├── archive/               ← 归档目录
    │   └── tasks/             ← 已完成任务归档
    └── templates/
        ├── codex-review.tpl.md    ← 审议模板
        ├── deepseek-task.tpl.md   ← 执行任务模板
        ├── codex-exec.tpl.md      ← Codex CLI 调用模板
        └── handoff.tpl.md         ← Blocker 交接模板
```

## 省 Token 策略速查

实际节省取决于项目规模、任务复杂度和模型执行习惯。下面是典型使用场景下的参考收益，不是固定承诺。

| 策略 | 作用 | 说明 |
|------|------|------|
| index.md 入口索引 | 减少重复上下文 | AI 不扫全目录，按索引读必要文件 |
| 最小读取规则 | 减少无关文件读取 | 每轮优先只读 index + 当前任务相关文件 |
| 拆分模板 | 降低默认加载内容 | 长模板放入 `.ai/templates/`，不随主规则反复加载 |
| 模型切换 | 控制成本 | 日常任务用低成本模型，关键决策再升级 |
| 审查分级 | 减少不必要审查 | 低风险快速查，中高风险再交 Codex |
| 批量出任务 | 减少对话轮次 | 多个 DeepSeek prompt 一次性输出 |
| 任务归档 | 防止 `.ai/` 膨胀 | 完成任务移到 `archive/` |
| 停止条件 | 防止无底洞消耗 | 多轮失败后升级或调整方案 |
| 差异输出 | 降低冗余内容 | 尽量输出 patch/diff，不重复解释 |

## 安全注意事项

- 不要把 API Key、账号密码、cookie、私有仓库地址写进模板文件。
- 不要把个人本机路径写进 README、CLAUDE.md、AGENTS.md。
- 分享给别人前，先搜索这些关键词：`/Users/`、`Desktop`、`Documents`、`sk-`、`api_key`、`secret`、`token`、`password`、`Bearer`。
- 分享前删除 `.DS_Store`、日志文件、缓存目录和本地 IDE 配置。

## 这个包不负责什么

- 不保证任何模型 100% 按规则执行。
- 不替代产品经理、架构师或代码审查。
- 不包含任何付费模型额度或 API Key。
- 不负责具体项目的业务代码质量。

## 更新日志

### 2026-06-10

- **新增 `全局模板/CLAUDE.md`**：全局协作规则完整可用版（此前仓库只有项目模板，全局规则需要自己写）
- **项目模板 CLAUDE.md 大幅瘦身**（245 行 → 30 行）：通用规则移到全局模板，项目文件只写差异。原理：CLAUDE.md 每个会话都全文加载，全局+项目重复 = 同样的规则每次付两遍 token
- **新增"省 token 守则"**：按需读取（≤5 文件）/ 大内容落盘（>30 行写文件）/ 命令输出节制 / 不重复 / 单一主存放地
- **新增"约束落盘"规则**：对话中途口头定的长期约束必须当场写入文件——上下文压缩和新建会话都不保证保留口头约束
- **codex-exec 模板补充沙箱踩坑**：`codex exec` 默认只读沙箱，落盘任务必须加 `--full-auto`，否则静默失败且 exit code 为 0
