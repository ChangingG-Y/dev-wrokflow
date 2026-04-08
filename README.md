# dev-workflow

面向大型 Java 项目和复杂迭代任务的 AI 开发流程 Skill，基于 GitHub Copilot / Claude 的 Skill 机制。

## 功能定位

六步法串联完整开发流程：

```
项目梳理 → 需求理解 → 方案设计 → 代码实现 → 代码审查 → Bug 修复
```

内置：
- 双主文档持久化记忆（`开发工作流记忆.md` + `项目需求逻辑梳理.md`）
- 候选方案与已确认事实严格分层
- 上下文不足时自动续接机制
- 公司数据库设计规范强约束（引用 `ai-coding` 仓）
- 公司接口设计规范强约束（引用 `ai-coding` 仓，含 Swagger 2.0 + YApi 兼容导入）

## 安装位置

将整个 `dev-workflow` 目录放到 Claude/Copilot 支持的 skill 路径下：

```
~/.claude/skills/dev-workflow/
```

或工作区内：

```
.github/skills/dev-workflow/
```

## 触发词

在对话中提到以下任一关键词即可触发：

| 类别 | 触发词示例 |
|------|-----------|
| 项目梳理 | 项目梳理、核心流程、业务逻辑、系统流程、现状分析 |
| 需求理解 | 需求分析、理解需求、整理需求、帮我梳理 |
| 方案设计 | 方案设计、技术设计、架构设计、怎么实现 |
| 数据库设计 | 数据库设计、建表、DDL、字段设计 |
| 接口设计 | 接口设计、API设计、Swagger、YApi、导入YApi |
| 代码实现 | 代码实现、开始写代码、帮我实现 |
| 代码审查 | 代码审查、Review、检查代码 |
| Bug 修复 | bug、报错、崩溃、异常、出错了 |
| 多轮续接 | 继续上一轮、接着做、继续分析、继续实现 |
| 其他 | 注释多一点、节省token、直接生成代码、中间记忆 |

## 与公司 ai-coding 仓的关系

本 skill 通过引用方式依赖公司 `ai-coding` git 仓中的规范文件，**不内嵌、不复制**公司规范内容：

- 数据库设计规范：`ai-coding/skills/mysql-design/`
- 接口设计规范：`ai-coding/skills/backend-api-design/`

当公司规范更新时，在公司 git 仓执行 `git pull` 即可，本 skill 不需要修改。

`ai-coding` 目录在本仓库中以 git submodule 形式存在（`.gitmodules` 未配置，直接作为目录引用）。

## 生成文件的 Git 忽略配置

dev-workflow 运行时会在**项目根目录**生成以下 AI 工作记忆文件，这些文件不应提交到各业务仓库：

```
开发工作流记忆.md
项目需求逻辑梳理.md
开发工作流方案.md
功能迭代方案.md
问题修复方案.md
重构分批方案.md
```

### 全局忽略（推荐）

已配置到 `~/.gitignore_global`，对本机所有 git 仓库生效：

```bash
# 查看当前全局 gitignore 路径
git config --global core.excludesfile

# 若未配置，执行以下命令
git config --global core.excludesfile ~/.gitignore_global
```

`~/.gitignore_global` 中已包含：

```
开发工作流记忆.md
项目需求逻辑梳理.md
开发工作流方案.md
功能迭代方案.md
问题修复方案.md
重构分批方案.md
```

### 项目级忽略（可选补充）

若某个项目的 `.gitignore` 需要单独配置，追加上述文件名即可。

## 目录结构

```
dev-workflow/
├── SKILL.md                    # 主入口，六步法流程定义
├── copilot-instructions.md     # 常驻硬规则（优先级高于 SKILL.md）
├── README.md                   # 本文件
├── ai-coding/                  # 公司规范仓（git 引用）
│   ├── skills/mysql-design/    # 数据库设计规范
│   └── skills/backend-api-design/  # 接口设计规范
└── reference/                  # 各阶段详细流程和模板
    ├── project-analysis.md     # 项目梳理
    ├── project-analysis-batching.md  # 梳理模式判定（轻量/标准/深度）
    ├── project-analysis-output.md    # 梳理输出模板（五块结构）
    ├── requirement.md          # 需求理解
    ├── design.md               # 方案设计（含 DB + 接口强约束）
    ├── db-design-rules.md      # 数据库设计入口规则
    ├── api-design-rules.md     # 接口设计入口规则
    ├── swagger-yapi-rules.md   # YApi 兼容 Swagger 生成规则
    ├── implementation.md       # 代码实现
    ├── review.md               # 代码审查
    ├── bug-fix.md              # Bug 修复
    ├── working-memory.md       # 开发工作流记忆.md 规范
    ├── project-logic-doc.md    # 项目需求逻辑梳理.md 规范
    ├── continuation.md         # 上下文续接机制
    ├── continue-prompt.md      # 续接提示模板
    ├── iteration-proposal.md   # 功能迭代方案模板
    ├── bugfix-proposal.md      # 问题修复方案模板
    ├── refactor-batch-proposal.md  # 重构分批方案模板
    └── proposal-doc.md         # 通用方案文档总则
```
