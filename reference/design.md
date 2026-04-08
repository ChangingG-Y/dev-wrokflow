# 方案设计

开发流程第二步。基于需求文档设计技术方案，包括架构设计、模块划分、技术选型与接口定义。

## 使用时机

- 用户提到「方案设计」「技术设计」「架构设计」「怎么实现」
- 用户已完成需求分析，准备进入设计阶段
- 作为开发流程的第二步被调用

## Step 0：读取中间记忆文档

设计前先读取项目根目录下的 `开发工作流记忆.md` 与 `项目需求逻辑梳理.md`，确认：

- 当前任务目标是否已经稳定
- 需求范围和约束是否已有结论
- 是否存在之前遗留的设计决策或待确认问题

若记忆文档中缺少需求事实，先补齐再设计；不要跳过上游约束直接给方案。

若当前设计只是候选方案，还未得到用户确认：

- 优先按 [iteration-proposal.md](iteration-proposal.md) 或 [refactor-batch-proposal.md](refactor-batch-proposal.md) 输出 proposal
- 无法明确归类时，再按 [proposal-doc.md](proposal-doc.md) 输出 `开发工作流方案.md`
- 询问用户是否按此设计执行
- 确认后再把设计决策同步到 `开发工作流记忆.md`
- 并把模块设计、流程变化、状态变化写入 `项目需求逻辑梳理.md`

## Step 1：需求回顾

首先确认已有需求文档：
- 如有，快速回顾核心功能点与约束条件
- 如无，提示用户先完成需求分析，或简要收集关键信息

## Step 2：技术选型

根据需求约束选择合适的技术栈：

**选型维度**
- 语言/框架：根据项目类型、团队熟悉度、生态成熟度选择
- 数据存储：根据数据结构、查询模式、一致性要求选择
- 第三方服务：根据功能需求评估是否引入外部 API 或库

**选型原则**
- 优先使用项目已有的技术栈，避免引入不必要的复杂度
- 给出选型理由，必要时提供备选方案对比

## Step 3：架构设计

设计系统的整体结构：

**分层架构**（适用于大多数项目）
- 表现层：用户交互、界面渲染
- 业务层：核心逻辑、流程控制
- 数据层：数据存储、外部接口

**模块划分**
- 按功能职责划分模块，明确各模块边界
- 定义模块间的依赖关系与通信方式

**关键设计决策**
- 列出需要权衡的设计点（如同步 vs 异步、轮询 vs 推送）
- 给出选择及理由

## Step 4：数据模型设计

> **强约束：必须读取公司规范，不得凭记忆生成**

**执行顺序：**

1. 读取 [reference/db-design-rules.md](db-design-rules.md) — dev-workflow 入口规则（含文件路径清单和补充约束）
2. 按入口规则中指定的路径，依次读取公司 `ai-coding` git 仓的以下文件：
   - `ai-coding/skills/mysql-design/SKILL.md`
   - `ai-coding/skills/mysql-design/references/templates/template.sql`
   - `ai-coding/skills/mysql-design/references/templates/news.sql`
   - `ai-coding/skills/mysql-design/references/templates/stats.sql`
3. 按公司规范设计表结构、字段类型、索引、审计字段，输出 DDL 文件：
   - 命名规则：`{模块名}.sql`（如 `order.sql`、`news.sql`），输出到**项目根目录**
   - 若已有同名 SQL 文件，在原文件中追加新表，不另起文件
4. 结果同步到：
   - `开发工作流记忆.md` → `方案与决策`（记录表名、关键字段、索引决策）
   - `项目需求逻辑梳理.md` → 第6节：数据库与字段说明
5. DDL 完成后直接衔接 Step 5 接口设计，将表结构作为接口字段的输入

**非数据库场景**（如纯内存结构、DTO 等）：

描述核心类/接口结构即可，不需要读取上述规范文件。

## Step 5：接口设计

> **强约束：必须读取公司规范，不得凭记忆生成**

**执行顺序：**

1. 读取 [reference/api-design-rules.md](api-design-rules.md) — dev-workflow 入口规则（含文件路径清单和补充约束）
2. 按入口规则中指定的路径，依次读取公司 `ai-coding` git 仓的以下文件：
   - `ai-coding/skills/backend-api-design/SKILL.md`
   - `ai-coding/skills/backend-api-design/references/swagger2-root-paths-template.md`
   - `ai-coding/skills/backend-api-design/references/swagger2-definitions-parameters.md`
   - `ai-coding/skills/backend-api-design/references/swagger2-delivery-checklist.md`
3. 若本轮已完成数据库设计（Step 4），以 DDL 字段作为接口字段的输入（`snake_case` → `camelCase`）
4. 按公司规范生成接口设计，输出两个文件到**项目根目录**：

| 文件 | 用途 |
|------|------|
| `swagger.json` | 标准版，含 `allOf` + `$ref`，用于契约评审和开发 |
| `swagger-yapi.json` | YApi 导入版，展开 allOf，按 [swagger-yapi-rules.md](swagger-yapi-rules.md) 生成 |

5. 输出前按 `swagger2-delivery-checklist.md` 逐项自检
6. 结果同步到：
   - `开发工作流记忆.md` → `方案与决策`（记录接口路径、关键入参/出参）
   - `项目需求逻辑梳理.md` → 第3节/第7节

## Step 6：输出技术方案

按以下模板输出方案文档：

```
## 技术方案概述
[一段话描述整体技术思路]

## 技术选型
| 类别 | 选择 | 理由 |
|------|------|------|
| 语言 | xxx | xxx |
| 框架 | xxx | xxx |
| 数据库 | xxx | xxx |

## 架构设计
[架构分层说明，可配文字描述或伪架构图]

## 模块划分
| 模块 | 职责 | 依赖 |
|------|------|------|
| ModuleA | xxx | - |
| ModuleB | xxx | ModuleA |

## 接口设计
### 接口1：xxx
[接口定义]

### 接口2：xxx
[接口定义]

## 数据模型
### 表/类1：xxx
[字段定义]

## 关键设计决策
| 决策点 | 选择 | 理由 |
|--------|------|------|
| xxx | xxx | xxx |

## 实现计划
1. 第一步：实现 xxx
2. 第二步：实现 xxx
3. 第三步：集成测试
```

## Step 7：确认与交接

- 将技术方案呈现给用户，请求确认
- 标注任何风险点或待讨论的设计决策
- 将已确认的设计同步写回项目根目录下的 `开发工作流记忆.md`
- 将相关技术设计细节增量写回 `项目需求逻辑梳理.md`
- 至少更新：`当前阶段`、`方案与决策`、`关键约束`、`待确认问题`、`下一步`
- 确认后提示：「方案已设计完成，可使用 `代码实现` 进入下一阶段」

若当前对话上下文不足以继续设计：

- 按 [continuation.md](continuation.md) 同步并生成续接提示

## 注意事项

- 方案设计应与需求规模匹配，小功能不必过度设计
- 优先考虑简单方案，避免过早优化
- 如需求不明确，应返回需求阶段澄清，而非自行假设
- 若方案与记忆文档中的旧设计冲突，必须明确覆盖旧结论并标记变更原因
- 流程串联：需求理解 → 方案设计 → 代码实现 → 代码审查；上游来自需求理解，下游交付代码实现