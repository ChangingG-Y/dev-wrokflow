# 接口设计规范入口

## 主规范来源（直接读取，每次接口设计前必须读，不得靠记忆生成）

> **这四个文件是接口设计的唯一权威来源。不读这四个文件直接生成 swagger，输出视为不合规。**

文件路径（相对于本 skill 所在目录 `~/.claude/skills/dev-workflow/`，用 read_file 读取绝对路径）：

| 文件 | 绝对路径 |
|------|----------|
| 接口设计主规范 | `~/.claude/skills/dev-workflow/ai-coding/skills/backend-api-design/SKILL.md` |
| paths 结构模板 | `~/.claude/skills/dev-workflow/ai-coding/skills/backend-api-design/references/swagger2-root-paths-template.md` |
| definitions/parameters 片段 | `~/.claude/skills/dev-workflow/ai-coding/skills/backend-api-design/references/swagger2-definitions-parameters.md` |
| 交付自检清单 | `~/.claude/skills/dev-workflow/ai-coding/skills/backend-api-design/references/swagger2-delivery-checklist.md` |

上述文件包含：HTTP 规范（仅 GET/POST）、路由规范（小写+复数+连字符）、参数规范（camelCase）、BaseResponse 信封、分页/列表结构（Paginated_/List_）、SM4 敏感字段处理、description 要求、Swagger 2.0 完整模板。

**每次接口设计前必须读取上述四个文件，读完后才能开始生成 Swagger JSON。**

## dev-workflow 补充规则

以下规则在 `ai-coding/skills/backend-api-design/SKILL.md` 基础上补充，如有冲突以本规则为准：

### 1. 输出两个文件

接口设计完成后，同时在项目根目录输出：

| 文件 | 用途 |
|------|------|
| `swagger.json` | 标准版，含 `allOf` + `$ref`，用于契约评审和开发 |
| `swagger-yapi.json` | YApi 导入版，展开 allOf，详见 [swagger-yapi-rules.md](swagger-yapi-rules.md) |

两个文件均输出到**项目根目录**（不是 docs/ 子目录）。

### 2. 与方案文档联动

接口设计结果必须同步到：

- `开发工作流记忆.md` → `方案与决策` 中记录接口路径、关键入参/出参决策
- `项目需求逻辑梳理.md` → `第3节：主流程与子流程` 和 `第7节：外部依赖与交互` 维护接口列表及主要流程

### 3. 以 DDL 作为输入

若本轮已完成数据库设计，接口设计的字段类型、字段命名应与 DDL 对齐（camelCase 转换规则：数据库 `snake_case` → 接口 `camelCase`）。

### 4. 交付自检

输出 Swagger JSON 前，按 `ai-coding/skills/backend-api-design/references/swagger2-delivery-checklist.md` 逐项自检。
